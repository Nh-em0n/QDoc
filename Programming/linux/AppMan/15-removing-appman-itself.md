# 15. Removing AppMan itself

There is a difference between uninstalling an application and uninstalling AppMan.

If you want to remove AppMan completely, first uninstall the applications it manages.

### Step 1. List installed applications

```
appman -f
```

### Step 2. Remove the applications

For example:

```
appman -r google-chrome firefox sublime-text
```

### Step 3. Remove AppMan

If you installed it using the official installer:

```
rm ~/.local/bin/appman
```

### Step 4. Remove its configuration (optional)

```
rm -rf ~/.config/appman
```

You can also inspect and remove AppMan's own cache and metadata if you no longer need them:

```
~/.cache/appman
~/.local/share/AM
```

For example:

```
rm -rf ~/.cache/appman
```

Be careful: `~/.local/share/AM` can contain shared metadata used by AM/AppMan installations. Do not remove it if you still use another compatible installation.

### Step 5. Remove the application directory (optional)

Only after checking that you have removed or backed up everything you need:

```
rm -rf ~/Applications
```

If you used another directory, replace that path accordingly.
