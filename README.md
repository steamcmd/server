# SteamCMD Server Configuration

Simple setup of the SteamCMD API server that uses Docker and Docker Compose to
run the SteamCMD API. The Ansible playbook (found in `ansible/`) is used for
configuring the server and the actual deployment.

## Installation

To install the SteamCMD server run the Ansible playbook:

```sh
ansible-playbook -i inventory.yml playbook.yml
```

Target a specific role with the corresponding name (tag). For example:

```sh
ansible-playbook -i inventory.yml playbook.yml -t steamcmd
```

This playbook will install some prerequisites, Docker and deploy the applications
like Traefik and SteamCMD API via Docker Compose.
