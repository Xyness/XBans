# XBans

Advanced sanctions, security, and AI-powered moderation addon for XCore.

## Features

### Sanctions
- **Ban** / **IP Ban** / **IP Range Ban** -- with optional duration, silent flag, server targeting, templates
- **Offline ban** -- ban / mute / warn players who have **never connected**; XBans resolves the UUID they will have on join, so the sanction applies the moment they log in (no Essentials workaround needed)
- **Mute** / **IP Mute** -- blocks chat and configurable commands (`/msg`, `/r`, `/tell`, `/w`, `/me`)
- **Warn** -- with configurable expiration and auto-escalation at thresholds (mute / ban / jail)
- **Kick** -- immediate expulsion with reason display
- **Jail** -- teleport to a predefined jail location with configurable restrictions (movement radius, chat, commands, interact, PvP), supports `-server` for server-specific jails
- **Report** -- with AI classification, chat evidence extraction, and GUI resolution workflow
- **Punish menu** -- `/punish <player>` opens a one-click sanction GUI, fully configurable in `guis/punish.yml`
- **Report reason picker** -- `/report <player>` (no reason) opens a configurable reason GUI (`guis/report.yml`)
- **Templates** -- shortcuts for common sanctions (e.g. `/ban player @cheat`)
- **Shadow ban** -- banned player can join but only sees their own messages

### Jail System
- **Multi-jail** -- create named jail locations at any position (`/jail-create <name>`)
- **Configurable restrictions** -- movement radius, chat, commands (with whitelist), interaction, item drop, PvP
- **Auto-expiration** -- configurable default duration, auto-release when time is up
- **Previous location restore** -- player teleported back to their original position on unjail
- **Join enforcement** -- jailed players are teleported to jail on login
- **Server targeting** -- `-server <name>` flag to limit jail to a specific server (same as ban/mute)
- **Cross-server sync** -- jail status propagates across all servers
- **GUI** -- `/jaillist` shows all jailed players with unjail/profile buttons

### AI Moderation (Bayesian Classifier)
- **Pre-trained out of the box** -- works immediately in EN, FR, ES, PT, DE
- **Self-learning** -- improves from confirmed/dismissed reports and moderator actions
- **Real-time chat analysis** -- classifies messages (toxicity, spam, scam) with escalating actions
- **Report classification** -- categorizes reports with confidence percentage
- **Chat evidence** -- analyzes target's recent messages when a report comes in, shows flagged ones to staff
- **Cross-server sync** -- training data synchronized via XCore SyncManager
- **Reads obfuscated chat** -- `f.u.c.k` used to become four one-letter words, all dropped, so the
  message scored as perfectly clean. Digit substitution (`n1gg3r`, `d1sc0rd`) shared no word with
  anything the model had been trained on, and a held-down letter made a new word every time
- **Learns from word pairs** -- what tells "kill you" from "kill the zombie". The bundled training
  data is written as phrases for exactly that reason; the model was only ever shown single words
- **Rebuilt, not reset** -- when the tokenizer changes, the counts are recomputed from the stored
  samples, so nothing your moderation taught it is lost

### IP Security
- **VPN/Proxy blocking** -- detects VPNs, proxies, Tor
- **Datacenter/Hosting blocking** -- blocks non-residential IPs
- **Mobile network blocking** -- blocks 4G/5G connections
- **ISP blocking** -- block specific providers by name or AS number
- **CIDR range blocking** -- supports `/notation` and wildcards (`192.168.1.*`)
- **GeoIP** -- country whitelist/blacklist (ip-api.com). Lookups happen during the asynchronous
  pre-login and are cached (6h for hits, 5min for failures) with an outbound rate limit, so they
  never block the server thread. Set `geoip.api-key` to an ip-api pro key to query over HTTPS;
  without a key the free tier is plain HTTP, and the answer drives ban decisions.

### Client Security
- **Client brand detection** -- identify and log player client types
- **Brand blocking** -- block specific modded clients (wurst, meteor, etc.)
- **Whitelist mode** -- only allow specific clients
- **Protocol version control** -- enforce min/max Minecraft protocol versions

### Alt-Account Detection (11-factor scoring)
- Shared IP, multiple shared IPs, same client brand, same protocol version
- Same country/ISP, login time proximity, name similarity (Levenshtein)
- Fingerprint matching, client settings (see below), sanction history correlation
- Risk levels: LOW / MEDIUM / HIGH / CRITICAL
- Configurable auto-action on score threshold (kick or ban)

### Client-settings fingerprinting
The strongest alt signal, and the one an alt never thinks about. Skin layers, main hand, chat
preferences and the answer to the resource pack come out of `options.txt` — they belong to the
**installation**, not the account. A second account is a new name and a new password; it is not a
new `options.txt`.

Only a match on an *unusual* value scores: everybody runs the defaults, so "both use their right
hand" describes most of the server. Capped so it can never trigger an action on its own, and a
disagreement is never counted against a player.

### Appeals
- `/appeal <message>` -- a muted or jailed player contests their sanction from in game
- Banned players appeal from the dashboard, which is the only place they can still reach
- Staff read the queue with `/appeals` and settle it with `/appeals accept|deny <id> [answer]`
- Accepting **lifts the sanction**: no ticket to copy back, no unban to forget
- One open appeal at a time, with a configurable cooldown between two

### Rank Immunity
- `xbans.immunity.<level>` -- a moderator cannot sanction somebody ranked at or above them
- Reads permissions, so it works with any permission manager and with none
- The console always outranks everyone

### Moderation Tools
- **Freeze** (`/freeze`) -- immobilize a player during investigation, configurable action on disconnect
- **Watchlist** (`/watchlist`) -- monitor players, Warden notifies on join
- **Staff Notes** (`/note`) -- private notes on players, visible in profile GUI
- **Warden** (`/warden`) -- real-time notification system for staff (sanctions, reports, AI alerts, alt detection)
- **Alt clusters** (`/alts <player>`) -- the accounts the detection engine linked, with confidence
- **Cluster ban** (`/alts <player> ban <reason>`) -- bans the whole set in one action, because
  banning them one at a time is how the third account gets missed

### GUIs (16 screens, fully YAML-configurable)
- **Ban/Mute/Warn/Report/Jail lists** -- paginated with left-click to remove, right-click for profile
- **Players** -- browse all tracked players with sanction status indicators
- **Profile** -- player head, all sanctions, alt accounts, notes, watchlist, 5 history sub-GUIs (ban, mute, warn, report, jail)
- **Punish menu** -- one-click sanctions on a target (`guis/punish.yml`); each button runs a configurable command as the staff member
- **Report reason picker** -- pick a reason to report a player (`guis/report.yml`); reuses the normal report flow
- **Report resolution** -- left-click to resolve (trains AI), shift+left to dismiss, right-click for profile
- **Duplicate accounts** -- players sharing IPs
- **Notes** -- view and delete staff notes

### Proxy mode (Velocity / BungeeCord)
The same jar is also a proxy plugin. Drop it in the proxy's `plugins/` folder and a banned player is
turned away there, instead of being handed to a backend that kicks them a moment later -- which also
covers a backend that does not run XBans at all.

- Reads the same tables your Paper servers write: no second ban list, no synchronisation to set up
- No cache, so a ban takes effect on the very next connection -- two indexed lookups per login
- Only network-wide sanctions are enforced; a ban scoped to one server stays that server's business
- If the database is unreachable, the connection is let through rather than the network being closed:
  the backend still checks
- Configured in `plugins/XBans-Proxy/proxy-config.yml`, kick screens in `proxy-lang.yml`
- MySQL/MariaDB or PostgreSQL. A SQLite network cannot share its file with the proxy; leave the
  plugin out there, the backends already enforce every sanction

### Integrations
- **Discord** -- webhook notifications for sanctions (configurable per action type)
- **Web Dashboard** -- REST API with stats, sanctions, audit log (search/filter), unban/unmute endpoints
- **Cross-server sync** -- sanctions and AI training propagate instantly via XCore
- **Audit log** -- complete record of all moderation actions with moderator attribution

## Commands

### Sanctions

| Command | Permission |
|---------|-----------|
| `/ban [-s] <player> [time] [reason] [-server <name>]` | `xbans.ban` |
| `/unban [-s] <player> [-server <name>]` | `xbans.unban` |
| `/ban-ip [-s] <player> [time] [reason] [-server <name>]` | `xbans.banip` |
| `/unban-ip [-s] <player> [-server <name>]` | `xbans.unbanip` |
| `/ban-ip-range [-s] <range> [reason] [-server <name>]` | `xbans.baniprange` |
| `/mute [-s] <player> [time] [reason] [-server <name>]` | `xbans.mute` |
| `/unmute [-s] <player> [-server <name>]` | `xbans.unmute` |
| `/mute-ip [-s] <player> [time] [reason] [-server <name>]` | `xbans.muteip` |
| `/unmute-ip [-s] <player> [-server <name>]` | `xbans.unmuteip` |
| `/warn [-s] <player> [reason] [-server <name>]` | `xbans.warn` |
| `/unwarn [-s] <player> [id]` | `xbans.unwarn` |
| `/kick [-s] <player> [reason] [-server <name>]` | `xbans.kick` |
| `/jail [-s] <player> [jail] [time] [reason] [-server <name>]` | `xbans.jail` |
| `/unjail [-s] <player>` | `xbans.unjail` |
| `/report <player> [reason]` -- with no reason, opens the reason GUI | `xbans.report` |
| `/unreport <player> [id]` | `xbans.unreport` |
| `/punish <player>` -- opens the one-click sanction GUI | `xbans.punish` |
| `/unban-all <player>` | `xbans.unban-all` |
| `/unmute-all <player>` | `xbans.unmute-all` |
| `/alts <player>` -- linked accounts and their confidence | `xbans.command.alts` |
| `/alts <player> ban <reason>` -- ban the whole cluster | `xbans.command.alts.ban` |
| `/appeal <message>` -- contest your own sanction | `xbans.command.appeal` |
| `/appeals` / `/appeals accept\|deny <id> [answer]` | `xbans.command.appeals` |

### Jail Management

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

### Information & Lists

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
| `xbans.ban` / `xbans.unban` | Ban/unban players |
| `xbans.banip` / `xbans.unbanip` | IP ban/unban |
| `xbans.mute` / `xbans.unmute` | Mute/unmute |
| `xbans.muteip` / `xbans.unmuteip` | IP mute/unmute |
| `xbans.warn` / `xbans.unwarn` | Warn/unwarn |
| `xbans.kick` | Kick |
| `xbans.jail` / `xbans.unjail` | Jail/unjail players |
| `xbans.jail.manage` | Create/delete jail locations |
| `xbans.report` / `xbans.unreport` | Report/unreport |
| `xbans.punish` | Open the punish menu (`/punish`) |
| `xbans.freeze` | Freeze players |
| `xbans.watchlist` | Manage watchlist |
| `xbans.note` | Manage staff notes |
| `xbans.warden` | Receive warden notifications |
| `xbans.sanctions` | Open sanction list GUIs (`/sanctions <subcommand>`) |
| `xbans.players` | Browse players GUI |
| `xbans.profil` | View player profile |
| `xbans.history` | Text-based sanction history |
| `xbans.whois` | Whois lookup |
| `xbans.admin` | Admin commands (reload, stats, export, import) |
| `xbans.unban-all` / `xbans.unmute-all` | Bulk removal |
| `xbans.exempt.ban` / `.mute` / `.kick` / `.warn` / `.report` / `.jail` | Exempt from sanctions |
| `xbans.bypass.vpn` / `.hosting` / `.mobile` | Bypass IP security checks |
| `xbans.bypass.chatai` | Bypass AI chat moderation |
| `xbans.notify.warn` / `.report` | Receive broadcast notifications |

## Configuration

Key sections in `config.yml`:

| Section | Description |
|---------|-------------|
| `cooldowns` | Chat and command cooldowns |
| `warn-duration` / `report-duration` | Default sanction durations |
| `require-reason` | Force moderators to provide reasons |
| `templates` | Sanction shortcuts (e.g. `@cheat`) |
| `reasons` / `durations` | Tab-complete suggestions |
| `auto-sanctions` | Warning threshold escalation (e.g. 3 warns = mute) |
| `reason-escalation` | Regex-based auto-escalation by reason |
| `auto-report-escalation` | Auto-action at report count thresholds |
| `jail` | Jail system (enabled, default-duration, move-radius, restrictions, allowed-commands) |
| `shared-ip-detection` | Shared IP detection and auto-ban |
| `broadcast-permissions` | Control who sees sanction broadcasts |
| `freeze` | Reminder interval and disconnect action |
| `discord` | Webhook URL and notification types |
| `geoip` | Country whitelist/blacklist |
| `ip-security.vpn` / `.hosting` / `.mobile` | IP security, each with its own bypass permission |
| `ip-security.isp` / `.ip-range` | Blocked ISPs and CIDR ranges |
| `client-security` | Client brand/version control |
| `alt-detection` | Risk scoring weights, thresholds, auto-actions |
| `ai-classifier` | Bayesian classifier settings |
| `chat-ai` | Real-time chat moderation with escalating actions |
| `exempt-permissions` | Bypass permissions per sanction type |
| `auto-purge-days` | Auto-delete old inactive sanctions |
| `anonymous-moderator` | Hide moderator name in broadcasts |
| `appeal-url` | URL shown on ban kick screen |

## Language

Language files live in `lang/<code>.yml` and follow XCore's single `language` setting in
`plugins/XCore/config.yml` — there is nothing to set per addon. English and French are bundled; an
addon with no translation for the chosen language falls back to English and says so once in the
console. A message added by a release is appended to your file on startup, and your own wording is
never overwritten.

## Web API

Base path: `/api/xbans` (requires XCore web dashboard)

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/stats` | GET | Sanction counts |
| `/bans` | GET | Active bans |
| `/ip-bans` | GET | Active IP bans |
| `/mutes` | GET | Active mutes |
| `/ip-mutes` | GET | Active IP mutes |
| `/warns` | GET | Active warnings |
| `/reports` | GET | Active reports |
| `/audit` | GET | Audit log (paginated, searchable) |
| `/ban` · `/ban-ip` · `/mute` · `/mute-ip` · `/warn` · `/jail` · `/kick` | POST | Apply a sanction |
| `/unban` · `/unban-ip` · `/unmute` · `/unmute-ip` · `/unwarn` · `/unjail` | POST | Lift one |
| `/report/resolve` · `/report/delete` | POST | Close a report |
| `/watchlist/add` · `/watchlist/remove` | POST | Manage the watchlist |

## Database

| Table | Description |
|-------|-------------|
| `xbans_banlist` | Player bans |
| `xbans_ipbanlist` | IP bans |
| `xbans_mutelist` | Player mutes |
| `xbans_ipmutelist` | IP mutes |
| `xbans_warnlist` | Warnings |
| `xbans_reportlist` | Reports |
| `xbans_jaillist` | Jailed players |
| `xbans_jail_locations` | Named jail locations |
| `xbans_audit_log` | Moderation action history |
| `xbans_ai_training` / `xbans_ai_model` | AI classifier data |
| `xbans_alt_detection` | Alt-account fingerprints |
| `xbans_watchlist` | Watched players |
| `xbans_notes` | Staff notes |
| `xbans_player_ips` | Address history, one row per (player, address) |

The address history used to be an `ips VARCHAR(2048)` column in XCore's shared `players` table. It
moves to `xbans_player_ips` on the first start after updating, writing a CSV backup next to the
configuration before the old column is dropped.
