# rhn

Ansible role for registering with Red Hat Network (RHN).

Also supports using offline repositories or registering with Red Hat Satellite (see role variables).

## Requirements

Any pre-requisites that may not be covered by Ansible itself or the role should be mentioned here. For instance, if the role uses the EC2 module, it may be a good idea to mention in this section that the boto package is required.

## Role Variables

- `role_action`: Set to 'register' or 'unregister' (default: register)
- `rhn_offline`: Set to `true` to use offline repos (see required variables below)
- `rhn_satellite`: Set to `true` to register with a Red Hat Satellite server (see required variables below)

### RHN variables

RHN variables when not using offline repos or Satellite:

- `rhn_username`: Username for RHN (required)
- `rhn_username`: Password for RHN (required)

### Offline variables

Variables when using offline repos (`rhn_offline` is True):

- `rhn_repo_base_url`: Set to URL to the directory where the yum repository’s ‘repodata’ directory lives (required)

### Satellite variables

Variables when using Satellite (`rhn_satellite` is True):

- `rhn_satellite_hostname`: Set to FQDN hostname of the Satellite server (required)
- `rhn_satellite_activation_key`: Set to the Satellite Activation Key to use (required)
- `rhn_satellite_org_id`: Set to the Satellite Organization ID/name to use (required)
- `rhn_satellite_certificate_rpm_url`: Set to URL of RPM package with the CA certificate for Satellite, e.g. `"https://{{ rhn_satellite_hostname }}/pub/katello-ca-consumer-latest.noarch.rpm"` for a self-signed Satellite CA (optional)

## Example Playbook

```yaml
---
- name: Register with RHN
  hosts: all
  vars:
    rhn_username: "rhnuser"
    rhn_password: "password1234"
  roles:
    - oatakan.rhn
```

## License

BSD

## Author Information

Orcun Atakan
