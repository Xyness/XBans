<p align="center">
  <img src="https://celestis.dev/banners/xbans.png" alt="XBans">
</p>

<p align="center">
  <b>Moderation for servers too big to watch by hand: sanctions, alt detection and a chat classifier your own staff trains.</b>
</p>

<p align="center">
  <a href="https://builtbybit.com/resources/xbans.102982/"><img src="https://img.shields.io/badge/version-2.1.1-d9695f?style=flat-square&labelColor=24292f" alt="Version 2.1.1"></a>
  <img src="https://img.shields.io/badge/Paper-1.21.1%2B-57606a?style=flat-square&labelColor=24292f" alt="Paper 1.21.1+">
  <img src="https://img.shields.io/badge/Folia-supported-57606a?style=flat-square&labelColor=24292f" alt="Folia supported">
  <img src="https://img.shields.io/badge/Java-21%2B-57606a?style=flat-square&labelColor=24292f" alt="Java 21+">
  <a href="https://github.com/Xyness/XCore"><img src="https://img.shields.io/badge/requires-XCore%202.0-4fb3a0?style=flat-square&labelColor=24292f" alt="Requires XCore 2.0"></a>
</p>

<p align="center">
  <a href="https://builtbybit.com/resources/xbans.102982/"><b>Get it on BuiltByBit</b></a>&nbsp;&nbsp;&middot;&nbsp;
  <a href="https://celestis.dev/plugins/xbans/wiki/getting-started">Documentation</a>&nbsp;&nbsp;&middot;&nbsp;
  <a href="https://discord.com/invite/6sRTGprM95">Discord</a>
</p>

<br>

A ban is the easy part. The work is everything around it: proving that the new account is the old one, finding the one line a report is about in an hour of chat, remembering why somebody was warned four months ago. XBans does that work, and keeps the record.

Alt detection weighs thirteen signals and tells you which ones it found. The chat classifier runs on your server and learns from what your staff decides, so no third party ever reads your players' chat. And the same jar runs on your Velocity or BungeeCord proxy, where a banned player is turned away before reaching a server at all.

<p align="center">
  <a href="#what-it-does">What it does</a>&nbsp;&middot;
  <a href="#quick-start">Quick start</a>&nbsp;&middot;
  <a href="#on-a-network">On a network</a>&nbsp;&middot;
  <a href="#commands-and-permissions">Commands</a>&nbsp;&middot;
  <a href="#configuration">Configuration</a>&nbsp;&middot;
  <a href="#dashboard-and-integrations">Dashboard</a>&nbsp;&middot;
  <a href="#under-the-hood">Under the hood</a>
</p>

<br>

## What it does

### One command, temporary or permanent

Ban, IP ban, IP range ban, mute, IP mute, warn, kick and jail. There is no `/tempban`: give a duration and the sanction is temporary, leave it out and it is permanent. Everything after the player is read as `[time] [@template] [reason]`, and read strictly, because a typo should never turn a week into forever.

| You type | What happens |
|---|---|
| `/ban Steve 7d X-ray` | Banned for seven days |
| `/ban Steve @cheat` | The `cheat` template: 30 days, "Cheating" |
| `/ban -s Steve 7d X-ray -server lobby` | The same without a broadcast, sent to the lobby server |
| `/ban Bob 7j spam` | Refused: `7j` is not a duration |
| `/ban Bob 30` | Refused as well, rather than a permanent ban |
| `/ban Bob @spam` | Refused: `spam` is a mute template |

A player who has never connected can be banned, muted or warned. XBans works out the UUID they will get, and the sanction is waiting for them at their first login.

A player whose UUID changes keeps their record. When the server switches between online and offline mode, or moves behind a proxy, XCore recognises them at login (by their verified Mojang account, or by exactly the same name) and XBans moves their sanctions, reports, notes, appeals, watchlist entry, address history and alt links before the ban check runs. The audit log stays as it was written.

For the rest of the team, `/punish <player>` opens a one-click sanction menu, and `/report <player>` without a reason gives players a reason picker.

<details>
<summary><b>Every sanction, in detail</b></summary>

<br>

- **Mutes and IP mutes** block chat and the commands people use to get around a mute: `/msg`, `/tell`, `/w`, `/whisper`, `/pm`, `/r`, `/reply`, `/me`, `/teammsg`, `/tm`. They are matched by command name, namespaced forms included, so `/msg` also blocks `/essentials:msg`.
- **IP bans and IP mutes** cover the player's last address and every address they used in the last 90 days, never a private or loopback one.
- **`/ban-ip-range`** bans the addresses players have already used in the range. It is a snapshot: an address of the range that nobody has used yet is not covered.
- **Warns** expire, and escalate at the thresholds you set into a mute, a ban or a jail.
- **Jails** are named locations made with `/jail-create <name>`. Each one keeps the player within a radius and can also block chat, commands (with a whitelist), interaction, item drops and PvP. A jail sentence runs out on its own and the player is taken back to where they were; a player who logs in while jailed is sent straight to the jail. Jails and their inmates are synced across servers, and a jail cannot be deleted while it holds anyone. In `/jail <player> [jail] [time] [reason]`, the word after the player is a jail only when one has that name; otherwise the default jail is used. `/sanctions jails` lists the inmates with unjail and profile buttons.
- **Durations** take `s`, `m`, `h`, `d`, `w`, `M` and `y`. A duration past 100 years makes the sanction permanent, and the moderator is told.
- **Templates** serve their own kind of sanction only: a ban template serves `/ban`, `/ban-ip` and `/shadowban`, a mute template `/mute` and `/mute-ip`. A `-server` name this server does not know is refused too, and nothing is sent.
- **Flags**: `-s` before the player skips the broadcast, `-server <name>` after it sends the command to another server. The command table below shows which commands take which.

</details>

### Alt detection that shows its work

An address is shared by a household, a school and a VPN exit, so XBans never stops at the address. It weighs thirteen signals, and every link it finds comes with a score and the evidence behind it.

The signal an alt forgets about is the client itself. Skin layers, main hand, chat preferences and the answer to your resource pack come out of `options.txt`: they belong to the installation, not to the account. A second account is a new name and a new password, not a new `options.txt`.

Only an unusual match counts. "Both use their right hand" describes most of your server and scores nothing; "both play left-handed with the cape hidden and coloured chat off" describes very few people. That part is capped, so it never triggers an action on its own, and a disagreement is never held against a player.

Addresses are weighed for what they are. A VPN exit, a datacentre or a mobile carrier is not a household, an address used by forty accounts is a school, and evidence loses weight as it ages. A banned account is offline by definition, so its fingerprint is read back from the database: its client, its language and its `options.txt` still count.

| Command | What it does |
|---|---|
| `/alts Steve` | Opens the linked accounts, each with its score and what the engine weighed |
| `/alts Steve ban Sanction evasion` | Bans the whole cluster, offline accounts included |
| `/alts Steve link Steve2` | Records a link the engine cannot see; it outranks anything scored later |

A cluster ban leaves alone, and names, the links scoring under the alert threshold and the accounts protected by their rank or an exemption. Scores land on LOW, MEDIUM, HIGH or CRITICAL, following the thresholds you set, with an optional kick or ban past the action threshold.

<details>
<summary><b>The thirteen signals and their default weights</b></summary>

<br>

Every weight lives in `alt-detection.risk-scoring`, except name similarity. Scoring ships switched off: set `alt-detection.risk-scoring.enabled: true` to use it.

| Signal | Default weight |
|---|---|
| A shared address | 30, plus 5 for each other account on it |
| Each further address the two accounts share | 10 |
| The same subnet (/24, or /64 in IPv6) without the same address | 12 |
| The same client brand | 15 |
| The same protocol version | 5 |
| The same language and view distance | 8 |
| The same country | 5 |
| The same ISP | 10 |
| The same network operator (AS) when the ISP name differs | 6 |
| Logins close in time | 25 under 2 minutes, 15 under 5, 8 under 15 |
| Similar names (`Player1` and `Player2`) | Up to 20, fixed |
| Client settings from `options.txt` | Up to 35 in all |
| A linked account that is banned or warned | 30 or 10, 45 at most |

A VPN or hosting address counts for 0.2 of its score and a mobile one for 0.35. An address shared by ten accounts or more counts for 0.15. A shared address is worth half after 90 days and never less than a quarter: two accounts that shared an address years ago did share it. The Warden is alerted from 30 (MEDIUM), the automatic action applies from 50 (HIGH), CRITICAL starts at 75, and no score goes past 150.

</details>

### A chat filter your staff trains

Two layers, both running on your server. The first is a set of chat rules for what a word model cannot see: a message in block capitals, a key held down, a link written as "discord dot gg", a word spelled with Cyrillic letters that look Latin. Those are measurements, not guesses, with no training and no confidence threshold involved.

The listed terms survive any disguise. Each word is reduced to its letters before the search, so `f.u.c.k` and `fuuuck` arrive as the same string, and a term spelled out in pieces is still found. Terms that live inside ordinary words are compared as whole words instead: `a55` is caught, `class` is left alone.

The second layer is a Bayesian classifier, pre-trained in English, French, Spanish, Portuguese and German, that scores toxicity, spam and scams. It learns from your staff: every confirmed report trains it, every dismissed one too, and so does a moderator sanctioning a reported player. What it does about a message is yours to write:

```yaml
chat-ai:
  monitored-categories:
    toxicity:
      reset-after: "1d"
      actions:
        1: "warn {player} {reason}"
        2: "mute {player} 10m {reason}"
        3: "mute {player} 1h {reason}"
        5: "mute {player} 1d {reason}"
        10: "ban {player} 7d {reason}"
```

On a new report it reads the target's recent messages and shows staff the flagged ones, with a confidence percentage. That history survives a disconnect, which is when reports usually arrive. A player who stays just under the bar is not forgotten either: near misses add up over half an hour, and enough of them count as one infraction. `/xbans ai test <message>` tells you which check would stop a message and which words weighed on the verdict.

> [!TIP]
> Live chat moderation ships switched off, rules and classifier alike, while report classification runs from the first start. That is the intended order: let the reports teach the model what an offence looks like on your server, then switch chat moderation on with warn-only actions and tighten from there.

<details>
<summary><b>How the classifier learns</b></summary>

<br>

- Training data is shared across servers through XCore. An update of the shipped samples never replaces what your staff taught it, and the same text is never trained twice.
- Obfuscated text (dots between letters, digits for letters, held-down keys) is normalised, and the model learns from consecutive word pairs as well as single words. When the tokenizer changes, the counts are recomputed from the stored samples instead of being reset.
- `ai-classifier.enabled: false` switches the model off everywhere: chat moderation keeps only the rules, and nothing is learned automatically. `/xbans ai train` still works by hand.
- `/xbans ai stats`, `test`, `train` and `reset` need `xbans.admin`. The dashboard has a classifier page listing the training set, newest first.
- `xbans.bypass.chatai` skips the classifier, `xbans.bypass.chatrules` the rules.

</details>

### VPNs, countries and clients

These checks run while the connection is being accepted, before the player has any permissions, so no permission exempts anyone from them. A moderator who plays through a VPN is refused like anybody else.

- VPNs, proxies and Tor, hosting and datacentre addresses, mobile networks.
- ISPs by name or AS number, ranges by CIDR or wildcard (`10.0.0.0/8`, `192.168.1.*`).
- Countries, as a whitelist or a blacklist.
- Client brands, blocked or whitelisted, and a minimum and maximum protocol version. Brands are logged either way.

Lookups run during the asynchronous pre-login, only when a feature actually needs the answer, and they are cached six hours for an answer and five minutes for a failure, with an outbound rate limit. Addresses on the local network are never looked up. When a lookup fails, `ip-security.fail-closed` decides whether the player gets in (the default) or is refused, and `geoip.fail-closed` does the same for a country whitelist.

| `geoip.provider` | Transport | Key | Reports |
|---|---|---|---|
| `ip-api` (default) | HTTP | None | Country, ISP, VPN, hosting and mobile flags |
| `ip-api-pro` | HTTPS | Paid | The same |
| `proxycheck` | HTTPS | Free | Country, AS, VPN and proxy; no mobile networks |
| `ipinfo` | HTTPS | Free token | Country and ISP; VPN and hosting flags need a paid plan |

The key goes in `geoip.api-key`, or better, in [`secrets.yml`](#keeping-secrets-out-of-configyml).

### The staff toolkit

| Tool | What it does |
|---|---|
| **Shadow ban** | `/shadowban` lets someone keep playing and typing with nobody else seeing a word of it. It suits the player who would make another account the minute they realised they were caught. Nothing is broadcast; only the Warden is told. |
| **Ban waves** | `/banwave` prepares sanctions and applies them together. The wave lives in the database, so several moderators can add to it and it survives a restart. |
| **Warden** | `/warden` switches on the live staff feed: sanctions, reports, classifier alerts, alt detection, watched players joining. |
| **Freeze** | `/freeze` holds a player still for a conversation. Chat, teleports, vehicles and entity interaction are blocked, and only `/msg` and `/r` stay open so they can answer. Disconnecting can run any command you set, a ban included. |
| **Watchlist and notes** | `/watchlist` marks players the Warden announces on join. `/note` keeps private staff notes, shown in the profile. |
| **Profiles** | `/profil` shows the head, every sanction, linked accounts, notes, watchlist entry and five history screens. `/whois` gives the names an account has gone by. |
| **Appeals** | `/appeal <message>` lets a muted or jailed player contest the sanction, from inside the jail if need be. Staff answer with `/appeals accept\|deny <id> [answer]`, and accepting lifts it. |
| **Rank immunity** | `xbans.immunity.<level>` stops a moderator from sanctioning anyone at or above their level. It reads permissions, so any permission manager works. The console outranks everyone. |
| **Scheduling** | `/xbans schedule <delay> <command>` applies a sanction or a lift later; `list` and `cancel` manage what is waiting. Only XBans sanctions are accepted, and only from someone who holds that command's own permission. |

Shadow bans, appeals and rank immunity ship switched off, so that nothing changes on your server until you decide: `shadow-ban.enabled`, `appeals.enabled` and `immunity.enabled` turn them on.

Ban waves exist because banning a group one at a time gives the rest of them the minutes they need to empty a shared vault or warn each other. A wave is built quietly over hours and lands at once.

A banned player cannot join to type `/appeal`, and the dashboard has no page open to them: the ban screen can point them to your `appeal-url` instead. One open appeal at a time, with a cooldown.

Every menu is a YAML file in `plugins/XBans/guis/`: the paginated sanction lists, the players browser, the profile and its history screens, the duplicate accounts, the staff notes, the report picker, and `/punish` with its five sub-menus, where each button runs the command you give it. In the lists, left-click lifts and right-click opens the profile; on a report, left-click resolves it and trains the classifier, shift + left-click dismisses it. The players screen reads only the page it shows, so the size of the table does not change what a page turn costs.

<br>

## Quick start

1. **Install [XCore 2.1.1](https://github.com/Xyness/XCore)**, the free framework XBans runs on. It brings the database, the cross-server sync, the menus and the web dashboard. XBans also starts on XCore 2.0, but from 2.1.1 on the buttons of its menus follow your menu files wherever you put them. It does not load on XCore 1.x.
2. **Put `XBans.jar` in `plugins/`**, next to XCore.
3. **Start the server.** XBans writes its configuration, languages and menus to `plugins/XBans/` and creates its tables in XCore's database. Edit `config.yml`, then run `/xbans reload`.

> [!IMPORTANT]
> If XBans cannot start (XCore down because its database is unreachable, settings that could not be brought over, an XCore that is too old), it does not quietly disappear. It stays enabled with a single job, refusing every connection, because a moderation plugin that is not running cannot tell a banned player from anybody else. Players read *This server cannot check bans right now*, and the console says:
>
> `Every connection is refused until XBans starts correctly: without it no ban can be checked (security.refuse-connections-on-failure in config.yml).`
>
> `security.refuse-connections-on-failure: false` keeps the server open instead, and the console then says plainly that bans are not enforced.

### Upgrading from 1.x

XBans used to live inside XCore as an addon. Since 2.0 it is a Paper plugin of its own: stop the server, replace XCore with 2.1.1, put the XBans 2.1.1 jar in `plugins/` and delete the old one from `plugins/XCore/addons/`, then start. On that first start XBans moves its folder by itself, `secrets.yml` and `wardens.yml` included:

> `Moved plugins/XCore/addons/XBans/ to plugins/XBans/: XBans is a plugin since XCore 2.0, and its settings and data come with it.`

The database does not change. Commands keep their names; only the namespaced form becomes `/xbans:ban` instead of `/xcore:ban`. On a network, update every server and the proxy together. The steps in full, the network case and how to roll back are on **[Upgrading to 2.0](https://celestis.dev/plugins/xcore/wiki/upgrading)**.

<br>

## On a network

Every server reads and writes the same tables through XCore. With cross-server sync on (`cross-server.enabled` in XCore's `config.yml`, and `sync-addons.XBans: true` in `plugins/XCore/addons.yml`), a sanction reaches the whole network as soon as it is issued, and so does the classifier's training. Every five minutes each server also checks its sanctions against the database, so a missed message is caught up on its own. `-server <name>` sends a sanction to one server in particular; a name this server has never heard from is refused.

### Proxy mode

The same jar runs on Velocity and BungeeCord. Drop it in the proxy's `plugins/` folder and a banned player is turned away there, instead of being handed to a backend that kicks them a moment later. That also covers a backend that does not run XBans at all.

| Mechanic | Behaviour |
|---|---|
| Source of truth | The tables your Paper servers write. No second ban list, nothing to keep in step. |
| Freshness | No cache: two indexed lookups per login, so a ban applies from the next connection. |
| Scope | Network-wide sanctions only. A ban limited to one server stays that server's business, and a shadow-banned player is let in, as on the backends. |
| Database down | Connections are let through rather than the network being closed; the backends still check. |
| Database | MySQL, MariaDB or PostgreSQL. SQLite cannot be shared with a proxy. |
| Files | `proxy-config.yml` and `proxy-lang.yml`, in `plugins/XBans-Proxy/` (`plugins/xbans-proxy/` on Velocity). |

> [!NOTE]
> The proxy runs the same XBans version as the backends. Update them together.

The setup, step by step: [Proxy mode](https://celestis.dev/plugins/xbans/wiki/getting-started#proxy-mode).

<br>

## Commands and permissions

| Area | Commands |
|---|---|
| Bans | `/ban` `/unban` `/ban-ip` `/unban-ip` `/ban-ip-range` `/shadowban` `/banwave` |
| Mutes, warns, kicks | `/mute` `/unmute` `/mute-ip` `/unmute-ip` `/warn` `/unwarn` `/kick` |
| Jails | `/jail` `/unjail` `/jail-create` `/jail-delete` `/jail-locations` |
| Reports and appeals | `/report` `/unreport` `/appeal` `/appeals` |
| Investigation | `/punish` `/alts` `/profil` `/history` `/whois` `/players` `/sanctions` |
| Staff tools | `/freeze` `/watchlist` `/note` `/warden` |
| Admin | `/xbans reload\|stats\|export\|import\|schedule\|ai` `/unban-all` `/unmute-all` |

Every command also answers to its namespaced form: `/xbans:ban`, `/xbans:mute` and so on.

<details>
<summary><b>Full syntax and permission of every command</b></summary>

<br>

**Sanctions**

| Command | Permission |
|---|---|
| `/ban [-s] <player> [time] [reason] [-server <name>]` | `xbans.ban` |
| `/unban [-s] <player> [-server <name>]` | `xbans.unban` |
| `/ban-ip [-s] <player> [time] [reason] [-server <name>]` | `xbans.banip` |
| `/unban-ip [-s] <player> [-server <name>]` | `xbans.unbanip` |
| `/ban-ip-range [-s] <range> [time] [reason]` | `xbans.baniprange` |
| `/shadowban <player> [time] [reason] [-server <name>]` | `xbans.shadowban` |
| `/banwave <add\|remove\|list\|clear\|execute> [player] [time] [reason]` | `xbans.banwave` |
| `/mute [-s] <player> [time] [reason] [-server <name>]` | `xbans.mute` |
| `/unmute [-s] <player> [-server <name>]` | `xbans.unmute` |
| `/mute-ip [-s] <player> [time] [reason] [-server <name>]` | `xbans.muteip` |
| `/unmute-ip [-s] <player> [-server <name>]` | `xbans.unmuteip` |
| `/warn [-s] <player> [time] [reason] [-server <name>]` | `xbans.warn` |
| `/unwarn [-s] <player> [id]` | `xbans.unwarn` |
| `/kick [-s] <player> [reason] [-server <name>]` | `xbans.kick` |
| `/jail [-s] <player> [jail] [time] [reason] [-server <name>]` | `xbans.jail` |
| `/unjail [-s] <player>` | `xbans.unjail` |
| `/report <player> [reason]` | `xbans.report` |
| `/unreport <player> [id]` | `xbans.unreport` |
| `/punish <player>` | `xbans.punish` |
| `/unban-all confirm` | `xbans.unban-all` |
| `/unmute-all confirm` | `xbans.unmute-all` |
| `/alts <player>` | `xbans.command.alts` |
| `/alts <player> ban <reason>` | `xbans.command.alts.ban` |
| `/alts <player> link\|unlink <other>` | `xbans.command.alts.link` |
| `/xbans schedule <delay> <command>` | `xbans.admin`, plus the scheduled command's own |
| `/xbans ai stats\|test\|train\|reset` | `xbans.admin` |
| `/appeal <message>` | `xbans.command.appeal` |
| `/appeals`, `/appeals accept\|deny <id> [answer]` | `xbans.command.appeals` |

**Jails**

| Command | Permission |
|---|---|
| `/jail-create <name>` | `xbans.jail.manage` |
| `/jail-delete <name>` | `xbans.jail.manage` |
| `/jail-locations` | `xbans.jail` |

**Moderation**

| Command | Permission |
|---|---|
| `/freeze <player>` | `xbans.freeze` |
| `/watchlist <add\|remove\|list> [player] [reason]` | `xbans.watchlist` |
| `/note <add\|list\|delete> <player\|id> [note]` | `xbans.note` |
| `/warden` | `xbans.warden` |

**Information**

| Command | Permission |
|---|---|
| `/profil <player>` | `xbans.profil` |
| `/history <player>` | `xbans.history` |
| `/whois <player\|ip>` | `xbans.whois` |
| `/players` | `xbans.players` |
| `/sanctions <bans\|ipbans\|mutes\|ipmutes\|warns\|reports\|jails>` | `xbans.sanctions` |

**Admin**

| Command | Permission |
|---|---|
| `/xbans reload` | `xbans.admin` |
| `/xbans stats` | `xbans.admin` |
| `/xbans export <bans\|mutes\|warns\|reports\|all>` | `xbans.admin` |
| `/xbans import <file>` | `xbans.admin` |

</details>

<details>
<summary><b>Every permission</b></summary>

<br>

| Permission | Grants |
|---|---|
| `xbans.ban`, `xbans.unban` | Ban and unban |
| `xbans.banip`, `xbans.unbanip` | IP ban and unban |
| `xbans.baniprange` | IP range ban |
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
| `xbans.exempt.ban`, `.mute`, `.kick`, `.warn`, `.report`, `.jail`, `.freeze` | Exempt from a sanction type |
| `xbans.bypass.chatai` | Skip the classifier's chat moderation |
| `xbans.bypass.chatrules` | Skip the chat rules |
| `xbans.command.alts`, `.alts.ban`, `.alts.link` | Open linked accounts, ban a cluster, link or unlink by hand |
| `xbans.command.appeal` | File an appeal |
| `xbans.command.appeals` | Read and decide appeals |
| `xbans.notify.warn`, `.report` | Receive the broadcasts |
| `xbans.immunity.<level>` | Rank immunity |

The profile's buttons need the permission of what they open: `xbans.command.alts`, `xbans.punish`, `xbans.note`, `xbans.history`. Deleting a note from its menu needs `xbans.note`, and `xbans.exempt.freeze` protects from `/freeze`.

</details>

<br>

## Configuration

Everything lives in `plugins/XBans/config.yml`, and `/xbans reload` applies a change. Templates and escalation are what most servers set up first:

```yaml
templates:                 # /ban Steve @cheat
  cheat: "ban 30d Cheating"
  hack: "ban Hacking - Permanent"
  spam: "mute 1d Spam / Flood"
  toxicity: "mute 12h Toxic behavior"

auto-sanctions:            # what a number of active warns turns into
  enabled: false
  thresholds:
    3: "mute 1d"
    5: "ban 3d"
    7: "jail 12h"
    10: "ban"
```

<details>
<summary><b>Every section of config.yml</b></summary>

<br>

| Section | What it sets |
|---|---|
| `security.refuse-connections-on-failure` | Whether every connection is refused while XBans cannot start (default `true`) |
| `cooldowns` | Chat and command cooldowns |
| `warn-duration`, `report-duration` | Default durations |
| `require-reason` | Force a reason |
| `blocked-commands-when-muted` | Commands a muted player cannot use, matched by name |
| `templates` | Sanction shortcuts such as `@cheat` |
| `offline-ban` | Sanctions on players who never connected, and how their UUID is worked out: `auto`, `online` or `offline` |
| `reasons`, `durations` | Tab-completion suggestions |
| `auto-sanctions` | Escalation past a warn threshold |
| `reason-escalation` | Escalation by reason, matched with a regex |
| `auto-report-escalation` | Action past a report count |
| `jail` | Enabled, default duration, move radius, restrictions, allowed commands |
| `shared-ip-detection` | Shared address detection and auto-ban |
| `broadcast-permissions` | Who sees the broadcasts |
| `freeze` | Allowed commands, reminder interval and disconnect action |
| `discord` | Webhook URL, events and per-group routes |
| `geoip` | Provider, API key, country whitelist or blacklist, `fail-closed` for the whitelist |
| `ip-security.vpn`, `.hosting`, `.mobile` | IP checks |
| `ip-security.fail-closed` | Whether a login whose address could not be looked up is refused (default `false`) |
| `ip-security.isp`, `.ip-range` | Blocked ISPs and CIDR ranges |
| `client-security` | Client brands and versions |
| `alt-detection` | Weights, thresholds, automatic actions (scoring ships off) |
| `ai-classifier` | The Bayesian classifier. `enabled: false` switches it off everywhere: chat moderation keeps only the chat rules, and nothing is learned automatically |
| `chat-rules` | Capitals, repetition, links, listed terms and mixed alphabets, with no training involved |
| `chat-ai` | Live chat moderation and escalation |
| `exempt-permissions` | Bypass permissions per sanction type |
| `immunity` | Rank immunity, off by default |
| `shadow-ban` | Makes `/shadowban` available, off by default |
| `auto-purge-days` | How long after they ended inactive sanctions are deleted (90 days) |
| `anonymous-moderator` | Hide the moderator name in broadcasts |
| `appeal-url` | URL shown on the ban screen |
| `appeals` | Enabled (off by default), cooldown between two appeals, longest message |

Who has `/warden` switched on is kept in `wardens.yml`, next to `config.yml`, so switching it never rewrites your configuration.

</details>

### Keeping secrets out of config.yml

`config.yml` gets pasted into support threads, shown by the dashboard's configuration editor and copied from server to server. The webhook addresses and the GeoIP key can live in `secrets.yml` instead, next to it in `plugins/XBans/`, under the same keys:

```yaml
geoip:
  api-key: "..."
discord:
  webhook-url: "https://discord.com/api/webhooks/..."
  routes:
    sanctions:            # a group declared in config.yml, which keeps its types
      url: "https://discord.com/api/webhooks/..."
```

A non-empty value in `secrets.yml` wins over `config.yml`; leave the key empty there. XBans only reads `secrets.yml`: it never creates or rewrites it, and never copies its values into `config.yml`. Without the file, everything is read from `config.yml` as before. `/xbans reload` picks up a change.

Every key, explained: [Configuration](https://celestis.dev/plugins/xbans/wiki/configuration#overview).

<br>

## Dashboard and integrations

### Web dashboard

XBans adds its pages to XCore's dashboard: bans, IP bans, mutes, IP mutes, warns, reports, jails, the watchlist, appeals, the audit log and the classifier, twenty rows at a time, and the editor of its `config.yml`. A sanction sent from the browser does what the command does: exemptions, rank immunity and `require-reason` are checked, it is announced in game and on Discord, and it is recorded under the name of whoever sent it. A duration the commands would refuse is refused.

Each member of staff sees and does only what their in-game permissions allow. A moderator given `xcore.dashboard` and `xcore.dashboard.xbans` works from the browser with the XBans permissions they already have. A member of staff who gets banned loses the dashboard at once; not for a shadow ban, which closing it would give away.

<details>
<summary><b>Dashboard permissions</b></summary>

<br>

None of these nodes is registered, so they all default to op: ops keep everything.

- **Reading.** Every page needs `xcore.dashboard.xbans`, and the permission of the matching screen in game: `xbans.sanctions` for the bans, IP bans, mutes, IP mutes, warns, reports and jails, `xbans.watchlist` for the watchlist, `xbans.command.appeals` for appeals, `xbans.admin` for the audit log and the classifier. A player's data needs `xcore.dashboard.players` as well as the command's own: `xbans.profil` for the profile, `xbans.history` for its history, `xbans.command.alts` for linked accounts, `xbans.note` for notes and `xbans.players` for the players list.
- **Acting.** Each action needs the permission of the command that does the same: `xbans.ban` and `xbans.unban`, `xbans.banip` and `xbans.unbanip`, `xbans.mute` and `xbans.unmute`, `xbans.muteip` and `xbans.unmuteip`, `xbans.warn` and `xbans.unwarn`, `xbans.jail` and `xbans.unjail`, `xbans.unreport` to resolve or delete a report, `xbans.watchlist` for the watchlist and `xbans.command.appeals` for appeals. Kicking, freezing and writing notes need `xcore.dashboard.xbans.manage`.
- **Saving the configuration** needs `xcore.dashboard.config`, `xcore.dashboard.config.save` and `xbans.admin`. The file can make XBans run console commands (`freeze.on-disconnect`, the report thresholds), so saving it is trusted like the console, and every save is logged with its author. Secrets are shown as `<hidden>`; saving `<hidden>` unchanged keeps the stored value.

Every node of the dashboard: [Dashboard roles](https://celestis.dev/plugins/xcore/wiki/configuration#dashboard-roles).

</details>

<details>
<summary><b>Web API</b></summary>

<br>

Base path `/api/xbans`.

| Endpoint | Method | Description |
|---|---|---|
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

Every route follows the permissions above. The complete reference: [Web Dashboard API](https://celestis.dev/plugins/xbans/wiki/web-api#endpoints).

</details>

### Discord

Webhooks per action type, removals included, with routes so that sanctions, removals and reports can each land in their own channel. They are sent through XCore, up to ten embeds per request, so a raid that fills a channel's rate limit delays notifications instead of losing them. Those still queued when the server stops are sent as it shuts down. The moderator's name stays in the webhook even when `anonymous-moderator` hides it in game.

### PlaceholderAPI

For TAB, scoreboards and holograms. Every value comes from memory, never from the database.

| Placeholder | Returns |
|---|---|
| `%xbans_banned%` | `true` or `false`. A shadow-banned player reads `false`, so a scoreboard cannot give it away |
| `%xbans_muted%` | `true` or `false`, IP mutes included |
| `%xbans_jailed%` | `true` or `false` |
| `%xbans_jail_name%` | The jail the player is held in |
| `%xbans_jail_time%` | Time left, `∞` when permanent |
| `%xbans_jail_reason%` | Why they were jailed |

<br>

## Under the hood

**Languages.** `lang/<code>.yml`, following XCore's `language` setting in `plugins/XCore/config.yml`. English and French are bundled; a language XBans does not ship falls back to English. New keys are added at startup, and existing values are never overwritten.

**The audit log** records every action with its author, dashboard actions included, and XBans never purges it: `auto-purge-days` only clears sanctions that ended long ago.

<details>
<summary><b>Database tables</b></summary>

<br>

| Table | Contents |
|---|---|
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
| `xbans_fingerprints` | The last client fingerprint of each account |
| `xbans_alt_links` | Links between accounts, scored or recorded by hand |
| `xbans_watchlist` | Watched players |
| `xbans_notes` | Staff notes |
| `xbans_player_ips` | Address history, one row per player and address |
| `xbans_name_history` | Names an account has gone by |
| `xbans_appeals` | Appeals and their decisions |
| `xbans_ban_wave` | Bans queued for the next wave |
| `xbans_scheduled` | Sanctions waiting to run |

The address history moves out of XCore's shared `players` table into `xbans_player_ips` on the first start after updating. A CSV backup is written before the old column is dropped.

</details>

<br>

## Support

Questions, bug reports and ideas go to the [Discord](https://discord.com/invite/6sRTGprM95). Every command, setting and screen is documented on [celestis.dev](https://celestis.dev/plugins/xbans/wiki/getting-started).

<p align="center">
  <sub>XBans is part of the XCore family, with <a href="https://celestis.dev/plugins/xlogin">XLogin</a>, <a href="https://celestis.dev/plugins/xauctionhouse">XAuctionHouse</a>, <a href="https://celestis.dev/plugins/xantilag">XAntiLag</a>, <a href="https://celestis.dev/plugins/xshop">XShop</a> and <a href="https://celestis.dev/plugins/xpass">XPass</a>. Made by <a href="https://github.com/Xyness">Xyness</a>.</sub>
</p>
