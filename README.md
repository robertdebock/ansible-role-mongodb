# [Ansible role mongodb](#ansible-role-mongodb)

Install and configure mongodb on your system.

|GitHub|GitLab|Downloads|Version|
|------|------|---------|-------|
|[![github](https://github.com/robertdebock/ansible-role-mongodb/workflows/Ansible%20Molecule/badge.svg)](https://github.com/robertdebock/ansible-role-mongodb/actions)|[![gitlab](https://gitlab.com/robertdebock-iac/ansible-role-mongodb/badges/master/pipeline.svg)](https://gitlab.com/robertdebock-iac/ansible-role-mongodb)|[![downloads](https://img.shields.io/ansible/role/d/robertdebock/mongodb)](https://galaxy.ansible.com/robertdebock/mongodb)|[![Version](https://img.shields.io/github/release/robertdebock/ansible-role-mongodb.svg)](https://github.com/robertdebock/ansible-role-mongodb/releases/)|

## [Example Playbook](#example-playbook)

This example is taken from [`molecule/default/converge.yml`](https://github.com/robertdebock/ansible-role-mongodb/blob/master/molecule/default/converge.yml) and is tested on each push, pull request and release.

```yaml
---
- name: Converge
  hosts: all
  become: true
  gather_facts: true

  pre_tasks:
    - name: Install openssl
      ansible.builtin.package:
        name: openssl
        state: present

    - name: Create a group that may read the key
      ansible.builtin.group:
        name: mongodbtls
        system: true

    - name: Create a directory for the certificate
      ansible.builtin.file:
        path: /etc/mongodbtls
        state: directory
        owner: root
        group: mongodbtls
        mode: "0750"

    - name: Create a self signed certificate
      ansible.builtin.command:
        cmd: >-
          openssl req -x509 -newkey rsa:2048 -nodes -days 3650 -subj /CN=localhost
          -addext subjectAltName=DNS:localhost
          -keyout /etc/mongodbtls/key.pem -out /etc/mongodbtls/cert.pem
        creates: /etc/mongodbtls/cert.pem

    - name: Combine the key and the certificate
      ansible.builtin.shell:
        cmd: cat /etc/mongodbtls/key.pem /etc/mongodbtls/cert.pem > /etc/mongodbtls/mongodb.pem
        creates: /etc/mongodbtls/mongodb.pem

    - name: Set the permissions of the certificate files
      ansible.builtin.file:
        path: "/etc/mongodbtls/{{ item }}"
        owner: root
        group: mongodbtls
        mode: "0640"
      loop:
        - key.pem
        - cert.pem
        - mongodb.pem

  roles:
    - role: robertdebock.mongodb
      mongodb_tls_mode: requireTLS
      mongodb_tls_certificate_key_file: /etc/mongodbtls/mongodb.pem
      mongodb_tls_ca_file: /etc/mongodbtls/cert.pem
      mongodb_tls_allow_connections_without_certificates: true
      mongodb_tls_disabled_protocols:
        - TLS1_0
        - TLS1_1
      mongodb_service_user_groups:
        - mongodbtls
```

The machine needs to be prepared. In CI this is done using [`molecule/default/prepare.yml`](https://github.com/robertdebock/ansible-role-mongodb/blob/master/molecule/default/prepare.yml):

```yaml
---
- name: Prepare
  hosts: all
  become: true
  gather_facts: false

  roles:
    - role: robertdebock.bootstrap
    - role: robertdebock.core_dependencies
```

Also see a [full explanation and example](https://robertdebock.nl/how-to-use-these-roles.html) on how to use these roles.

## [Role Variables](#role-variables)

The default values for the variables are set in [`defaults/main.yml`](https://github.com/robertdebock/ansible-role-mongodb/blob/master/defaults/main.yml):

```yaml
---
# defaults file for mongodb

# The version of MongoDB to install, the repository must exist for your distribution.
mongodb_version: "8.0"

# You can overwrite the mongodb_dbpath, which is determined in `vars/main.yml`.
# When you overwrite this value, please ensure the directory exists and has the correct permissions and ownership.
mongodb_dbpath: "{{ mongodb_default_dbpath }}"
mongodb_systemlog_path: /var/log/mongodb/mongod.log
mongodb_port: 27017
mongodb_bindip: "127.0.0.1"

# The maximum number of incoming connections. Not set by default.
# mongodb_max_incoming_connections: 1000

# TLS, enabled when `mongodb_tls_certificate_key_file` is set. The names follow the MongoDB `net.tls` options.
# mongodb_tls_certificate_key_file: /etc/ssl/private/mongodb.pem
# mongodb_tls_certificate_key_file_password: secret
# mongodb_tls_ca_file: /etc/ssl/certs/ca.pem
# One of "disabled", "allowTLS", "preferTLS" or "requireTLS".
mongodb_tls_mode: preferTLS
mongodb_tls_allow_connections_without_certificates: true
# Protocols to disable, for example [ "TLS1_0", "TLS1_1" ]. By default MongoDB's own defaults apply.
# mongodb_tls_disabled_protocols:
#   - TLS1_0
#   - TLS1_1

# Groups to add the user that runs MongoDB (`mongodb` on Debian, `mongod` elsewhere) to, for example to be able to read a key in a group readable directory
# (on Debian `ssl-cert` for /etc/ssl/private).
mongodb_service_user_groups: []
```

## [Requirements](#requirements)

- pip packages listed in [requirements.txt](https://github.com/robertdebock/ansible-role-mongodb/blob/master/requirements.txt).

## [State of used roles](#state-of-used-roles)

The following roles are used to prepare a system. You can prepare your system in another way.

| Requirement | GitHub | GitLab |
|-------------|--------|--------|
|[robertdebock.bootstrap](https://galaxy.ansible.com/robertdebock/bootstrap)|[![Build Status GitHub](https://github.com/robertdebock/ansible-role-bootstrap/workflows/Ansible%20Molecule/badge.svg)](https://github.com/robertdebock/ansible-role-bootstrap/actions)|[![Build Status GitLab](https://gitlab.com/robertdebock-iac/ansible-role-bootstrap/badges/master/pipeline.svg)](https://gitlab.com/robertdebock-iac/ansible-role-bootstrap)|
|[robertdebock.core_dependencies](https://galaxy.ansible.com/robertdebock/core_dependencies)|[![Build Status GitHub](https://github.com/robertdebock/ansible-role-core_dependencies/workflows/Ansible%20Molecule/badge.svg)](https://github.com/robertdebock/ansible-role-core_dependencies/actions)|[![Build Status GitLab](https://gitlab.com/robertdebock-iac/ansible-role-core_dependencies/badges/master/pipeline.svg)](https://gitlab.com/robertdebock-iac/ansible-role-core_dependencies)|

## [Context](#context)

This role is part of many compatible roles. Have a look at [the documentation of these roles](https://robertdebock.nl/) for further information.

Here is an overview of related roles:
![dependencies](https://raw.githubusercontent.com/robertdebock/ansible-role-mongodb/png/requirements.png "Dependencies")

## [Compatibility](#compatibility)

This role has been tested on these [container images](https://hub.docker.com/u/robertdebock):

|container|tags|
|---------|----|
|[Debian](https://hub.docker.com/r/robertdebock/debian)|bookworm|
|[EL](https://hub.docker.com/r/robertdebock/enterpriselinux)|all|
|[Ubuntu](https://hub.docker.com/r/robertdebock/ubuntu)|noble, jammy|

The minimum version of Ansible (ansible-core) required is 2.20, tests are done with the latest release of ansible-core.

If you find issues, please register them on [GitHub](https://github.com/robertdebock/ansible-role-mongodb/issues).

## [License](#license)

[Apache-2.0](https://github.com/robertdebock/ansible-role-mongodb/blob/master/LICENSE).

## [Author Information](#author-information)

[robertdebock](https://robertdebock.nl/)

Please consider [sponsoring me](https://github.com/sponsors/robertdebock).
