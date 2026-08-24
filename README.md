# XBans

Sanctions, security and AI-assisted moderation for XCore.

## Features

### Sanctions

Bans, IP bans and IP range bans, with an optional duration, a silent flag, a target server and
templates. Mutes and IP mutes block chat and the listed commands (`/msg`, `/r`, `/tell`, `/w`,
`/me`). Warns expire and escalate at configurable thresholds into a mute, a ban or a jail. Jails
teleport to a named location with the restrictions you set. All of them accept `-server`.

A player who has never connected can be banned, muted or warned: XBans resolves the UUID they will
get on join and the sanction applies at their first login.

`/punish <player>` opens a one-click sanction menu (`guis/punish.yml`). `/report <player>` without a
reason opens a reason picker (`guis/report.yml`).

`/shadowban <player>` lets someone keep playing and typing with nobody else seeing a word of it.
It suits the player who would simply make another account the minute they realised they were
caught. Nothing is broadcast; only the Warden is told.

`/banwave` prepares sanctions and applies them together. Banning a group one at a time gives the
rest of them the minutes they need to empty a shared vault or warn each other; a wave is built
quietly over hours and lands at once. It lives in the database, so several moderators can add to it
and it survives a restart.

### Jails

`/jail-create <name>` creates one. Each jail restricts movement to a radius, and optionally chat,
commands (with a whitelist), interaction, item drops and PvP. Jails expire on their own and the
player is teleported back. A player logging in while jailed is sent to the jail. The status is
synced across servers. `/jaillist` lists jailed players with unjail and profile buttons.

### AI moderation

A Bayesian classifier, pre-trained in English, French, Spanish, Portuguese and German, learning from
confirmed and dismissed reports and from moderator actions. It classifies chat in real time
(toxicity, spam, scams) with escalating actions, and classifies reports with a confidence
percentage. On a new report it also scans the target's recent messages and shows the flagged ones.
Training data is synced through XCore's SyncManager.

It handles obfuscated text (`f.u.c.k`, `n1gg3r`, held-down letters) and learns from consecutive word
pairs. When the tokenizer changes, the counts are recomputed from the stored samples instead of
being reset.

### IP security

Blocks VPNs, proxies and Tor, hosting and datacenter addresses, and mobile networks. ISPs are
blocked by name or AS number, ranges by CIDR or wildcard (`192.168.1.*`).

GeoIP drives a country whitelist or blacklist. Lookups run during the asynchronous pre-login, cached
six hours for a hit and five minutes for a failure, with an outbound rate limit.
`geoip.provider` takes `ip-api`, `ip-api-pro`, `proxycheck` or `ipinfo`; the last three answer over
HTTPS. `geoip.api-key` holds the key for the paid ones.

### Client security

Client brands are detected and logged. Specific clients can be blocked or a whitelist enforced, and
a minimum and maximum protocol version required.

### Alt detection

Eleven factors: shared address, several shared addresses, same client brand, same protocol version,
same country or ISP, login time proximity, name similarity (Levenshtein), fingerprint, client
settings and sanction history. Result: LOW, MEDIUM, HIGH or CRITICAL, with an optional kick or ban
past a threshold.

Client settings come from `options.txt`: skin layers, main hand, chat preferences and the resource
pack answer. Only unusual values score, the total is capped so they alone never trigger an action,
and a disagreement is never counted against a player.

### Appeals

`/appeal <message>` for a muted or jailed player; a banned player appeals from the dashboard. Staff
read the queue with `/appeals` and settle it with `/appeals accept|deny <id> [answer]`. Accepting
lifts the sanction. One open appeal at a time, with a cooldown.

### Rank immunity

`xbans.immunity.<level>` blocks a moderator from sanctioning someone at or above their level. Reads
permissions, works with any permission manager. The console outranks everyone.

### Moderation tools

`/freeze` immobilises a player, with a configurable action on disconnect. `/watchlist` marks players
the Warden announces on join. `/note` keeps private notes, shown in the profile. `/warden` is the
live staff feed: sanctions, reports, AI alerts, alt detection.

`/alts <player>` opens the linked accounts, each with its score and the evidence the engine actually
weighed: the client, `options.txt`, the network and the timing, not just a shared address. `/alts <player> ban <reason>` bans the whole cluster. `/alts <player> link
<other>` records a link the engine cannot see, and outranks anything it scores afterwards.

Fingerprints are read back from the database, so the client, the language and the `options.txt`
comparison count against an account that is offline. That covers every ban evasion there is. A shared
address is weighted by what it is: a VPN exit, a datacentre or a mobile carrier is not a household,
and an address used by forty accounts is a school. Evidence loses weight as it ages. Every weight is
in `alt-detection.risk-scoring`, and the risk levels follow the thresholds you set.

`/xbans schedule <delay> <command>` applies a sanction later, `/xbans schedule list` and `cancel`
manage what is waiting. `/whois` shows the names an account has gone by.

### Menus

Fourteen screens, configurable in YAML. Ban, mute, warn, report and jail lists are paginated, with
left-click to lift and right-click for the profile. The players screen browses everyone tracked and
reads only the page it shows, so the size of the table does not change what a page turn costs. The
profile shows the head, every sanction, linked accounts, notes, watchlist entry and five history
screens.

The punish menu runs a configurable command per button. Report resolution: left-click resolves and
trains the AI, shift + left-click dismisses, right-click opens the profile. Two more screens list
duplicate accounts and staff notes.

### Proxy mode

The same jar runs on Velocity and BungeeCord. Drop it in the proxy's `plugins/` folder and banned
players are turned away there.

- Reads the same tables the Paper servers write. No second ban list.
- No cache: two indexed lookups per login.
- Only network-wide sanctions are enforced.
- If the database is unreachable, connections are let through; the backend still checks.
- Configuration in `plugins/XBans-Proxy/proxy-config.yml`, kick screens in `proxy-lang.yml`.
- MySQL, MariaDB or PostgreSQL. SQLite cannot be shared with a proxy.

### Integrations

Discord webhooks per action type, sent through XCore so a raid that fills a channel's rate limit
delays notifications instead of losing them. A REST API with stats, sanctions and a searchable audit
log. Cross-server propagation of sanctions and AI training. An audit log with the author of every
action.

## Commands

### Sanctions

| Command | Permission |
|---------|-----------|
| `/ban [-s] <player> [time] [reason] [-server <name>]` | `xbans.ban` |
| `/unban [-s] <player> [-server <name>]` | `xbans.unban` |
| `/ban-ip [-s] <player> [time] [reason] [-server <name>]` | `xbans.banip` |
| `/unban-ip [-s] <player> [-server <name>]` | `xbans.unbanip` |
| `/ban-ip-range [-s] <range> [time] [reason]` | `xbans.baniprange` |
| `/shadowban <player> [time] [reason]` | `xbans.shadowban` |
| `/banwave <add\|remove\|list\|clear\|execute> [player] [time] [reason]` | `xbans.banwave` |
| `/mute [-s] <player> [time] [reason] [-server <name>]` | `xbans.mute` |
| `/unmute [-s] <player> [-server <name>]` | `xbans.unmute` |
| `/mute-ip [-s] <player> [time] [reason] [-server <name>]` | `xbans.muteip` |
| `/unmute-ip [-s] <player> [-server <name>]` | `xbans.unmuteip` |
| `/warn [-s] <player> [reason] [-server <name>]` | `xbans.warn` |
| `/unwarn [-s] <player> [id]` | `xbans.unwarn` |
| `/kick [-s] <player> [reason] [-server <name>]` | `xbans.kick` |
| `/jail [-s] <player> [jail] [time] [reason] [-server <name>]` | `xbans.jail` |
| `/unjail [-s] <player>` | `xbans.unjail` |
| `/report <player> [reason]` | `xbans.report` |
| `/unreport <player> [id]` | `xbans.unreport` |
| `/punish <player>` | `xbans.punish` |
| `/unban-all <player>` | `xbans.unban-all` |
| `/unmute-all <player>` | `xbans.unmute-all` |
| `/alts <player>` | `xbans.command.alts` |
| `/alts <player> ban <reason>` | `xbans.command.alts.ban` |
| `/alts <player> link\|unlink <other>` | `xbans.command.alts.link` |
| `/xbans schedule <delay> <command>` | `xbans.admin` |
| `/xbans ai stats\|test\|train\|reset` | `xbans.admin` |
| `/appeal <message>` | `xbans.command.appeal` |
| `/appeals`, `/appeals accept\|deny <id> [answer]` | `xbans.command.appeals` |

### Jails

| Command | Permission |
|---------|-----------|
| `/jail-create <name>` | `xbans.jail.manage` |
| `/jail-delete <name>` | `xbans.jail.manage` |
| `/jail-locations` | `xbans.jail` |

### Moderation

| Command | Permission |
|---------|-----------|
| `/freeze <player>` | `xbans.freeze` |
| `/watchlist <add\|remove\|list> [player] [reason]` | `xbans.watchlist` |
| `/note <add\|list\|delete> <player\|id> [note]` | `xbans.note` |
| `/warden` | `xbans.warden` |

### Information

| Command | Permission |
|---------|-----------|
| `/profil <player>` | `xbans.profil` |
| `/history <player>` | `xbans.history` |
| `/whois <player\|ip>` | `xbans.whois` |
| `/players` | `xbans.players` |
| `/sanctions <bans\|ipbans\|mutes\|ipmutes\|warns\|reports\|jails>` | `xbans.sanctions` |

### Admin

| Command | Permission |
|---------|-----------|
| `/xbans reload` | `xbans.admin` |
| `/xbans stats` | `xbans.admin` |
| `/xbans export <bans\|mutes\|warns\|reports\|all>` | `xbans.admin` |
| `/xbans import <file>` | `xbans.admin` |

## Permissions

| Permission | Description |
|-----------|-------------|
| `xbans.ban`, `xbans.unban` | Ban and unban |
| `xbans.banip`, `xbans.unbanip` | IP ban and unban |
| `xbans.mute`, `xbans.unmute` | Mute and unmute |
| `xbans.muteip`, `xbans.unmuteip` | IP mute and unmute |
| `xbans.warn`, `xbans.unwarn` | Warn and unwarn |
| `xbans.kick` | Kick |
| `xbans.jail`, `xbans.unjail` | Jail and unjail |
| `xbans.jail.manage` | Create and delete jails |
| `xbans.report`, `xbans.unreport` | Report and unreport |
| `xbans.punish` | Open `/punish` |
| `xbans.shadowban` | Shadow-ban a player |
| `xbans.banwave` | Prepare a ban wave |
| `xbans.banwave.execute` | Apply a ban wave |
| `xbans.freeze` | Freeze |
| `xbans.watchlist` | Manage the watchlist |
| `xbans.note` | Manage staff notes |
| `xbans.warden` | Receive the Warden feed |
| `xbans.sanctions` | Open the sanction lists |
| `xbans.players` | Browse the players screen |
| `xbans.profil` | View a profile |
| `xbans.history` | Text sanction history |
| `xbans.whois` | Whois lookups |
| `xbans.admin` | Reload, stats, export, import |
| `xbans.unban-all`, `xbans.unmute-all` | Bulk removal |
| `xbans.exempt.ban`, `.mute`, `.kick`, `.warn`, `.report`, `.jail` | Exempt from a sanction type |
| `xbans.bypass.vpn`, `.hosting`, `.mobile` | Skip an IP check |
| `xbans.bypass.chatai` | Skip AI chat moderation |
| `xbans.notify.warn`, `.report` | Receive the broadcasts |
| `xbans.immunity.<level>` | Rank immunity |

## Configuration

| Section | Description |
|---------|-------------|
| `cooldowns` | Chat and command cooldowns |
| `warn-duration`, `report-duration` | Default durations |
| `require-reason` | Force a reason |
| `templates` | Sanction shortcuts such as `@cheat` |
| `reasons`, `durations` | Tab-completion suggestions |
| `auto-sanctions` | Escalation past a warn threshold |
| `reason-escalation` | Escalation by reason, matched with a regex |
| `auto-report-escalation` | Action past a report count |
| `jail` | Enabled, default duration, move radius, restrictions, allowed commands |
| `shared-ip-detection` | Shared address detection and auto-ban |
| `broadcast-permissions` | Who sees the broadcasts |
| `freeze` | Reminder interval and disconnect action |
| `discord` | Webhook URL and events |
| `geoip` | Provider, API key, country whitelist and blacklist |
| `ip-security.vpn`, `.hosting`, `.mobile` | IP checks and their bypass permissions |
| `ip-security.isp`, `.ip-range` | Blocked ISPs and CIDR ranges |
| `client-security` | Client brands and versions |
| `alt-detection` | Weights, thresholds, automatic actions |
| `ai-classifier` | The Bayesian classifier |
| `chat-ai` | Live chat moderation and escalation |
| `exempt-permissions` | Bypass permissions per sanction type |
| `auto-purge-days` | When old inactive sanctions are deleted |
| `anonymous-moderator` | Hide the moderator name in broadcasts |
| `appeal-url` | URL shown on the ban screen |

## Languages

`lang/<code>.yml`, following XCore's `language` setting in `plugins/XCore/config.yml`. English and
French are bundled; an addon without the chosen language falls back to English. New keys are
appended at startup, existing values are never overwritten.

## Web API

Base path `/api/xbans`.

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/stats` | GET | Sanction counts |
| `/bans` | GET | Active bans |
| `/ip-bans` | GET | Active IP bans |
| `/mutes` | GET | Active mutes |
| `/ip-mutes` | GET | Active IP mutes |
| `/warns` | GET | Active warnings |
| `/reports` | GET | Active reports |
| `/audit` | GET | Audit log, paginated and searchable |
| `/ban`, `/ban-ip`, `/mute`, `/mute-ip`, `/warn`, `/jail`, `/kick` | POST | Apply a sanction |
| `/unban`, `/unban-ip`, `/unmute`, `/unmute-ip`, `/unwarn`, `/unjail` | POST | Lift one |
| `/report/resolve`, `/report/delete` | POST | Close a report |
| `/watchlist/add`, `/watchlist/remove` | POST | Manage the watchlist |

## Database

| Table | Contents |
|-------|----------|
| `xbans_banlist` | Player bans |
| `xbans_ipbanlist` | IP bans |
| `xbans_mutelist` | Player mutes |
| `xbans_ipmutelist` | IP mutes |
| `xbans_warnlist` | Warnings |
| `xbans_reportlist` | Reports |
| `xbans_jaillist` | Jailed players |
| `xbans_jail_locations` | Named jails |
| `xbans_audit_log` | Moderation history |
| `xbans_ai_training`, `xbans_ai_model` | Classifier data |
| `xbans_alt_detection` | Alt fingerprints |
| `xbans_watchlist` | Watched players |
| `xbans_notes` | Staff notes |
| `xbans_player_ips` | Address history, one row per player and address |

The address history moves out of XCore's shared `players` table into `xbans_player_ips` on the first
start after updating. A CSV backup is written before the old column is dropped.
