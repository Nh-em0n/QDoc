# 9. Listing installed applications

AppMan provides commands to see which applications are installed.

### List installed applications

```
appman -f
```

This displays installed programs and their sizes.

### Sort applications by name

```
appman -f --byname
```

### Display only the number of installed applications

```
appman -f --less
```

### Find the installation directory of an application

You can inspect the application directory:

```
ls -lah ~/Applications/
```

For example:

```
ls -lah ~/Applications/google-chrome/
```

Find the command-line launcher:

```
which google-chrome
```

Find its desktop entry:

```
ls ~/.local/share/applications/
```

### Find the actual application executable

For example:

```
find ~/Applications/google-chrome -maxdepth 2 -type f
```

This helps you understand where AppMan has placed the application's files.
