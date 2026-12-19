# 3. Understanding AppImage before using AppMan

Before installing applications, it helps to understand what an AppImage actually is.

### What is an AppImage?

An AppImage is a portable application format for Linux.

It usually contains an application and many of the libraries and resources required to run it.

For example:

```
GoogleChrome.AppImage
```

You can download this file, make it executable, and run it without installing a traditional `.deb` package.

### How does an AppImage work?

[openSUSE Conference 2017: Your desktop application as a cross-distribution AppImage - Speaker Deck](https://images.openai.com/static-rsc-4/p99ZR8xOuZsjnnTOrRQRj5DBc71wIMLLbBrJlXTkHp5aqeUW1TeD8gOSv9N85lDZfE1xYKglFpeDmMOiEbtxpKwFw7-dtyvbmpsXlJbTzjZECas4z_GOXGQdHj05f9f_bvyqqR81q_KzjXZzzaoRR0hEh7Z7bYc0fs9HWg9Hw8Y?purpose=inline)

[speakerdeck.com](https://speakerdeck.com/probonopd/opensuse-conference-2017-your-desktop-application-as-a-cross-distribution-appimage?utm_source=chatgpt.com)

An AppImage generally contains:

1. Runtime: Handles launching and mounting the application.
2. SquashFS filesystem: Contains the application files.
3. Application binaries: The actual executable programs.
4. Libraries and resources: Dependencies, icons, themes and other resources.

When you launch an AppImage:

1. Linux executes its runtime.
2. The runtime accesses the embedded filesystem.
3. The application files become accessible.
4. The main application executable starts.

AppImages are generally self-contained, but they are not guaranteed to work on every Linux distribution. Some require additional system libraries or FUSE support.

### AppImage vs traditional installation

| Feature            | Traditional DEB        | AppImage                          |
| ------------------ | ---------------------- | --------------------------------- |
| Installation       | Package installation   | Usually just download and execute |
| Root permission    | Usually required       | Usually not required              |
| System integration | Package manager        | Optional integration              |
| Updates            | APT repositories       | Application-specific              |
| Removal            | APT uninstall          | Delete file or use manager        |
| Portability        | Distribution-dependent | Generally portable                |

### AppImage types

There are two commonly encountered generations:

- Type 1: Older AppImage format.
- Type 2: Newer and more widely used AppImage format.

Some older Type 2 applications require `libfuse2` to run.

On Ubuntu, if you encounter a FUSE-related error, check your Ubuntu release and install the appropriate compatibility package:

```
sudo apt update
sudo apt install libfuse2
```

Do not install this package automatically unless it is needed. Some newer Ubuntu releases use a differently named compatibility package.
