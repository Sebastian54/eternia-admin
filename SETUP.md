# Set up Eternia Server Admin

Eternia connects independently hosted Minecraft servers to one administration backend. Staff can work in a browser or use the optional in-game dashboard.

Eternia is an independent Minecraft administration tool. It is not approved by or associated with Mojang or Microsoft.

## Choose your downloads

| Download | Minecraft | Runtime and installation |
| --- | --- | --- |
| Eternia Backend ZIP | Any combination of the supported collectors | Java 21 on the machine that serves the dashboard and stores its data |
| Fabric server collector | 1.20.1 | Java 17 or later, Fabric Loader 0.16.10 or later, server `mods/` |
| NeoForge server collector | 1.21.1 | Java 21, NeoForge 21.1.267 or a later 21.1 build, server `mods/` |
| Paper server collector | 1.20.1 | Java 17 or later, server `plugins/` |
| Vanilla collector | Java Edition 1.20.1 and 1.21.1 | Java 17 or later for the separate collector process. Minecraft 1.21.1 itself requires Java 21. |
| Fabric staff client | 1.20.1 | Java 17 or later, Fabric Loader 0.16.10 or later, staff member's `mods/`. Use this build when joining Paper 1.20.1. |
| NeoForge staff client | 1.21.1 | Java 21, NeoForge 21.1.267 or a later 21.1 build, staff member's `mods/` |

The Fabric downloads contain the Fabric API modules they use. Install the Minecraft server or client and the matching loader independently. Ordinary players use the same client they already use to join the server.

Compare the SHA-256 value of each download with `SHA256SUMS.txt`. Use `Get-FileHash -Algorithm SHA256 .\DOWNLOAD` on Windows or `shasum -a 256 DOWNLOAD` on Linux or macOS.

## Start the backend

Extract the backend ZIP. Create a separate working directory for the app data and start the launcher from inside that directory. Set the initial owner account only on the first startup. Use a unique password of 12 or more characters.

**Windows PowerShell**

```powershell
$launcher = 'C:\Eternia\backend-0.1.0-preview.2\bin\backend.bat'
$env:ETERNIA_OWNER_USERNAME = 'owner'
$password = Read-Host 'Initial owner password' -AsSecureString
$env:ETERNIA_OWNER_PASSWORD = [System.Net.NetworkCredential]::new('', $password).Password
try { & $launcher } finally { Remove-Item Env:ETERNIA_OWNER_PASSWORD }
```

**Linux or macOS with Bash**

```bash
export ETERNIA_OWNER_USERNAME=owner
read -r -s -p "Initial owner password: " ETERNIA_OWNER_PASSWORD
printf '\n'
export ETERNIA_OWNER_PASSWORD
/opt/eternia/backend-0.1.0-preview.2/bin/backend
unset ETERNIA_OWNER_PASSWORD
```

Open `http://127.0.0.1:8787/` on the backend machine, sign in and create a network. The backend listens on loopback. To let Minecraft servers and staff connect remotely, configure an HTTPS reverse proxy or tunnel on that machine and set `ETERNIA_WEB_ORIGIN` to its exact public origin, such as `https://admin.example.net`. Keep the upstream on `http://127.0.0.1:8787` and redirect public HTTP to HTTPS. Run the backend as a dedicated OS account with a private data directory.

For example, a Caddy installation with DNS for the host can use the following site block.

```caddyfile
admin.example.net {
    reverse_proxy 127.0.0.1:8787
}
```

Run the backend behind the proxy with the same origin configured. Keep the optional development operator token unset on a hosted install. Staff sign in to Eternia with their own accounts.

## Pair a Minecraft server

1. In **Network overview**, choose **Link server** and give it a display name.
2. Put the matching server JAR in the server folder from the table. Start the game server once to create its config, or create the config beforehand.
3. Set `backend-url.txt` to the Eternia HTTPS origin on one line. The file is `config/eternia/backend-url.txt` on Fabric and NeoForge, and `plugins/EterniaServer/backend-url.txt` on Paper. Restart the collector or game server after changing this address.
4. Run `link ####-####` in the game server console using the code from Eternia. Enter the six-digit confirmation phrase shown in the console into Eternia. The server appears as reporting after its first heartbeat.

For **vanilla**, keep `enable-status=true` and run the collector alongside the game server, with access to its loopback port. Put `backend-url.txt` in a dedicated collector directory. Launch it with the matching version and game port. Run the link command in the collector console.

```text
java -jar eternia-vanilla-collector-0.1.0-preview.2.jar --directory eternia-vanilla --port 25565 --minecraft-version 1.21.1
```

Vanilla provides status, connection counts, player capacity, local response time and connection-count history. Per-player profiles, moderation, inventory, tick metrics and optional integrations require a supported loader collector.

## Give staff access

Open **Staff access** to invite an account. Share the one-time code privately and use **Permissions** to select what the account can do. A Manager starts with broader permissions, and inventory inspection is a separate grant. To use the in-game client, link the account to an authenticated Java UUID observed on the network. Install the matching staff client on that player's machine, press **F8**, pair it with the same origin and approve the code under **Game clients** in the signed-in browser.

## Back up and upgrade

Preview 2 adds **Cases** to player profiles and **Allowlist** to active Fabric, NeoForge and Paper server details. Grant view access separately from editing access for each feature. Adding to an allowlist requires a verified Java UUID and native online mode on the target server. Update both the backend and the desired collector to manage an allowlist from Eternia.

From the backend working directory, run the packaged launcher with `--backup NEW_BACKUP_DIR` before replacing any binaries. Keep the database and pairing key together. Test a backup using `--restore BACKUP_DIR NEW_WORKING_DIR` and launch that copy on a different local port. Keep the original binaries and data until the upgrade is verified. Backups contain private account and player data. Keep them access-controlled.

Stop the backend, replace its application files, then restart it from its original working directory. Replace collector or staff client JARs during their normal restart window, retaining their configuration. Restore reopens accounts and collector links as of the backup time. Reapply later revocations before reopening production traffic. See [Data handling](DATA.md).
