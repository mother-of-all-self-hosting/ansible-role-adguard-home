<!--
SPDX-FileCopyrightText: 2020 - 2024 MDAD project contributors
SPDX-FileCopyrightText: 2020 - 2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Julian-Samuel Gebühr
SPDX-FileCopyrightText: 2023, 2026 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024 - 2025 Suguru Hirahara
SPDX-FileCopyrightText: 2024 MASH project contributors
SPDX-FileCopyrightText: 2024 Sergio Durigan Junior

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up AdGuard Home

This is an [Ansible](https://www.ansible.com/) role which installs [AdGuard Home](https://adguard.com/en/adguard-home/overview.html) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

AdGuard Home is a network-wide DNS software for blocking ads & tracking.

See the project's [documentation](https://adguard.com/kb/) to learn what AdGuard Home does and why it might be useful to you.

> [!WARNING]
> Running a public DNS server is not advisable. You'd better install AdGuard Home in a trusted local network, or adjust its network interfaces and port exposure (via the variables you can find on the section below about [opening ports](#open-ports)) so that you don't expose your DNS server publicly to the whole world. If you're exposing your DNS server publicly, consider restricting who can use it by adjusting the **Allowed clients** setting in the **Access settings** section of **Settings** -> **DNS settings**.

## Prerequisites

### Open ports

You may need to open the following ports on your server:

- `53` over **TCP**, controlled by `adguard_home_container_dns_tcp_bind_port` — used for DNS over TCP
- `53` over **UDP**, controlled by `adguard_home_container_dns_udp_bind_port` — used for DNS over UDP

With the default bridge networking, Docker automatically opens these ports in the server's firewall, so you likely don't need to do anything. If you use another firewall in front of the server, you may need to adjust it. With [host networking](#using-host-networking), you need to open the necessary ports in the host's firewall yourself.

By default, those ports will be exposed by the container on **all network interfaces**. To expose these ports only on **some** network interfaces, add the following configuration to your `vars.yml` file:

```yaml
# Expose only on 192.168.1.15
adguard_home_container_dns_tcp_bind_port: '192.168.1.15:53'
adguard_home_container_dns_udp_bind_port: '192.168.1.15:53'
```

On hosts where the `systemd-resolved` stub listener is active, exposing the ports on all interfaces fails; see [Running alongside systemd-resolved](#running-alongside-systemd-resolved) for the required configuration.

## Adjusting the playbook configuration

To enable AdGuard Home with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# adguard_home                                                         #
#                                                                      #
########################################################################

adguard_home_enabled: true

########################################################################
#                                                                      #
# /adguard_home                                                        #
#                                                                      #
########################################################################
```

### Set the hostname

To enable AdGuard Home you need to set the hostname as well. To do so, add the following configuration to your `vars.yml` file. Make sure to replace `example.com` with your own value.

```yaml
adguard_home_hostname: "example.com"
```

After adjusting the hostname, make sure to adjust your DNS records to point the domain to your server.

>[!WARNING]
> When hosting under a subpath with `adguard_home_path_prefix`, there are quirks caused by [this bug](https://github.com/AdguardTeam/AdGuardHome/issues/5478), such as:
>
> - upon initial usage, you will be redirected to `/install.html` and would need to manually adjust this URL to something like `/adguard-home/install.html` (depending on your `adguard_home_path_prefix`). After the installation wizard completes, you'd be redirected to `/index.html` incorrectly as well.
>
> - every time you hit the homepage and you're not logged in, you will be redirected to `/login.html` and would need to manually adjust this URL to something like `/adguard-home/login.html` (depending on your `adguard_home_path_prefix`)

### Using host networking

By default, AdGuard Home runs in a dedicated Docker bridge network. To use the host's network instead, as required by [AdGuard Home's DHCP server](https://adguard-dns.io/kb/adguard-home/docker/#dhcp-server), add the following to your `vars.yml` file:

```yaml
adguard_home_container_network: host
```

In this mode, the role skips Docker network creation and deletion, DNS port publishing, the custom container hostname, and connections to additional container networks (including networks supplied by the MASH playbook). The `adguard_home_container_dns_tcp_bind_port` and `adguard_home_container_dns_udp_bind_port` settings have no effect. Configure listening addresses and ports in AdGuard Home itself, and ensure they do not conflict with other services on the host. Remove any port publishing arguments you added to `adguard_home_container_extra_arguments_custom`.

The web interface also listens directly on the host (port `3000` during initial setup). If using Traefik, keep the web interface on port `3000` and ensure Traefik can reach the host, as described in its [host networking documentation](https://doc.traefik.io/traefik/reference/install-configuration/providers/docker/#host-networking). When accessing AdGuard Home directly without Traefik, set `adguard_home_container_labels_traefik_enabled: false` and use `http://<server-ip>:3000` for initial setup.

Host networking does not enable or configure DHCP by itself. Configure it in AdGuard Home after installation; see the upstream [DHCP documentation](https://adguard-dns.io/kb/adguard-home/dhcp/). DHCP also needs raw socket permissions, which this role's default container capabilities do not grant. Additional capabilities can be supplied via `adguard_home_container_extra_arguments_custom`; non-root containers may also encounter the upstream [DHCP permissions issue](https://github.com/AdguardTeam/AdGuardHome/issues/8319).

### Running alongside systemd-resolved

This section applies to the default bridge networking. If you use [host networking](#using-host-networking), follow the instructions in that section instead.

On hosts where `systemd-resolved` is active, its stub listener occupies port `53` on `127.0.0.53` (and, on some systems, `127.0.0.54`). Publishing AdGuard Home's DNS ports on the default `0.0.0.0:53` overlaps those addresses, and the container fails to start with:

> Error response from daemon: failed to set up container networking: driver failed programming external connectivity on endpoint ...: failed to bind host port 0.0.0.0:53/tcp: address already in use

On such hosts, instead of disabling the stub listener, publish AdGuard Home on specific addresses rather than `0.0.0.0`, and optionally route the host's own lookups through it.

Add the following configuration to your `vars.yml` file:

```yaml
# Publish DNS on a specific address (e.g. the public IP) instead of 0.0.0.0
adguard_home_container_dns_tcp_bind_port: "1.2.3.4:53"
# The UDP bind port inherits the TCP bind port by default

# Also publish on loopback so the host itself can use AdGuard Home
# (systemd-resolved forwards here)
adguard_home_container_extra_arguments_custom:
  - "-p 127.0.0.1:53:53/tcp"
  - "-p 127.0.0.1:53:53/udp"
```

To make the host resolve through AdGuard Home, configure `systemd-resolved`'s upstream resolver to use a published address (e.g. `127.0.0.1`); do not point `/etc/resolv.conf` at it directly. The exact procedure depends on the host's network configuration. For example, with `netplan` and an interface using DHCP, add the following to the interface and run `sudo netplan try`:

```yaml
      dhcp4-overrides:
        use-dns: false
      nameservers:
        addresses: [127.0.0.1]
```

Disabling the interface's DHCP-provided DNS servers (via `dhcp4-overrides`) is required: `systemd-resolved` queries the global, per-link and link-provided DNS servers in parallel, so leaving them in place would only route some lookups through AdGuard Home.

> [!NOTE]
> On the host, the `systemd-resolved` stub listener stays enabled, so `/etc/resolv.conf` continues to point at `127.0.0.53`. Other split-DNS routes configured on the host are preserved as well.

Configure AdGuard Home's upstream DNS servers (via the set up wizard or the web interface) to external resolvers, such as `9.9.9.9`. Do **not** use an address that resolves back to AdGuard Home itself (e.g. `127.0.0.1` or `127.0.0.53`), as that would create a loop.

> [!WARNING]
> When the host resolves through AdGuard Home, DNS resolution is unavailable while the AdGuard Home container is down. The role already configures `Restart=always`.

### Extending the configuration

There are some additional things you may wish to configure about the service.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file. You can override settings (even those that don't have dedicated playbook variables) using the `adguard_home_environment_variables_additional_variables` variable

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, AdGuard Home becomes available at the specified hostname like `https://example.com`.

To get started, open the URL with a web browser, and follow the set up wizard.

On the set up wizard, **make sure to set the HTTP port under "Admin Web Interface" to `3000`**. This is the in-container port that our Traefik setup expects and uses for serving the install wizard to begin with. If you go with the default (`80`), the web UI will stop working after the installation wizard completes.

Things you should consider doing later:

- increasing the per-client Rate Limit (from the default of `20`) in the **DNS server configuration** section in **Settings** -> **DNS Settings**
- enabling caching in the **DNS cache configuration** section in **Settings** -> **DNS Settings**
- adding additional blocklists by discovering them on [Firebog](https://firebog.net/) or other sources and importing them from **Filters** -> **DNS blocklists**
- reading the AdGuard Home [README](https://github.com/AdguardTeam/AdGuardHome/blob/master/README.md) and [Wiki](https://github.com/AdguardTeam/AdGuardHome/wiki)

## Troubleshooting

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu adguard-home` (or how you/your playbook named the service, e.g. `mash-adguard-home`).

### Workaround for the issue related non-root account

Adguard Home does not currently support being setup with a non-`root` account (refer to [issue](https://github.com/AdguardTeam/AdGuardHome/issues/4714)). As the playbook uses the user `mash` when starting services, you will likely encounter the following error when `adguard-home.service` tries to start for the first time:

```txt
mar 02 19:11:59 $hostname adguard-home[872496]: 2024/03/02 18:11:59.706251 [info] Checking if AdGuard Home has necessary permissions
mar 02 19:11:59 $hostname adguard-home[872496]: 2024/03/02 18:11:59.706257 [fatal] This is the first launch of AdGuard Home. You must run it as Administrator.
```

You can workaround this issue by editing `adguard-home.service` and temporarily make it start Adguard Home as the `root` user for the first time, and then revert it back to using a regular user afterwards. Follow the steps below, which require you to be `root` to execute the commands. The commands use the default service name (`adguard-home`), so adjust them if your playbook names the service differently (e.g. `mash-adguard-home`).

1. Run `systemctl edit --full adguard-home.service` to edit Adguard Home's service file and remove or comment out the line starting with `--user` (e.g. `--user=996:3992 \` — the numbers represent the uid/gid of the `mash` user, so your values may be different):

    ```txt
    ExecStartPre=/usr/bin/env docker create \
                            --rm \
                            --name=adguard-home \
                            --log-driver=none \
                            --user=996:3992 \  <--- remove temporarily
    ```

2. Run `systemctl restart adguard-home.service` to restart the service.
3. Perform the first time setup as documented under [usage](#usage).
4. Run `systemctl stop adguard-home.service` to stop the service.
5. Run `chown -R mash:mash /mash/adguard-home/workdir` to change ownership of the files created during the first-time setup from `root` to `mash`. Optionally, use `ls -ll /mash/adguard-home/workdir` to check the file ownership before and after running `chown`.
6. Run the playbook again to rebuild `/etc/systemd/system/adguard-home.service` and start AdGuard Home again: `just install-service adguard-home`.
7. If you didn't get any errors, Adguard Home should be running correctly. You can also check on the service with: `journalctl -fu adguard-home.service`.
