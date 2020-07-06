# Where are the SDW Updater logs?

These are pretty generic "something went wrong" logs, but a good place to start because they will tell you which VM(s) being provisioned saw an error. Once you know which VM saw an error, you can [look at the Salt provisioning logs](#where-are-the-salt-provisioning-logs) to learn more.

#### VM: `dom0`
#### File directory: `~/.securedrop_launcher/logs/launcher.log.<timestamp>`

# Where are the Salt provisioning logs?

These are the logs from the disposable VMs that are used for Salt provisioning during a run of the SDW Updater.

#### VM: `dom0`
#### File directory: `/var/log/qubes/mgmt-*`