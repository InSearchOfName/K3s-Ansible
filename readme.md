# K3s Ansible Automation

This project provides an Ansible-based automation for deploying and configuring a K3s (Lightweight Kubernetes) cluster. It supports multi-node clusters with dedicated server and agent roles, and configures necessary firewall rules and system services for a secure and functional Kubernetes environment.

## Features

- Automated installation of K3s on server and agent nodes
- Dynamic retrieval and distribution of cluster join tokens
- A pinned K3s version, checked against the release's SHA-256 sums
- K3s flags in `/etc/rancher/k3s/config.yaml`, built from variables; no token in the repo (the first server generates it)
- Secrets encrypted at rest, kubeconfig readable by root only, container logs capped at 3 × 10 MB
- Optional firewalld rules for the Kubernetes ports and CIDRs (`k3s_firewalld`), daily security updates on Debian, SSH keys only
- Customizable via group and host variables

## Project Structure

```
k3s/
├── inventory/
│   ├── hosts
│   └── group_vars/
│       ├── all.yml
│       ├── mainserver.yml
│       ├── servers.yml
│       └── agents.yml
├── roles/
│   └── k3s/
│       ├── defaults/
│       │   └── main.yml
│       ├── handlers/
│       │   └── main.yml
│       ├── meta/
│       │   └── main.yml
│       ├── tasks/
│       │   └── main.yml
│       ├── templates/
│       │   ├── k3s.server.service.j2
│       │   └── k3s.agent.service.j2
│       ├── tests/
│       │   ├── inventory
│       │   └── test.yml
│       └── vars/
│           └── main.yml
├── playbook.yml
└── readme.md
```

## Usage

1. **Configure Inventory**

   Edit `inventory/hosts` to define your server and agent nodes. Adjust SSH connection variables as needed.

2. **Set Group Variables**

   Customize `inventory/group_vars/*.yml` for ports, K3s arguments, and other settings.

3. **Run the Playbook**

   ```sh
   ansible-playbook -i inventory/hosts playbook.yml
   ```

   The playbook will:
   - Set up the main server node, initialize the cluster, and retrieve the join token.
   - Configure additional server and agent nodes to join the cluster using the token and server IP.

## Requirements

- Ansible 2.9+ with the `ansible.posix` collection
- SSH access to all nodes
- Sudo privileges on target machines

## Customization

`inventory/` is an example (a lab with three servers and two agents). Keep a real inventory outside this public repo and point `-i` at it; its `group_vars/` and `host_vars/` are read from next to it.

| Variable | Default | What it does |
|---|---|---|
| `k3s_version` | see `roles/k3s/defaults/main.yml` | K3s release to install |
| `k3s_node_ip` | the default IPv4 | Address other nodes reach this one on |
| `k3s_cluster_init` | `false` | Embedded etcd on the first server; only needed for more than one server |
| `k3s_firewalld` | `true` | Open `ports` with firewalld; turn off behind a cloud firewall |
| `k3s_config` | `{}` | Any other K3s flags, as `config.yaml` keys (`node-label`, `node-taint`, `flannel-iface`, `disable`, ...) |
| `k3s_registries` | `{}` | Written to `/etc/rancher/k3s/registries.yaml` when set |

Changing any of them restarts K3s on the next run. Node labels and taints only apply when a node first joins.

## License

MIT, see [LICENSE](LICENSE). The software this playbook installs or needs keeps its own licence; see [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).

## Author

[InSearchOfName](https://github.com/InSearchOfName)
