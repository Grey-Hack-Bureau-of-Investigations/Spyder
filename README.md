# Spyder

[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-blue)](LICENSE)

Spyder is a Multi-Purpose tool  for **Grey Hack**. 
* Disclaimer: This is a hacking tool for the game [GreyHack](https://greyhackgame.com/). 

## Build

1. Clone this repository or download and extract the ZIP.
2. Open the project in Greybel and configure the Grey Hack message hook with BPX.
3. Build `system32/spyder.src`.

## Command reference

Expand a command to see what it does and which arguments it takes. The first name is the command and the second, where shown, is its shortcut. Names in angle brackets are positional arguments. Options use `--name` or the short flag shown in the table, where available. Run `commands` to list commands or `help <command>` for built-in help.

[Command line](#command-line) · [Kernel](#kernel) · [Files](#files) · [Sessions](#sessions) · [System](#systems) · [Networking](#networking) · [Pipes and redirection](#pipes-and-redirection) · [Utilities](#utilities) · [Database](#database) · [Hacking](#hacking) · [Apps](#apps)

### Command line

<details>
<summary><code>commands</code> / <code>cmds</code></summary>

List all available commands.

| Argument | Type | Use |
| --- | --- | --- |
| `--description` / `-d` | `bool` | Whether to include command descriptions in the output. |
| `<class>` | `string` | Filter commands by class. |

Example `commands --description`.

</details>

<details>
<summary><code>help</code> / <code>?</code></summary>

Get help for a command or list all commands. Shows information for parameters and usage.

| Argument | Type | Use |
| --- | --- | --- |
| `<command>` | `string` | The command to get help for. |

Example `help ls`.

</details>

<details>
<summary><code>clear</code> / <code>cls</code></summary>

Clears the terminal screen.

No arguments.

</details>

<details>
<summary><code>echo</code></summary>

Display a message to the standard output.

| Argument | Type | Use |
| --- | --- | --- |
| `<message>` | `string` | The message to be displayed by the Echo command. |

</details>

### Kernel

<details>
<summary><code>env</code> / <code>$</code></summary>

List, set, or delete environment variables.

| Argument | Type | Use |
| --- | --- | --- |
| `--list` / `-l` | `bool` | Show all environment variables and their values. |
| `--set` / `-s` | `string` | Set an environment variable. |
| `--delete` / `-d` | `string` | Unset an environment variable. |
| `<value>` | `string` | The value to set the environment variable to. |

</details>

<details>
<summary><code>error</code> / <code>err</code></summary>

Display system errors.

| Argument | Type | Use |
| --- | --- | --- |
| `--list` / `-l` | `bool` | Show all system errors and their details. |
| `--id` / `-i` | `number` | The ID of the error to display details for. |
| `--details` / `-d` | `bool` | Show detailed information for error(s). |

</details>

<details>
<summary><code>debug</code> / <code>dbg</code></summary>

Debug logs and cloud state.

| Argument | Type | Use |
| --- | --- | --- |
| `--cloud` / `-c` | `bool` | Print cloud storage summary grouped by IP, LAN, type and user. |
| `--exists` / `-e` | `bool` | Check if object exists in cloud at IP/LAN/type/user. |
| `--new` / `-n` | `bool` | Create a new cloud instance from current shell/computer source. |
| `--source` / `-s` | `string` | Object source for --new: shell or computer. Default `shell`. |
| `--ip` / `-i` | `string` | Public IP key for cloud query. |
| `--lan` / `-l` | `string` | LAN key for cloud query. |
| `--type` / `-t` | `string` | Object type key for cloud query: shell/computer/disk. |
| `--user` / `-u` | `string` | User key for cloud query. |

</details>

<details>
<summary><code>settings</code> / <code>sets</code></summary>

Modify settings quickly.

No arguments.

</details>

<details>
<summary><code>sessions</code> / <code>#</code></summary>

Display and manage active sessions.

| Argument | Type | Use |
| --- | --- | --- |
| `--list` / `-l` | `bool` | List all active sessions. |
| `--kill` / `-k` | `number` | Kill the session with the specified ID. |
| `--info` / `-i` | `number` | See info about the specified session. |
| `--switch` / `-s` | `number` | Switch to the specified session ID. |

</details>

### Files

<details>
<summary><code>listfiles</code> / <code>ls</code></summary>

List files in a directory.

| Argument | Type | Use |
| --- | --- | --- |
| `<path>` | `path` | Directory to list. Defaults to the current directory. |
| `--recursive` / `-r` | `bool` | List files in the specified directory and all subdirectories. |
| `--short` / `-s` | `bool` | Show only file names, user permissions, and file type. |
| `--long` / `-l` | `bool` | Show detailed information for each file, including size, permissions, and modification date. |

Example `ls /home --long`.

</details>

<details>
<summary><code>fileinfo</code> / <code>fifo</code></summary>

Get information about a file.

| Argument | Type | Use |
| --- | --- | --- |
| `<path>` | `path` | The path of the file to get information about. Default `/`. |

</details>

<details>
<summary><code>concatenate</code> / <code>cat</code></summary>

Read one or more files and combine their contents.

| Argument | Type | Use |
| --- | --- | --- |
| `<file1>` | `path` | The first file to concatenate. Required. |
| `<file2>` | `path` | The second file to concatenate. |
| `<file3>` | `path` | The third file to concatenate. |
| `<file4>` | `path` | The fourth file to concatenate. |
| `<file5>` | `path` | The fifth file to concatenate. |
| `--session` / `-s` | `string` | The session in which to perform the concatenation. |
| `--output_file` / `-o` | `path` | The output file where the concatenated content will be saved. |

</details>

<details>
<summary><code>swap</code> / <code>sw</code></summary>

Swap two files.

| Argument | Type | Use |
| --- | --- | --- |
| `<file1>` | `string` | The first file to swap. Required. |
| `<file2>` | `string` | The second file to swap. Required. |

</details>

<details>
<summary><code>move</code> / <code>mv</code></summary>

Moves a file.

| Argument | Type | Use |
| --- | --- | --- |
| `<file>` | `path` | The source file that needs to be moved. Required. |
| `<destination>` | `path` | The destination path where the file should be moved. Required. |
| `<new_name>` | `string` | The new name for the file being moved. |

</details>

<details>
<summary><code>rename</code> / <code>rn</code></summary>

Rename a file or directory.

| Argument | Type | Use |
| --- | --- | --- |
| `<path>` | `path` | The target file or directory to rename. Required. |
| `<newname>` | `string` | The new name for the file or directory. Required. |

</details>

<details>
<summary><code>remove</code> / <code>rm</code></summary>

Remove a file or directory.

| Argument | Type | Use |
| --- | --- | --- |
| `<target>` | `path` | The target file or directory to remove. Required. |
| `--recursive` / `-r` | `bool` | Toggles Removal of Directories. |

</details>

<details>
<summary><code>copy</code> / <code>cp</code></summary>

Copy a file or directory.

| Argument | Type | Use |
| --- | --- | --- |
| `<source>` | `path` | The source file or directory to copy. Required. |
| `<destination>` | `path` | The destination path to copy the file or directory to. Required. |
| `<newname>` | `string` | Optional new name for the copied file or directory. |

</details>

<details>
<summary><code>change_owner</code> / <code>chown</code></summary>

Change the owner of a file or directory.

| Argument | Type | Use |
| --- | --- | --- |
| `<path>` | `path` | Path to the file or folder to change ownership. Required. |
| `<owner>` | `string` | New owner for the file or folder. Required. |
| `--recursive` / `-r` | `bool` | Recursively change ownership for all files and folders within the specified path. |

</details>

<details>
<summary><code>change_group</code> / <code>chgrp</code></summary>

Change group of a file or folder.

| Argument | Type | Use |
| --- | --- | --- |
| `<path>` | `path` | Path to the file or folder to change group. Required. |
| `<group>` | `string` | New group for the file or folder. Required. |
| `--recursive` / `-r` | `bool` | Recursively change group for all files and folders within the specified path. |

</details>

<details>
<summary><code>change_mode</code> / <code>chmod</code></summary>

Change file or directory permissions.

| Argument | Type | Use |
| --- | --- | --- |
| `<mode>` | `string` | The new permission mode (e.g., 'rwxr-xr--'). Required. |
| `<path>` | `path` | The path of the file or directory to change permissions for. Required. |
| `--verbose` / `-v` | `bool` | Display verbose output for every file processed. |
| `--changes` / `-c` | `bool` | Only display output if changes were made. |
| `--recursive` / `-r` | `bool` | Recursively change permissions for all files and directories within the specified path. |

</details>

### Sessions

<details>
<summary><code>change_directory</code> / <code>cd</code></summary>

Change the directory.

| Argument | Type | Use |
| --- | --- | --- |
| `<directory>` | `path` | The directory to change to. Required. |

Example `cd /home`.

</details>

<details>
<summary><code>find_file</code> / <code>find</code></summary>

Find files by name, metadata, or text content.

| Argument | Type | Use |
| --- | --- | --- |
| `--name` / `-n` | `string` | The name of the file to find. |
| `--dir` / `-d` | `path` | The path to start searching from. Default `/`. |
| `--perm` / `-p` | `string` | The permissions to match. |
| `--owner` / `-o` | `string` | The owner to match. |
| `--group` / `-g` | `string` | The group to match. |
| `--size` / `-s` | `int` | The size of the file to match. |
| `--type` / `-t` | `string` | The type of the file to match. |
| `--content` / `-c` | `string` | The content to match within all text files. |
| `--list` / `-l` | `bool` | Display it as a ls -d or just the path. |
| `--casematch` / `-nC` | `bool` | Enable case-sensitive matching. Default will match Bob & bob. |
| `--importable` / `-i` | `bool` | Filter for files that are importable. |

</details>

<details>
<summary><code>tree</code> / <code>fs</code></summary>

Displays the directory structure in a tree format.

| Argument | Type | Use |
| --- | --- | --- |
| `<directory>` | `path` | The directory to display in a tree format. Default `/`. |
| `--long` / `-l` | `bool` | Display the tree in long format with detailed information. |
| `--sort` / `-s` | `string` | Sort the tree by any of the listed columns. |
| `--reverse` / `-Rs` | `bool` | Reverse the sort order of the tree. |
| `--nocolor` / `-n` | `bool` | Disable colors in the tree. |
| `--trail` / `-t` | `bool` | Display directories with a trailing slash. ex: /root/. |

</details>

<details>
<summary><code>make_directory</code> / <code>mkdir</code></summary>

Create a new directory.

| Argument | Type | Use |
| --- | --- | --- |
| `<path>` | `path` | The path where the new directory will be created. Required. |
| `<name>` | `string` | The name of the new directory. |

</details>

<details>
<summary><code>touch</code> / <code>tc</code></summary>

Create a new file.

| Argument | Type | Use |
| --- | --- | --- |
| `<path>` | `path` | The path where the new file will be created. Required. |
| `<name>` | `string` | The name of the new file. |

</details>

<details>
<summary><code>disk_commands</code> / <code>disk</code></summary>

Browse or refresh the active session’s disk index.

| Argument | Type | Use |
| --- | --- | --- |
| `--list` / `-l` | `bool` | List the contents of the disk. |
| `--update` / `-u` | `bool` | Update the disk contents. |
| `--intresting` / `-I` | `bool` | List files flagged as interesting in the disk index. |
| `--search` / `-s` | `string` | Search for files on the disk. |
| `--writeable` / `-w` | `bool` | Display writeable folders on the disk. |
| `--folders` / `-F` | `bool` | Display all folders on the disk. |
| `--binarys` / `-b` | `bool` | List binaries in the disk index. |
| `--libs` / `-l` | `bool` | Display library files on the disk. |

Use the long options for list and library views. Both declare the same short flag.

</details>

<details>
<summary><code>processes</code> / <code>ps</code></summary>

List processes in the active session.

| Argument | Type | Use |
| --- | --- | --- |
| `--all` / `-a` | `bool` | Show all proccesses by the current user. |
| `--user` / `-u` | `string` | Show processes for a specific user. |
| `--sort` / `-s` | `string` | Sort processes by a specific field (pid \| cpu \| memory). |

</details>

<details>
<summary><code>killprocess</code> / <code>kill</code></summary>

Terminate a running process.

| Argument | Type | Use |
| --- | --- | --- |
| `--name` / `-n` | `string` | The name of the process to terminate. |
| `--force` / `-f` | `bool` | Force terminate protected ROOT/USER processes. |
| `<pid>` | `int` | The PID of the process to terminate. |
| `--all` / `-a` | `bool` | Terminate all processes with the specified name, if no name is specified ALL will be targeted. |

</details>

<details>
<summary><code>pcstat</code> / <code>pcs</code></summary>

Displays information about the computer.

No arguments.

</details>

<details>
<summary><code>initiate</code> / <code>init</code></summary>

Read system metadata from the active shell session.

No arguments.

</details>

<details>
<summary><code>upload</code> / <code>put</code></summary>

Upload a file to the remote system.

| Argument | Type | Use |
| --- | --- | --- |
| `<source_path>` | `path` | the source file to be uploaded from the current system. Required. |
| `<destination_path>` | `path` | the destination path on the remote system - default is /root/Downloads. Required. Default `/root/Downloads`. |
| `--name` / `-n` | `string` | The name of the new file. |
| `--sessionID` / `-i` | `string` | (uuid is safer) The session ID for the remote system the file will be uploaded to. |
| `--sessionUUID` / `-u` | `string` | (safer) The session UUID for the remote system the file will be uploaded to. |

</details>

<details>
<summary><code>download</code> / <code>get</code></summary>

Download a file from the remote system.

| Argument | Type | Use |
| --- | --- | --- |
| `<source_path>` | `path` | the source file to be downloaded from the remote system. Required. |
| `<destination_path>` | `path` | the destination path on the current system - default is /root/Downloads. Required. Default `/root/Downloads`. |
| `--name` / `-n` | `string` | The name of the new file. |
| `--sessionID` / `-i` | `string` | (uuid is safer) The session ID for the remote system the file will be downloaded from. |
| `--sessionUUID` / `-u` | `string` | (safer) The session UUID for the remote system the file will be downloaded from. |

</details>

<details>
<summary><code>remote_code_execution</code> / <code>rce</code></summary>

In-game remote script execution.

</details>

<details>
<summary><code>launch</code> / <code>run</code></summary>

Launch an executable in the active session.

| Argument | Type | Use |
| --- | --- | --- |
| `<path>` | `path` | The path to the binary or executable to launch. Required. |
| `--arguments` / `-a` | `string` | Arguments to pass to the binary or executable. |
| `--safe_launch` / `-s` | `bool` | purges the GCO before launching the binary incase its a trap. (recommended). |

</details>

<details>
<summary><code>jump</code> / <code>j</code></summary>

In-game session bootstrap utility.

</details>

### Systems

<details>
<summary><code>ifconfig</code> / <code>ifc</code></summary>

Display network interfaces.

| Argument | Type | Use |
| --- | --- | --- |
| `--device` / `-d` | `string` | Specify a network device to view its configuration. Default `wlan0`. |
| `--ipaddress` / `-i` | `ip` | Set a static IP address for the specified device. |
| `--gateway` / `-g` | `ip` | Set a static gateway for the specified device. |

</details>

<details>
<summary><code>iwconfig</code> / <code>iwc</code></summary>

View or change a wireless connection.

| Argument | Type | Use |
| --- | --- | --- |
| `--device` / `-d` | `string` | Specify a wireless network device to view its configuration. Default `wlan0`. |
| `--essid` / `-e` | `string` | Set the ESSID for the specified device. |
| `--bssid` / `-b` | `string` | Set the BSSID for the specified device. |
| `--password` / `-p` | `string` | Set the WIFI password for the specified device. |
| `--gui` / `-g` | `bool` | Use GUI prompt to enter WIFI password. |

</details>

<details>
<summary><code>useradd</code> / <code>u+</code></summary>

Add a new user to the system.

| Argument | Type | Use |
| --- | --- | --- |
| `<user>` | `string` | The username of the new user to be added. Required. |
| `<password>` | `string` | The password for the new user account. |
| `<group>` | `string` | The group to which the new user will be added. |

</details>

<details>
<summary><code>userdel</code> / <code>u-</code></summary>

Delete a user from the system.

| Argument | Type | Use |
| --- | --- | --- |
| `<user>` | `string` | The username of the user to be deleted. Required. |
| `<clean>` | `bool` | Whether to erase the users /home or not. |

</details>

<details>
<summary><code>groupadd</code> / <code>g+</code></summary>

Add a new group to the system.

| Argument | Type | Use |
| --- | --- | --- |
| `<user>` | `string` | The username of the user the group belongs to. Required. |
| `<group>` | `string` | The name of the group to be created. Required. |

</details>

<details>
<summary><code>groupdel</code> / <code>g-</code></summary>

Delete an existing group from the system.

| Argument | Type | Use |
| --- | --- | --- |
| `<user>` | `string` | The username of the user the group belongs to. Required. |
| `<group>` | `string` | The name of the group to be deleted. Required. |

</details>

<details>
<summary><code>groups</code> / <code>g</code></summary>

List all groups of a user.

| Argument | Type | Use |
| --- | --- | --- |
| `<user>` | `string` | The username of the user to list groups for. Required. |

</details>

<details>
<summary><code>apt-get</code> / <code>apt</code></summary>

Package management using aptclient.so.

| Argument | Type | Use |
| --- | --- | --- |
| `--addrepo` / `-ar` | `ip` | Adds a new repository ip to the system's apt sources. |
| `--port` / `-p` | `int` | Specifies the port for the repository. Default `1542`. |
| `--path` / `-P` | `string` | Specifies the installation path for the package. Default `/lib`. |
| `--delrepo` / `-dr` | `ip` | Removes a repository ip from the system's apt sources. |
| `--update` / `-u` | `bool` | Updates the package lists for upgrades and new package installations. |
| `--lib` / `-l` | `string` | Specifies the library/package to operate on (update cmd). |
| `--install` / `-i` | `string` | Installs the specified package using apt-get. |
| `--upgrade` / `-U` | `string\|bool` | Upgrades specified package to its latest version, or leave blank for all. |
| `--search` / `-S` | `string` | Searches for the specified package in the apt-get repositories. will show multiple entries if multiple servers have it. |
| `--show` / `-s` | `ip\|bool` | Displays packages in the specified repository. |

</details>

<details>
<summary><code>ssh</code></summary>

Connect to an in-game host over SSH or FTP using an account.

| Argument | Type | Use |
| --- | --- | --- |
| `<target>` | `string` | The target server to connect to, in the format [ip@user]. Required. |
| `--password` / `-p` | `string` | The password for the SSH connection, can leave blank if you want to hide password. |
| `--port` / `-P` | `int` | The port for the SSH connection, default is 22. Default `22`. |
| `--service` / `-s` | `string` | The service to connect to, (ssh \| ftp). Defaults to ssh. Default `ssh`. |
| `--no_load` / `-n` | `bool` | Skips the file on boarding for libs and other resources. |

</details>

<details>
<summary><code>tryuser</code> / <code>su</code></summary>

Switch user.

| Argument | Type | Use |
| --- | --- | --- |
| `<username>` | `string` | The username to switch to. Required. |
| `--password` / `-p` | `string` | The password for the user. |

</details>

<details>
<summary><code>loadmetalibs</code> / <code>loadmeta</code></summary>

Load meta libraries into the current session.

No arguments.

</details>

<details>
<summary><code>loadlibrarys</code> / <code>loadlibs</code></summary>

Load libraries into the current session.

No arguments.

</details>

### Networking

<details>
<summary><code>network_map</code> / <code>nmap</code></summary>

Maps the network and identifies connected devices.

| Argument | Type | Use |
| --- | --- | --- |
| `<ip>` | `ip` | The IP address of the network to scan. |
| `--random` / `-r` | `bool` | find and scan a random network. |
| `--port` / `-p` | `number` | Filter the result by service port. |
| `--connected` / `-c` | `bool` | Show connected devices. |

</details>

<details>
<summary><code>scanlan</code> / <code>lmap</code></summary>

Scan the local network for connected devices.

| Argument | Type | Use |
| --- | --- | --- |
| `--tree` / `-t` | `bool` | Display the network tree. |

</details>

<details>
<summary><code>crawl</code></summary>

Crawl through the internet looking for networks that match certian critera. 
| Argument | Type | Use |
| --- | --- | --- |
| `-c` / `--count` | `number` | sets the maximum number of matches (default 1).
| `-m` / `--max_time` | `seconds` | sets the search time limit (default 20 seconds).
| `-t` / `--network` | `type` | filters by network type, such as `bank` or `company`.
| `-s` / `--service` | `name` | filters by service name.
| `-l` / `--library` | `name` | filters by library name.
| `-v` / `--version` | `version` | filters by the version of the service selected with `--service`.
| `-k` / `--kernel` | `version` | filters by router kernel version.
| `-p` / `--port` | `number` | filters by service port. Omit it to search across all ports.
</details>

### Pipes and redirection

<details>
<summary><code>globalregex</code> / <code>grep</code></summary>

Search for a pattern in command output or a file.

| Argument | Type | Use |
| --- | --- | --- |
| `--ignore_case` / `-i` | `bool` | Perform a case-insensitive search. |
| `--whole_word` / `-w` | `bool` | Match only whole words. |
| `--invert_match` / `-v` | `bool` | Invert the match to select non-matching lines. |
| `--count` / `-c` | `bool` | Only output the count of matching lines. |
| `--line_numbers` / `-n` | `bool` | Prefix each matching line with its line number in the file. |
| `<pattern>` | `string` | The regex pattern to search for. Required. |
| `<file>` | `path` | Text file to search when reading from a file. |

</details>

<details>
<summary><code>append_file</code> / <code>&gt;&gt;</code></summary>

Appends output to the specified file.

| Argument | Type | Use |
| --- | --- | --- |
| `--input` / `-i` | `string` | Text to append or input from the preceding command. |
| `<output_file>` | `path` | The file to which the output should be appended. |
| `--session` / `-s` | `string` | Reserved for session selection. Writes currently use the active session. |

Example `ps >> processes.txt`.

</details>

<details>
<summary><code>overwrite_file</code> / <code>&gt;</code></summary>

Overwrites the specified file with new content.

| Argument | Type | Use |
| --- | --- | --- |
| `--input` / `-i` | `string` | Text to write or input from the preceding command. |
| `<output_file>` | `path` | Destination file to overwrite. |
| `--session` / `-s` | `string` | Reserved for session selection. Writes currently use the active session. |

Example `ps > processes.txt`.

</details>

### Utilities

<details>
<summary><code>whois</code> / <code>nslookup</code></summary>

Perform a whois lookup on a target IP address.

| Argument | Type | Use |
| --- | --- | --- |
| `<ip>` | `ip` | The target IP address to lookup. Required. |

</details>

<details>
<summary><code>find_hackshop</code> / <code>fhs</code></summary>

Find a hackshop in Grey Hack.

| Argument | Type | Use |
| --- | --- | --- |
| `--max_tries` / `-m` | `number` | The maximum number of tries to find a hackshop. Default is 100. Default `100`. |

</details>

<details>
<summary><code>aes</code> / <code>e256</code></summary>

Encrypt or decrypt text and files.

| Argument | Type | Use |
| --- | --- | --- |
| `--encrypt` / `-e` | `bool` | Sets the Encryption mode. |
| `--decrypt` / `-d` | `bool` | Sets the Decryption mode. |
| `--file` / `-f` | `path` | Source file to read from. |
| `--text` / `-t` | `string` | Use literal text as the input. |
| `--standard` / `-s` | `int` | AES standard to use: 64,128,192,256,512. Default `256`. |
| `--encryption_key` / `-k` | `string` | Key to Encrypt/Decrypt the file/text. |
| `--file_destination` / `-fd` | `path` | file path to save the encryption/decryption results to. |
| `--hex_input` / `-hi` | `bool` | Indicates if the input text is in hexadecimal format instead of raw text. |
| `--hex_output` / `-ho` | `bool` | Indicates if the output text should be in hexadecimal format instead of raw text. |

</details>

### Database

<details>
<summary><code>sqlight</code> / <code>sql</code></summary>

Browse databases, tables, and records.

| Argument | Type | Use |
| --- | --- | --- |
| `<database>` | `string` | Database to browse. Omit to list databases. |
| `<table>` | `string` | Table to display. Omit to list tables. |
| `--columns` / `-c` | `string` | Comma-separated column names. |
| `--ids` / `-i` | `bool` | Include record IDs. |
| `--limit` / `-l` | `int` | Maximum rows to display. Use 0 for all rows. Default `20`. |

</details>

### Hacking

<details>
<summary><code>scan</code></summary>

In-game target and library inspection.

</details>

<details>
<summary><code>brute</code> / <code>hydra</code></summary>

In-game password hash tooling.

</details>

<details>
<summary><code>rshell</code> / <code>rc</code></summary>

In-game reverse-shell management.

</details>

<details>
<summary><code>netuse</code> / <code>nuse</code></summary>

In-game network session tooling.

</details>

### Apps

<details>
<summary><code>Mesh</code></summary>

In-game network bounce management.

</details>

## License

SPYDER is licensed under the **PolyForm Noncommercial License 1.0.0**.

You are permitted to use, modify, fork, and redistribute SPYDER for noncommercial purposes, subject to the license terms.

Commercial distribution, resale, and monetization of SPYDER or its derivative works are prohibited unless separately authorized by the copyright holder.

Copyright © 2026 Grey Hack Bureau of Investigations.

See [LICENSE](LICENSE) for the full license terms.
