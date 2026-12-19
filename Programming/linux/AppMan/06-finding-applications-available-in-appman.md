# 6. Finding applications available in AppMan

AppMan maintains an online database of applications with installation scripts.

You can search for applications rather than downloading AppImages manually.

### Search for an application

For example, search for Google Chrome:

```
appman -q google-chrome
```

Search for Firefox:

```
appman -q firefox
```

Search for Sublime Text:

```
appman -q sublime-text
```

The exact application identifier matters. Use the name shown in the search results.

### Display available applications

```
appman -l
```

### Get information about an application

```
appman -a google-chrome
```

This can display application information and its source details.

### Find the complete application database

You can browse the online application catalog:

[Portable Linux Apps – Application Database](https://portable-linux-apps.github.io/apps/?utm_source=chatgpt.com)

This is useful when you do not know the exact application identifier.
