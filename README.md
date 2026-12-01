# field-ledger

A shadow board for things in flight. Everything checked out has a visible slot, and an
empty slot is a question someone has to answer.

**One tool, two modes:**

| Mode | Tracks | Answers |
|---|---|---|
| Field | Physical items: batteries, cameras, gazebos, vans | Where is BAT-12, and who moved it last? |
| Code | Branches and builds | Which build is at which location? Which branches are going stale? |

Both modes share one model (nodes, events, one replay function) and one command grammar.

Python 3.10+, standard library only. Nothing to install on a field laptop.

> **Status.** This README describes the target design. Each section says what works today
> (**v0**) and what is **planned**. If they disagree, the v0 line is what the code does.
>
> **Decisions vs mechanics.** Design decisions (the model, what events mean, the conflict and
> trust rules, scope, deadlines) live in a private design doc. This README is canonical for
> mechanics: commands, grammar, settings, file formats and setup. If the two disagree, the
> decision stands and this README gets fixed.

---

## Quick start (v0)

```bash
pip install -e .                     # installs the `fl` command
fl init teyr                         # once per laptop: creates ./ledger, sets your name
fl kit kit.csv                       # create item groups (see "Items and IDs")
fl move BAT-07 site-b                # log a move; prints the logged event and its ID
fl move BAT-07 CAS-01                # packs it into the case (CAS must be a container kind)
fl move CAS-01 van                   # ...and everything inside the case goes with it
fl where BAT-07                      # BAT-07: van (in CAS-01)
fl resolve BAT-07 van                # settle a ⚠ when two devices disagree
fl at site-b                         # everything there, including inside cases
fl flags                             # everything that needs a second look
fl audit                             # what today's audit still has to check
fl audit --check                     # ...and check each one: here, elsewhere or missing
fl undo                              # take back your own last command, within 10 minutes
fl void <event-id> "wrong battery"   # correct a mistake (history is kept)
```

Without installing: `python -m field_ledger.ledger`.

---

## The model

**Everything is a node.** A battery, a case, a van and a site are all nodes. Every node has:

- an **ID** (`BAT-12`),
- a **kind** (`battery`), which defines the states it can be in,
- one **parent**: the node it sits in (BAT-12 in Case A, Case A in the van, the van at Site B).

**Locations are fixed nodes.** A site or storeroom is a node flagged `fixed`: it can hold
things but can't be moved on the fast path. Locations can nest too (Site B > Storeroom).

**Contents follow their container.** Moving the van moves everything in it, in one event.
Moves that would create a loop (the van inside BAT-12) are rejected.

**Location and state are separate.** Where a battery is (its parent) and what's happening to
it (its state) change independently: a move never changes a state, and a STATE event never
moves anything. Each kind lists its own states; batteries, for example:

| State | Meaning |
|---|---|
| `ready` | Charged, good to fly |
| `depleted` | Needs a charge |
| `storage` | Storage-charged for the long term |
| `damaged` | Puffed or dropped: don't fly it |

Kinds and their states are config, not code: they live in the ledger's `settings.json`, so
every laptop and phone uses the same list. A kind has no states until someone gives it some:

```bash
fl kind BAT states ready depleted storage damaged   # replaces BAT's list, in the order shown
fl state BAT-12 depleted flew two sorties           # STATE BAT-12 · Blue 6S · was ready → depleted
fl where BAT-12                                     # BAT-12: van (in CAS-01) · depleted
```

A state outside the kind's list is refused with the list. Places have no state, and a build's
condition is its security label (SEC). The latest state wins, and `undo` brings the previous one
back. Dropping a state from a list leaves the events that used it alone: the log says what was
true then. On the board, a picked card shows its kind's states as buttons.

**Only log containment that lasts beyond a work session.** A battery's parent is its case,
charger station or van, never the drone it is flying in. Test: *would I chase someone about
where this is tomorrow?* If not, it isn't a parent.

**Bulk items** (cable ties, spare props) are one node with an optional count.

Status: **v0** has nesting, and `field-ledger deploy` creates its destination as a fixed
location node (moving one asks for confirmation). Locations named by `fl move` are still
free text, and older ledgers full of them keep working. Kit states are **v0** (`fl state`).

---

## Items and IDs

IDs are `KIND-NN`: a 3-letter prefix and a number (`BAT-07`, `GAZ-03`).

- The number's minimum width is a setting, `id_digits` (default `2`). Numbers past the width
  still work (`BAT-100`).
- Kit file:

  ```csv
  prefix,name,count,location,container
  BAT,Battery,12,truck,
  CAM,SIYI camera,3,case-1,
  CAS,Pelican case,2,truck,yes
  ```

  Creates `BAT-01`..`BAT-12`, `CAM-01`..`CAM-03` and `CAS-01`..`CAS-02`; cases can hold things
  (`container` is `yes`, `no`, or blank to leave the kind as it is). Re-running the same file changes nothing;
  raising a count only adds the missing items. `fl add BAT 2 --at truck` adds BAT-13, BAT-14.

  A camera (or anything with a maker's serial) can carry it from the start:
  `fl add CAM 1 --at hq --serial SN-0042` adds CAM-04 with that serial on its ADD event, and
  `fl where CAM-04` shows it. The camera registry joins on the serial, so it never needs ledger
  names. One item per serial: a count above 1, or a serial already on another item, is refused.
  The serial is set once; to fix a wrong one, void the ADD and add the item again.

Status: **v0** pads to 2 digits (fixed). `id_digits` is **planned**.

---

## Logging a move

**On a phone (planned):** tap an item, drag it to where it went. Under 2 seconds.
**From the CLI or chat (v0):** the text grammar below.

Every move prints a **readback** with where the item was, innermost first: the case you'd
open, then where that case is.

```
✓ BAT-12 · Blue 6S · was in CAS-01 in VAN-01 at hq → site-b        [Undo]
```

If the "was in" doesn't match what's in your hand, you have the wrong ID: tap Undo.

Status: **v0** `field-ledger deploy` prints the readback with the previous location
(`✓ feat/x · build · was in site-b → drone-3, deployed as 4b7e0d1`) and `fl undo` /
`field-ledger undo` cancel it. `fl move` still prints the logged event
(`logged: 5918e80f  BAT-02  van > site-b`); its readback is **planned**. The "from" side
is where the log last had the item, whether or not you typed one; a typed one is only
checked against it (`from-mismatch` below).

### Text grammar (v0)

The same grammar works with `fl run "..."`, imported files, and (planned) the phone board and bot.

```
MOVE <ITEM> [<FROM>] > <TO>     MOVE BAT-07 truck > site-B
WHERE <ITEM>
AT <LOCATION>
VOID <EVENT-ID> <reason>        VOID 3f9a2c1e wrong battery
RENAME <OLD> > <NEW>            RENAME site-bb > site-b   (location typo fix)
```

### What gets accepted (v0)

| Input | Verdict | Why |
|---|---|---|
| `MOVE BAT-07 > site-b` | OK | |
| `move bat7 > Site-B` | OK | ID format and case are canonicalised by fixed rules |
| `MOVE BTA-07 > site-b` | REJECT, "did you mean BAT-07?" | Fuzzy matches are suggested, never auto-corrected |
| `MOVE BAT-99 > site-b` | REJECT | Not in the kit. Add it with `fl add` |
| `MOVE BAT-07 truck > site-b`, log says `site-a` | WARN, written + `from-mismatch` | Someone moved it without logging. Rejecting would throw away true information |
| `MOVE BAT-07 > site-bb` (close to `site-b`) | CONFIRM, "did you mean site-b?" | Probable typo, caught before entry |
| `MOVE BAT-07 > yoeng's bag` (nothing similar) | WARN, written + `new-location` | A new place, flagged. Changing: see below |
| `MOVE BAT-07 > site-b` when already at `site-b` | CONFIRM | Probably moved away and back without being logged |
| Same move, same person, within 2 minutes | IGNORED | Double tap |
| `MOVE BAT-07` | REJECT, shows usage | |

CONFIRM asks `Log it anyway? [y/N]`. `--yes` answers yes; with no terminal the answer is no.
Exit codes: `0` written or ignored, `1` rejected, `2` confirmation declined.

**Planned** (decided 2026-12-01): a destination that names no place and no item opens **Add
item** before the move, with a **Location** toggle. On, it becomes a place. Off, it becomes a
new item that can hold things, starting at the place the moved item is at; then the move goes
ahead. An ID-shaped one (`DRN-03`) with no DRN kit opens it with the kind filled in. The
same **Location** toggle is in the Menu's **+ Add items**. The bot only replies that the
destination is unknown.

### Corrections never edit history

| Mistake | Fix | Status |
|---|---|---|
| Just logged the wrong move | **Undo** within 10 minutes (`undo_minutes`). Undo takes back your own last command: every event it wrote (a deploy's new nodes and its move, a whole kit, a whole import) is voided together, except a node someone has used since. After the window it is refused and asks for `void <id> <reason>` | v0 |
| Older wrong entry | `fl void <id> <reason>`. The event stays, marked void; the item goes back to where it was | v0 |
| Location typo | `fl rename-location site-bb site-b`. Views show the new name; stored events keep what was typed | v0 |

---

## Who and when

Every event records:

| Field | Meaning |
|---|---|
| `logged_by` | Who logged it. Automatic: from the phone's device ID or the Telegram sender. **This is who gets chased** |
| `moved_by` | Who carried it, if different. Optional, defaults to `logged_by`, editable later |
| `actor_source` | `device`, `telegram` or `import` |
| `occurred_at` | When it happened (phone clock) |
| `recorded_at` | When the hub received it |
| `time_source` | `device`, `prompted` or `import`. A prompted time was typed in later and is approximate |

No logins and no PINs. The threat model is honest mistakes. On first open, a phone picks its
person from the ledger's **People** list.

Status: **v0** records `logged_by`, `device`, `occurred_at` and `recorded_at`. A board write
carries the phone's own time; `fl` stamps both with the laptop's. An event whose `occurred_at`
is more than 5 minutes after its `recorded_at` is flagged `future` (`fl flags`), and replay
counts every event at the earlier of the two, so a phone whose clock runs fast can't beat moves
logged after its event arrived. `moved_by` and `actor_source` are **planned**, and an imported
line is still attributed to the importer and timed at import.

---

## When two moves disagree

Normally the latest move wins. A move gets a **⚠** instead when all of these hold:

1. Two moves affect the same node's location (directly, or through its container),
2. their times are within `conflict_window`,
3. they disagree on the destination, **and**
4. they came from different devices, or either time is `prompted` / `import`.

Two exact-timed moves from the same phone never conflict: the phone's sequence number orders them.
Same destination from two devices is a duplicate and is merged.

A ⚠ item shows the latest location plus the other candidate. One tap confirms either and writes a
`RESOLVE` event. Anyone can resolve. A later move of the item settles it too: latest wins again.

**v0**: computed on every replay, never stored. `fl where` shows it and `fl resolve` settles it
(picking the other place moves the item there; `undo` brings the ⚠ back):

```bash
fl where BAT-01
# BAT-01: site-b  ⚠ or van
#   Two devices disagree. Settle it: fl resolve BAT-01 <site-b or van>
fl resolve BAT-01 van
```

An imported line counts as an approximate time (`time_source: import`, stored on the event),
so it gets the 60-minute window. In v0 its time is when it was imported.

**Every ledger has a field-ops owner**, who settles the ⚠s. **v0**:

```bash
fl owner                 # Field-ops owner: teyr / 1 ⚠ to settle; nudged since 2026-10-30T14:02
fl owner ivan            # OWNER teyr → Ivan (a name from the People list)
```

- `fl init` makes whoever creates the ledger its owner. **Nothing can be moved in a ledger
  with no owner** (moves, deploys, ⚠ settles, an audit's "found elsewhere"): someone has to be
  there to settle the ⚠s. A ledger made before owners existed has none; anyone may take it
  (`fl owner <name>`, **Owner** on the board, or `fl init <name>` again), once.
- Only the current owner hands over, to anyone on the People list. Handover is its own,
  attributed event (`OWNER teyr → Ivan`), and `undo` takes it back.
- While a ⚠ is open, the owner is **nudged**: the board shows a banner to everyone. The nudge
  runs from the oldest open ⚠, or from when this owner took over if that was later, and
  settling the ⚠s answers it. It's worked out on every read; nothing is written.
- Once a nudge has gone unanswered for `nudge_after` (1 day; every day counts), anyone may
  claim the owner for themselves (not for someone else). The claim is an `OWNER` event
  flagged `claimed`.
- A handover needs the hub: who may do it depends on the owner and the nudge as they are now.
  The Telegram nudge comes with the relay.

---

## In the field

| Piece | What it is |
|---|---|
| **Network** | A travel router (preferred) or a phone hotspot. Laptops join as normal clients. Don't use a laptop hotspot |
| **Hub** | One laptop runs `field-ledger serve`: it serves the phone board, writes events and commits them. Give it a fixed address on the router (DHCP reservation), and set its clock to the right time. The audit's midnight and a time typed to the bot (`14:30`) are read in the ledger's `timezone` (`fl set timezone Asia/Singapore`), or the hub's own zone if that isn't set. **v0**: serves the board and takes its writes, including ones that waited on a phone (see "The hub" below) |
| **Phones** | Open the board in a browser and add it to the home screen. Moves queue on the phone if the hub is unreachable and send when it's back. **v0**: yes; and on a phone added by QR code the board opens with no hub too (see "Phones offline") |
| **Relay** | When phones can't reach the hub (company or public Wi-Fi, or no hub on site), moves go through the Telegram bot. The hub fetches them over outbound HTTPS. The bot carries moves; it is never the record. **v0**: yes (see "The relay") |
| **Backup** | The hub pushes the ledger repo when it has internet. **Planned** |

### The hub (v0)

```bash
field-ledger serve                             # this laptop: http://127.0.0.1:8765/
field-ledger serve --lan                       # phones on the field network too; prints the address
field-ledger serve --web-dir ~/designs/board   # try a design without touching the repo
```

**Using the board.** On first open a phone asks "Who are you?": pick your name, or add it once
("I'm new"). That name goes on every move you log. Then:

- **Move:** tap a card, then tap a place, or a card whose kind holds things (a case, a van) to
  pack it inside; tapping any other card picks that one instead. On a laptop, drag it. Or type
  where it went in the bar at the bottom. While a card is picked, the board holds other
  people's changes until you drop or cancel, and the status line says so.
- **Readback:** every write shows `✓ BAT-03 · Blue 6S · was in truck → van` with **Undo**.
  "Undo my last" in the Menu works for 10 minutes.
- **The header** is the same on the board and the space: **Menu**, a panel from the left (the
  side its button is on), most-used first and the same on both: Find an item, Audit, Undo my
  last, + Add items, Owner, You, Add a phone, Dark mode / Light mode. **Find an item** takes an
  ID (`bat12` finds BAT-12), part of a name, or a serial, and lists matching items and places
  with where each is, innermost first (`CAS-01 in VAN-01 at hq`). Then **Board | Space** (the
  page you're on lit; tap to go to the other), and on the space **Zoom 2×** (each tap a size
  up, 1× → 2× → 3×, then back to 1×). **Dark mode / Light mode** switches every page, and the
  phone remembers it; until it's tapped, every page follows the phone's own setting.
- **Asked first:** the same rules as `fl`. A new ID-shaped place or a fixed location asks
  before it logs; a refusal says why.
- **⚠:** a card two devices disagree on shows both places; pick it and tap where it really is.
- **Builds:** pick one to set its security label. **+ Add items** creates N more of a kind at a
  place, without the CLI.
- **Audit (N):** the end-of-day check. It lists, by place, every piece of kit nobody has moved
  or checked since midnight (on the hub's clock; every day counts). One tap each: **✓ Here**
  (nothing moves), **Elsewhere…** (it's put where it was found) or **Missing** (it goes to
  `lost`). Each check is an AUD event, written as it's tapped and queued offline like a move.
  Found elsewhere or missing is a **mismatch**, and so is a Lost item turning up; the screen
  and `fl audit` list today's. `fl audit --check` is the same screen in a terminal, one item at
  a time. Checks are only made on an audit screen, never typed as a command, so a check never
  poses as a move. Places and builds aren't audited (a build's config is CFG's
  job), and a case being checked doesn't check what's inside it.

`fl people` lists the names; `fl people add <name>` adds one; `fl init` adds its own.

**Phones offline.** Each write gets its event id, its time (`occurred_at`) and the phone's own
sequence number when it's tapped. If the hub can't be reached, a move, add, label, state or resolve
waits on the phone, the header shows **N unsynced**, and the write goes out by itself, oldest
first, when the hub is back: on reconnecting, on each 10-second refresh, and after each write.
The hub logs an event id once, so a resend is harmless ("already logged"). Undo and "I'm new"
need the hub.

Every write shows at once that it was taken: its card says **Sending…** (then **Waiting for the
hub**, if it has to wait) and a toast says the same. A hub that hasn't answered in 3 seconds
counts as away, and until the next refresh reaches it, writes wait at once instead of trying.
Tapping the same write again while it's on its way or waiting adds nothing ("Already on its
way").

A waiting write that the hub would refuse or ask about when it arrives is neither logged nor
dropped. It goes on **Needs a look** at the top of the board, for anyone to settle:

- **Log it anyway** (a question) or **Try again** (a refusal) writes it as its phone sent it:
  same person, time and sequence. Every rule still applies, so a refusal stays on the list.
- **Dismiss** logs nothing.

Each one is a file in the ledger repo, `needs-a-look/<event-id>.json`, committed when it
arrives. Settling writes who settled it, when, and how into the file, and the file stays.

Waiting writes live in the browser's storage, so they survive closing the tab; clearing the
browser's data loses them.

**Adding a phone** (once per phone, about a minute). For the board to open with no hub, the
phone must use it over HTTPS: browsers only keep a page working offline on a secure page. The
hub has its own certificate authority for that, and joining works like linking WhatsApp to a
computer:

1. On the laptop, open **Menu** and tap **Add a phone** (or use the QR code `serve --lan` prints).
2. Point the phone's camera at the code and open the link.
3. The phone shows three steps for its own kind (Android or iPhone): get the hub's certificate,
   trust it in Settings (a web page isn't allowed to do that part), and a check that turns
   green by itself. Then **Open the board**, and add it to the home screen.

After that, the board opens on that phone with no hub, showing the last board it saw and saying
so ("Showing the board from 14:32"). A phone that skips the setup still uses the board over
plain http, as long as the hub is reachable.

**The hub's certificate authority.** `serve --lan` makes it once, in
`~/.local/share/field-ledger/hub-ca/` (never in the ledger repo), and signs the hub a fresh
certificate for its current address on every start, so the travel router and a phone hotspot
both work. It can only vouch for private network addresses (192.168.x, 10.x, 172.16–31.x),
so a phone that trusts it can't be fooled about any site on the internet. Its name says whose
it is and when (`field-ledger hub casio CA 2026-10`); the setup page shows it, and how to
remove any other, older "field-ledger hub" certificate. To name it for your team, make it
before the first `serve --lan`: `field-ledger hub-ca new casio` (without that it's
`field-ledger hub CA 2026-10`). `field-ledger hub-ca` shows this laptop's CA and when it
expires (three years). http and HTTPS share the one
port, so the firewall setup below doesn't change. It needs the `openssl` command (Ubuntu and
WSL have it); without it the hub says "HTTPS off" and phones use plain http.

**Which kinds hold things.** Only a container kind can have things packed into its items: a case,
a van, a drone a build is deployed onto. A kind holds nothing until someone says so, in the kit
file's `container` column (`yes`/`no`), with `fl add CAS 2 --at truck --container`,
`fl kind CAS container yes|no`, or the board's "+ Add items". Places always hold things;
builds never do. `fl move BAT-01 BAT-02` is refused: `BAT-02 can't hold things`.

**Vehicles.** A vehicle is a kind marked vehicle (`fl kind VAN vehicle yes`, or "It's a vehicle"
in "+ Add items"): it holds things without being marked a container, and it parks at a
location, the last one it was moved to. It never rides inside a case or another vehicle
(`VAN-01 is a vehicle: it parks at a location, not in VAN-02`). Anything still in a vehicle
when the day after the move that put it there begins shows as critical (!) on the space, so
it gets unloaded that day; that's worked out from the move, nothing is written.

**What it serves.** `GET /state.json` is the replayed state: every node with its place, container
chain and last event; a build's commit and label; an item's `state` and its kind's `states`
(only for kinds that have states); any ⚠ with both places; the People list;
`needs_look`, the held writes nobody has settled; `audit`: `since` (today's start), `due` (ids)
and today's `mismatches` (`item`, `logged`, `found`, `by`, `at`, `event`); `owner`: `name`,
`since`, `open` (⚠s), `nudged_since`, `claimable`.
`POST /api/move | undo | resolve | label | state | audit | owner | add` takes JSON naming the person (`actor`, from the
People list) and the browser (`device`), runs the same service functions as `fl`, and answers
`{verdict, messages, event, readback}`. A refusal is a verdict, not an error; a malformed request
is a 400. A phone adds `id` (a lowercase UUID, logged once), `occurred_at` (ISO, with a zone) and
`seq`, plus `queued: true` on a write that waited: the hub holds that one instead of refusing or
asking (`{..., held: true}`). `POST /api/settle {id, how: log | dismiss}` settles a held write.
`POST /api/people {name}` adds a name. Writes run one at a time: the hub is the only
committer. `GET /` is the board from `field_ledger/web/`: plain files, no build step.
`tokens.css` holds colours, spacing and type; each file in `components/` carries its own markup
and style; `board.js` wires them up and `api.js` does the writes. A design pass swaps the files;
`/state.json` and the API are the contract it must keep.

**The space (prototype).** `/space.html` is the board's next shape, beside today's: locations as
icons laid out freely, vehicles parked beside them, each with its name and a status (✓ all good,
? needs a look, ! critical: a ⚠, a CRIT label, kit left in a vehicle). Tap one and it slides to
the left edge as its box opens: what's in it, with items that look the same stacked (same kind,
colour and name) unless one needs a look. Tap an item for its menu (Move to, Colour, Details), a
stack to spread it, a case to open it. Drag an item onto a case, a place, a vehicle or the box;
hold it over ◀ ▶ to flip places, or ‹ to go up out of a case, while carrying it. Drag a location
to rearrange the space, or a vehicle onto another location to drive it there. Three zooms (Out,
Normal, In: icons at 1×, 2×, 3×) are one **Zoom** button (`Zoom 2×`); the rest are in **Menu**. Where each
location sits and each icon's colour live in `layout.json` in the ledger repo (`GET
/layout.json`, `POST /api/layout {positions: {place: [x, y]}, colours: {id:
green|blue|red|gold|metal|null}}`): shared by the team, committed, and never an event, so moving
an icon never moves anything. The layout needs the hub; moves wait offline as on the board.

**The look.** Pixel art, drawn for this board: one small palette (day and night, following the
phone's setting), framed panels, a ▶ pointer on the picked card, and readbacks in a text box
at the bottom that types out fast (tap it to show the rest, tap again to put it away; three at
a time, the rest wait their turn). Headings, buttons and menus use Pixelify Sans
(`web/fonts/`, SIL Open Font License, served by the hub, never a CDN); IDs and body text stay in
a plain font, where `l`/`1` and `O`/`0` can't be mixed up. Item icons are 16×16 grids of
letters in `web/icons.js`, one per kind (by ID prefix: `BAT`, `CAM`, `CAS`; builds: `build`).
A kind with no icon gets a tile with its letters. To draw one, copy a sprite there and change
the letters; `pytest` checks each is 16×16 with a colour for every letter.

**Reaching it from phones.** Phones and the hub join the travel router. Then:

- **Ubuntu laptop:** `--lan` is enough. If `ufw` is on: `sudo ufw allow 8765/tcp`.
- **Windows laptop, hub in WSL2:** WSL2's default (NAT) networking hides the hub from the
  network, and `serve --lan` says so. One-time fix, either:
  1. **Mirrored networking** (Windows 11 22H2 or later). Put this in `%UserProfile%\.wslconfig`,
     run `wsl --shutdown`, then allow the port in an admin PowerShell:
     ```
     [wsl2]
     networkingMode=mirrored
     ```
     ```powershell
     New-NetFirewallHyperVRule -Name field-ledger -DisplayName "field-ledger hub" -Direction Inbound -VMCreatorId '{40E0AC32-46A5-438A-A0B2-2B479E8F2E90}' -Protocol TCP -LocalPorts 8765
     ```
  2. **Port proxy** (any Windows; redo it after each WSL restart, because WSL's address
     changes). In an admin PowerShell, with the address `hostname -I` prints inside WSL:
     ```powershell
     netsh interface portproxy add v4tov4 listenport=8765 listenaddress=0.0.0.0 connectport=8765 connectaddress=<WSL address>
     New-NetFirewallRule -DisplayName "field-ledger hub" -Direction Inbound -Protocol TCP -LocalPort 8765 -Action Allow
     ```

  Tried 2026-10-28 on a Windows 11 laptop with option 1: a phone on the same Wi-Fi opened the
  board. Watch for Notepad saving `.wslconfig.txt`; WSL only reads `.wslconfig`. The Ubuntu
  laptops and option 2 are not tried yet.

### The relay (v0)

When phones can't reach the hub (company or public Wi-Fi, mobile data, or no hub on site), their
writes go through the team's Telegram bot, and the hub fetches them over outbound HTTPS when it
has internet. The bot carries writes; it is never the record.

**Setting it up (once per team):**
1. In Telegram, ask **@BotFather** for a new bot (`/newbot`). It gives you a token.
2. Put the token on the hub laptop, outside both repos: `FL_TELEGRAM_TOKEN=<token>`, or the
   file `~/.config/field-ledger/telegram-token` (`chmod 600` it). Never commit it.
3. `field-ledger serve` now polls the bot and prints `Relay: on, as @<bot>` once it reaches
   Telegram. Only one hub may poll a bot at a time.
4. Link each person once: `fl people link Yoeng` prints a one-time code; Yoeng sends
   `/start <code>` to the bot. The bot answers nobody it doesn't know, so a stranger who
   finds it learns nothing.

**Using it:**
- **From the board:** while writes wait on a phone, **Send through Telegram** packs them into
  messages (a readable line, then `#fl` and the write itself). Copy, open the bot, paste,
  send. Each write keeps the id, time and sequence number the phone gave it, so the hub logs
  it once, in the order it was tapped, however often it's sent; one the hub won't log goes on
  Needs a look. It's logged as the person whose Telegram sent it. The writes stay on the phone
  too, and the hub answers "already logged" when it's back. Undo, owner and settling need the
  hub itself.
- **Typed:** `MOVE BAT-12 > van` to the bot. It asks when ("14:30" or "now"). A clock time is
  marked `prompted` (approximate, so it gets the 60-minute ⚠ window); `now` is when you sent
  it, as exact as a phone's own time, so it isn't. `MOVE BAT-12 > van @14:30`
  gives the time at once, and so does `… van now` or `… van 14:30`. A number with no colon
  stays part of the place (`Gate 1430`). Only moves are typed this way.
- **Questions:** `WHERE BAT-12`, `AT van`. `WHERE` names the chain and who put each link there:
  `BAT-12: CAS-01 in VAN-01 at hq` / `Put there: BAT-12 by Teyr, 14:02 · CAS-01 by Yoeng, 13:40 · VAN-01 by Ivan, 31 Oct 09:15`.
- **Help while typing:** type `/` in the chat for the bot's menu (`/move`, `/where`, `/at`, each
  with an example); `/move BAT-12 > van now` works as well as `MOVE …`. A near-miss command,
  item or place gets `Did you mean: MOVE BAT-12 > van now`: reply `yes` to send that, or send
  yours again to keep it as typed (a place that's really new). A bot sees nothing until a
  message is sent, so the menu is the only help it can give while you type.

A hub with no internet keeps working and tries Telegram again every 30 seconds. Telegram keeps
unfetched messages for 24 hours; after that, recover them from a chat export with `fl import`.

### Takeover: the hub laptop dies

1. Stop the old hub if it's still running (only one hub may poll the bot).
2. On another laptop: clone the ledger repo (from its remote, or a USB `git bundle`).
3. Copy the bot token file (see "Secrets"), and bring the hub's certificate authority so
   phones keep working without being set up again. On the old laptop, ahead of time:
   `field-ledger hub-ca export /media/usb/casio-ca.p12` (it asks for a passphrase; the file
   holds the CA's key, so it is refused inside a Git repo). On this one:
   `field-ledger hub-ca import /media/usb/casio-ca.p12`. A laptop that already has a different
   CA keeps it unless you add `--replace`; phones set up for the replaced one then scan the
   QR code again. Every hub laptop of a team can share one CA this way.
4. Run `field-ledger serve`. Phones send their queued moves; the bot hands over anything it held.

Telegram keeps relayed moves for 24 hours. After that, recover them from a chat export with
`fl import`.

### No laptop on site

Phones must already have the board installed. Moves go through the bot (see "The relay"); if a
typed move has no time, the bot asks for one. A rough time beats none, and it's marked `prompted`
(`now` isn't: it's exact).

### Fallbacks

| Situation | What to do |
|---|---|
| No network at all | Every laptop logs to its own ledger repo. Afterwards: `git pull` in `ledger/` from the other laptop (or a USB `git bundle`); `fl` picks up the new event files on its next run |
| An older ledger (SQLite only) | `fl merge other-laptop.db` copies its events in and writes them as event files |
| A phone without the board | Type commands into chat or a notes app, then `fl import notes.txt`. A phone with the board queues its moves or sends them through the bot (above) |

`fl import` picks up UPPERCASE commands anywhere in a line, so a chat export line like
`[17/10/26, 13:05] Teyr: MOVE BAT-07 > site-B` works and ordinary chat is skipped. Re-running
`merge` or `import` adds nothing twice, and a line that repeats the previous move of the same
item (same destination) is ignored, judged from the text alone. v0 limit: imported lines are attributed to the importer
and timestamped at import time.

---

## Code mode

A build is a node of kind `build`. Its parent is where it is deployed:

```bash
field-ledger deploy feat/secure-cdr drone-3 --repo /path/to/repo
# ✓ feat/secure-cdr · build · was in site-b → drone-3, deployed as 4b7e0d1
```

The destination may be a location (created as a fixed location node the first time it is
named) or an item ID, which deploys the build onto that thing. A destination shaped like an
item ID (three letters and a number) is checked against the kit. If the ledger has a DRN kit
but no DRN-03, `deploy feat/x DRN-03` is refused as a typo (`DRN-03 is not in the kit`). If
there is no DRN kit at all, it may be a real place (a building number, `Blk 12`), so it asks
once (`--yes` to skip); from then on it's a known place. The same goes for `fl move`, and
the phone board will follow the same rule: it goes through the same service layer. The deploy records the
branch's head commit in the event's `sha` field (full SHA; empty if unknown), read from
`--repo` without fetching; with no such branch there the move is still recorded and the
readback says `commit unknown`. `field-ledger undo` takes it back within 10 minutes.

Code comes from somewhere too: a build's first deploy starts at `build_home` (default `hq`,
change it with `fl set build_home <location>`), so it reads `was in hq → drone-3`, and
undoing that first deploy takes all of it back: the build node and any location it created.

Branch age, last commit and merge state come from **local Git** and work offline and airgapped.

```bash
field-ledger show feat/secure-cdr --repo /path/to/repo   # no fetch
# feat/secure-cdr
#   age: 2 day(s) since the last commit
#   last commit: 9c1d4ae  2026-10-26 18:40  teyr  harden the CDR path
#   merged into origin/main: no
#   at drone-3, deployed as 4b7e0d1
#   moved on since deploy: deployed as 4b7e0d1, head is now 9c1d4ae
#   security label: HIGH
#   config: 854e00f83420 (deploy/site-b.yaml@9c1d4ae…)
```

When the branch has moved on since its deploy, `show` says so. It only warns: nothing is
written, and the label doesn't change. PR/MR status from GitHub or GitLab is optional and
needs a token.

Each build carries a **security label**, set by hand (no scanner): exactly `CRIT`, `HIGH`,
`MED`, `LOW` or `NA`, with an optional reason kept on the SEC event. The latest wins; `undo`
or `void` brings the previous one back. A build nobody has labelled shows `none set`, which
is not the same as `NA` (checked, not applicable). **v0**:

```bash
field-ledger label feat/secure-cdr HIGH opens the CDR port to the site LAN
# SEC feat/secure-cdr · drone-3 · was LOW → HIGH
```

Each build also carries its **config**, as a SHA-256 that the ledger computes itself. You
point it at the files, never at a hash: no command, import line or hub request takes one, so
nobody can record a hash for a config that isn't there. A file is either on this laptop, or
`path@commit` in the code repo (`--repo`, a local clone's folder), which the record names by
its full commit id. A branch name reads where `deploy` does, `origin/<branch>` first, so a
local branch you haven't pulled can't record an older config than the one deployed.
One file's hash is its plain SHA-256, the same as `sha256sum` prints; several (a chart and
its values) hash together, and only their bytes count, not their order or names. Image
digests aren't taken yet: they can't be recomputed offline. **v0**:

```bash
field-ledger cfg feat/secure-cdr deploy/site-b.yaml@HEAD --repo /path/to/repo --reason "port 8443"
# CFG feat/secure-cdr · drone-3 · was 1a2b3c4d → 854e00f8
field-ledger cfg feat/secure-cdr --check ./from-drone-3.yaml   # the audit's half
# ✓ feat/secure-cdr's config matches the record (854e00f8).
```

Each new config is a CFG event: the log of what changed after deploying to the location.
Recording the hash it already has adds nothing. `--check` takes a copy of what's deployed
(pulled off the device); if it differs, that's written as a CFG flagged `mismatch`, the log
follows what was found, and the audit's mismatches count it. `undo` takes a CFG back. The
board shows the first 8 characters of the hash on a build's card; it can't record one.

### Sample: one build, end to end (v0)

The stage 5 trial (2026-10-28), run on a fresh clone of this repo. Every command reads
local Git only; nothing is fetched.

```mermaid
sequenceDiagram
    actor You
    participant CLI as field-ledger / fl
    participant Code as code clone (local Git)
    participant Ledger as ledger repo (./ledger)

    You->>CLI: fl init teyr
    CLI->>Ledger: git init, events/, .gitignore
    CLI-->>You: OK, device 0dec4055, name teyr

    You->>CLI: field-ledger show feat/build-4
    CLI->>Code: last commit, merged into origin/main?
    CLI-->>You: last commit 7d2ab65, merged: yes

    You->>CLI: field-ledger deploy feat/build-4 drone-3
    CLI->>Code: head of feat/build-4
    Code-->>CLI: 7d2ab65
    CLI->>Ledger: read settings.json, build_home = hq
    CLI->>Ledger: commit 4 events: ADD hq and drone-3 (fixed locations),<br/>ADD feat/build-4 at hq, MOVE hq > drone-3 @7d2ab65
    CLI-->>You: ✓ feat/build-4 · build · was in hq → drone-3, deployed as 7d2ab65

    You->>CLI: field-ledger deploy feat/build-4 site-b
    CLI->>Ledger: commit 2 events: ADD site-b, MOVE drone-3 > site-b
    CLI-->>You: ✓ feat/build-4 · build · was in drone-3 → site-b, deployed as 7d2ab65

    You->>CLI: fl where feat/build-4
    CLI->>Ledger: replay the event files
    CLI-->>You: feat/build-4: site-b

    You->>CLI: field-ledger undo (inside 10 minutes)
    CLI->>Ledger: commit VOIDs of your last command: ADD site-b, MOVE drone-3 > site-b
    CLI-->>You: Took back 2 events from one command.

    You->>CLI: fl where feat/build-4
    CLI-->>You: feat/build-4: drone-3
```

The tool repo's `git status` stays clean throughout: the ledger is its own repo in a
gitignored folder.

### Stale-work board (v0)

Every remote branch is a tool checked out; a branch merged and deleted is a tool back in its slot.

| Label | Meaning | Usual fix |
|---|---|---|
| `no-PR` | Branch exists, nobody has been asked to review it | Open the PR, or delete the branch |
| `PR-stale` | PR open, untouched for more than `--stale-days` | Ping the reviewer, or close it |
| `merged-not-deleted` | Every commit already in `--base` | Delete the remote branch |
| `in-flight` | PR open and moving | Nothing |
| `branch-gone` | The ledger has it deployed, but its branch no longer exists | Confirm with `fl where`, update with `fl move <build> <location>` |
| `base` | The base branch itself (e.g. `main`), deployed somewhere per the ledger | Nothing; Build shows which commit, and `(moved on)` once `main` has moved past it |

```bash
python -m field_ledger --repo /path/to/repo --base origin/develop
python -m field_ledger --repo /path/to/repo --base origin/develop --prs gh --hide-in-flight
```

**This is the 10-30 board.** When a ledger is there (`--ledger-dir`, default `./ledger`) it
adds three columns, read straight from the event files, offline and without writing anything:
**Location** (with `⚠ <other place>` when two devices disagree), **Build** (the deployed commit,
`unknown`, and `(moved on)` when the branch has new commits since) and **SEC** (the label, blank
if nobody has set one). A deployed build whose branch was merged and deleted gets a
`branch-gone` row of its own. Without a ledger the table is exactly as above.

```
branch-gone: 1 (confirm with fl where, update with fl move <build> <location>) · no-PR: 2

| Label | Branch | Age (d) | Author | PR | Location | Build | SEC |
|---|---|---|---|---|---|---|---|
| branch-gone | `feat/old-site` | - | - | - | site-a | da94d1f | LOW |
| no-PR | `feat/build-6` | 0 | TeyrCrimson | - | site-b | 231ce51 |  |
| no-PR | `feat/build-7` | 0 | TeyrCrimson | - | drone-3 | 3c533aa | HIGH |
```

It runs `git fetch --prune` first (`--no-fetch` skips it and works offline). Use a full clone:
a shallow one breaks `merged-not-deleted`. On WSL, repos under `/mnt/c/...` work but Git is slower.

Known gaps: GitLab support (`--prs glab`) is unverified: it hasn't been run against a real
GitLab, and glab's JSON flag differs across versions. `--prs gh` is
unit-tested but not yet run against a live repo; fork PRs are matched by branch name only.

---

## Storage and privacy

This tool's repo is **public**. Ledger data never goes in it.

- **The record:** each ledger is its own Git repo inside a gitignored folder (`ledger_dir`,
  default `./ledger`), created by `field-ledger init` (`--ledger-dir` to put it elsewhere).
  One JSON event file per move, committed as it is written; Git gives history, merge and
  offline commits. A new file is never a merge conflict, so two people logging offline is a
  non-event. Give it a private or internal remote, or none on airgapped sites.
  Running `init` twice is safe: nothing already on disk is touched.
- **The cache:** one SQLite file, `./field-ledger.db` (override with `--db` or `FL_DB`),
  gitignored. `fl` writes every event to the files first, then the cache, and picks up new
  files (from a `git pull`) each time it starts. `fl rebuild` recreates it from the files;
  `--ledger-dir` / `FL_LEDGER_DIR` point `fl` at a ledger elsewhere.

### Secrets

Bot tokens and forge tokens live in a local, gitignored file or an environment variable.
Never commit them. The bot's token: `FL_TELEGRAM_TOKEN`, or `~/.config/field-ledger/telegram-token`
(outside both repos). Copying the token file is part of takeover.

---

## Settings

| Setting | Default | What it does |
|---|---|---|
| `id_digits` | `2` | Minimum width of the ID number |
| `undo_minutes` | `10` | How long the one-tap Undo is offered |
| `conflict_window` | `5 min` device / `60 min` prompted or import | How close two moves must be to get a ⚠ |
| `nudge_after` | `1` day | When an unresolved ⚠ nudges the field-ops owner. Every day counts: no guessing at workdays or public holidays |
| `ledger_dir` | `./ledger` | Where the ledger's own repo lives |
| `build_home` | `hq` | Where a build is before its first deploy. **v0**: `fl set build_home <location>`; stored in the ledger repo's `settings.json`, so every device shares it |
| `timezone` | this machine's | The site's zone: when the audit's day starts, and how a time typed to the bot (`14:30`) is read. **v0**: `fl set timezone Asia/Singapore` (an IANA name; one this machine doesn't know is refused); shared like `build_home` |

**v0**: only `build_home` and `timezone` can be changed (`fl set`). `ledger_dir` comes from `--ledger-dir` or
`FL_LEDGER_DIR`. `undo_minutes` and `conflict_window` are in force at their defaults but fixed.
`nudge_after` is in force at 1 day but fixed. `id_digits` is **planned**.

---

## Layout (v0)

| Module | Job | Pure? |
|---|---|---|
| `ledger/model.py` | Data types | yes |
| `ledger/ids.py` | Item ID and location rules | yes |
| `ledger/parse.py` | Text grammar | yes |
| `ledger/state.py` | Events to current state | yes |
| `ledger/validate.py` | Accept/reject rules | yes |
| `ledger/kit.py` | Kit file, numbering | yes |
| `ledger/importer.py` | Finding commands in text | yes |
| `ledger/store.py` | Event files (the record), SQLite cache, merge, Needs a look files | no |
| `ledger/service.py` | Validate, then write | no |
| `ledger/cli.py` | `fl` command; opening a ledger, shared with code mode | no |
| `cli.py` | `field-ledger` command: board, `show`, `deploy`, `label`, `undo`, `serve` | no |
| `hub.py` | The hub: `/state.json`, the web front end, the board's writes (`/api/*`), http and HTTPS on one port | no |
| `relay.py` | The Telegram relay: polls the bot, logs phones' waiting writes and typed moves through the hub, answers WHERE / AT | no |
| `tls.py` | The hub's certificate authority and certificate (runs `openssl`) | no |
| `qr.py` | QR codes for "Add a phone" | yes |
| `web/` | The board: `tokens.css`, `components/*.js`, `icons.js`, `fonts/`, `board.js`, `api.js`, `sw.js` (offline), `setup.html`/`setup.js` (adding a phone). No build step | (front end) |

## Tests

```bash
pip install pytest
python -m pytest -q
```
