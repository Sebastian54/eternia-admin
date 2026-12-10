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
$launcher = 'C:\Eternia\backend-0.1.0-preview.8\bin\backend.bat'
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
/opt/eternia/backend-0.1.0-preview.8/bin/backend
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

Use `GET /health` to check whether the backend process answers HTTP. `GET /ready` returns HTTP 503 when the backend cannot read the accounts, servers or performance tables. A proxy or service monitor can poll readiness at the local upstream address.

### Separate client rate limits on a shared backend

Enable `ETERNIA_TRUST_PROXY_CLIENT_IP` only when the proxy on the backend machine overwrites `X-Eternia-Client-IP` with the verified client IP on every request. Keep port 8787 on loopback. Set `ETERNIA_WEB_ORIGIN` and `ETERNIA_TRUST_PROXY_CLIENT_IP=true` together. Anonymous sign-in, invitation and pairing requests then get separate budgets by IPv4 address or IPv6 subnet. When staff accept an invitation while signed in or approve a pairing, the limit follows their account.

For Caddy directly facing the internet, configure the upstream like this. When another proxy or CDN sits in front of Caddy, configure Caddy's trusted proxies first and use its verified `{client_ip}` placeholder. Leave the Eternia trust option disabled until the proxy can provide a verified address. [Caddy reverse proxy headers](https://caddyserver.com/docs/caddyfile/directives/reverse_proxy) · [Caddy trusted proxy settings](https://caddyserver.com/docs/caddyfile/options#trusted-proxies)

```caddyfile
admin.example.net {
    reverse_proxy 127.0.0.1:8787 {
        header_up X-Eternia-Client-IP {http.request.remote.host}
    }
}
```

## Pair a Minecraft server

1. In **Network overview**, choose **Link server** and give it a display name.
2. Put the matching server JAR in the server folder from the table. Start the game server once to create its config, or create the config beforehand.
3. Set `backend-url.txt` to the Eternia HTTPS origin on one line. The file is `config/eternia/backend-url.txt` on Fabric and NeoForge, and `plugins/EterniaServer/backend-url.txt` on Paper. Restart the collector or game server after changing this address.
4. Run `link ####-####` in the game server console using the code from Eternia. Enter the six-digit confirmation phrase shown in the console into Eternia. The server appears as reporting after its first heartbeat.

For **vanilla**, keep `enable-status=true` and run the collector alongside the game server, with access to its loopback port. Put `backend-url.txt` in a dedicated collector directory. Launch it with the matching version and game port. Run the link command in the collector console.

```text
java -jar eternia-vanilla-collector-0.1.0-preview.8.jar --directory eternia-vanilla --port 25565 --minecraft-version 1.21.1 --log-file "/path/to/minecraft/logs/latest.log"
```

Vanilla provides status, connection counts, player capacity, local response time and connection-count history. To include joins and departures in **Activity**, add `--log-file "/path/to/minecraft/logs/latest.log"` and give the collector process read access to that file. Collection starts at the end of the log after enrollment or collector restart. A departure is paired with a join seen by that collector process. The entries have server-scoped player names and use the collector observation time. Per-player profiles, moderation, inventory, tick metrics and optional integrations require a supported loader collector.

## Give staff access

Open **Staff access** to invite an account. Share the one-time code privately and use **Permissions** to select what the account can do. A Manager starts with broader permissions, and inventory inspection is a separate grant. To use the in-game client, link the account to an authenticated Java UUID observed on the network. Install the matching staff client on that player's machine, press **F8**, pair it with the same origin and approve the code under **Game clients** in the signed-in browser.

Installation owners can grant **Manage staff access for this network** to an operator. That operator can invite staff, edit network roles and grants, and revoke access. The installation owner assigns other staff administrators and handles Minecraft account linking. Existing staff can accept a delegated invitation while signed in using **Accept invitation** in the workspace footer.

## Review alerts

Open **Alert history** from Overview for ongoing incidents and incidents that ended in the last 30 days. Staff with **Acknowledge active alerts** can record that they reviewed an ongoing incident. Staff with **Change live alert thresholds** can change collector silence and sampled tick-time thresholds under **Overview → Settings**. Both controls are available on the website and in the updated Minecraft staff clients.

### Send new alerts to Discord

Create an incoming webhook in the intended Discord channel. Store one pair per line in a private file readable by the backend service. Find network UUIDs at `/api/v1/web/networks` while signed in as the installation owner.

```text
NETWORK_UUID https://discord.com/api/webhooks/WEBHOOK_ID/WEBHOOK_TOKEN
```

Set `ETERNIA_DISCORD_WEBHOOKS_FILE` to the file's full path and restart the backend. New incidents enter the delivery queue. If Discord accepts a post but its confirmation is lost, a retry can repeat the same incident ID. [Discord webhook documentation](https://docs.discord.com/developers/resources/webhook#execute-webhook)

## Review player reports

Players can use `/eterniareport <player> <reason>` on Fabric, NeoForge and Paper with the Preview 4 collector. Both players must be on the same server and included in the latest roster. Staff with **View submitted player reports** and case access can see the inbox under **Cases → Player reports**. Staff with case editing access can dismiss a report or open a case with its original context. A server's command logging can also retain the report text.

In **Overview → Settings → Report location settings**, opt in to saving the reporter’s block and dimension with new reports. Staff who can read cases, reports, and player details can see that evidence in the inbox or promoted case. With the additional **Visit saved report locations with your linked player** permission, staff can visit the saved block using their verified Java player while it is connected to the reporting server. The collector checks the landing and records the result in the action receipt.

## Player statistics

Open **Activity** to see totals for a server and time range. Search for a player or session to narrow the results. Open **Daily activity (UTC)** to see daily joins, departures, and completed connection time. Connection time counts sessions with both a join and departure in the selected range and splits the total at midnight.

Staff with activity access can see the age of a current connection on the player profile when the collector has supplied a fresh sample. Under **Minecraft statistics**, staff with player-details access can see the latest gameplay totals for each server. Minecraft play time converts the game's recorded ticks at 20 ticks per second.

## Change a connected player

Open **Players** and choose the player and server. Preview 7 adds **Change game mode**, **Set health**, and **Teleport player** for current connections on updated Fabric, NeoForge, and Paper collectors. Choose a connected destination on the same server when teleporting. Supply a reason and open the corresponding history to check the collector's receipt. In **Staff access**, grant each action separately.

## Back up and upgrade

From the backend working directory, run the packaged launcher with `--backup NEW_BACKUP_DIR` before replacing any binaries. Keep the database and pairing key together. Test a backup using `--restore BACKUP_DIR NEW_WORKING_DIR` and launch that copy on a different local port. Keep the original binaries and data until the upgrade is verified. Backups contain private account and player data. Keep them access-controlled.

Stop the backend and start the new application from the original working directory. Existing Preview 6 collectors can keep reporting. Update the Fabric, NeoForge, or Paper collector for the new player actions, and update the optional staff-client JARs to access them in game. Retain the collector and staff-client configuration. Restore reopens accounts and collector links as of the backup time. Reapply later revocations before reopening production traffic. See [Data handling](DATA.md).
