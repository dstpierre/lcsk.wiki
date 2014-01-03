# How to reset LCSK password

You have two options:

1. Go to the ``/lcsk/install.html`` and change the password there.
1. If you forgot your admin password, simply delete the ``App_Data/lcsk.dat`` file and browse back to ``/lcsk/install.html`` to set new password.

Optionally you may change the default config file name in the ``ChatHub.cs`` file like so:

```c#
private const string CONFIG_FILE = "lcsk.dat";
```