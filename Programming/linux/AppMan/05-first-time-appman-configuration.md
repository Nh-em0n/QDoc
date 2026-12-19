# 5. First-time AppMan configuration

When you run AppMan for the first time, it asks where you want to store your applications.

This is one of AppMan's most useful features.

For example, you might choose:

```
/home/emon/Applications
```

Or:

```
/home/emon/AppImages
```

Or a directory on another drive:

```
/mnt/data/Applications
```

AppMan uses this directory as its main application storage location.

### Recommended directory structure

I recommend keeping portable applications separate from your normal documents.

For example:

```
/home/emon/
│
├── Applications/
│   ├── GoogleChrome/
│   ├── Firefox/
│   ├── SublimeText/
│   ├── Cursor/
│   └── OtherApplications/
│
├── .local/
│   ├── bin/
│   └── share/
│       └── applications/
│
└── .config/
    └── appman/
        └── appman-config
```

The `Applications` directory stores the application files, while `.local/bin` and `.local/share/applications` contain launch commands and desktop launchers.

### Where is the configuration stored?

AppMan's configuration file is:

```
~/.config/appman/appman-config
```

Read it:

```
cat ~/.config/appman/appman-config
```

You can also inspect the directory:

```
ls -lah ~/.config/appman/
```

Important: Do not simply edit the configuration file to change the application directory. Changing it changes where AppMan looks for applications; it does not automatically move existing installations. Use the relocation procedure described later.

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1
