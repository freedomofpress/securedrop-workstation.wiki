# Overview
The `securedrop-workstation-dom0-config` package is an RPM containing the VM provisioning logic required to run SecureDrop Workstation. It's meant to be installed in Qubes dom0. Use `make dom0-rpm` in this repository to build a current version of it for development purposes. Release procedures for release candidate (rc) and production versions are documented below.

## Preparing an rc version
Prior to preparing a prod package, we'll make an rc version that's suitable for QA by the development team. To create an rc version:


```
# Create a new branch for the changes, for version 1.2.3-rc1
git checkout -b dom0-config-1.2.3-rc1
# Run the version-bump script:
./update_version.sh 1.2.3-rc1
# Manually edit the changelog, adding proper date, and rc version,
# along with a list of changes included in the release:
vim ./rpm-build/SPECS/securedrop-workstation-dom0-config.spec 
```

Once that's done, commit your changes and open a PR. Wait for a team member to approve the PR, confirming that the version strings and changelog contents are correct. Then it's time to append an rc1 tag, used for the build:

```
# Make sure you're on the same feature branch as the PR
git checkout dom0-config-1.2.3-rc1
# Create an annotated tag, signed with your personal key
git tag -a --sign -m "SecureDrop Workstation 1.2.3-rc1"
# Push tag to remote
git push origin 1.2.3-rc1
```

Then merge the PR. You're ready to proceed with the build. 