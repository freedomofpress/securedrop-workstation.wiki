This page contains various tips used by the `securedrop-workstation` developers. Please add yours below.

## Check securedrop-workstation version
```
dnf info securedrop-workstation-dom0-config
```

## Run the highstate for one VM

```
sudo qubesctl --show-output --skip-dom0 --targets VM_NAME state.highstate
```

To learn more, see https://github.com/freedomofpress/securedrop-workstation/blob/main/scripts/provision-all#L16.

## Log into `securedrop-client` with any password+totp value

In the [login](https://github.com/freedomofpress/securedrop/blob/develop/securedrop/models.py#L661) method at the `Journalist` class in `models.py`, you can add `return user` as soon as you get the user object (instead of checking password/totp). This will allow the client to login with any 14+ password and 1 char totp.

```patch
         # type: (str, str, str) -> Journalist
         try:
             user = Journalist.query.filter_by(username=username).one()
+            return user
         except NoResultFound:
             raise InvalidUsernameException(
                 "invalid username '{}'".format(username))

```

## Make temporary edits to an AppVM (without rebuilding and reinstalling a new deb)

Copy individual files to `/opt/venvs/securedrop-packagename/lib/python3.5/site-packages/` in the AppVM. When you reboot, you will get the clean VM back. 

## Connect to the Journalist Interface in Qubes

If you already have SecureDrop Workstation installed, this is easy. In `dom0`, create a VM with Tor Browser that uses `sd-whonix` as its NetVM, e.g.: 

```bash
$ qvm-create sd-journalist --template whonix-ws-15 --label orange --property netvm=sd-whonix
```

The use of `sd-whonix` ensures that the VM has access to the authentication token for the Journalist Interface hidden service. **Note:** You must temporarily change the NetVM, e.g., to `sys-whonix`, before uninstalling SecureDrop Workstation or running `make clean`; otherwise, the destruction of the `sd-whonix` VM will fail due to it being in use.