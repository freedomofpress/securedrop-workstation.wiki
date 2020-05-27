_**The following instructions are for Release QA processes only and should not be used on production hardware or in production contexts.**_

### Scenario Overview

Three scenarios are supported through the `environment` key in `config.json`:
* **prod**: prod RPM server, prod APT server
* **staging**: dev RPM server, dev APT server
* **dev**: local salt provisioning logic, dev APT server.

### Clean install testing
In order to test latest release candidate and dom0 changes, we should use the `staging` `environment` key and install as per the install docs.

### Upgrade install testing
In order to test the upgrade in place scenario, the best way would be to install a workstation using the `production`, and then switching over the configuration to `staging`.

All commands to be typed in `dom0`:
```
# edit /srv/salt/sd/config.json and change `environment` key from `prod` to `staging`
# update dom0 configuration (RPM sources)
sudo qubesctl --show-output --targets dom0 state.highstate
# update sys-firewall configuration
sudo qubesctl --show-output --targets sys-firewall state.highstate
# update TemplateVMs to use test apt repo(call fpf-apt-test-repo to make minimal changes)
sudo qubesctl --show-output --max-concurrency 2 --skip-dom0 --targets sd-log-buster-template,securedrop-workstation-buster,sd-proxy-buster-template,sd-app-buster-template,sd-devices-buster-template,sd-viewer-buster-template,whonix-gw-15 state.sls fpf-apt-test-repo 
# run the GUI updater, if necessary, remove the update status:
rm ~/.securedrop_launcher/sdw-update-status
```
The next time the preflight updater is run, it will apply all updates, in dom0 and TemplateVMs, using apt-test.freedom.press and yum-test.securedrop.org.
