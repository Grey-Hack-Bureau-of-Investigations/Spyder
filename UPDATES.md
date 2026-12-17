<details>
<summary>Update 0.2.4</summary>
- Mesh now extracts passwords from the bounces and can pass them back to the disk for brute -d decryption 

- fixed bug with loading rshells from rshell -l due to missing Settings.INPUT.rshell 

</details>


<details>
<summary>Update 0.2.5</summary>
fixed local and remote scanning when providing lan ips instead of a public/local router for services not being port fowarded 

- brute -u now stores brute forced passwords in credentials / cracked as public@user | password

</details>

<details>
<summary>Update 0.2.6</summary>
    
- fixed local and remote lmap 

</details>

<details>
<summary>Update 0.2.7</summary>

- The CLI is now changeable between 4 diffrent styles that you can configure. use < noparse > if the tags are messing up the design.
- Mesh Supports regex in find and cat. 
- ifconfig now checks if user has a ethernet interface and returns correct error code.
- Toml Error handling improved if the local user tries to run the script outside of the local path of the script. 
- command line reads from settings now for live updates to the changes to the style and colors. 

## cmd line editing:
- CLI.style<1-4> support the tags: 
"NAME":session.name,
* "LAN"
* "OBJ"
* "USR"
* "DIR"
* "CLINAME"
* "CLILAN"
* "CLIOBJ"
* "CLIUSR"
* "CLISTATUS"
* "CLIINPUT"

To use them Wrap them in {} and if its a color add <{}>
CLISTATUS and CLIINPUT are chars, they dont need <> the rest of the CLI do.
LAN,OBJ,USR,DIR are ENV chars so they need {} not <>. 

WARNING: Failing to configure the settings properly might cause a crash so try to avoid messing this part up. 

</details>

<details>
<summary>Update 0.2.8</summary>

- Added the `targets` command to browse cached scan results. You can group records by public IP, filter by public or LAN IP or by target type, inspect or remove individual records by ID, and clear the cache with confirmation.
- Scan results with an associated target are now cached under numeric IDs. Repeat results for the same target type, permissions, public IP, LAN IP, and port share one cache entry.
- Scan reports now use defaults for missing metadata and can still be generated when the database is unavailable.
- `sessions --kill <id>` now removes a session from the list and protects the currently active session from removal.
- Fixed `ifconfig` so it can display network information on Wi-Fi-only systems. Static IP changes still require Ethernet, and the interface check now accepts either `eth0` or `eth1`.

</details>


<details>
<summary>Update 0.2.9</summary>

- Improved AES encryption initialization in Kernel.src to use a default standard.
- Modified Metaxploit.src to utilize the default AES cipher for encrypted logs.
- Refined SettingsExplorer.src to enhance settings exploration and modification functionality.
- added Crawl Command. 
  - `crawl` samples random in-game IP addresses, filters router scan results, and returns the IPs that match. It stops when it reaches the requested count or the time limit.
  - `-c` / `--count <number>` sets the maximum number of matches (default 1).
  - `-m` / `--max_time <seconds>` sets the search time limit (default 20 seconds).
  - `-t` / `--network <type>` filters by network type, such as `bank` or `company`.
  - `-s` / `--service <name>` filters by service name.
  - `-l` / `--library <name>` filters by library name.
  - `-v` / `--version <version>` filters by the version of the service selected with `--service`.
  - `-k` / `--kernel <version>` filters by router kernel version.
  - `-p` / `--port <number>` filters by service port. Omit it to search across all ports.
</details>


<details>
<summary>Update 0.3.0</summary>

- Added Settings GUI for new version of the game! using it is pretty simple as you just launch it with `settings -g` and select your catagory, make your changes, and if you want to save it press stage, if thats all you have to do then press save stages`
</details>


<details>
<summary>Update 0.3.2</summary>

- Reworked the `grep` command to improve stability, performance, and error handling.
- Fixed inverted matching (`-v`) incorrectly returning both matching and non-matching lines.
- Implemented whole-word matching (`-w`).
- Fixed line numbering (`-n`) to start at 1 instead of 0.
- Improved count mode (`-c`) and compatibility with chained commands.
- Fixed empty piped output causing subsequent `grep` commands to fail.
- Improved file validation, read permission checks, and blank line handling in `grep`.
- Improved CommandLoader stability by normalizing piped output into strings before passing it to subsequent commands.
- Fixed a runtime error in command piping caused by attempting to validate arguments before checking for parser errors.
- Fixed a bug in BruteForce preventing cracked email passwords from updating the Mail database.
- Unified credential database updates across `brute -h`, `brute -d`, and `brute -u`.
- Hydra now retains raw cracked passwords separately from formatted command output.
- Improved credential updates by matching records against their original password hashes.
- Reduced duplicate entries in the Cracked database.
- Optimized BruteForce database writes by saving once per cracking operation.
- Added automatic database merging before saving to prevent stale caches from overwriting existing progress.
- Added database conflict detection to prevent conflicting record and schema changes from silently overwriting each other.


## Database Reloading

- `sql -r` / `sql --reload` - Reload all databases.
- `sql Credentials -r` - Reload a specific database.
- `sql Credentials Mail -r` - Reload a database and display a specific table.

</details>

<details>
<summary>Update 0.3.3</summary>

- Improvements to SQL TUI
- Fixed bug in AES making standerds not change able 
- Added the lockdown (lock) command to secure system-wide file permissions and ownership.
- Added optional permission and ownership backups, path exclusions, and verbose output to the lockdown command.
- Added the unlock (ulk) command to unlock system permissions, with optional restoration from a previous lockdown backup.
- Removed the obsolete Database V1 driver source.
- Fixed a bug in the aes command that prevented users from selecting alternative encryption standards.
- Fixed numeric enumeration validation in Argparse by converting arguments to their declared types before validating available options.
- Fixed AES supported-size validation incorrectly rejecting valid encryption standards.
Improved argument validation errors to include the supplied value, its data type, and available options.
- Improved chmod documentation to explain Linux-style numeric and symbolic permissions.
</details>
