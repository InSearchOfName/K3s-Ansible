# Third-party notices

The [MIT licence](LICENSE) covers the code in this repository. It does not cover the software below. This repository includes none of it: the playbook downloads or needs it at run time, and each keeps its own licence.

| Software | From | Licence | How it is used |
|---|---|---|---|
| [K3s](https://github.com/k3s-io/k3s) | the K3s project | Apache-2.0 | The role downloads the release binary from GitHub onto each node |
| [ansible-core](https://github.com/ansible/ansible) | the Ansible project | GPL-3.0-or-later | Runs the playbook; installed separately |
| [ansible.posix](https://github.com/ansible-collections/ansible.posix) | the Ansible project | GPL-3.0-or-later | Its `firewalld` module opens the K3s ports; installed separately |

Nothing here is redistributed, so these licences ask nothing of this repository. Anyone who redistributes that software follows its own licence.

The role's folder layout and README headings started from the `ansible-galaxy role init` template, which Ansible publishes under MIT-0 (no credit required).
