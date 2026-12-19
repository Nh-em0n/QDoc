# 13. Installing AppMan applications on another drive

You can store your applications on a different physical drive instead of your Ubuntu system SSD.

For example:

```
Ubuntu SSD:
/
├── Ubuntu
├── home
└── .local

Secondary drive:
└── Applications
    ├── google-chrome
    ├── firefox
    ├── sublime-text
    └── obs-studio
```

This is useful when your system SSD has limited storage.

### Step 1. Identify your drives

Run:

```
lsblk -f
```

Find the partition where you want to store applications.

For example:

```
NAME   FSTYPE LABEL  SIZE MOUNTPOINTS
sda
└─sda1 ext4   DATA   500G
sdb
└─sdb1 ext4   Ubuntu 100G /
```

The example assumes that `/dev/sda1` is the secondary data partition.

Do not copy this device name blindly. Check your actual partition layout first.

### Step 2. Find the mount point

Run:

```
findmnt
```

Suppose your secondary drive is mounted at:

```
/mnt/data
```

### Step 3. Create an Applications directory

```
mkdir -p /mnt/data/Applications
```

### Step 4. Make sure your user can write to it

For an ext4 partition dedicated to your personal applications:

```
sudo chown -R "$USER":"$USER" /mnt/data/Applications
```

Check:

```
touch /mnt/data/Applications/test.txt
```

If the command succeeds, your user can write there.

Remove the test file:

```
rm /mnt/data/Applications/test.txt
```

For NTFS, ownership and permissions depend on how the partition is mounted. Configure its mount options rather than assuming `chown` will work as expected.

### Step 5. Configure AppMan

If this is your first AppMan configuration:

```
appman_location="/mnt/data/Applications" appman
```

If AppMan is already configured, use:

```
appman relocate
```

Select:

```
/mnt/data/Applications
```

### Important: Make sure the drive mounts reliably

If your drive is mounted only when you manually click it in the file manager, AppMan applications may become unavailable when the drive is not mounted.

For a permanently installed secondary drive, configure automatic mounting through `/etc/fstab` or Ubuntu's Disks utility.

You can identify its UUID using:

```
sudo blkid
```

Prefer a stable UUID-based mount point such as:

```
/mnt/data
```

Do not configure AppMan to use a removable drive that may frequently be disconnected.
