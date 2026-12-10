# Data handling in Eternia

This document describes the self-hosted preview. The person running a backend controls its database, hosting, backups, reverse-proxy logs and access policy. Collectors and staff clients connect to the origin set by the operator. Eternia does not select a hosted endpoint on the operator's behalf.

| Data | Collection and retention |
| --- | --- |
| Staff accounts and access | Usernames, Argon2id password hashes, scoped grants and linked Java UUIDs are stored in the local database. Web and game sessions expire after eight hours. Device and account access can be revoked. |
| Server and player status | Fabric, NeoForge and Paper report server status and recent player snapshots, including Java UUID or server-scoped offline identity, name, world, location, game mode and health. Vanilla reports aggregate status and player counts. Latest player observations persist while the installation retains them. |
| Vanilla log activity | With an explicitly configured log file, the standalone collector reads new join and leave lines from the local Minecraft log. It sends the player name, a server-scoped synthetic identity and session ID, the event type, and when it observed the event. The shared activity view retains these rows for 30 days. |
| Performance and activity | Minute performance rollups are kept for seven days. Supported player activity and integration event histories use a 30-day window. Old rows are pruned when new reports arrive. Some source health and latest-state summaries persist separately from history. |
| Moderation and audit | Recorded actors, actions, reasons, timestamps and receipts persist in the local database. Account and collector pairing credentials are stored separately from the game. |
| Staff cases | Case titles, linked player identities, assignments and staff notes persist in the database. Access is restricted to staff with case permissions on the selected network. |
| Player reports | Reports retain the reporter and subject identities, server, reason, time and triage outcome. Report access uses separate network permissions. Opening a case copies the reason and source into the first case note. Servers that log player commands can also record the reason. |
| Alert history | The backend stores incident type, server, observation and end times, the tick sample when applicable, and the first staff acknowledgement. Ended incidents are retained for 30 days. Restore closes incidents that were ongoing in the snapshot. |
| Optional Discord alerts | Discord receives the server display name, alert type, observation time and incident ID for new alerts on configured networks. Mentions are disabled. Webhook credentials stay in the operator's private config file. Restoring a backup cancels its queued sends. |
| Server allowlists | A compatible collector sends the latest allowlist and enforcement state. Submitted changes record the staff actor, target server, player UUID when applicable, and the collector's receipt. Existing backups can contain earlier lists and change records. |
| Inventory inspection | Occupied slots, item IDs and counts are captured on request and held temporarily in backend memory. An audit entry records the requester, player and server. |
| Optional modules | Enabled integrations can report player activity, item changes and world coordinates. NeoForge command logging records recognized names and submitter information, with arguments kept out of Eternia. The Plan feature uses the operator's configured Plan site. |
| Backups | Snapshots preserve the data available at the backup time. The operator controls how long these copies are kept. Restore invalidates previous login sessions, invitations and queued moderation commands. |

Staff can explicitly save an inventory capture to a case. The database and backups then retain its occupied slots, item IDs, quantities, source server, capture time, and staff attribution for the lifetime of the case. Staff need both case-view and inventory-inspection access to read the saved capture.

The preview has network-scoped access controls. Review grants before exposing sensitive player information to staff. Arrange retention and deletion through the installation operator. The preview includes neither a retention policy editor nor a player self-service export. Minimize access to database files, backups and reverse-proxy logs.

Preview 6 stores the last gameplay statistics reported for each player and server, including deaths, kills, jumps, walked distance, and game ticks played. Staff with player-details access can read the latest sample. The database and its backups retain that sample while the installation retains the player observation.

Preview 7 records each game mode request with the player, server, requested mode, staff account, reason, and outcome. Staff with the game mode grant can read that history.

Health change requests retain the player, server, requested HP, staff account, reason, and outcome. Staff with the health change grant can see those receipts.

Teleport requests retain the source player, destination player, their connection identifiers, server, staff account, reason, and outcome. Staff with the teleport grant can see the player names and receipt, without connection identifiers, in the action history.

Preview 8 supports optional report location collection. If the network enables it, updated collectors can send the reporter’s dimension and block coordinates when a new report is submitted. Those coordinates remain with the report and can be read from a case opened from it. Staff need case access, report access, and player-details access to read that evidence. Turning off collection affects future reports. A visit records the staff account, linked Java player and connection, source report, server, and outcome.
