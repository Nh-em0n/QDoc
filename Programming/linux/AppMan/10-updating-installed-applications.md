# 10. Updating installed applications

One of the biggest advantages of AppMan is application update management.

You do not need to manually visit every application's website to download updates.

### Update all installed applications

```
appman -u
```

### Update a specific application

```
appman -u google-chrome
```

### Update applications with debugging information

```
appman -u --debug
```

This is useful when an application fails to update and you want to investigate the problem.

### Update AppMan itself

```
appman -s
```

This synchronizes AppMan with its latest script version.

### Check the current version

```
appman -v
```

Note: AppMan's updater depends on the application-specific installation script. Not every upstream application necessarily provides the same update mechanism.

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1
