## Uninstalling applications with AppMan

You can uninstall an application without manually deleting all its files.

---

#### Normal uninstall

```
appman -r APPLICATION_NAME
```

For example:

```
appman -r google-chrome
```

AppMan will ask you to confirm the removal.

#### Uninstall without confirmation

```
appman -R APPLICATION_NAME
```

For example:

```
appman -R google-chrome
```

Be careful with uppercase `-R`: it removes the application without asking for confirmation.

#### Uninstall multiple applications

```
appman -r firefox google-chrome obs-studio
```

You can also use the non-interactive form:

```
appman -R firefox google-chrome obs-studio
```

**What happens when you uninstall an application?**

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

---

### Removing Application installed with `--launcher`

`--launcher` integrates an AppImage you already have locally (menu entry and icon) without managing it through the AM/AppMan database. So appman -r <name> usually won't find it. `appman -`c i s the way to clean up orphaned launcher

- Locate the application.AppImage file
- Remove it manually by pressing delte button or `rm application.AppImage`
- Then clenup appman
  ```bash
  appman -c
  ```


</name>