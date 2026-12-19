# 4. Installing AppMan on Ubuntu

There are two ways to install AppMan.

### Method 1: Official installer (recommended)

This is the easiest and recommended method.

Step 1. Install required dependencies

Open your terminal:

```
sudo apt update
sudo apt install curl wget grep sed coreutils
```

Step 2. Download the official installer

```
wget -q https://raw.githubusercontent.com/ivan-hc/AM/main/AM-INSTALLER
```

Step 3. Give it executable permission

```
chmod +x AM-INSTALLER
```

Step 4. Run the installer

```
./AM-INSTALLER
```

The installer will present two choices:

```
1. Install AM
2. Install AppMan
```

Choose:

```
2
```

This installs AppMan in your user environment.

Step 5. Remove the installer file

```
rm AM-INSTALLER
```

Installation complete

### Method 2. Install AppMan using a single command

If you prefer a one-line installation:

```
wget -q https://raw.githubusercontent.com/ivan-hc/AM/main/AM-INSTALLER \
&& chmod +x AM-INSTALLER \
&& ./AM-INSTALLER \
&& rm AM-INSTALLER
```

Choose option 2 when prompted.

### Where is AppMan installed?

The installer normally places the executable here:

```
~/.local/bin/appman
```

Check its location:

```
which appman
```

Expected output:

```
/home/emon/.local/bin/appman
```

You can also use:

```
command -v appman
```

Check its version:

```
appman -v
```

Check available commands:

```
appman -h
```

### If the terminal cannot find AppMan

Check whether the directory is in your PATH:

```
echo "$PATH"
```

If `~/.local/bin` is missing, add it to your Bash configuration:

```
echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.bashrc
```

Reload the configuration:

```
source ~/.bashrc
```

Now try:

```
appman -h
```

Official installation instructions: [AppMan installation documentation](https://github.com/ivan-hc/AppMan?utm_source=chatgpt.com).
