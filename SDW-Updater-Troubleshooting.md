# Logs

## Where are the SDW Updater logs?

These are pretty generic "something went wrong" logs, but a good place to start.

**dom0**: `~/.securedrop_launcher/logs/launcher.log.<timestamp>`

## Where are the SDW Updater disposable VM logs?

These are logs from the disposable VMs used during a run of the SDW Updater. While the updater is running you can view the salt logs here:

**dom0**: `/var/log/qubes/mgmt-*`

## Errors

```
ERROR: Error writing update status flag to 0 in dom0
...
ERROR: Error writing last updated flag to sd-app
```

```
ERROR: Updates required for sd-viewer-buster-template or cannot check for updates
...
ERROR: Updates required for whonix-gw-15 or cannot check updates
```