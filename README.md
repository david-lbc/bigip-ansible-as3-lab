## BIGIP AS3 and Declarative Onboarding ansible templating lab

Used for declaratively managing BIG-IP base onboarding with Declarative
Onboarding (DO) and application delivery with AS3.
It is not meant to be a fully complete AS3 or DO templating tool. This is meant
more as a base for your device and application templates, GitLab/AWX/Rundeck
automation, and enterprise deployment experiments.

### Templates

The `bigip_do_gen` role generates a BIG-IP Declarative Onboarding declaration
from inventory variables and the Jinja2 template in
[`roles/bigip_do_gen/templates/onboarding.j2`](roles/bigip_do_gen/templates/onboarding.j2).
Use it for day-0/base-device configuration: hostname, license, provisioning,
DNS, NTP, users, management/network routes, VLANs, self IPs, syslog, SNMP, SSHD,
and HTTPD settings.

The `bigip_as3_gen` role uses application templates (three are already provided (`https`, `dns`, `forward`)) to generate AS3 configuration using ansible variables with Jinja2.

You should be able to create your own templates easily under [roles/bigip_as3_gen/templates/app/templates](roles/bigip_as3_gen/templates/app/templates) using some of the already defined AS3 objects (some of the configuration may be different from what is specified in AS3 schema reference but it is kept as close as possible).

### Requirements

Install the pinned local requirements:

```bash
pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml -p ./collections
```

#### Usage:

- Export connection secrets. For local lab use, `BIGIP_PASSWORD` can be the
  current admin password. In GitLab, store these as masked/protected variables.

```bash
export BIGIP_USER=admin
export BIGIP_PASSWORD='current-admin-password'
export BIGIP_TARGET_ADMIN_PASSWORD='desired-admin-password'
export BIGIP1_MGMT_IP=192.168.86.154
export BIGIP2_MGMT_IP=192.168.86.155
export BIGIP1_DO_LICENSE_KEY='AAAAA-BBBBB-CCCCC-DDDDD-EEEEEEE'
export BIGIP2_DO_LICENSE_KEY='FFFFF-GGGGG-HHHHH-IIIII-JJJJJJJ'
```

- Run `ansible-playbook do_gen_playbook.yml` to generate DO configs in
  `backup/do/` in JSON and YAML format.
- Run `ansible-playbook do_deploy_playbook.yml --limit bigip1` to generate and
  deploy DO to a specific BIG-IP.
- Run `ansible-playbook gen_playbook.yml` to generate AS3 configs in `backup/` directory (directory is auto generated) in JSON and YAML format
- Exchange correct credentials for BIGIP in `inventory.yml` and run `ansible-playbook deploy_playbook.yml` to deploy generated configuration to BIGIPs defined in inventory.yml
- In GitLab, the included `.gitlab-ci.yml` validates declaration generation on
  every pipeline and exposes manual `deploy_do` and `deploy_apps` jobs on the
  default branch.

See [docs/enterprise-deployment.md](docs/enterprise-deployment.md) for the
end-to-end flow from VM creation to DO onboarding to AWX/Rundeck gap handling
and application deployment.

#### Updating the validation schema
The validation schema currently uses 3.26.1 version and it can be updated from [AS3 repo](https://github.com/F5Networks/f5-appsvcs-extension/tree/master/schema/latest).
After replacing it in `roles/bigip_as3_gen/as3-schema.json`, you have to remove the `$id`, as it seems that having `URN` in `$id` causes errors, see [this issue](https://github.com/Julian/jsonschema/issues/544)

#### Declarative Onboarding reference

F5 documents the DO endpoint at
`/mgmt/shared/declarative-onboarding`; async requests can be polled through the
DO task endpoint. The DO examples and schema reference are maintained in the F5
CloudDocs:

- [BIG-IP Declarative Onboarding API docs](https://clouddocs.f5.com/products/extensions/f5-declarative-onboarding/latest/apidocs.html)
- [Composing a standalone DO declaration](https://clouddocs.f5.com/products/extensions/f5-declarative-onboarding/latest/composing-a-declaration.html)
- [BIG-IP DO example declarations](https://clouddocs.f5.com/products/extensions/f5-declarative-onboarding/latest/bigip-examples.html)

### Reference
Can be found under [REFERENCE.md](REFERENCE.md)
