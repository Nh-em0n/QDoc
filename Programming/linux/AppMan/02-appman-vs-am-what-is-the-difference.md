# 2. AppMan vs AM: What is the difference?

AppMan and AM are closely related projects. They use the same underlying application-management engine but operate differently.

| Feature                | AppMan                   | AM                                    |
| ---------------------- | ------------------------ | ------------------------------------- |
| Installation scope     | User-level               | System-level and user-level           |
| Root privileges        | Not normally required    | Required for system-wide installation |
| Application directory  | User-selected            | Usually `/opt`                        |
| Command                | `appman`                 | `am`                                  |
| Application management | Local applications       | Local and system applications         |
| Suitable for           | Individual desktop users | Administrators and advanced users     |

### Which one should you use?

For a regular Ubuntu desktop, AppMan is a good choice.

You can install and manage applications without running every installation command with `sudo`.

For example:

```
appman -ia google-chrome
```

You do not need:

```
sudo appman -ia google-chrome
```

In fact, avoid running AppMan with `sudo`. It is designed to manage applications in your user environment.
