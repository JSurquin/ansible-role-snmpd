# Ansible role — Net-SNMP agent (snmpd)

Rôle Ansible pour déployer **snmpd** avec configuration Jinja2 et vérification `snmpwalk`.

## Installation

**`requirements.yml`** :

```yaml
---
roles:
  - name: snmpd
    src: https://github.com/JSurquin/ansible-role-snmpd
    version: main
```

```bash
ansible-galaxy role install -r requirements.yml -p roles/
```

## Variables (`group_vars/all.yml`)

```yaml
snmp_community: "labpublic"
snmp_location: "Paris DC1"
snmp_contact: "ops@example.com"
snmp_agent_address: "udp:161,udp6:[::]:161"
```

## Playbook (`site.yml`)

```yaml
---
- name: Enable SNMP monitoring agent
  hosts: all
  roles:
    - snmpd
```

## Override CLI

```bash
ansible-playbook site.yml --tags snmp \
  -e 'snmp_community=airbus_lab snmp_location="Toulouse"'
```

## Licence

MIT — SNMPv2c **lab only**, préférer SNMPv3 en production.
