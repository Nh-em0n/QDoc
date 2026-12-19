# 14. Manually moving an existing installation

Sometimes you may want to move application files yourself rather than using AppMan's relocation procedure.

For example:

```
/home/emon/Applications
```

to:

```
/mnt/data/Applications
```

The recommended approach is still `appman relocate`.

If you are performing a manual migration for recovery purposes, first back up your files and understand that simply copying the application directory does not update AppMan's configuration or recreate all the integration files.

A basic file copy would look like:

```
mkdir -p /mnt/data/Applications
cp -a ~/Applications/. /mnt/data/Applications/
```

However, this is only a file copy, not a completed AppMan relocation.

Do not delete the old directory or change the configuration until you have verified the new installation and its launchers.

For normal users, use the official relocation command instead.
