# 18. Troubleshooting common problems

### Problem 1. AppMan command not found

Check:

```
which appman
```

If it is missing, check:

```
ls -l ~/.local/bin/appman
```

If the script exists but is not executable:

```
chmod +x ~/.local/bin/appman
```

Ensure `~/.local/bin` is in your PATH.

### Problem 2. AppImage cannot execute

Check permissions:

```
chmod +x application.AppImage
```

Try running it:

```
./application.AppImage
```

If you receive a FUSE-related error, investigate the required FUSE compatibility package for your Ubuntu version.

### Problem 3. Application does not appear in the application menu

Check:

```
ls ~/.local/share/applications/
```

Then inspect its `.desktop` file.

### Problem 4. Application cannot update

Run:

```
appman -u --debug APPLICATION_NAME
```

Check your internet connection, the application's upstream release availability, and any error shown by the installation script.

### Problem 5. Application does not launch after moving to another drive

Check:

```
findmnt /mnt/data
```

If the drive is not mounted, the application files may be inaccessible.

Also check:

```
ls -lah /mnt/data/Applications/
```

### Problem 6. AppMan cannot write to the installation directory

Check:

```
ls -ld /mnt/data/Applications
```

Test write access:

```
touch /mnt/data/Applications/test
```

If it fails, correct the filesystem mount permissions.

### Problem 7. AppMan does not recognize a manually downloaded AppImage

An AppImage downloaded manually is not automatically a managed AppMan installation.

You can integrate it using:

```
appman --launcher ~/Downloads/application.AppImage
```

For fully managed installation and updating, use a supported AppMan application script or external repository installation.
