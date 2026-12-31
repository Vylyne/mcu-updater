# Decisions

Things that look like gaps and are not. Each one was decided deliberately, and
each one has been proposed again at least once — so the reasoning lives here
rather than in a commit message nobody re-reads.

This file is for *standing* decisions. Rules that a change can violate silently
live in [AGENTS.md](../AGENTS.md)'s ground rules instead; the split is
that a ground rule is checked before every commit, and a decision here is
consulted before starting work that would undo it.

## Do not do

### Do not add plugin auto-discovery for providers, flashers or discovery sources

No `pkgutil`, no entry points. This process holds the exclusive lock, writes
firmware, and has NOPASSWD `systemctl` for Klipper — importing whatever `.py`
landed in a directory is privilege escalation, not a plugin system.

The extension point is deliberately manual and documented: **one module + one
line in the registry tuple**. `providers/registry.py`, `flashers/registry.py`
and `discovery/registry.py` each say so in their own docstring.

### CAN discovery and flashing use UUID identity and live interfaces

CAN discovery and flashing are implemented. CAN nodes are identified by their
UUID and tracked in `canbus_uuids`; Linux interface names are never persisted.
Ignored untracked nodes follow the same identity rule: `ignored_canbus_uuids`
stores a UUID once and marks every interface sighting ignored until restored.
Discovery scans every current network device whose sysfs type is `ARPHRD_CAN`,
retains successful results when another interface reports an error, and keeps
non-USB CAN nodes in the result. USB adapter topology metadata is attached when
the shared USB sysfs collector can resolve it.

For an adopted node, Klipper's configured `canbus_interface` is used when
present (defaulting to `can0`); otherwise the updater retries every current CAN
interface. The unified `flashtool` flasher handles both USB serial and CAN
targets, and its `-f` operation performs the bootloader transition itself.

**The pre-write offset check does not, over CAN.** flashtool's `-s` reboots a
running board into katapult over USB but not over CAN, so a node Klipper says is
native is sent `-r` before `-s`. The `-r` is not redundant with `-f`'s own jump:
without it the check times out on any node running Klipper. A bridge gets
neither, because jumping it takes down the interface the write needs, and a node
that may be a bridge is probed but not jumped. Both are checked only after the
write, from what `-f` reported.

### Do not enable the katapult deployer

It overwrites the bootloader region and is linked against the *currently
installed* bootloader's offset. A wrong guess bricks the board with no software
recovery — the failure mode is a DFU hunt, and on a toolhead that means opening
the hotend assembly.

### Do not "fix" `-dirty` in reported versions

Normal for makefile-patched types: Klipper stamps the version from git while the
patch is applied, so the tree is briefly dirty and
`v0.13.0-712-g6d43f8b3-dirty-...` is the correct output. It must not be
suppressed, because it must not read as out of date.

### Do not synthesize a sha into Cartographer's `CONFIG_VERSION`

Cartographer's fork patches Klipper's `buildcommands.py` to stamp
`CONFIG_VERSION` (a literal from the `.config`) instead of `build_version()`'s
git describe. The describe is still computed, just discarded — so `mcu_version`
carries no commit at all, and `CartographerHelper.running_sha()`
(`helpers/cartographer.py`) correctly returns `None`.

Since `read_config_version()` returns the string verbatim, appending the fork's
HEAD before `make` — `CARTOGRAPHER 6.2.0-gd34db33` — would work:
`device_info.KLIPPER`'s sha regex would match it and the whole existing
sha-comparison path would run unchanged. Rejected anyway, because the cost
lands on things that matter more than the convenience:

- A synthesized value in the saved `.config` differs from the vendor seed, so
  `profiles.status` reports `customised` permanently — destroying the one
  signal that means "the user edited this".
- It moves `config_sha256` on every commit of the fork, so `artifact_status`
  reports `CONFIG_CHANGED` forever.
- Avoiding both means injecting it outside the saved config, which makes our
  builds unreproducible by the vendor's own instructions.
- It does not even remove the need for the sha-less path: a board on the
  official prebuilt binary still reports a bare string, so `states.VERSION_ONLY`
  has to exist regardless. Synthesizing a sha would only move *our own* boards
  onto the good path, at that cost, for no boards we don't already control.

So the sha is gone, and putting one back costs more than it buys. A cartographer
is instead judged by comparing `CONFIG_VERSION` itself against what the built
`.config` carries (`profiles.stamped_version`), backed by our own flash record
the same way the sha path already is — see `states.VERSION_ONLY` and
`FlashLog.entry_for`'s version-based discard clause.

### Do not reintroduce per-port board tracking

Removed deliberately in `9ebbaef`. This is an updater, not an asset tracker —
which port a board sat on last time is not a fact worth persisting, and keeping
it invites writes addressed to a remembered port rather than a confirmed one.

### Do not rename `needs_ports_free`

`discovery.spec.Source.needs_ports_free` is a distinct question from
`flashers.spec.Flasher.needs_services_stopped` - one asks whether a discovery
pass needs the bus quiet, the other whether a write needs its device's
holders released - and the two must not be renamed to match each other. The
flasher side generalised to a per-type `stop_services` list in the
`stop_services` module; this one did not need the same treatment and is
unrelated to it.

### Do not rename `STATE_KLIPPER`

It means "running an application", not "running Klipper" — the bootloader
predicate in `discovery/spec.py` reads any non-Katapult firmware name as this
state, so a Cartographer sights as `STATE_KLIPPER`. That inversion is the point:
it stops every vendor fork being a case to handle.

The constant is what every flasher's `states` tuple matches on, so per the
`needs_services_stopped` precedent (it was `needs_klipper_stopped` until the
`stop_services` list landed with it) the rename lands with the thing that
makes it true, or not at all. The meaning is documented where it is defined.

### Do not revert `is_mcu` to a firmware-name allowlist

Inverted to a denylist on 2026-08-29: `is_klipper or is_katapult` refused
every board this tool didn't already know the firmware name of, which
blocked legitimate custom-firmware boards (a Raspberry Pi Pico was the
motivating case) from ever being tracked. `is_mcu` now denies a short list
of known USB-serial-bridge chip identifiers (`KNOWN_SERIAL_BRIDGE_NAMES` in
discovery/byid.py) instead - the actual thing it exists to protect against
(a Knomi's CH340 offered as if it were a trackable board). This matches the
`STATE_KLIPPER` decision above: any firmware name this tool doesn't
recognise is presumed to plausibly be a board, not refused for being
unfamiliar.

### Do not delete `src/updatefw.py` or 'mcu-updater.py'

they are the documented entry points.

### The USB topology collector is shared by discovery and diagnostics

USB sysfs collection lives in `discovery/usb.py` and is shared by topology,
by-id discovery, watcher support, and CAN adapter metadata. The standalone
`scripts/usb_topology.py` remains a human diagnostic CLI, while the package
collector supplies the reusable data path; the old split is no longer a reason
to defer topology or CAN support.

The standalone UI runs `fw.status` and the explicit `fw.canbus.scan` together
on refresh. Their results are stored independently, but the refresh itself is
single-flight: initial load, reconnect, event reactions and the toolbar all
share the same in-progress pair rather than starting overlapping scans. The
agent independently refuses a second concurrent CAN scan, protecting it from
multiple tabs and non-UI clients, and each flashtool query has a ten-second
deadline so an abandoned browser request cannot strand a subprocess.

### New firmware-specific code goes behind the helper seam

`helpers/` exists because of Cartographer. Its one oddity - a hand-maintained
`CONFIG_VERSION` literal with no commit in it - was squeezed into the build and
status paths as special cases, and it is still there, spread across files that
have no other reason to know that vendor's name. The seam was added so the next
such oddity would have somewhere to go that is not "inside whichever generic
path noticed it first".

So, going forward:

- **Providers are generic.** A provider answers questions about a *build
  system* - PlatformIO, CMake, kconfig+make. Nothing in `providers/` should
  name a vendor or a board.
- **Flashers are generic.** A flasher answers questions about a *transport* -
  flashtool over USB/CAN, a PlatformIO upload to a port (`platformio`), DFU,
  BOOTSEL mass-storage. `dfu` and `bootsel` are the shape to copy: they
  describe a mechanism, not a product.
- **Discovery may be firmware-specific, and legitimately is.** How a board
  announces itself is a property of its firmware, so `discovery/roadrunner.py`
  and `discovery/knomi_serial/` are in the right place. `byid` is generic.
  `canbus`, as built, is Klipper/Katapult-specific - that is a known
  inaccuracy of the current shape, not a licence to add more.
- **Everything else vendor-shaped goes in `helpers/`.** A one-off protocol, a
  provisioning step, a version string only one firmware stamps: a helper, named
  in config on the `[firmware ...]` family, reached through `helpers/spec.py`.

This is a rule about *new* code. Migrating what already exists - Cartographer's
version handling in particular - needs its own design and plan. The seam
answers a narrower question today than discovery and version reporting need,
so it likely has to widen before anything moves.

### Auto-provisioning is opt in, watcher-inline, and deployment-gated

Spec section 10, Ruling 14. The klippy extra provisions on `klippy:connect`,
which reaches only boards already configured in Klipper; the host's watcher is
the component that sees a board plugged in and configured nowhere.

`auto_provision: true` is per-family opt-in because a `[firmware]` section
should not write to hardware nobody mentioned. It is not sufficient authority
on its own: the deployment-wide hardware-write predicate that controls the
advertised maintenance methods also gates this unattended irreversible write,
and defaults closed at the provisioning function's boundary. Late adoption is
not gated because it is a registry write completing an operation the operator
already requested.

Provisioning runs inline on the watcher thread, with no job: it is a sub-second
helper call, and a job entry would appear in the panel for something nobody
asked for. A held operation lock is the one failure worth retrying because the
unchanged bus would not otherwise prompt another attempt. Deployment-policy
refusals and non-busy updater errors are not retries. A handler retry does not
re-emit the `bus` event because its payload is identical.

Within one watcher sweep, a serial reaches the provisioning write path at most
once, even if multiple opted-in families claim it. A failed or busy attempt is
also spent for that sweep; the next poll is the retry boundary.

### Do not give `Confidence` a fourth degree of certainty

Three tones and a tri-state `safe_to_write`, built the way `states.py` is. A
"probably" bucket is one more thing for two call sites to disagree about.

`safe_to_write` is never `True` on absent evidence, for the reason
`DeviceStatus.needs_flash` already enforces: absence of evidence is not
evidence.

### Do not derive `tone` from `needs_flash`

`tone` is `ok` | `warn` | `problem`: how bad the state is for the printer. It
was `needs_flash` coloured in (`ok` | `unknown` | `attention`) until
2026-10-02, which made "wants a flash" the loudest thing on the panel and an
offline toolhead a quiet grey. The two are separate questions now, with a
table each in `states.py` - `_NEEDS_FLASH` drives every button and the bulk
flash filter and did not change; `_DEVICE_TONE` only picks a colour.

Two things here look wrong and are not:

- **A bench with nothing plugged in is a wall of red.** `offline` is a
  `problem` on purpose. A board the printer cannot reach is the worst thing
  this panel can report, and on a test host that is the validation.
- **`unexpected_image` is amber, though it wants a flash.** A digest mismatch
  says the bytes differ, not how far: a rebuild nobody flashed and a different
  firmware altogether are the same measurement, and telling them apart is not
  this tool's job - see the next entry.

### Do not detect a board running the wrong firmware family

A type declared `klipper` whose board answers as Cartographer is not this
tool's to catch. Whether the firmware on a board is one the printer can drive
is Klipper's question, and the firmware's own klippy extras'; this tool
compares the versions, commits and digests of the family it was told to expect
and reports what it finds. Such a board shows as `source_changed` or
`unexpected_image`, amber, and that stands.

So: no family comparison in `verdict.decide`, no red reason for it, and no
per-family "this version string is not mine" hook. It was written up as a
NEEDS DESIGN item for a day (2026-10-02) and withdrawn.

### Config keys borrow the upstream tool's own vocabulary

When a key names a concept some external tool already owns, spell it that
tool's way rather than inventing a house word for it. `cmake_target:` names
what `add_executable()` creates and what `make <target>` / `cmake --build
--target <name>` address; an earlier draft called it `variant:`, which was
wrong twice — it is not CMake's word, and CMake Tools already uses "variant"
for the *build type* (Debug, Release, MinSizeRel), so a user would reasonably
have put `Release` in it. `platformio_env:` follows the same rule: `env` is
what `platformio.ini` calls the section, and the `platformio_` prefix says
which module reads it.

The user reading the key has the upstream tool's documentation open, not ours.
A house synonym means they have to learn a mapping, and a synonym that
*collides* with a real upstream term means they learn the wrong one first.

Namespace it when the bare word is already loaded here. `cmake_target:` rather
than `target:`, because `BuildTarget`, `FlashTarget` and the `targets[]` wire
shape are three different things a bare `target:` would sit ambiguously
beside. The prefix also says which vocabulary the word belongs to, which is
the point.

A key read by one seam module is spelled `<seam module>_<param>`:
`platformio_env`, `cmake_target`, `kconfig_make_profile`,
`knomi_serial_device_map`. The param keeps the upstream word; the prefix says
which builder or helper reads it. Keys every type has (`firmware`, `chipset`,
`serials`, `canbus_uuids`, `stop_services`) and keys every family can have
(`source`, `builder`, `helper`, `flashers`, `submodules`) stay unprefixed, and
per-family kconfig keys keep their family prefix (`klipper_extra_args`). An
old spelling is refused with the new one named, never read under both.

### Do not spell the stop-list key `managed_services:`

The backlog once sketched `managed_services:`, borrowed from Moonraker's
`[update_manager] managed_services:` next door in the same file. Rejected when
the list actually landed, for two reasons.

It drops the false cognate: Moonraker's key accepts only a restricted
vocabulary (the section's own name, `klipper`, or `moonraker`), while ours
takes arbitrary systemd unit names - two files, open in the same Mainsail
editor, using the same word for different rules is the kind of thing a user
copies from one into the other and gets a silent refusal or a silent no-op.

And `stop_services:` is imperative rather than declarative: *stop these*
reads as an instruction, and instructions replace - which is what makes
`stop_services.py`'s override-never-merges resolution rule self-evident
instead of a rule to memorise. A declarative name invites the merge the
design specifically rejects.

### Do not widen sudoers for an arbitrary `stop_services` unit

`scripts/sudoers.d-mcu-updater` grants NOPASSWD for exactly three commands on
the literal unit `klipper` - "three exact commands for one unit, no
wildcards," deliberately. A `stop_services` list can name any unit, and
`install.sh` does not go editing that file to widen it for one.

A unit missing from sudoers (systemd backend) or `moonraker.asvc` (moonraker
backend) hard-fails instead: `service.services_stopped` verifies every stop
and raises `ServiceControlError`, naming the exact sudoers lines to add,
before any write happens. This is deliberately not best-effort the way
`service.paused()` is - a firmware write racing a service that still holds
the port is not a clean failure, it is a corrupted flash. Widening the
allowlist for a third-party unit (a display's own watcher, say) is that
project's own installer's job, the same way `knomi_serial`'s would be -
not ours to do on their behalf, and not `install.sh`'s to guess at.

### Do not serve the standalone UI from inside the agent's git checkout

`~/mcu-updater-ui` (`UI_PATH`), never `~/mcu-updater/ui/dist`. Moonraker's
`type: web` update manager (`net_deploy.py`, `_validate_release_info`) refuses
a `path` inside a git repository — the install is marked invalid and never
updates. See [docs/standalone-ui.md](standalone-ui.md).

### Do not move the standalone UI under `~/printer_data/mcu-updater/`

It would technically work — Moonraker does not forbid it — but
`_extract_release()` `rmtree()`s a `type: web` path before every update, and
one directory up from there is `.updater.state`, the flash-recovery journal.
A Moonraker-managed directory that gets wiped on a schedule has no business
sharing a parent with state that must survive every update. `UI_PATH`
defaults to `~/mcu-updater-ui`, a sibling of `~/mcu-updater` itself, matching
what `~/mainsail` and `~/fluidd` already do.

### Do not edit Mainsail's own nginx site file to add the standalone UI as a subpath

nginx has no Caddy-style `import` that lets one server block inject a
`location` into another from the outside. The only way to run the standalone
UI as a Mainsail subpath is hand-editing the file KIAUH/mainsail-config owns
and rewrites on update — fragile, and not something `install.sh` does on a
user's behalf. The supported path is the UI's own nginx site on its own port
or FQDN (`scripts/nginx.sites-available-mcu-updater`); an iframe embed
(planned) is the supported way to fold it back into Mainsail visually.

### Do not move the cancellation boundary

It stays *between* targets, in `flashers/batch.py`. Cancellation is never
checked inside a single write, because half an image is a brick.

### Do not revert Kconfig bools to a bare checkbox

Tried, reversed on 2026-08-29. A bare `<input type="checkbox">` was meant to
read as menuconfig's `[*]` symbol rather than a preference toggle, but the
standalone UI is not menuconfig - visual consistency with the rest of the
panel's `.switch` toggles won. Tristate nodes are unaffected: they render
through a `<select>` (y/n/m), not a checkbox, so no third state is lost by
this.

## Conclusions that close an avenue

### Historical Mainsail-fork decisions

The former fork and its release channel are retired. This historical decision
is superseded; the supported client is the standalone UI documented in
`docs/mainsail-fork.md`.

### One walk over `[type]` sections

`typelist.py` is the only code that decides which builder owns a `[type]`
section. `Registry.load`, `pio.load` and `cmake.load` are views that filter its
list by builder, until their callers read the list directly. Three private
walks were how a Roadrunner type existed for the agent and not for the CLI. A
new reader of type sections reads the list; it does not open the file.

`Registry`'s `declared_*` methods (`declared_type_names`,
`find_declared_types_for_serial`, and friends) still call `sections.read`
directly - deliberately, since they answer "what's in the file, whoever builds
it", the one place ownership does not apply. That walk names sections; it
never decides who builds them.

`typelist.read` never raises and `typelist.validate` is strict. Anything that
answers a question about one name (`providers.selection`) uses the lenient
half, so one malformed section cannot break another type. `validate` is also
where a rule about the list as a whole lives - an identifier two types both
track (see "One identifier, one type").

### Presence comes from the inventory

`inventory.py` joins the declared identities from the one type list with one
injected sweep. A status path, the CLI or anything else that asks "is this
board plugged in" reads a row; it does not scan and match on its own. The rule
is exact serial, exactly one sighting. The by-id chipset segment is not a
filter: it is the firmware's choice of name, not the board's identity.

### A family declares its flashers and its helper

`flashers:` is required on every `[firmware ...]` section. Neither it nor
`helper:` is inferred: an inferred flasher list is the chipset-and-state guess
the one-pipeline design removes. The known names are static tuples in
`firmware.py` held equal to the registries by tests, so `typelist` never
imports hardware code.

The two keys are refused in different places, on purpose. A missing or
misspelt `flashers:` is refused when the config loads, which `fw.status`
reaches too - so a printer upgrading past this shows a config error naming the
line to edit instead of a panel, and the hand edit is the migration. A
misspelt `helper:` raises from `helpers.for_name`, where a capability is
actually asked for. That difference is the asymmetry it looks like: `flashers:`
is required of every section, so a config missing it cannot flash anything,
while `helper:` is optional and a typo in it should cost one family rather
than every row in the panel.

A `[type]` whose `firmware:` names no declared family is refused at load too,
for every builder (`typelist.validate`), and `fw.status` answers
`config_corrupt` naming the fix. Confirmed as intended on 2026-10-01: it is not
to be softened into one degraded row.

### A family's list picks the flasher

`flashers.select` walks the family's `flashers:` list and takes the first
flasher whose `supports(device, helper)` says yes. There is no global
chipset-and-state table: the former global selector made an RP2040 reach exactly
one flasher whatever it ran. `helper_bootsel` is folded into `bootsel` because a flasher
describes a mechanism, and "ask the firmware to enter BOOTSEL first" is a step
of that mechanism the helper supplies, not a second product-named flasher.
`needs_services_stopped` can therefore differ per target, and a target's own
value wins over its flasher's. Do not turn it back into a class-only
attribute: a board already in BOOTSEL would then stop Klipper for nothing, or a
helper-requested one would write under a running Klipper.

### Do not infer builder/flasher compatibility from the staged filename

The family's `flashers:` list is configuration-authoritative. An artifact's
extension can provide positive evidence for a mechanism - a staged UF2 is what
BOOTSEL copies - but it cannot prove that another mechanism is incompatible.
A `.bin` does not reveal whether it contains an application, a Katapult image,
or something with a vendor-specific layout, and a filename is not an image
contract.

Do not add a builder-to-flasher compatibility matrix or reject a family from
extensions alone. The configured flasher and its runtime requirements remain
the authority; an administrator who pairs them is asserting knowledge the
updater cannot derive from arbitrary firmware bytes. Add a validation rule only
when a builder or image format supplies actual machine-readable evidence, not
because today's known trees happen to use different suffixes.

Resolved without a matrix (2026-09-24): a builder now reports what it staged
*by kind* - `bin`, `uf2`, `pio_env` - and each flasher declares the kinds it
`accepts`. That is the machine-readable evidence the paragraph above asks for:
the builder says which file it made, not a filename guessed at by selection.
Selection hands a flasher the first staged file of a kind it takes, and a
family whose builder staged nothing its flashers take is refused with the
missing kind. It still does not judge what is *inside* a file: a `.bin`
flashtool is handed is trusted to be an application, exactly as before. Do
not grow `accepts` into a content check.

### A device nothing can write is a failure, not an abort

Spec §8 step 1. `flashers.select_each` turns a `NoFlasherError` into a
`failures[]` entry with `"flasher": null`, and `write_all` reports it with the
writes that failed. A single-device RPC raises instead, before a job exists.
First install asks the type's install family the same question - its
bootloader family, or its application family when it has none - and keeps its
`unsupported_chipset` refusal, naming that family's `flashers:` line. The
serial `fw.flash` job collects its write's exception (`write_all(errors=...)`)
and re-raises it, because the job's error code was already on the wire.

### One device, one write

Two entries can be one physical device: a configured `/dev/ttyACM8` beside a
board whose by-id link points at it, two types whose helpers list the same
section, a hand-made link or udev rule. A batch that wrote each in turn left
the device with whichever image came last, and reported two successes.

`flashers.batch.write_all` refuses every target that shares its resolved node
with a different entry (`refuse_shared`). Each becomes a `failures[]` entry
naming the others and the node; the rest of the batch is written. Four things
about that are deliberate:

- **All of them are refused, not all but one.** Nothing knows which entry is
  right, and writing the first is the same bug with a different winner. It is
  the rule `name_tracked` already follows for a board two types claim.
- **In the batch, not in selection.** Every caller selects each identity kind
  on its own and joins the lists (see "One selection per identity"), so a board
  and a PlatformIO device for one node never meet inside `select_each`.
- **The path is the lister's, the resolving is selection's.** Whoever lists a
  device hands over where it found it (`Device.path`, any spelling); `select`
  follows the links onto `FlashTarget.resolved_path`. No flasher's `target()`
  sets it. A selection that leaves the path off is silently unprotected, which
  is why each one has a "reaches the batch with where it is" test - add one
  with any new selection.
- **This is not per-port tracking.** The node is resolved for one batch,
  compared and dropped. It is not on the wire and not in the ledger, so nothing
  can address a later write to a remembered port.

An entry is its `(type, id)`: the same one listed twice is a repeat, not a
conflict, and is left alone.

What it does not cover: a CAN board has no node, so nothing is compared for
one - a uuid two types claim is refused when the config loads instead (see "One
identifier, one type"). An `fw.flash` that names one device has nothing to collide
with and writes the entry it was given - but `fw.flash` on a whole PlatformIO
type is a batch of that type's devices, and refuses like any other. The
`platformio` flasher asks its devices where they are again once the ports are
free, so what is compared is where each was listed, not where the write lands.
And `fw.status` does not flag the conflict - the panel shows both rows as
writable until a batch refuses them.

With what ships today this is a backstop. The case that prompted it - a
board's by-id link and a `knomi_serial` section's `/dev/ttyUSB0` naming one
port - is already refused by that firmware's own Klipper extra. It matters for
a firmware that finds its devices the same way and does not check. Do not grow
it - a status flag, a per-device `fw.flash` check - until one exists.

### One identifier, one type

A serial or CAN uuid listed under two `[type]` sections is a config error:
`typelist.validate` refuses the file (`config_corrupt`, `data.shared` naming
each identifier and every type that lists it), so every strict load and every
save stops on it. It used to load, and a batch wrote that board once per type.

- **Only a hand edit gets there.** `tracking.add_serial` and the uuid add
  already refuse an identifier another type holds; there is no UI or CLI path
  to a duplicate. So there is nothing to disambiguate and no "which did you
  mean" prompt - `ambiguous_serial` and `ambiguous_uuid` are still raised by
  `Registry.resolve_*`, but a loaded file can no longer reach them.
- **It is a whole-file refusal, like any other strict rule here.** The panel
  shows the config error rather than the boards, and the message lists every
  duplicate at once so one edit fixes it.
- **Serials and uuids are compared within their own key.** They are separate
  identities (see `canbus_uuids`); the same text under each is two devices.
  Compared as written, the way every other lookup matches them.
- **The lenient half still sees the duplicate.** `typelist.read` never raises,
  so a scan built on it (`fw.bootsel.scan`) still answers on a file the strict
  load is refusing, and `name_tracked` names no owner for that device. That
  rule is not only for broken files: two different serials can derive to one
  DFU serial in a config that is valid.

### The batch loop is the only writer of the flash ledger

Ruling 12. `Flasher.record` describes what was written; `flashers.batch.
write_all` files it, right after the write and before `settled`, the service
restart, or a later device's failure. Four writers each carried their own
dry-run guard and their own idea of which sidecar schema to read, and the
CMake one filed after the batch returned — so a failed service restart lost
the record of a copy that had already landed.

A flasher still reads its own builder's sidecar, because the two schemas in
this tree spell the tree commit differently (`fw_sha`, `sha`) and the flasher
that wrote the image is the one side that knows which it is reading. What a
flasher no longer decides is whether the run was a rehearsal, where the ledger
lives, or whether losing it is worth failing a good write over.

### Device info is read through the family's helper

What a board is running - its commit, whether it was dirty, its image digest -
is read by the handler its family's helper supplies (`helpers.DeviceInfoReader`,
`helpers.ImageReporter`), and by `device_info.KLIPPER` for a family with none.
There used to be a sha regex in `status.py` for boards and another in `pio.py`
for screens, and a Roadrunner's describe went through whichever the caller
reached for. One reader per firmware means one answer per board. Cartographer
has a helper for exactly one reason: to say its version has no sha, rather
than leave that to a regex that happens not to match. A Roadrunner reports the
same device info on usbserial, i2c and uart; a field firmware does not report
is absence, never mismatch, whatever the transport.

### A digest match is the end of the question

`verdict.decide` checks the board's reported image digest before it looks at
any version string, and the check is decisive in both directions. A mismatch is
`unexpected_image`; a match is up to date, and neither a version that reads as
older, nor a dirty tree, nor this tool's own flash record can overturn it.

The tempting extra caution - "the digest matches, but our record says we last
wrote a different binary, so call it `artifact_changed`" - is wrong, and
`artifact_changed`'s own definition says why. It exists because a *commit*
match is a weak proxy: same commit, edited makefile patch, different bytes. The
record is what makes that case visible. A digest match is not a proxy for
anything; it is the running bytes measured against the bytes on disk, and the
sidecar computes `bin_sha256` and the digest fields from the same file in the
same write, so they cannot disagree about which image they describe. Letting
the weaker witness overrule the stronger one would report "newer build
available" for a board provably holding the newest build - and send someone to
reflash it mid-print.

That only holds while both sides digest the same span. A board digests its
linked image; a UF2 pads its last block past the end of it and does not say
where the image stops. So the sidecar takes the image's length from the raw
`.bin` the same build staged, once that `.bin` is shown to be the container's
own leading bytes (`uf2._linked_length`), and digests the container over that
length. Recorded over the padded extent instead, a Roadrunner running exactly
the staged build read as `unexpected_image` (2026-10-01: a 30004-byte image
against a 30208-byte record). Without a `.bin` the padded extent is still what
gets recorded - right for an image that ends on a block boundary, and a false
`unexpected_image` for one that does not. Do not "fix" that by rounding the
board's length up, or by stripping trailing zeros off the container: an image
can end in zeros.

The same reasoning puts the digest ahead of `device_dirty`, which is
`needs_flash: null`, "cannot be shown current". The digest shows it current.
The unrecoverable-tree worry behind `device_dirty` is real, but it is a fact
about the artifact and is already reported there as `built_dirty`; carrying it
on the device axis as well double-counts one doubt as two.

### Trackability owns identity durability, not registry uniqueness

Spec section 11, Ruling 13. A firmware helper's optional `Trackable` capability
judges one serial string: whether it is a durable identity and, if not, the
operator-facing reason and a machine-readable remedy. It performs no I/O and
receives no paths or registry. A helper without the capability makes every
serial trackable.

`tracking.add_serial` understands the `provision` remedy: when the same helper
also offers `Provisioner` and caller policy permits the irreversible write, it
provisions under the op lock and tracks what came back. A missing provisioner,
withheld write, or unknown remedy is a refusal carrying the helper's reason; an
unknown token is never silently treated as trackable. Registry uniqueness stays
in `tracking.py` because "already tracked under another type" is one shared fact
about the registry, not firmware knowledge. Helpers are not passed `Paths` or
taught to read the registry to answer trackability.

The refusal remains `UnprovisionedSerialError`, with wire code
`serial_unprovisioned` since the version-5 rename (was
`roadrunner_unprovisioned`; see "Codes renamed in version 5" in
`docs/agent-api.md`). Only the message now comes from the helper. A held lock
still refuses rather than waits: the
write is irreversible, and a caller queued behind a flash would perform it at
a moment nobody chose.

### The provisioning gate lives on the branch, not the method

`fw.serial.add` performs the same irreversible hardware write
`fw.identity.provision` does whenever the type it is asked to track under
has an unprovisioned board and a family that can provision it - reached from
ordinary tracking rather than the dedicated maintenance call. Left alone,
that write would sit in the ungated `METHODS` table: a read-only agent, or
one with `enable_flashing` off, already cannot reach `fw.identity.provision`
for exactly this reason, and would otherwise reach the identical write through
`fw.serial.add` regardless.

`fw.serial.add` is not moved into `HARDWARE_METHODS`, and is not itself
withheld: every other outcome it can produce - tracking a serial that needs no
provisioning, refusing one already tracked elsewhere - has nothing to do with
hardware and must keep working under any deployment. Instead
`tracking.add_serial` takes a `may_provision` keyword the caller answers for
itself, and the agent passes `_hardware_writes_allowed()` - the same
expression `available_methods` already uses to decide whether
`HARDWARE_METHODS` is advertised, shared rather than re-derived so the two
cannot drift. Withheld, the write refuses with the same generic code,
`serial_unprovisioned`, exactly as a family with no provisioner would -
not a new code for what is, from the caller's side, the same "I can't do
that here" answer. The CLI passes no such gate and provisions unconditionally
by default: `enable_flashing` is documented as an agent-only safety gate the
CLI has always ignored (`Settings.enable_flashing`), and grepping `cli.py`
confirms it never consults it anywhere today.

### First install is gated by flashers

Setting up a bare board is a question for the install family's `flashers:`
list, not for the builder or a chipset prefix: `flashers.first_install` walks
that list and takes the first `CandidateScanner` whose `supports()` takes a
bare device of the type's `chipset`. A new mechanism is one capability on
its flasher module, and the callers ask for capabilities
(`candidate_scanner`, `first_writer`) rather than naming a flasher.

That it would need "no change to the agent, the wire, or the wizard" was the
aim and did not survive the first mechanism that was not a boot ROM. The
`platformio` flasher sets a new device up with the same upload that updates a
configured one, and three things the ROM path takes for granted are false for
it: Klipper has to stop, no board comes back under a serial to adopt, and its
candidates are ports that configured devices also sit on. So there is a second
capability, `FirstWriter`, and `fw.add_mcu.start` hands a flasher that has it
to `_add_by_write` - an ordinary one-device `write_all` behind the print gate -
instead of the ROM write and its wait. That is one branch on a capability, not
on a builder, and it is the whole of the difference; do not fold the two paths
together to remove it, and do not grow a third without a third capability.

Configured ports are gathered from Klipper only for a `FirstWriter`'s scan
(`_scan`). A ROM scan names its finds by serial and has no use for the list,
and must not be made to wait on Klipper for it.

A PlatformIO candidate is a USB serial port whose ids the type's board
manifest declares (`build.hwids`), read through `pio project config` at scan
time. Not cached, and never from `fw.status`: `first_install` runs on every
poll and stays pure, so a row can say a type is scannable when its manifest
declares nothing - the scan then says `unfiltered`, and an unfiltered scan is
never ready. Declared ids that match nothing are `none`, not a fall back to
every port: a manifest that is wrong should be corrected, not routed around.

Identification lives in the scanner, not in a caller: it is handed the type
list's tracked boards, because deriving a ROM id from a running serial is
flasher knowledge, and no generic path should carry it.

The wait after the write is keyed on the USB port the scan saw, never on the
by-id chipset segment - the same rule "Presence comes from the inventory"
(above) gives for tracking. It falls back to any new board, with a warning,
only when the scan cannot trace a port.

Staged vs just-built is two right answers for two callers, not one to
reconcile: `fw.add_mcu.start` writes a build made earlier, so it reads
`providers.staged`. The CLI's `add-mcu` builds first and writes the files it
just made, which is why `flash_initial_bootloader` rejects `providers.staged`.
Neither is to be "fixed" to match the other.

Choosing one of several devices is the scan's to offer, not a caller's to
know about: a scan that can be aimed names the device key to choose by
(`CandidateScan.pick`), `fw.add_mcu.start` matches its `pick` argument against
that key, and the wizard shows a chooser for any not-ready scan that declares
one. The wizard's DFU pick-a-serial (`dfu_serial`, keyed on the flasher's
name) predates this and is kept as it is - it is the one flasher-specific
branch in a caller, it works, and moving it onto `pick` is a wire change with
nothing to show for it.

A PlatformIO first install ends by *saying* which port and id to put in
`printer.cfg`, and stops there. Building, flashing and setting a device up
read `printer.cfg` and never write it: that file is the user's and Klipper's,
and the day-to-day tool that holds the flash lock is not also the thing that
edits the config Klipper boots from. Do not add "adopt it for me" to close the
loop. (`install.sh` is a different question - a one-time, interactive setup
step may yet offer to; nothing in the agent or the CLI's operations does.)

### One selection per identity, every builder

A fleet flash's selection is one list per kind of identity a type can declare -
a by-id `serials:` entry, a `canbus_uuids:` entry, a cmake type's `serials:` -
and the callers concatenate them. Adding a builder adds a selection beside the
others; it never adds a branch to a caller, and it never adds a refusal saying
this operation does not serve that builder. `type_not_bulk_flashable` and the
CLI's `-t`-only CMake refusal were both honest while the selection did not
exist, and both became the only remaining way to leave a board behind once it
did.

The verdict behind each selection is the verdict the panel shows.
`_cmake_devices` is the one judgement both read, which makes "the panel says
this board is behind" and "the fleet flash writes this board" the same claim.

Whether a host has any types at all is `providers.Install.empty`, not a list of
section maps at the call site. The list was `registry` and `platformio`, and it
told a Roadrunner-only host it had nothing configured.

### Identity is a helper capability, not a discovery source

`discovery`'s sources — `byid`, `dfu`, `bootsel`, the knomi listen pass, the
knomi watcher map — all answer the same question: *which of these sightings do
I trust?* They exist because a board can be seen twice, differently, and
something has to rank the answers. Every one of them is about an identity the
host can already read off the bus.

A KNOMI screen has no such identity. The CH340K in front of it reports no USB
serial at all, so `/dev/serial/by-id` has nothing to say and neither does
anything else the host can do on its own. The only stable name the screen has
is one its *firmware* knows and will state if asked — which makes "what is this
thing" a question about the firmware, not about the host, and therefore a
`helpers.Identifier` rather than a `discovery.Source`.

Both seams stay, and each has its own caller. The identifier answers at write
time too: the `platformio` flasher asks it with `ask=True` inside the stop,
and never runs `confirm()`. `confirm()` ranks sightings for boards.

The capability carries `ask` as a required keyword because the two sources cost
three orders of magnitude apart — reading `devices.json` versus opening every
free serial port for six seconds — and only the caller knows whether it has
stopped the services holding those ports. `fw.status`'s `targets[]` row no
longer calls this at all: a device's listing comes from the klippy module's
own printer objects (`DeviceLister.device_from_klipper`), which is read-only
and costs no port, so there is nothing left for a status poll to `identify()`
for. The CLI, choosing what to flash inside `_ports_free`, passes False first
and True only when the map is empty, because the write asks again anyway. For
knomi_serial, True means the listen is the answer: the map is used only when
the listen cannot run, and a device the listen did not hear is not reported
with a remembered port. There is no default, so that cost cannot be acquired
by omission.

One consequence worth stating: `providers.pio` no longer re-exports
`read_device_map`, `discover` or `device_map_path`. A provider is handed its
configuration and builds from it; going looking for devices was never its job,
and the shim that made it look like it was is gone.

### The PlatformIO flasher is `platformio`, not `esptool`

It runs `pio run -t upload` for any PlatformIO env and does not implement
esptool; PlatformIO runs esptool underneath for an ESP32, and would run
something else for another target. The name `esptool` stays free for a real
ESP32 image flasher, one that writes an image without PlatformIO - nothing
needs one yet. The old name was dropped without an alias because the
`flashers:` key had not reached `main`.

Its kind is `KIND_PORT`, and its `detail` names an env and a port, not a
display or a screen. That vocabulary no longer survives on the wire either
(`displays`, `screens`, `display_flash` are all gone as of `API_VERSION` 5 -
see "Screen and display are firmware words" below). The flash log's keys were
not wire, so they moved here, to `hwid:<id>`. There is no migration from the
old `display:<id>` keys: one shipped briefly on `develop` and was dropped
(2026-09-28) once every host running the agent had reflashed its screens, and
nobody else is known to run it. A log that still holds a `display:` key just
reports that screen's image as unknown until its next flash.

### Screen and display are firmware words

Only `helpers/knomi_serial.py` and `discovery/knomi_serial/` may use "screen"
or "display" for a device; everywhere else - the wire, the core seams, every
other helper - the word is "device". `tests/test_vocabulary.py` enforces it,
with a line-by-line allowlist for the other meanings the words have - a
menuconfig "screen", a CSS `display: none`. Why: the wire grew a second
vocabulary once - `displays`, `screens`, `display_flash` alongside `targets`,
`devices`, `flash` - and every consumer of the API paid for carrying both
until version 5 removed the first set outright. One vocabulary, enforced,
costs a test; two vocabularies cost every reader forever.

### `extras` is a list the UI renders blind

A seam that knows a fact worth showing on a `targets[]` row returns an
`Extra` (`{seam, name, key, label, value}`); the row collects them and the UI
renders `label value`, never branching on `key`. Why: a new builder, flasher
or helper should not need a UI release to show one field - the per-builder
`extra` bag this replaced grew one TypeScript type per builder, which is
exactly the branching a uniform list exists to remove. Reversing it means
putting the branch back in the UI, and relearning why that was the wrong
place for it.

### Identity writes route by claim, not by name

`fw.identity.provision`/`.clear` name no family - every registered helper
with the provisioning capability is asked whether the serial is its identity
and in which state, and the one that claims it takes the call. None, or more
than one, refuses `not_provisionable` rather than guessing. Why: the board is
untracked at the point this runs, so there is no family to name, and picking
one claimant over another ahead of an irreversible write is not a call this
tool gets to make on a caller's behalf. Reversing it - routing by a `family`
param instead - would need the caller to already know which firmware a board
that has, by definition, no durable identity yet is running.

### The identity lock is process-local, and stays that way

`fw.identity.provision`, `fw.identity.clear` and `fw.serial.add` refuse each
other with `busy` while one is running (`_identity_change` in
`agent/methods/status.py`), so a serial cannot become tracked between an
identity write's untracked check and the write itself. The lock is a
`threading.Lock`: it covers the agent's RPC pool and nothing else.

The known gap is the CLI. A `provision` or `add` run from a shell while the
agent handles the other call is a second process, and can still land in that
window - leaving the registry naming a serial the board no longer has.
Accepted, not pending: both commands have to start within the same moment, on
the same board, from two different front ends, and the result is a stale
registry entry an untrack fixes, not a bad write.

Do not close it by taking the operation lock in `fw.serial.add`. That lock is
held by every build and flash, so tracking would be refused for the length of
any job, and `tracking.add_serial`'s own provisioning branch takes it again
underneath and would refuse itself. A second untracked check inside the write's
lock only narrows the window, and makes the first check's mutation guards
redundant. And do not make the lock wait instead of refuse: a queued add tracks
the old serial the moment a clear finishes, which is the outcome the lock
exists to prevent.

### One loop per operation, and handlers for everything else

Ten changes, one rule: a caller never branches on which firmware, which
builder or which flasher it is holding. The branch becomes a capability
somebody registered by hand.

What that looks like in practice. `fw.status` joins one inventory against one
type list and produces one verdict per device, and a firmware with an odd
version string answers through a `DeviceInfoReader` rather than being special-
cased in the join. `fw.flash_all` walks every provider's boards through one
selection, and a family that needs a particular tool says so in `flashers:`
rather than being routed by a name comparison. A board that has to be talked
into its bootloader first has a `BootselRequester`; a screen whose hardware
carries no name has an `Identifier`; a board that needs an identity written to
it before it can be tracked has a `Provisioner`. `update-all` is build-all then
flash-all, over the same lists, for every provider there is.

The cost is real and worth stating. There are now four capability Protocols and
a registry of helpers, where before there were `if` statements - more
indirection to read through, and a new firmware means writing a module and
adding two lines to two registries rather than one branch in one function.
That trade was taken because the branches did not stay in one function: the
same "is this a display?" question was being asked in `status.py`, `flash.py`,
`bulk.py` and `cli.py`, and the four answers drifted. A Roadrunner tracked in
the UI and invisible to the CLI was that drift, reported as a bug.

Configuration never chooses which Python module gets imported. Every helper is
named in `helpers.registry.HELPERS` and every flasher in the flashers registry,
by hand, because a helper can stop services and write firmware. A misspelt
`flashers:` refuses the config when it loads, naming the known values; a
misspelt `helper:` resolves lazily when that family's capability is asked for,
so it costs one family rather than the whole panel. Both refuse rather than
falling back.

### The config is one snapshot per file, keyed on stat

`mcu-updater.cfg` is parsed once per process and reused by every loader until
its `(st_dev, st_ino, st_size, st_mtime_ns, st_ctime_ns)` changes
(`cfgsnapshot.py`). One `fw.status` poll used to parse it 46 times. Every
reader still opens the file, because the key comes from `fstat` on the handle
the text is read from, never from `os.stat(path)`: on Windows, Python 3.12+
reports the change time as `st_ctime`, and a path's can trail the handle's.

A parse is kept only if its read began more than 2 s after the file's mtime -
git's racy-clean rule. A rewrite in place, at the same size, inside one mtime
tick keeps every field of the key, and nano rewrites in place and ext4 reuses
the inode `os.replace` frees; any read that could have raced such a rewrite
began inside that tick, so it is never kept. The key is taken from the handle
before the read and after it, and a parse whose key moved is not kept: `cp -p`
or `rsync --inplace -t` landing mid-read puts the old mtime back, but not the
ctime. Writers (`Registry.mutate`,
`settings.mutate`, `seed`) never read the snapshot - they parse under their
lock, so the lost-update guarantee does not rest on the window - and drop it
after `os.replace`, as belt and braces. The shared parse is frozen: an edit
through a `Registry.load` raises rather than changing every reader's view.

The accepted gap is narrow on Linux: `utime` itself moves ctime, so restoring
an mtime changes the key. What is left is two same-size, mtime-restoring
rewrites inside one ctime tick (a few ms), the first after a read has already
been kept. On Windows `st_ctime` is creation time, so any same-size in-place
rewrite with its mtime restored goes unseen until the next real change - not a
host this runs on. Writers are unaffected either way.

Do not replace this with inotify. It is not stdlib, it needs a thread, and an
event still leaves a gap between the write and the read that the stat check
has to cover anyway.
