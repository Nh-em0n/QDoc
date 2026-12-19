# 16. Making AppMan applications visible in Ulauncher

You mentioned using Ulauncher to search and launch Linux applications.

AppMan creates desktop launcher files in:

```
~/.local/share/applications/
```

It also creates command-line launchers in:

```
~/.local/bin/
```

This desktop integration is important because application launchers allow desktop environments and application search tools to discover installed programs.

### Check whether an application has a desktop launcher

For example:

```
ls ~/.local/share/applications/ | grep -i chrome
```

You might see:

```
google-chrome-AM.desktop
```

### Check the launcher contents

```
cat ~/.local/share/applications/google-chrome-AM.desktop
```

A desktop launcher normally contains entries similar to:

```
[Desktop Entry]
Type=Application
Name=Google Chrome
Exec=/home/emon/.local/bin/google-chrome
Icon=/home/emon/Applications/google-chrome/icons/google-chrome.png
Terminal=false
Categories=Network;WebBrowser;
```

The actual entries depend on AppMan's installation script.

### Refresh the desktop application database

If you have `desktop-file-utils` installed:

```
sudo apt install desktop-file-utils
```

Then:

```
update-desktop-database ~/.local/share/applications
```

Restart Ulauncher or refresh its application index using its settings.

### If Ulauncher still cannot find the application

Check the following:

1. The `.desktop` file exists.
2. The `Exec` path points to an existing executable.
3. The launcher is not hidden.
4. The application directory is accessible.
5. Ulauncher has refreshed its application index.

You can also launch the application directly:

```
google-chrome
```

If this works but Ulauncher does not find it, the issue is likely with application discovery rather than AppMan itself.
