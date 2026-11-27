# Homelab Ansible: laptops and k3s servers

Scope: the three Fedora Server 45 laptops, from a fresh install to a running k3s control plane. Not covered yet: the kickstart file, kube-vip, Cilium, the mini guest (k3s agent), the Mac host, and rolling OS updates.

## Layout

```
ansible.cfg
requirements.yml
inventory/
  hosts.yml                      groups: laptops, k3s_servers
  group_vars/all/vars.yml        ansible_user, k3s_version, CIDRs, VIP, join gate
  group_vars/all/secrets.sops.yml.example
  group_vars/laptops.yml         firewalld on/off
  group_vars/k3s_servers.yml     firewalld ports and trusted CIDRs
  host_vars/laptop-N.yml         ansible_host (LAN IP), battery device
playbooks/
  laptops.yml                    DNF5 bindings bootstrap, fedora_base, laptop
  k3s.yml                        first server, then servers 2 and 3 (gated)
  site.yml                       both, in order
roles/
  fedora_base/                   hostname, packages, chrony, modules, sysctls, swap, SELinux, firewalld
  laptop/                        lid/suspend, Wi-Fi power save, battery cap
  k3s/                           config.yaml, install script, start, wait, kubeconfig
```

## Before the first run

1. Each laptop has Fedora Server 45, an admin user, SSH key login and sudo.
2. On the control machine: a recent ansible-core, then `ansible-galaxy collection install -r requirements.yml`, plus `sops` and `age`.
3. Fill in the placeholders: `ansible_user` and `k3s_version` in `inventory/group_vars/all/vars.yml`, and `ansible_host` in each `inventory/host_vars/laptop-N.yml`. Give each laptop a DHCP reservation on the router first.
4. Create the secrets file. Put your age public key in a `.sops.yaml` next to it:

   ```yaml
   creation_rules:
     - path_regex: \.sops\.ya?ml$
       age: age1...yourpublickey
   ```

   Then `cp secrets.sops.yml.example secrets.sops.yml`, set `k3s_token` (`openssl rand -hex 32`), and run `sops --encrypt --in-place secrets.sops.yml`. Export `SOPS_AGE_KEY_FILE` when running Ansible.

## Running it

From this directory:

```
ansible-playbook playbooks/laptops.yml                          # OS baseline on all three
ansible-playbook playbooks/k3s.yml                              # first server only
# install Cilium using .generated/kubeconfig.yaml; nodes stay NotReady until then
ansible-playbook playbooks/k3s.yml -e k3s_join_servers=true     # servers 2 and 3, one at a time
```

Try one laptop first with `--limit laptop-1 --check --diff`. Check mode skips the command-based tasks, so it is a partial preview.

## Choices worth knowing

- **k3s is installed only when absent.** Re-running never changes the version; upgrades belong to system-upgrade-controller.
- **The first server is the first host in `k3s_servers`** in `hosts.yml`.
- **The install script is not checksum-pinned.** It comes from get.k3s.io over HTTPS, with the k3s version pinned through `INSTALL_K3S_VERSION`.
- **firewalld stays on by default**, with the node ports opened and the pod and service CIDRs trusted. Set `base_firewalld_enabled: false` in `group_vars/laptops.yml` to disable it instead.
- **A reinstalled laptop** that rejoins needs its old node and etcd member removed first; this role does not handle that.

## Untested

This was written without Ansible or a Fedora machine to run it on, so it has only been checked for YAML and template syntax. Things most likely to need a tweak:

- The `python3-libdnf5` bootstrap and whether the generic `package` module picks the DNF5 backend with your ansible-core version.
- Whether Rancher's `k3s-selinux` supports Fedora 45 yet. The role fails loudly if the RPM is missing.
- The firewalld port list, which follows the k3s and Cilium docs from memory.
- Wi-Fi power saving only applies after NetworkManager reconnects, so check with `iw dev <iface> get power_save` after a reboot.
- The battery cap needs `charge_control_end_threshold` in sysfs. The role says so, per laptop, when it is missing (the XPS may need a different mechanism).
