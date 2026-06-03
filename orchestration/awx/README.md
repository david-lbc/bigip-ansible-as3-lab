# AWX Job Template Sketches

Create separate AWX job templates instead of one all-powerful workflow job:

| Job template | Playbook | Prompt/survey values |
| --- | --- | --- |
| `f5-do-generate` | `do_gen_playbook.yml` | `limit`, `check_mode` |
| `f5-do-deploy` | `do_deploy_playbook.yml` | `limit`, approval/ticket reference |
| `f5-app-generate` | `gen_playbook.yml` | `limit` |
| `f5-app-deploy` | `deploy_playbook.yml` | `limit`, cutover approval |

Recommended AWX workflow order:

1. Wait for VM management IP/API readiness.
2. Install or verify DO/AS3 extensions if the image does not include them.
3. Run `f5-do-generate`.
4. Approval gate for license/provisioning/network changes.
5. Run `f5-do-deploy`.
6. Wait for post-DO readiness and validate management login with the final
   credential.
7. Run `f5-app-generate`.
8. Approval gate for VIP/app changes.
9. Run `f5-app-deploy`.
10. Run smoke checks and backup/export jobs.

Store BIG-IP passwords, target admin passwords, and license keys in AWX
credentials or injected environment variables. Do not put them in surveys or
extra-vars that users can read back.
