## About the tips

This page contains various tips used by the `securedrop-workstation` developers. Please add yours below.


### How to make login with any password+totp value in securedrop-client with a `make dev` container in `securedrop`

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

Allie showed this one.

## How to test securedrop-workstation debian packages related changes in production without building a new deb file?

Copy over the individual file into the right path under `/opt/venvs/securedrop-packagename/lib/python3.5/site-packages/`. You should do this in the AppVMs, that way when you reboot, you will get the clean VM back. 