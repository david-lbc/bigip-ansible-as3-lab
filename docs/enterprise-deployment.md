# Enterprise BIG-IP Deployment Flow

This lab now models the larger lifecycle:

1. A VM platform creates BIG-IP VEs and returns management IPs.
2. GitLab validates declaration generation and stores masked secrets.
3. Declarative Onboarding builds the base F5 state from management access.
4. AWX or Rundeck handles approval, missing primitives, and operational gates.
5. Ansible deploys application services, using the existing AS3 path today or a
   future direct VIP role when you want to replace AS3.

## Layer Ownership

Keep these boundaries clear:

- **VM/infra layer:** creates the BIG-IP VM, management NIC, management IP,
  routing, image, and optionally pre-installs DO/AS3 RPMs.
- **DO layer:** owns device/base configuration: license, provisioning,
  hostname, DNS, NTP, users, SSH/HTTP management access, VLANs, self IPs,
  routes, syslog, and SNMP.
- **AWX/Rundeck layer:** owns workflow orchestration, approvals, retries,
  waiting for reboot/readiness, extension install/upgrade if the image did not
  include it, and gap tasks that are not cleanly represented by DO or AS3.
- **Application layer:** owns VIPs, pools, monitors, profiles, certificates,
  iRules, persistence, and SNAT. In this repo that is currently AS3 via
  `gen_playbook.yml` and `deploy_playbook.yml`.

Do not hide the entire enterprise deployment behind a single playbook task.
The handoffs are useful: they make approvals, credentials, failure domains, and
rollback points visible.

## GitLab Variables

Create these as masked and protected CI/CD variables for real environments:

| Variable | Purpose |
| --- | --- |
| `BIGIP_USER` | Shared fallback BIG-IP API username. Defaults to `admin` if omitted. |
| `BIGIP_PASSWORD` | Shared fallback BIG-IP API password. |
| `BIGIP_DO_USER` | Optional username used only by the DO deploy job. |
| `BIGIP_DO_PASSWORD` | Optional bootstrap/current password used only by DO. |
| `BIGIP_AS3_USER` | Optional username used only by the app deploy job. |
| `BIGIP_AS3_PASSWORD` | Optional post-DO password used only by app deploy. |
| `BIGIP_TARGET_ADMIN_PASSWORD` | Desired admin password set by DO. Falls back to the AS3 password. |
| `BIGIP1_MGMT_IP` | Management IP for `bigip1` after VM creation. |
| `BIGIP2_MGMT_IP` | Management IP for `bigip2` after VM creation. |
| `BIGIP1_DO_LICENSE_KEY` | Optional BYOL registration key for `bigip1`. |
| `BIGIP2_DO_LICENSE_KEY` | Optional BYOL registration key for `bigip2`. |
| `BIGIP_VALIDATE_CERTS` | Set to `true` when the management certificate chain is trusted. |
| `BIGIP_LIMIT` | Optional Ansible limit, for example `bigip1` or `bigip`. |

If a VM is booted with temporary credentials, set `BIGIP_DO_PASSWORD` to that
bootstrap password and set `BIGIP_AS3_PASSWORD` to the desired post-DO password.
That keeps the DO and application jobs independent.

## Pipeline Shape

The included `.gitlab-ci.yml` has three stages:

- `validate_declarations`: syntax-checks and generates DO and AS3 declarations.
  It does not deploy to devices.
- `deploy_do`: manual job on the default branch. It regenerates DO declarations
  and posts them to `/mgmt/shared/declarative-onboarding?async=true`.
- `deploy_apps`: manual job on the default branch. It regenerates and deploys
  the existing AS3 app declaration.

Generated declarations can contain secrets, so `backup/` is ignored and no
pipeline artifact is published by default.

## Typical Run

```bash
# VM/infra stage outside this repo:
# - create two BIG-IP VEs
# - record management IPs
# - make sure DO and AS3 extensions are installed or schedule that in AWX/Rundeck

export BIGIP1_MGMT_IP=192.168.86.154
export BIGIP2_MGMT_IP=192.168.86.155
export BIGIP_DO_PASSWORD='bootstrap-password'
export BIGIP_AS3_PASSWORD='post-do-password'
export BIGIP_TARGET_ADMIN_PASSWORD='post-do-password'

ansible-playbook do_gen_playbook.yml --limit bigip
ansible-playbook do_deploy_playbook.yml --limit bigip1
ansible-playbook do_deploy_playbook.yml --limit bigip2

# After DO is complete and the devices are reachable with the post-DO password:
ansible-playbook gen_playbook.yml --limit bigip
ansible-playbook deploy_playbook.yml --limit bigip
```

## AWX/Rundeck Gap Tasks

Use AWX or Rundeck for workflow steps that are operationally real but do not
belong inside the DO or AS3 declarations:

- Install or upgrade DO/AS3 RPMs when the VM image does not already include
  them.
- Wait for first boot, management API readiness, provisioning restarts, or
  reboot after certificate/device changes.
- Require human approval before license overwrite, provisioning reduction, HA
  trust changes, or app cutover.
- Run smoke checks from a known network location after DO and after app deploy.
- Trigger config backup/QKView/export jobs after successful onboarding.
- Open service-management tickets or update CMDB/IPAM records.

Keep missing F5 primitives explicit. If a future flow needs an operation that
is not represented in DO/AS3 or a typed Ansible/F5 module, track it as a
specific gap instead of burying shell or raw REST calls in a generic task.

## Replacing AS3 With Direct Ansible VIP Tasks

The current application deploy remains AS3 because this repo already has an AS3
templating engine. To replace AS3 with AWX/Ansible VIP deployment, keep the same
boundary but swap the application layer:

- Define a service input model: FQDN, VIP IP/port, VLAN, pool members, monitor,
  TLS profile/cert, persistence, SNAT, and redirect behavior.
- Use typed F5 Ansible modules or a typed internal role per object family:
  monitor, pool, profile, certificate, virtual server, and policy/iRule.
- Preview drift before mutation and verify the live post-state after each
  change.
- Keep DO out of VIP deployment. DO should finish the base device so the VIP
  layer has stable VLANs, self IPs, routes, DNS, NTP, and provisioning.

That gives you a clean migration path: `deploy_apps` can call
`deploy_playbook.yml` while AS3 is the app engine, then call a future direct VIP
playbook when that role exists.
