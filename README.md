<img src="docs/logo.png" alt="OmniCrates" width="160" align="right">

# OmniCrates

**Crates and keys with animations for Java and Bedrock**, for Paper and Folia. Every animation in the world is played
twice at the same time: a Java version (display entities) and a Bedrock version (items, particles, titles), and each
player sees the one made for their client. A Bedrock player on a phone opens a crate with a short tap, without
sneaking or shift-clicking, and sees the animation.

A key is taken and the reward drawn in one database transaction, before any animation: spamming clicks, mass opening
on a phone, a `/stop` or a crash in the middle of an animation never give a reward twice. No license server, no
mandatory dependency, no resource pack. `/oc simulate` shows the real odds of a crate before players open it, and
`/oc import` brings your crates from six other crate plugins.

> **Status:** version 1.0.0: free edition on [SpigotMC](https://www.spigotmc.org/resources/omnicrates-free.141378/)
> and [CurseForge](https://www.curseforge.com/minecraft/bukkit-plugins/omnicrates-free), and in
> [Releases](../../releases/latest); full edition on [Payhip](https://payhip.com/b/3Ap1l).
>
> **Video:** https://youtu.be/vyNMcgn8Cs0

## Editions

Bedrock support, the anti-dupe, the in-game editor, the simulation and the import are never limited in the free
edition.

| | Free | Full (12.99 USD) |
|---|---|---|
| Java and Bedrock rendering of each animation, Bedrock forms | yes | yes |
| Anti-dupe and crash recovery | yes | yes |
| In-game editor | yes | yes |
| Crates | 3 | unlimited |
| Rewards per crate | unlimited | unlimited |
| Physical and virtual keys | yes | yes |
| Preview with odds, `/oc simulate`, odds export | yes | yes |
| Animations | 3: instant, roulette, wheel (skip and fast mode included) | all 8 |
| Animation settings | basic settings | all, plus end sequences per rarity |
| Choice mode (the player picks the reward, no randomness) | yes | yes |
| Pity (guaranteed rare or better within N openings) | no | yes |
| Mass opening (up to 64 at once by default) | no | yes |
| Unique rewards, cooldowns, global cap per reward | no | yes |
| Opening paid with money (Vault) | no | yes |
| Storage | SQLite | SQLite or MySQL/MariaDB, keys shared between servers |
| Journal of openings and key gifts | text file | SQL table, `/oc logs`, CSV export |
| PlaceholderAPI | no | yes |
| Import from 6 crate plugins | yes (3 crates loaded) | yes |
| Languages | server language | each player's game language |

Beyond 3 crates, the free edition loads the first 3 by id, ignores the others and says so once in the console. An
animation of the full edition is played as `instant` in the free edition, with a console line.

## Animations

| Animation | Edition | What the player sees |
|---|---|---|
| `instant` | free | the reward at once, its rarity color 400 ms before |
| `roulette` | free | a CS:GO-style strip in a chest menu that slows down on the reward; 7 columns for the Bedrock phone layout |
| `wheel` | free | 8 rewards in a circle above the crate, a cursor that turns 3 times and slows down; the losers vanish in smoke, the winner comes to the center |
| `meteor` | full | the reward falls from the sky onto the crate with a trail of its rarity color, then a real impact |
| `cards` | full | 5 face-down cards in a menu: the player turns one, the others turn after it (the reward is drawn before the click, and the docs say so) |
| `rise` | full | a mystery item whose rarity climbs step by step, then a last wait where nothing happens |
| `elimination` | full | 5 candidates fall one by one, a final duel, the last one is won |
| `mass` | full | for a mass opening: a counter, then the rewards sorted by rarity, the best one last |

Common rules for every animation:

- **No hint too early**: no rarity color while the items scroll. The color (particles, boss bar, sound) comes during
  a short pause just before the reward.
- **The reveal grows with the rarity**: 300 ms for a common reward, 2.5 s for a legendary one (lightning without
  damage, fireworks, announcement). 5 rarities, all configurable (`rarities.yml`).
- **Honest scrolling**: the items that scroll are drawn with the real weights of the crate, no near-miss trick.
- **Skip and fast mode**: sneak (or close the menu) to jump to the result; `/oc fast` for short animations. An epic or
  legendary reveal is never cut. `allow-skip: false` per crate.
- Settings per crate: duration, speed curve (`douce`, `cs`, `seche`), sounds, particles, firework colors, titles. Full
  edition: end sequences per rarity (particles, sound, firework, title, action bar, message, broadcast, command,
  lightning).

## Java and Bedrock

- **Two renders, one draw**: each animation in the world makes a Java scene and a Bedrock scene from the same result
  and the same timing. Java players get display entities with smooth client interpolation; Bedrock players get item
  entities, particles, titles and the boss bar, which Geyser shows. Each entity is shown only to the players of its
  client, within 32 blocks. No Java entity was sent to a Bedrock player, or the reverse: checked with a Java bot on Paper
  1.21.11 and with server-side tracking checks on Paper 26.3 and Folia.
- **Bedrock without left click or sneak**: a short tap on the crate opens a form with "Open", "Open several" (full
  edition), "Contents and chances" and "My keys". A long press shows the preview. A player can choose the chest menus
  instead (`/oc forms off`).
- **Keys at a glance**: a player who looks at a crate block sees its name and their keys in the action bar (Java and
  Bedrock). After an opening: the keys left.
- Bedrock players are detected by Floodgate (or Geyser on the same server), or by a name prefix when both run on the
  proxy only. Forms need Floodgate or Geyser on the server; without them everyone gets the chest menus.
- Items with `custom-model-data` show as the vanilla item on Bedrock, unless your server has a resource pack and
  Geyser mappings for them.
- Only the Bukkit and Paper API: no packets, no NMS, no PacketEvents.

## Never a reward twice

The key is taken and the reward drawn in one database transaction, **before** the animation. The animation only shows
a result already written. Then:

- one opening at a time per player, and one per crate block by default (`world-lock`);
- a virtual key is one conditional database update: no key, no opening;
- a player who leaves during an animation gets the reward at the next join;
- a `/stop` during an animation: on Paper the reward is given during the stop; on Folia at the next join;
- a crash during an animation: the reward is given at the next join;
- a crash during the delivery itself: the reward is **never given again on its own**. It is listed in the console
  and in `/oc pending`, and an admin gives it once (`/oc pending give <id>`) or drops it. A loss stays visible and
  fixable; a double would be invisible;
- a full inventory: the items wait in the claim box (`/oc claim`), never on the ground;
- animation entities are never saved with the chunk and are removed at startup if a crash left any. Bedrock scene
  items cannot be picked up, merged or taken by a hopper.

Tested with bots on Paper 1.21.11, Paper 26.3 and Folia 26.3:

- 50 clicks on a crate: 1 opening, 1 key taken (Java and Bedrock);
- Bedrock mass openings, 20 times 10 crates in a row: 200 keys taken, 200 rewards, each delivered once;
- `/stop` and `kill -9` during a wheel animation: 1 reward, the key taken once, no entity left after the restart;
- `kill -9` during the delivery: the opening waits in `/oc pending`; `/oc pending give` run twice gives 1 reward;
- two servers on the same MariaDB database, the same player and the same virtual key, `/oc open` on both servers at
  the same instant: 30 rounds, 30 openings, one per round.

Physical keys are items marked by the plugin, never recognized by name or lore. They are protected from the uses that
would consume them (name tag on a mob, item frame, allay, placing, eating, crafting, smelting, dispensers).

## Fair odds and simulation

- **Odds in %** in the preview, computed from the weights.
- **`/oc simulate <crate> [n]`**: draws n openings (10 000 by default) with the real draw rule, pity and limits
  included, on a fake player. Nothing is written. It shows the expected and observed chance of each reward, the
  average number of openings per rarity and how often the pity triggered.
- `/oc odds export <crate>`: a markdown file with every reward and its chance, to paste on your web store.
- **Choice mode** per crate (`choice-mode: true`) or per permission (`omnicrates.norandom`): the player picks the
  reward instead of drawing it, optionally with a cost in keys per reward (`choice-cost`).
- **Journal** of every opening and every key gift, with its origin (console, admin, in-game).
- `/oc lock all` closes every crate in one command, for maintenance.
- A crate can never draw "nothing": a reward without any action is refused at load.

## Import from other crate plugins

`/oc import <plugin> --dry-run` shows what would be imported and writes nothing; `/oc import <plugin>` imports.
Source files are only read, never changed. A report (`imports/<plugin>-<date>.md`) lists every line not imported as
is. Imported virtual keys are added to the balance, and a second import of the same plugin does not add them again.
The import is in the free edition too (3 crates loaded).

| Plugin | `/oc import` | What is imported |
|---|---|---|
| Crate Reloaded | `cratereloaded` | crates, rewards, positions |
| CrazyCrates | `crazycrates` | crates, rewards, positions, virtual keys (`data.yml`) |
| ExcellentCrates | `excellentcrates` | crates, keys, positions; items while nightcore is still installed |
| Phoenix Crates | `phoenix` | crates, rewards, keys, key cost of the "Selective" mode |
| SpecializedCrates | `specializedcrates` | crates, rewards, keys, cost, cooldown (best effort) |
| Advanced Crates | `advancedcrates` | crates, rewards, keys, read from the running plugin (best effort) |

Crate Reloaded, CrazyCrates, ExcellentCrates and Phoenix Crates (Lite) were tested on real files made by these
plugins. SpecializedCrates and Advanced Crates were tested on files written from their public code and docs, not on a
real install: they are "best effort", and the report says what was not imported. Each competitor animation becomes
the closest OmniCrates animation; the report says which.

## Commands

| Command | What it does | Permission (default) |
|---|---|---|
| `/crates` (alias `/keys`) | "My keys" menu, open a virtual crate | `omnicrates.use` (everyone) |
| `/oc open <crate> [player]` | open a virtual crate (for another player: admin) | `omnicrates.use`; other player: `omnicrates.admin` |
| `/oc preview <crate>`, `/oc claim` | preview with odds, claim box | `omnicrates.use` |
| `/oc forms on\|off`, `/oc fast [on\|off]` | Bedrock forms or chest menus, short animations | `omnicrates.use` |
| `/oc key give\|take\|set <player\|uuid\|*> <key> <n> [virtual\|physical]` | keys (virtual keys: offline players too); a name the server never saw gets its virtual keys at its next join | `omnicrates.admin` (op) |
| `/oc editor`, `/oc set <crate>`, `/oc remove` | in-game editor, place or remove a crate block | `omnicrates.admin` |
| `/oc simulate <crate> [n]`, `/oc odds export <crate>` | odds | `omnicrates.admin` |
| `/oc logs [player]`, `/oc logs export [player]` | journal, CSV export (full edition; the free edition writes `logs/journal.log`) | `omnicrates.admin` |
| `/oc pending`, `/oc doctor` | interrupted deliveries, invalid crates with the faulty line | `omnicrates.admin` |
| `/oc import <plugin> [--dry-run]`, `/oc lock\|unlock all\|<crate>`, `/oc reload`, `/oc version` | admin | `omnicrates.admin` |

Other permissions: `omnicrates.norandom` (choice mode forced), `omnicrates.bypass` (ignore limits and cooldowns, full
edition; not given to ops by default).

## PlaceholderAPI (full edition)

`%omnicrates_keys_<key>%` (virtual keys), `%omnicrates_pity_<crate>%` (openings left until the guaranteed reward),
`%omnicrates_opened_<crate>%` (rewards won from this crate), `%omnicrates_cooldown_<crate>%` (time before the next
opening).

## Configuration

`plugins/OmniCrates/config.yml` (settings), `rarities.yml`, `crates/<id>.yml` (one file per crate), `menus/*.yml`
(titles, sizes, borders, buttons), `lang/en.yml` and `fr.yml` (MiniMessage). Three example crates are included
(vote, rare, legendary). It works without any change (SQLite).

```yaml
# crates/vote.yml
format: 1
name: crate.vote.name
keys:
  vote: 1                 # /oc key give Steve vote 1
animation: roulette       # instant, roulette, wheel; meteor, cards, rise, elimination, mass (full edition)
animation-settings:
  curve: cs
  duration: 80            # ticks of scrolling
hologram:
  - "<green>Vote crate"
  - "<gray>Right-click with a key"
rewards:
  diamonds:
    weight: 9
    rarity: rare
    items:
      - material: DIAMOND
        amount: 3
  gem-sword:
    weight: 3
    rarity: epic
    broadcast: true
    items:
      - material: DIAMOND_SWORD
        name: "<aqua>Vote Blade"
        enchants:
          sharpness: 4
```

A crate can also be made entirely in game: `/oc editor`, create a crate, drop an item in its menu to add a reward,
then set its weight, rarity, commands and limits. The editor keeps the comments and the order of your files. Rewards
can give items, run console commands, send a message and broadcast. An item is written by hand (material, name,
lore, enchantments, `custom-model-data`), copied exactly by the editor, or referenced from another plugin:
`nexo:<id>`, `itemsadder:<id>`, `oraxen:<id>`, `mmoitems:<type>:<id>` (compatibility not verified: OmniCrates was not
tested with Nexo, Oraxen, ItemsAdder or MMOItems).

A crate with an error (broken YAML, unknown material, missing key) is reported in the console and in `/oc doctor` with
the faulty line, and skipped; the other crates load.

## Several servers (full edition)

Set `storage.type: mysql` with the same MySQL or MariaDB database on every server. Virtual keys, pity counters,
limits and cooldowns, global caps, the claim box and the journal are shared; crate files and positions stay on each
server (two servers share a crate when its file has the same id). No Redis, no proxy plugin.

## Performance

Measured on Paper 26.3 with 50 Bedrock players around and 20 crates opening at the same time: OmniCrates' own code
took about 0.9 ms per tick (JFR profile), and 0.6 ms per tick with nobody opening. The server tick time (MSPT) rose
by about 4 to 5 ms on average, up to 7 ms in a single wave and 13 ms for the first cold wave, on a baseline already at
13 to 17 ms (50 Bedrock players through Geyser). Particles are sent only to nearby players, with a cap per tick
(`max-particles-per-tick`). Database writes run on their own thread.

## Requirements

- Paper or Folia 1.21.4 to 26.x, Java 21+ (tested on Paper 1.21.11, Paper 26.3 and Folia 26.3, with Geyser 2.12)
- Optional: [Floodgate](https://geysermc.org/download), for the Bedrock forms.
- Optional (full edition): [PlaceholderAPI](https://www.spigotmc.org/resources/placeholderapi.6245/),
  [Vault](https://www.spigotmc.org/resources/vault.34315/) (openings paid with money).
- No license server, no IP lock, no external service. No PacketEvents, no hologram plugin, no Citizens.

## Data

`plugins/OmniCrates/data.db` (SQLite) or your MySQL database, tables prefixed `oc_`. The schema and the crate files
are migrated automatically between versions (a `.bak` copy is kept before a crate file is rewritten).

## Support

Bug reports and questions: [issues](https://github.com/TheMax98000/OmniCrates/issues).

## Also by the author

- [ActiveRewards](https://www.spigotmc.org/resources/activerewards-free.140095/): daily login, streaks and AFK-proof
  playtime rewards, with native Bedrock menus.
- [CrossplayMarket](https://www.spigotmc.org/resources/crossplaymarket-free.139834/): auction house with native
  Bedrock menus, duplication-proof.
- [CrossplayShield](https://www.spigotmc.org/resources/crossplayshield.139762/): anti-exploit for cross-play servers
  that does not kick Bedrock players.
- [BedrockGuard](https://www.spigotmc.org/resources/bedrockguard-free.139718/): anti-cheat built for Bedrock players.
