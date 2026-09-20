
# VS Code Server on Linux: Complete Online and Offline Installation Guide

This guide explains how to install, configure, and troubleshoot **VS Code Server** on a remote Linux machine using Visual Studio Code Remote-SSH.

It covers:

- VS Code Server architecture and directory structure
- Prerequisites for Windows and Linux
- Automatic online installation
- Automatic installation when only Windows has internet access
- Fully offline manual installation
- Modern and legacy server installation layouts
- Offline extension installation
- Configuration and troubleshooting

The examples use **Windows as the local computer and Ubuntu Linux as the remote machine**, but most procedures also apply to other supported Linux distributions.

> **Recommendation:** If your Windows computer has internet access but your remote Linux machine does not, use VS Code's built-in local download and transfer feature. Manual installation should generally be reserved for cases where automatic installation fails or neither machine has internet access.

---

# 1. What Is VS Code Server?

When you connect to a Linux machine using VS Code Remote-SSH, VS Code uses a client-server architecture.

```text
+-------------------------------------+
|       Local Computer (Windows)      |
|                                     |
|  VS Code Desktop                    |
|  Editor UI                          |
|  Remote-SSH Extension               |
+------------------+------------------+
                   |
                   |
              SSH Connection
                   |
                   |
+------------------+------------------+
|       Remote Computer (Linux)       |
|                                     |
|  VS Code Server                     |
|  Remote Extensions                  |
|  Terminal                           |
|  Compiler and Debugger              |
|  Source Code and Project Files      |
+-------------------------------------+
```

The local VS Code application provides the graphical interface.

The remote Linux machine runs VS Code Server, remote extensions, and development tools.

Some extensions run locally, while others run remotely.

The server is normally installed under:

```bash
~/.vscode-server/
```

VS Code automatically manages the server installation when connecting through Remote-SSH.

You normally do not need to start the server manually.

## 1.1 VS Code Server Directory Structure

The installation layout depends on the VS Code version and Remote-SSH configuration.

### Modern installation layout

Recent versions commonly use the following structure when the Exec Server installation flow is enabled:

```text
~/.vscode-server/
│
├── code-<commit>
│
├── cli/
│   └── servers/
│       └── Stable-<commit>/
│           └── server/
│               ├── bin/
│               │   └── code-server
│               ├── node
│               ├── extensions/
│               └── ...
│
├── extensions/
├── data/
└── ...
```

The important locations are:

| Path | Description |
|---|---|
| `code-<commit>` | VS Code CLI executable used by certain installation flows |
| `cli/servers/Stable-<commit>/server/` | Modern VS Code Server installation |
| `extensions/` | Installed remote extensions |
| `data/` | Server-side user data |

The exact contents may differ between releases.

### Legacy installation layout

Older versions and certain non-Exec Server configurations use:

```text
~/.vscode-server/
│
├── bin/
│   └── <commit>/
│       ├── bin/
│       ├── node
│       ├── server.sh
│       └── ...
│
├── extensions/
└── data/
```

**Important:** Do not assume that extracting a server archive into `bin/<commit>` is correct for every VS Code version.

You must determine which installation layout your Remote-SSH extension expects.

---

# 2. Prerequisites

Before installing VS Code Server, verify the following requirements.

## Local computer

- Visual Studio Code is installed.
- The Remote-SSH extension is installed.
- An SSH client is available.
- You know the remote Linux machine's IP address and username.

## Remote Linux machine

- An SSH server is installed and running.
- The SSH port is reachable from the local computer.
- The Linux user has write access to its home directory.
- The CPU architecture and system libraries are supported by the VS Code Server version.

For current Linux requirements, consult:

https://code.visualstudio.com/docs/remote/linux

## 2.1 Install OpenSSH Server on Ubuntu

Run the following commands on the remote Linux machine:

```bash
sudo apt update
sudo apt install openssh-server
```

Start SSH and enable it at boot:

```bash
sudo systemctl enable --now ssh
```

Check its status:

```bash
sudo systemctl status ssh
```

If UFW is enabled, allow SSH:

```bash
sudo ufw allow OpenSSH
```

Only permit SSH access from trusted networks.

Find the Linux machine's IP address:

```bash
hostname -I
```

Example output:

```text
192.168.1.100
```

If the remote machine is completely offline and OpenSSH is not installed, obtain the required Ubuntu packages and dependencies from a compatible package repository or installation medium.

## 2.2 Test SSH from Windows

Open PowerShell:

```powershell
ssh user@192.168.1.100
```

Replace:

- `user` with your Linux username.
- `192.168.1.100` with your Linux machine's IP address.

If the SSH connection succeeds, you can proceed.

If the `ssh` command is not recognized, install the Windows OpenSSH Client optional feature.

## 2.3 Check the Linux Architecture

On the remote Linux machine:

```bash
uname -m
```

Typical results:

| Output | Architecture |
|---|---|
| `x86_64` | Linux x64 |
| `aarch64` | Linux ARM64 |
| `armv7l` | Linux ARM 32-bit |

Check the GNU C Library version:

```bash
ldd --version
```

A matching CPU architecture is not sufficient by itself. The Linux distribution must also provide the system libraries required by your VS Code Server version.

---

# 3. Find the Local VS Code Commit ID

VS Code Server must match the build of your local VS Code application.

On Windows, open PowerShell:

```powershell
code --version
```

Example output:

```text
1.96.4
<40-character-commit-id>
x64
```

The second line is the commit ID.

You can also find it in VS Code:

```text
Help -> About -> Commit
```

Save the commit ID.

For the Linux commands in this guide, define:

```bash
COMMIT="YOUR_40_CHARACTER_COMMIT_ID"
```

Replace the placeholder with the actual commit.

> Do not use a random GitHub commit or a commit from a different VS Code version.

---

# Part I: Online Installation

# 4. Method A: Automatic Installation

Use this method when both the local computer and the remote Linux machine have internet access.

This is the simplest installation method.

## Step 1: Install the Remote-SSH Extension

Open VS Code on Windows.

Press:

```text
Ctrl + Shift + X
```

Search for:

```text
Remote - SSH
```

Install the Microsoft extension.

Extension identifier:

```text
ms-vscode-remote.remote-ssh
```

## Step 2: Configure SSH

Open the Command Palette:

```text
Ctrl + Shift + P
```

Select:

```text
Remote-SSH: Open SSH Configuration File...
```

Choose your Windows SSH configuration file.

Usually:

```text
C:\Users\<WindowsUser>\.ssh\config
```

Add:

```sshconfig
Host my-linux
    HostName 192.168.1.100
    User user
    Port 22
```

Replace the IP address and username.

Test the configuration from PowerShell:

```powershell
ssh my-linux
```

## Step 3: Connect to Linux

Open the Command Palette:

```text
Remote-SSH: Connect to Host...
```

Select:

```text
my-linux
```

If prompted, select Linux as the remote operating system.

VS Code will:

1. Establish an SSH connection.
2. Determine the required VS Code Server version.
3. Check whether the matching server is already installed.
4. Download the server if necessary.
5. Extract and install the server.
6. Start the server.
7. Open a remote VS Code window.

## Step 4: Open a Remote Project

After connecting, select:

```text
File -> Open Folder
```

For example:

```text
/home/user/projects/my_project
```

Open a terminal in VS Code:

```text
Terminal -> New Terminal
```

Verify that the terminal is running on Linux:

```bash
hostname
pwd
uname -a
```

Your build tools and commands will now execute on the remote machine when launched through the remote environment.

---

# 5. Method B: Windows Has Internet, Linux Has No Internet

This is the recommended method for a remote Linux machine without internet access when your Windows computer can download files.

You do not need to manually download and extract the server archive.

VS Code Remote-SSH can download the server on Windows and transfer it to Linux through SSH.

## Step 1: Open VS Code Settings

On Windows, open the Command Palette:

```text
Ctrl + Shift + P
```

Select:

```text
Preferences: Open User Settings (JSON)
```

Add:

```json
{
    "remote.SSH.localServerDownload": "always"
}
```

If your settings file already contains other properties, add this setting to the existing JSON object rather than replacing the file.

## Step 2: Understand the Installation Process

The process becomes:

```text
+--------------------------------------+
| Windows Computer                     |
|                                      |
| Internet available                   |
|                                      |
| Downloads VS Code Server package     |
+-------------------+------------------+
                    |
                    |
               SSH Transfer
                    |
                    |
+-------------------+------------------+
| Remote Linux Machine                 |
|                                      |
| No internet required for the         |
| VS Code Server download              |
|                                      |
| Receives and installs server files   |
+--------------------------------------+
```

## Step 3: Connect Normally

Open the Command Palette:

```text
Remote-SSH: Connect to Host...
```

Select your Linux host.

VS Code should download the required server package locally, transfer it to Linux, and install it.

## Step 4: Verify the Installation

After connecting, open a remote terminal:

```bash
ls -la ~/.vscode-server/
```

For a modern installation:

```bash
ls -la ~/.vscode-server/cli/servers/
```

You should see an installation corresponding to your local VS Code commit.

**Important:** The `localServerDownload` setting controls where VS Code downloads the server. It does not make Windows itself capable of downloading files without internet access.

Some extensions may also require separate downloads.

---

# Part II: Fully Offline Manual Installation

# 6. Method C: Manual Offline Installation

Use this method when:

- The remote Linux machine has no internet access.
- Automatic local download and transfer fails.
- Both Windows and Linux are offline.
- You need to transfer the installation packages using USB, SCP, or another approved method.

You will need an internet-connected computer to obtain the installation packages initially.

This guide uses the official Microsoft VS Code Stable release.

## 6.1 Determine the Expected Installation Layout

Before installing manually, determine whether your Remote-SSH extension uses the modern Exec Server flow or the legacy flow.

### Modern Exec Server

Common installation structure:

```text
~/.vscode-server/
├── code-<commit>
└── cli/
    └── servers/
        └── Stable-<commit>/
            └── server/
```

### Legacy Server

Installation structure:

```text
~/.vscode-server/
└── bin/
    └── <commit>/
```

The installation layout depends on your VS Code and Remote-SSH versions.

## Step 1: Check the Remote-SSH Configuration

On Windows, open VS Code User Settings (JSON).

For the modern installation flow:

```json
{
    "remote.SSH.useExecServer": true
}
```

For the legacy installation flow, where supported:

```json
{
    "remote.SSH.useExecServer": false
}
```

The legacy option is a compatibility setting, not a universal solution.

To determine which flow is actually being used, open:

```text
View -> Output -> Remote - SSH
```

Look for information such as:

```text
remote.SSH.useExecServer = true
```

Also inspect the expected installation directory and download URL.

**The Remote-SSH log is the most useful source for determining the installation layout expected by your specific version.**

## Step 2: Find the Commit ID

On Windows:

```powershell
code --version
```

Copy the second line.

For subsequent Linux commands:

```bash
COMMIT="YOUR_40_CHARACTER_COMMIT_ID"
```

## Step 3: Identify the Remote Architecture

On Linux:

```bash
uname -m
```

Choose the matching server package:

| Architecture | Server package platform |
|---|---|
| x86_64 | `server-linux-x64` |
| aarch64 | `server-linux-arm64` |
| armv7l | `server-linux-armhf` |

The ARM 32-bit package must also be available for your particular VS Code release.

The remaining examples assume an x86-64 Linux machine.

## Step 4: Download the Server Archive

On an internet-connected Linux machine or WSL terminal:

```bash
COMMIT="YOUR_40_CHARACTER_COMMIT_ID"

curl -fL \
  "https://update.code.visualstudio.com/commit:${COMMIT}/server-linux-x64/stable" \
  -o vscode-server-linux-x64.tar.gz
```

Alternatively, open the following URL in a browser, replacing the commit:

```text
https://update.code.visualstudio.com/commit:<COMMIT>/server-linux-x64/stable
```

For ARM64, replace:

```text
server-linux-x64
```

with:

```text
server-linux-arm64
```

Verify the downloaded archive:

```bash
file vscode-server-linux-x64.tar.gz
```

List its contents:

```bash
tar -tzf vscode-server-linux-x64.tar.gz | head
```

If the archive cannot be listed, the download may have failed or returned an error page.

---

# 7. Manual Installation: Modern Exec Server

This section covers the modern installation layout.

**Important:** The exact CLI packaging and installation checks can change between Remote-SSH releases. The procedure below describes a commonly used layout. Confirm the expected package and paths in your Remote-SSH log.

## Step 1: Download the VS Code CLI Package

Recent Exec Server installations may require a separate VS Code CLI executable.

For an x64 Linux target, a commonly used CLI package endpoint is:

```text
https://update.code.visualstudio.com/commit:<COMMIT>/cli-alpine-x64/stable
```

Download it:

```bash
curl -fL \
  "https://update.code.visualstudio.com/commit:${COMMIT}/cli-alpine-x64/stable" \
  -o vscode-cli-alpine-x64.tar.gz
```

For ARM64, use the corresponding `cli-alpine-arm64` package where available.

The `alpine` identifier refers to the CLI package variant. It does not mean that the remote operating system must be Alpine Linux.

Verify the archive:

```bash
tar -tzf vscode-cli-alpine-x64.tar.gz | head
```

If your Remote-SSH log specifies a different package, use the package expected by that version.

## Step 2: Transfer Both Archives to Linux

From an internet-connected Linux computer or WSL:

```bash
scp vscode-server-linux-x64.tar.gz \
    vscode-cli-alpine-x64.tar.gz \
    user@192.168.1.100:~/
```

Alternatively, from Windows PowerShell:

```powershell
scp .\vscode-server-linux-x64.tar.gz `
    .\vscode-cli-alpine-x64.tar.gz `
    user@192.168.1.100:~/
```

If there is no network connection between the machines, transfer the files using USB or another approved method.

## Step 3: Connect to the Remote Linux Machine

```bash
ssh user@192.168.1.100
```

Set the commit ID:

```bash
COMMIT="YOUR_40_CHARACTER_COMMIT_ID"
```

## Step 4: Create the Server Directory

```bash
SERVER_DIR="$HOME/.vscode-server/cli/servers/Stable-${COMMIT}/server"

mkdir -p "$SERVER_DIR"
```

The resulting directory is:

```text
/home/user/.vscode-server/cli/servers/Stable-<commit>/server/
```

## Step 5: Extract the Server Archive

```bash
tar -xzf "$HOME/vscode-server-linux-x64.tar.gz" \
    -C "$SERVER_DIR" \
    --strip-components=1
```

The `--strip-components=1` option removes the first directory component from each archive entry.

This command assumes that the downloaded archive contains a single top-level directory.

Inspect the archive first if its structure differs.

Verify the server executable:

```bash
ls -l "$SERVER_DIR/bin/code-server"
```

Also check:

```bash
ls -l "$SERVER_DIR/node"
```

If these files do not exist, inspect the archive structure and your Remote-SSH log.

Do not create empty replacement files.

## Step 6: Install the CLI Executable

Inspect the CLI archive:

```bash
tar -tzf "$HOME/vscode-cli-alpine-x64.tar.gz" | head -20
```

For the commonly used CLI archive containing a top-level executable named `code`, create a temporary directory:

```bash
CLI_TMP="$(mktemp -d)"
```

Extract the CLI:

```bash
tar -xzf "$HOME/vscode-cli-alpine-x64.tar.gz" \
    -C "$CLI_TMP"
```

Verify:

```bash
ls -l "$CLI_TMP/code"
```

Install it:

```bash
install -m 755 "$CLI_TMP/code" \
    "$HOME/.vscode-server/code-${COMMIT}"
```

Remove the temporary directory:

```bash
rm -rf "$CLI_TMP"
```

The resulting structure should resemble:

```text
~/.vscode-server/
│
├── code-<commit>
│
└── cli/
    └── servers/
        └── Stable-<commit>/
            └── server/
                ├── bin/
                │   └── code-server
                ├── node
                └── ...
```

Some Remote-SSH versions use additional installation markers or different CLI handling.

The presence of these files alone does not guarantee that every Remote-SSH release will recognize the installation.

## Step 7: Verify the Installation Files

Check the CLI executable:

```bash
test -x "$HOME/.vscode-server/code-${COMMIT}" \
    && echo "CLI executable found"
```

Check the server executable:

```bash
test -x "$SERVER_DIR/bin/code-server" \
    && echo "Server executable found"
```

Check the file types:

```bash
file "$HOME/.vscode-server/code-${COMMIT}"
```

```bash
file "$SERVER_DIR/bin/code-server"
```

For an x64 Linux target, the executable must be compatible with Linux x86-64.

These checks confirm that the files exist and are executable. They do not verify all runtime dependencies or Remote-SSH installation checks.

## Step 8: Reconnect from VS Code

On Windows, open VS Code User Settings (JSON).

For the modern flow:

```json
{
    "remote.SSH.useExecServer": true
}
```

Then select:

```text
Remote-SSH: Connect to Host...
```

Choose the Linux machine.

If VS Code recognizes the installation, it should reuse the existing files.

If it still attempts to download files, inspect:

```text
View -> Output -> Remote - SSH
```

Determine which component or path is missing.

Do not create arbitrary completion markers or empty executable files to bypass installation checks.

---

# 8. Manual Installation: Legacy Server

Use this method only when your Remote-SSH version expects the legacy installation directory:

```text
~/.vscode-server/bin/<commit>/
```

On Windows, configure the legacy flow if supported:

```json
{
    "remote.SSH.useExecServer": false
}
```

On the remote Linux machine, define the commit:

```bash
COMMIT="YOUR_40_CHARACTER_COMMIT_ID"
```

Create the installation directory:

```bash
mkdir -p "$HOME/.vscode-server/bin/${COMMIT}"
```

Extract the server archive:

```bash
tar -xzf "$HOME/vscode-server-linux-x64.tar.gz" \
    -C "$HOME/.vscode-server/bin/${COMMIT}" \
    --strip-components=1
```

Verify the directory:

```bash
ls -l "$HOME/.vscode-server/bin/${COMMIT}"
```

For archives containing `server.sh`, check:

```bash
test -f "$HOME/.vscode-server/bin/${COMMIT}/server.sh" \
    && echo "Legacy server script found"
```

If `server.sh` does not exist, inspect the archive and Remote-SSH log.

**Do not create an empty `server.sh` file.**

Reconnect from VS Code.

If the installation is not recognized, inspect the Remote-SSH output before making further changes.

---

# Part III: Configuration and Extensions

# 9. Recommended Remote-SSH Settings

On Windows, open:

```text
Preferences: Open User Settings (JSON)
```

For normal use when Windows has internet but Linux does not:

```json
{
    "remote.SSH.localServerDownload": "always",
    "remote.SSH.showLoginTerminal": true
}
```

Settings reference:

| Setting | Description |
|---|---|
| `remote.SSH.localServerDownload` | Controls whether server packages are downloaded locally or remotely |
| `remote.SSH.showLoginTerminal` | Displays the SSH login terminal for troubleshooting |
| `remote.SSH.useExecServer` | Selects the Exec Server flow where supported |
| `remote.SSH.serverInstallPath` | Configures a custom server installation location |

The `localServerDownload` setting does not prevent every possible download attempt. It controls where VS Code obtains server packages.

## 9.1 Custom Server Installation Directory

If the Linux home directory has limited disk space, you can configure a custom installation location.

Example:

```json
{
    "remote.SSH.serverInstallPath": {
        "my-linux": "/opt/vscode-server/user"
    }
}
```

The host name must match the alias in your SSH configuration.

An administrator can prepare the directory:

```bash
sudo mkdir -p /opt/vscode-server/user
```

Set ownership:

```bash
sudo chown user:user /opt/vscode-server/user
```

Replace `user` with the actual Linux username.

Inspect the Remote-SSH log to confirm the exact subdirectories used under the custom installation path.

---

# 10. Install VS Code Extensions Offline

Installing VS Code Server does not automatically install all the extensions required for development.

For example, you may also need:

- C/C++ extension
- Python extension
- CMake Tools
- Other project-specific extensions

Extensions can be installed offline using VSIX packages.

## Step 1: Download the Extension

On an internet-connected computer, open:

https://marketplace.visualstudio.com/vscode

Download the appropriate `.vsix` package.

For example, a platform-specific C/C++ extension package may have a filename resembling:

```text
ms-vscode.cpptools-<version>@linux-x64.vsix
```

The exact filename depends on the extension version and platform.

Make sure the extension is compatible with:

- Your VS Code version
- Your remote Linux architecture
- Your remote operating system

## Step 2: Transfer the VSIX File

From Windows PowerShell:

```powershell
scp .\extension.vsix user@192.168.1.100:~/
```

## Step 3: Install the Extension in VS Code

Connect to the remote Linux machine using Remote-SSH.

Open the Command Palette:

```text
Extensions: Install from VSIX...
```

Select the transferred package.

Make sure you install the extension in the intended remote environment.

## Step 4: Alternative CLI Installation

For a compatible modern server installation, you may be able to use the remote server CLI:

```bash
COMMIT="YOUR_40_CHARACTER_COMMIT_ID"
```

```bash
"$HOME/.vscode-server/cli/servers/Stable-${COMMIT}/server/bin/code-server" \
    --install-extension "$HOME/extension.vsix"
```

The command must match the CLI available in your server version.

Some extensions require additional runtime packages or download dependencies during installation.

For a completely isolated environment, obtain those dependencies separately.

---

# Part IV: Troubleshooting

# 11. Common Problems and Solutions

## 11.1 VS Code Repeatedly Downloads the Server

Possible causes:

- Commit ID mismatch
- Incorrect installation directory
- Missing CLI executable
- Incorrect server architecture
- Incomplete installation
- Different installation flow than expected

Check the local VS Code commit:

```powershell
code --version
```

Inspect the remote installation:

```bash
ls -la ~/.vscode-server/
```

For modern installations:

```bash
ls -la ~/.vscode-server/cli/servers/
```

For legacy installations:

```bash
ls -la ~/.vscode-server/bin/
```

Open the Remote-SSH log:

```text
View -> Output -> Remote - SSH
```

Find the expected installation path and compare it with the actual files.

## 11.2 Permission Denied

First inspect ownership and permissions:

```bash
ls -ld ~/.vscode-server
```

```bash
ls -la ~/.vscode-server
```

Check ownership:

```bash
stat -c '%U:%G %a %n' ~/.vscode-server
```

If the directory was accidentally created by root and is intended to belong entirely to your current user, an administrator can correct its ownership:

```bash
sudo chown -R "$USER:$(id -gn)" "$HOME/.vscode-server"
```

Only use this command when the entire directory should belong to your account.

If a specific executable lacks its execute bit, correct that executable individually.

**Do not use this as a general fix:**

```bash
chmod -R 755 ~/.vscode-server
```

Recursively applying `755` can expose files to other local users and unnecessarily change permissions on data files.

## 11.3 Exec Format Error

Example:

```text
Exec format error
```

This often indicates that the executable is incompatible with the operating system or CPU architecture.

Check the architecture:

```bash
uname -m
```

Inspect the executable:

```bash
file ~/.vscode-server/code-<commit>
```

Make sure you downloaded the correct Linux package.

For example:

```text
server-linux-x64
```

is intended for Linux x86-64.

A Windows executable cannot run directly as a Linux server binary.

Also verify that the downloaded archive is valid and not an HTML error page.

## 11.4 GLIBC or GLIBCXX Version Not Found

Example:

```text
GLIBC_2.xx not found
```

Check the installed GNU C Library version:

```bash
ldd --version
```

Compare the installed version against the requirements of your VS Code Server release.

Official Linux requirements:

https://code.visualstudio.com/docs/remote/linux

Possible solutions include:

- Updating to a supported Linux distribution
- Using a compatible VS Code release
- Updating the required runtime libraries through supported distribution packages

Do not replace system libraries manually without understanding the consequences.

## 11.5 SSH Works but VS Code Cannot Connect

First test SSH from Windows:

```powershell
ssh my-linux
```

If SSH succeeds, inspect the VS Code log:

```text
View -> Output -> Remote - SSH
```

Enable the login terminal:

```json
{
    "remote.SSH.showLoginTerminal": true
}
```

Check:

- SSH authentication
- Remote shell startup errors
- Home directory permissions
- Server installation errors
- SSH port forwarding restrictions
- Available disk space

Do not delete the entire `.vscode-server` directory before identifying the actual problem.

## 11.6 Offline Extension Installation Fails

Possible causes:

- Wrong VSIX platform
- Extension version incompatible with VS Code
- Missing extension dependencies
- Missing Linux runtime packages
- Extension attempts to download additional components

Check whether the VSIX package targets Linux.

For platform-specific extensions, a Windows package may not work on Linux.

Install the correct VSIX in the remote VS Code window.

If the extension requires additional components, obtain them separately.

---

# 12. Inspect the Remote-SSH Log

The Remote-SSH log is particularly important for offline installations.

On Windows:

```text
View -> Output -> Remote - SSH
```

Look for messages containing:

```text
commitId
useExecServer
Downloading
Installing
serverInstallPath
Failed
```

The log may reveal:

- The expected commit ID
- The required architecture
- The server download URL
- The CLI download URL
- The expected installation directory
- Missing installation components
- Startup failures

When a manual installation is not recognized, use the log to identify the exact mismatch rather than guessing.

---

# 13. Reset a Broken Installation

If the server installation is incomplete, use the VS Code Command Palette:

```text
Remote-SSH: Kill VS Code Server on Host...
```

If available, you can also use:

```text
Remote-SSH: Uninstall VS Code Server from Host...
```

Uninstalling the server may remove remote extensions and settings.

For manual troubleshooting, consider renaming only the affected version directory rather than deleting the entire `.vscode-server` directory.

This allows you to restore the previous installation if necessary.

---

# 14. Verify the Complete Installation

After connecting successfully, open a terminal in the remote VS Code window.

Run:

```bash
echo "Host: $(hostname)"
echo "User: $(whoami)"
echo "Architecture: $(uname -m)"
echo "Home: $HOME"
```

Check the server processes:

```bash
ps -ef | grep '[v]scode-server'
```

Process names may differ depending on the installation version.

Find the server executable:

```bash
find "$HOME/.vscode-server" \
    -maxdepth 6 \
    -name code-server \
    -type f
```

For a C++ development environment, verify your tools:

```bash
g++ --version
```

```bash
cmake --version
```

```bash
git --version
```

Open a remote project and try building it.

If the project builds successfully in the remote terminal, your Linux development environment is accessible through VS Code.

---

# 15. Installation Method Comparison

| Situation | Recommended method |
|---|---|
| Windows and Linux both have internet | Automatic online installation |
| Windows has internet, Linux does not | Local download and SSH transfer |
| Both computers are offline | Manual offline installation |
| Automatic installation fails | Inspect logs, then consider manual installation |
| Older Remote-SSH installation | Legacy layout, if supported |
| Modern Exec Server installation | Modern layout with the required CLI components |

For most restricted Linux systems, start with:

```json
{
    "remote.SSH.localServerDownload": "always"
}
```

Then connect normally.

Manual installation is more sensitive to VS Code version changes and should be used only when necessary.

---

# 16. Official Documentation and References

The following resources provide current installation instructions and compatibility information.

### Remote Development Using SSH

https://code.visualstudio.com/docs/remote/ssh

Official documentation for connecting to remote machines using SSH.

### Remote Development FAQ

https://code.visualstudio.com/docs/remote/faq

Information about remote development, downloads, extensions, and offline environments.

### Remote Development Troubleshooting

https://code.visualstudio.com/docs/remote/troubleshooting

Troubleshooting procedures for SSH connections and server installation.

### Remote Linux Prerequisites

https://code.visualstudio.com/docs/remote/linux

Linux compatibility requirements and supported environments.

### VS Code Remote Development Issues

https://github.com/microsoft/vscode-remote-release/issues

Version-specific installation problems, bug reports, and discussions.

---

# 17. Final Recommendations

For a Windows computer connected to an offline Ubuntu server over SSH:

1. Install OpenSSH Server on Ubuntu.
2. Verify SSH connectivity from Windows.
3. Install the Remote-SSH extension in VS Code.
4. Set `remote.SSH.localServerDownload` to `always`.
5. Connect normally and allow VS Code to transfer and install the server.
6. If installation fails, inspect the Remote-SSH log.
7. Use manual installation only after identifying the required commit, architecture, installation layout, and CLI components.

**Important:** The VS Code Server installation layout and package requirements may change between releases. Always use the Remote-SSH log and official documentation to verify the requirements of your installed version.