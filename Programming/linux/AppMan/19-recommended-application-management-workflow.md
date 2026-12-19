# 19. Recommended application-management workflow

For a clean Ubuntu installation, I recommend following this workflow:

```
                 Ubuntu
                    |
                    |
                 AppMan
                    |
                    |
          Applications directory
                    |
          +---------+---------+
          |         |         |
       Chrome    Firefox   Sublime
          |         |         |
          +---------+---------+
                    |
             Desktop Launchers
                    |
               Ulauncher
                    |
             Launch applications
```

Your regular maintenance commands can be:

Install an application:

```
appman -ia APPLICATION_NAME
```

Check installed applications:

```
appman -f
```

Update everything:

```
appman -u
```

Remove an application:

```
appman -r APPLICATION_NAME
```

Relocate your applications:

```
appman relocate
```

Update AppMan:

```
appman -s
```
