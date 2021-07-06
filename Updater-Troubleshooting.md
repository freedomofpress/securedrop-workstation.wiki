# Where are the SDW Updater logs?

These are pretty generic "something went wrong" logs, but a good place to start because they will tell you which VM(s) being provisioned saw an error. Once you know which VM saw an error, you can [look at the Salt provisioning logs](#where-are-the-salt-provisioning-logs) to learn more.

In dom0, check: `~/.securedrop_launcher/logs/launcher.log.<timestamp>`

Also, check: `~/.securedrop_launcher/logs/launcher-detailed.log.<timestamp>`

# Where are the Salt provisioning logs?

These are the logs from the disposable VMs that are used for Salt provisioning during a run of the SDW Updater.

In dom0, check: `/var/log/qubes/mgmt-*`

In addition, if the `dom0` file manager `thunar` has been initialized, you may be able to find logs in `journalctl`. To follow the logs while an update is running, type: `journalctl -f | grep FileManager`


# When was the Updater last updated?

In dom0, check: `~/.securedrop_launcher/sdw-last-updated`

# How to run the Updater off-schedule in dom0

In dom0, run: `/opt/securedrop/launcher/sdw-launcher.py --skip-delta 0`

# Time Drift

If your timezone isn't set correctly in Qubes, the SDW Updater may fail with a Salt provisioning log message such as this:

```
2020-06-30 14:54:52,993 output:      Comment: E: Release file for https://deb.debian.org/debian-security/dists/buster/updates/InRelease is not valid yet (invalid for another 6min 44s). Updates for this repository will not be applied.
```
Or 
```
2020-06-30 14:54:52,993 output:      Comment: E: Release file for https://apt-test.freedom.press/dists/buster/InRelease is not valid yet (invalid for another 1min 18s). Updates for this repository will not be applied.
```

To set your timezone correctly in Qubes, follow these steps: https://www.qubes-os.org/doc/change-time-zone/. You'll also need to set the system clock in the Qubes settings panel in the upper right-hand corner by following these steps:

1. Right click on the OS clock in the Qubes panel and select "Properties"
2. Type in your timezone in the timezone field. To see a list of options, run `sudo timedatectl list-timezones` in `dom0`.