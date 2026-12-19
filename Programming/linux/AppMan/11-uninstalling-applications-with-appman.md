# 11. Uninstalling applications with AppMan

You can uninstall an application without manually deleting all its files.

### Method 1. Normal uninstall

```
appman -r APPLICATION_NAME
```

For example:

```
appman -r google-chrome
```

AppMan will ask you to confirm the removal.

### Method 2. Uninstall without confirmation

```
appman -R APPLICATION_NAME
```

For example:

```
appman -R google-chrome
```

Be careful with uppercase `-R`: it removes the application without asking for confirmation.

### Uninstall multiple applications

```
appman -r firefox google-chrome obs-studio
```

You can also use the non-interactive form:

```
appman -R firefox google-chrome obs-studio
```

### What happens when you uninstall an application?

AppMan normally removes its managed application directory and associated integration files, including:

- Application files.
- Update helper.
- Removal script.
- Application command launcher.
- Desktop launcher.
- Associated application icons.

Application-specific settings and user data may not be removed. These can remain in your home directory.

For example:

```
~/.config/google-chrome/
~/.cache/google-chrome/
~/.local/share/google-chrome/
```

These directories may contain browser profiles, cache, extensions, and user settings.

Important: If you want to preserve your browser profile, back it up before uninstalling. Do not blindly delete the entire `.config` or `.local/share` directories.
