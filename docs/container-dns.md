# Names inside the container (DNS)

The server runs in a container, and every connection it makes starts there: to the vault, to the
git remote, to your identity provider. A container looks names up in its own way, and that is often
not the host's way. A name that works in a terminal on the host can still fail inside the container.
This page shows how to tell when that is happening and how to fix it for good.

## What it looks like

| Where | What you see |
| --- | --- |
| *Connections*, adding or checking a vault | `Can't reach ldaps://vault.example.com:636: the name vault.example.com doesn't resolve from the server (no DNS answer). …` |
| The sign-in check (top bar, *Connections* list) | `Can't reach the vault at ldaps://vault.example.com:636: the name vault.example.com doesn't resolve from here …` |
| Releases before 0.100.0 | `Can't reach ldaps://vault.example.com:636: vault.example.com`, as if the name were in twice. It is the same problem: Java reports a name it can't look up by repeating the bare name. |
| Cloning, fetching or pushing a remote repository | `Could not resolve host: git.example.com` |
| Signing in through your identity provider (team server) | the sign-in fails; the server log (`docker compose logs idmweb`) says why |
| `docker exec idmweb idm …` against a vault | the same messages as the page |
| The release notice | nothing happens; a server that can't reach GitHub just never shows it |

A name that resolves but whose port doesn't answer looks different: `Connection refused` or
`connect timed out`. That is a firewall or listener problem, not DNS, and nothing on this page
fixes it.

## Check from inside the container

Run these on the host. The local install's container is called `idmweb`; for a team server, use
your service's name (`docker compose exec idmweb …`). With Podman, use `podman` in place of
`docker`.

```bash
docker exec idmweb getent hosts vault.example.com
```

An address in the output means the container can resolve the name. No output means it can't. Then
compare with the host:

```bash
getent hosts vault.example.com
```

If the host prints an address and the container doesn't, this page is the fix. To see what the
container uses for lookups:

```bash
docker exec idmweb cat /etc/resolv.conf
docker exec idmweb cat /etc/hosts
```

Once the name resolves, check that the port answers from inside the container:

```bash
docker exec idmweb curl -sv --max-time 5 telnet://vault.example.com:636
```

A line saying `Connected to` means the network path is open (the command then waits until
`--max-time` ends). A timeout or `Connection refused` means DNS is fine and something else blocks
the port.

## Why the container doesn't see the name

The host can resolve the name in several ways that a container doesn't share:

- **The host's `/etc/hosts`.** Docker doesn't copy it into the container. Podman does by default
  (`base_hosts_file` in `containers.conf`), unless that was changed.
- **A local resolver on the host,** such as systemd-resolved's `127.0.0.53` or a `dnsmasq` on
  `127.0.0.1`. Inside the container, `127.0.0.1` is the container itself. The container runtime has
  to find the real upstream servers instead, and it can end up with servers that don't know your
  internal names. Docker falls back to public DNS servers when it finds no other.
- **A VPN's DNS.** Many VPN clients send internal names to the VPN's DNS server only for the host's
  own lookups. A container, or the virtual machine that Docker Desktop and WSL 2 run containers in,
  may not get that routing.
- **A search domain.** On the host, `vault` may resolve because the host appends `corp.example.com`.
  The container may not have the same search domains. Use the full name in the address.

## Fix it

Pick one way. Each one starts with your vault's full name and an address or DNS server that the
host already uses successfully.

### 1. Add the name to the container (one or a few names)

This is the most direct fix. It works whatever the container's DNS does.

- **The local install** (`compose.yml` in your folder): add `extra_hosts` to the `idmweb` service:

  ```yaml
  services:
    idmweb:
      extra_hosts:
        - "vault.example.com:10.1.2.3"
  ```

  Then run `docker compose -f "$HOME/idmweb/compose.yml" up -d` (Podman: the two-file command in
  [quickstart.md](quickstart.md#podman)). Compose recreates the container with the new setting. **`setup` writes `compose.yml` again on every run, including an upgrade.**
  Add the lines again after each `setup`, or use one of the fixes in steps 3 and 4, which `setup`
  doesn't touch.
- **`docker run` or `podman run`:** add `--add-host vault.example.com:10.1.2.3` and recreate the
  container: remove it, then run it again.
- **A team server:** add `extra_hosts` to the server's service in your own compose file. You own
  that file, so the lines stay.

### 2. Give the container the DNS server that knows the name

Use this when there are many internal names, or the addresses change.

- **Compose:** `dns: ["10.1.2.53"]` on the service, and `dns_search: ["corp.example.com"]` if you
  rely on a search domain. The same note about `setup` applies to the local install.
- **`docker run` or `podman run`:** `--dns 10.1.2.53`, and `--dns-search corp.example.com`.

### 3. Set it for every container on the host (survives `setup`)

- **Docker on Linux:** set `"dns": ["10.1.2.53"]` in `/etc/docker/daemon.json`, then
  `sudo systemctl restart docker` and recreate the container.
- **Podman:** set `dns_servers = ["10.1.2.53"]` under `[containers]` in `containers.conf`. That is
  `~/.config/containers/containers.conf` for rootless Podman, or `/etc/containers/containers.conf`
  for every user. Podman also copies the host's `/etc/hosts` by default, so a line there reaches
  new containers too. Recreate the container afterwards.
- **Docker Desktop (macOS, Windows):** the same `"dns"` setting is under *Settings → Docker
  Engine*. Docker Desktop uses the host's resolver by default, so first check whether a VPN is the
  cause (step 4).

### 4. VPNs, WSL 2 and Docker Desktop

- **WSL 2 (Docker inside WSL, or Docker Desktop's WSL backend):** a VPN on Windows often breaks name
  lookups inside WSL. Turning on DNS tunneling in `%UserProfile%\.wslconfig` usually fixes it:

  ```ini
  [wsl2]
  dnsTunneling=true
  ```

  Then run `wsl --shutdown` and start again. Older WSL versions don't have this setting; there, set
  `generateResolvConf = false` in `/etc/wsl.conf` and write the VPN's DNS server into
  `/etc/resolv.conf` yourself.
- **A VPN on macOS or Linux:** check the VPN client for a setting that sends all DNS through the
  VPN. Otherwise, use step 1 or 2 with the VPN's DNS server or the vault's address.

### 5. The vault is on the same machine as the container

`localhost` and `127.0.0.1` inside the container mean the container, not the host. Use the host's
own name, if the container can resolve it. Otherwise use the name the runtime gives the host:

- Podman: `host.containers.internal`.
- Docker Desktop: `host.docker.internal`.
- Docker on Linux: add `extra_hosts: ["host.docker.internal:host-gateway"]` first.

eDirectory must listen on an address the container can reach, not only on `127.0.0.1`. The
vault's certificate carries its real name, not `host.containers.internal`. Either pin the
certificate on the *Connections* page, or keep the real name and map it with `extra_hosts` (step
1) to the host's address.

## Name, not IP address

It's tempting to type the vault's IP address instead of its name. Keep the name in the address:
the vault's certificate is issued to the name, so an address with an IP fails the certificate check
unless the certificate also lists that IP. The exception is a certificate you pinned on the
*Connections* page: a pinned certificate is trusted whatever name it carries. Fixing the name
lookup (steps 1–4) avoids the question.

## After the fix

- In the page, press **Try again** next to the address, or reopen *Connections*.
- From the host: `docker exec idmweb getent hosts vault.example.com` prints the address.
- For a remote repository, use *Get latest main* or open a branch again. Git looks the name up on
  each fetch.

## See also

- [quickstart.md](quickstart.md): the local install, *Vaults* and *Podman*.
- [hosted-install.md](hosted-install.md): the team server's own DNS (the public name and TLS).
- [upgrading.md](upgrading.md): what `setup` keeps and what it writes again.
