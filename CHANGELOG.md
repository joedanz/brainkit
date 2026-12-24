# Changelog

All notable changes to this project are documented here.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

While brainkit is pre-1.0, minor versions may contain breaking changes. Anything
that changes a vault layout, a `_meta` schema, or a permission rule will say so
explicitly under **Changed**, with what to do about it.

## [Unreleased]

### Fixed

- **Agent backups survive more than 10 vanished files.** `hermes backup` lists
  the first 10 files it could not add, then prints `... and N more`.
  `backup-agents.sh` read that line as a real error, so a night with 11 or more
  vanished files failed and its archive was never copied out. The line is now
  accepted when every listed file is missing (ENOENT), and the log says the
  list was cut short, because the files past the cut can't be checked.
  Reinstall with `install -m 755
  /opt/brainkit/deploy/agents-box/backup-agents.sh
  /usr/local/sbin/backup-agents.sh` — upgrades do not refresh it.

## [0.9.2] - 2026-10-30

### Fixed

- `.brain/` (a vault's local search index) can no longer enter a vault's git history.
  The cycle and the agents' `vault-sync` now exclude it by name instead of trusting
  `.gitignore`, and untrack it if it was ever committed. After a hard reboot left the
  vaults' `.gitignore` files empty, both sides committed the 118 MB index every run:
  the brain disk filled and every agent sync failed.
- A manifest rewrite that is cut short (for example on a full disk) now leaves the old
  manifest whole. It is written to a temp file and renamed into place.

## [0.9.1] - 2026-10-30

### Fixed

- The agents image builds on hermes v0.22 again. From v0.22 the hermes base image
  bundles its own Node, and npm's global prefix moved there, off `PATH`, so the
  `m365` CLI install failed the build with exit 127. The Dockerfile now installs it
  with `--prefix /usr/local`, which works on every base image.

## [0.9.0] - 2026-10-06

### Added

- **Connect your brain in Claude on the web and on your phone.** `brain mcp --http`
  serves one person's brain over HTTPS, `brain mcp-router` gives a company one address
  and sends each person to their own brain, and a new `brain_capture` tool saves a note
  into the person's Inbox. Sign-in is handled by an identity edge in front (Cloudflare
  Access is documented); brainkit only checks the signed identity it attaches. Saved
  notes wait in a per-person spool, and `brain cycle --spool-root DIR` files them into
  the Inbox. It needs the optional extra `brainkit[remote]`; nothing changes for a
  deployment that doesn't use it. See [Remote Access](https://brainkit-docs.vercel.app/guides/remote-access).

### Fixed

- `brain-liveness.sh` no longer reports systemd template units (such as
  `brain-mcp@.service`) as down, and now checks their running instances. Its
  `HEALTHCHECK_URL` error message no longer breaks the script under macOS's `sh`.

## [0.8.0] - 2026-10-05

### Added

- **A weekly digest of what changed.** Once a week, each person's agent gets
  `People/<id>/Inbox/weekly-digest.md`: a short summary of what changed in the
  notes that person can read during the previous Monday to Sunday. Facts that
  started or ended come first, then new, edited, removed and renamed notes,
  grouped by space and capped so a busy week stays readable. It leaves out the
  person's own edits and anything in a space they cannot read, including who
  made a change there, and it is built from the master's git history, so no
  model is involved. A week with nothing to report writes nothing and removes
  last week's note. The digest is not indexed, and the doctor does not read
  it. **When you upgrade:** the first cycle after the upgrade writes the
  digest for the week just ended, so people's agents will mention it once.
- **`brain relink OLD NEW`** keeps links working when a note is renamed or
  moved. If the note still exists, it is moved and every link to it follows;
  if an agent already renamed it, the links that now point nowhere are
  repaired. Every link that reached the note before still reaches it, and no
  other link changes. It only reports what it would change until you add
  `--write`, which makes one commit. It leaves a link alone, and counts it,
  when some reader of the note holding it cannot see the note it points at, so
  a rewrite can never show anyone the name of a note they are not cleared to
  see. It refuses cross-space moves, name collisions, and notes named by a
  pending promotion or held edit. If anything fails part-way, everything is put
  back.
- **A retrieval check for developers.** `brain.evalcases` scores known
  questions against a vault's index (hit rate and mean reciprocal rank), and a
  new test runs a small synthetic vault and fails when a pinned question stops
  finding its note. There is no command yet.

### Changed

- **`brain doctor` no longer reports `Memory.md` as a duplicate name.** Every
  person's folder and the shared space each get a `Memory.md` when they are
  created, so the stem-collision warning fired once per member and landed in
  inbox digests. It is now exempt, like `Home.md`. (#116)
- The per-person agent instructions gain one line about the weekly digest. The
  master `AGENTS.md` is unchanged, so no `protocol-stale` warning appears.

## [0.7.16] - 2026-10-05

### Changed

- **`brain doctor` and `brain stats` run faster on large brains.** Looking up
  which permission rule covers a folder used to read every rule each time; it
  now uses a lookup table, which matters when there are hundreds of rules.
  Doctor also remembers how each note splits into chunks in
  `_meta/cache/dedup.db`, so it only splits notes that are new or changed.
  The findings are the same. The first cycle after upgrading fills the new
  table and runs slightly longer once.

## [0.7.15] - 2026-10-05

### Changed

- **`brain doctor` finds similar notes much faster on large brains.** When an
  embedding provider is set up, doctor compares notes by meaning, and it used
  to compare every note with every other note on every run. Now the cycle
  remembers those results in `_meta/cache/dedup.db`, so the next run only
  compares notes that are new or changed. The findings are the same. If a
  saved embedding cannot be read, doctor now says so with a `dup-semantic`
  warning instead of quietly skipping the comparison.

## [0.7.14] - 2026-10-02

### Changed

- **`brain doctor` reads each note once per run.** It used to walk the brain
  and re-read every note for each of its checks; now it walks once and shares
  what it read, so it runs faster on large brains. The findings are the same.

## [0.7.13] - 2026-10-02

### Added

- **`brain doctor` finds credentials pasted into notes.** The new `secrets`
  check reads every text file the compiler copies into vaults (notes, and
  also files like `.env`, JSON, YAML or CSV exports; binaries and files over
  2 MB are skipped) and looks for private keys, AWS access key ids, GitHub, Slack, Stripe
  live, OpenAI, Anthropic and Google API keys, Slack webhook URLs, and
  passwords written into URLs (placeholders like `your_password` and local or
  `example` hosts are ignored). It only matches formats with a fixed,
  recognisable shape, so ordinary prose and ids are not flagged. Each finding
  is an `error` naming the kind of credential, the note, the line numbers and
  how many people can read the note, and never includes any part of the value.
  Findings go to the admins' digest only. Rotate the key: deleting the line
  does not remove it from git history or from vaults already synced. Triage
  remembers each note's result in `_meta/cache/dedup.db`, so an unchanged
  note is not scanned again.

## [0.7.12] - 2026-09-28

### Added

- **`timings_ms` in `brain cycle --json`.** Next to the total
  `duration_ms`, each cycle now reports how long each stage took:
  `corrections`, `writeback`, `sweeps`, `compile`, `index` (only with
  `--index`) and `triage`. When a cycle starts running long, its own output
  shows which stage grew.

## [0.7.11] - 2026-09-28

### Fixed

- **Agent backups survive files that vanish during the backup.** `hermes
  backup` keeps the archive but exits non-zero when a file disappears between
  its scan and its archive, and hermes cron rotates its own output files. A
  busy agent now lost that race nightly, and `backup-agents.sh` then skipped
  the copy: one agent had no backup for three nights. When every file hermes
  could not add is missing (ENOENT) and the archive exists, it is copied and
  the log says so; any other failure still fails the run. Reinstall with
  `install -m 755 /opt/brainkit/deploy/agents-box/backup-agents.sh
  /usr/local/sbin/backup-agents.sh` — upgrades do not refresh it.

## [0.7.10] - 2026-09-28

### Fixed

- **`Shares.md` and `Pending-corrections.md` can't be faked.** Only brainkit
  writes these notes in `People/<id>/`. An agent's own copy is never saved
  back, for anyone's folder, and a copy already in master is never compiled
  into anyone's vault. `brain doctor` lists any such master copy so an admin
  can delete it. Names match in any letter case (`shares.md` too); the same
  name deeper in a folder is an ordinary note.
- **Held edits for someone removed from `org.yaml` are still reported.** Admins
  now see them in doctor; `brain held show <id>` reads them, and deleting
  `People/<id>/.held.json` clears them.
- **Write-back never writes through a link in master.** A file that is a link
  is replaced by the saved note, and put back as the same link if the
  write-back fails (it used to be deleted). A change inside a folder that is a
  link is held, not applied, so nothing lands where the link points.
- A failed compile names the person once (`failed bob: ...`, not
  `failed bob: bob: ...`).
- The dashboard's correction routes accept only `confirm` and `dismiss`;
  anything else is "not found".

## [0.7.9] - 2026-09-25

### Changed

- **The graph legend shows one chip per top folder, not one per space.** A vault
  with one space per property (`Properties/<address>`) drew 40+ chips over the
  canvas. Spaces in one top folder now share one chip, one color, one region
  and one name; the chip toggles all of them. The legend scrolls past 40% of
  the graph's height.

### Added

- **Zoom out / zoom in buttons** in the graph toolbar, for 2D and 3D.

### Changed

- **A standing correction takes effect only after its person confirms it.**
  An agent can still write `People/<id>/Corrections/<slug>.md`, but the rule
  stays out of the protocol until the person confirms that exact text in
  their dashboard (or an admin does, from the admin dashboard or
  `brain corrections confirm`). Editing a confirmed rule puts it back to
  waiting. Confirmations are kept in `People/<id>/.corrections.json`, which
  is never compiled into a vault. A rule that is more than one line, longer
  than 280 characters, contains a web address (full-width or capitalised
  look-alikes included) or a backtick, or contains a hidden character (an
  invisible, formatting or line-breaking character) is refused. Only the
  person or an admin can confirm or dismiss a correction.
  The person sees what is waiting in `People/<id>/Pending-corrections.md`,
  and doctor reports `corrections-pending`, `corrections-rejected` and
  `corrections-record`.
- **One-time migration.** The first `brain cycle` after upgrading records
  every existing well-formed correction as confirmed (`"by": "grandfathered"`)
  and gives everyone else an empty record, in one "Brain Cycle" commit, before
  any write-back. That commit also writes `_meta/corrections-grandfathered`,
  and once it exists this never runs again: a person added later, or a record
  that goes missing, has every rule waiting. Do not delete that file. Nothing
  to do for corrections already in force.

### Added

- `brain corrections list|confirm|dismiss`.
- `brain dashboard --vault <vault> --corrections-master <master>` adds a
  Corrections tab for that person; the admin dashboard has one for everyone.
  It is refused unless the dashboard listens on loopback (`--host` 127.0.0.1,
  ::1 or localhost). On the boxes, Caddy's login and the dashboard's
  JSON-only write check are the only guards in front of it.

**Upgrading a brain box:** upgrade, then add
`--corrections-master /srv/brain/master` to each `brain-dash-<person>` unit
(it already runs as `brain-sync`) and restart it. Agents boxes are unchanged.
Before upgrading, run `git -C /srv/brain/master log --all -- 'People/*/.corrections.json'`
and confirm it prints nothing: a record written back before the upgrade would be trusted.

## [0.7.8] - 2026-09-25

### Changed

- **Write-back no longer throws away a whole sync over one file.** Changes a
  person may write are applied even when the same sync has changes they may
  not. Those are held: never applied, recorded in
  `People/<id>/.held.json` (never compiled into any vault), and the person
  gets `People/<id>/Inbox/held-edits.md` saying which files and what to do.
  Deleting that note clears the hold. `brain cycle` statuses are now
  `applied`, `partial`, `held`, `skipped` and `error` (`rejected` is gone);
  `ok` is false on any hold or error.
- Write-back commits only the files it applied, so uncommitted admin edits
  elsewhere in the master are no longer committed under a person's name.
- A git or disk failure during one person's write-back is reported as that
  person's `error` and the master files are put back; the cycle carries on
  for everyone else, and that person's vault is not recompiled, so their
  edits are retried next cycle.
- OS clutter (`.DS_Store`, `Thumbs.db`, `desktop.ini`, `._*`, `*~`,
  `*.swp`) is ignored at any depth.
- `brain compile --person` now handles a failed build like a full compile
  does (exit 1 with the reason) and sets up the vault's git history.
- `brain status` no longer counts `Sessions/` notes as awaiting reindex.
- Docs no longer suggest running the cycle from a master git hook; use cron
  with `flock`.

### Added

- `brain held show <id>`: what a person's sync had for each held file.
- `brain doctor` check `held-edits`: one warning per open hold, sent to the
  admins' digest.
- While a cycle works on a vault, git refuses the agent's pushes (an
  uncommitted `busy` key in `.brain-manifest.json`); `vault-sync` keeps the
  commit and pushes it on its next run. The cycle also writes back once more
  just before each compile. Older brainkit ignores the `busy` key.

## [0.7.7] - 2026-09-25

### Added

- **The agents box checks each agent's instructions with the container's
  own Hermes.** Every sync, `vault-sync` runs the image's Hermes filter over
  `/vault/AGENTS.md`, `/vault/CLAUDE.md` and `SOUL.md`. If Hermes would drop
  one, it leaves `/opt/data/.brain-context-blocked`, and
  `agents-liveness.sh` fails its check with `blocked: <agent>(<file>:<what
  matched>)`. This catches the gap when Hermes changes its filter before
  brainkit's copy is updated. It needs an image rebuild and the updated
  `agents-liveness.sh` in `/usr/local/sbin/`.

## [0.7.6] - 2026-09-25

### Changed

- **A few ordinary words can no longer switch off an agent's instructions.**
  Hermes Agent refuses to load a context file (`AGENTS.md`, `CLAUDE.md`,
  `SOUL.md`) when any line matches its list of suspicious phrases. It
  replaces the whole file with a one-line notice, and the agent carries on
  without its rules. Everyday text can match: a standing correction such as
  "Check in with Maria before scheduling", a client called "Mythic Games", or
  an invisible joiner inside an emoji. brainkit now checks what it writes
  into those files against a copy of that list and works around a match:
  - a standing correction that matches is left out, the rest still render,
    and its author's doctor digest names the file and what matched, with a
    hint on rewording it;
  - a space whose name matches is counted in its folder's summary line
    instead of listed by name;
  - a person whose name matches is shown by their id;
  - a charter that matches is left out of every protocol and the master
    `AGENTS.md`, and the admins get an error asking them to rephrase it.
- **Per-space `AGENTS.md`/`CLAUDE.md` notes now start with `# This space`**
  instead of the space's path, so a space's name can never get one dropped.
  Every per-space note changes once on the next compile. The text below the
  heading is unchanged.
- **New client names can't contain invisible characters** (zero-width
  joiners and non-joiners, direction marks, a byte-order mark), because
  Hermes Agent refuses a whole protocol that contains one. Existing names
  aren't renamed; `brain doctor` lists them.

### Added

- **`brain doctor` reports protocols Hermes Agent would refuse**
  (`protocol-blocked`). It's an error when a name brainkit can't work around
  matches the list: the shared space, the entities folder or a person id, or
  the master's own `AGENTS.md`. The file still ships, and the admins are told
  what to rename. What brainkit worked around shows at info. Errors reach the
  admins' inbox digest.

## [0.7.5] - 2026-09-25

### Fixed

- **`brain doctor` now reads the embedding cache `brain cycle` writes.** The
  cycle keeps a brain's embeddings in `<master>/_meta/cache/embeddings.db`,
  but doctor's semantic near-duplicate check was reading the shared cache
  (`~/.cache/brain/embeddings.db`, or `BRAIN_EMBED_CACHE`), which on a
  server running the cycle is often empty or stale. Doctor now reads the
  master's cache (read-only; it never creates it) and falls back to the
  shared cache only when the master has none. **After upgrading, expect more
  near-duplicate (`dup-near`) findings** on brains where doctor was reading
  the wrong cache: the check now actually sees their notes' embeddings, so
  it finds pairs it was missing before. Nothing about your notes changed.
- **`brain index` says when it had to rebuild a damaged embedding cache.**
  The warning was recorded but never shown; it now prints on stderr like the
  command's other warnings and appears in `warnings` in `--json` output.

- **The cycle no longer creates an embedding cache git could commit.** Like
  the health snapshot and the near-duplicate cache, `_meta/cache/embeddings.db`
  is only written when the master's `.gitignore` covers `_meta/cache/`.
  Otherwise indexing still runs without the cache, and the cycle prints one
  warning saying which line to add.
- **A damaged embedding cache rebuilds itself.** If `embeddings.db` is corrupt
  or is not a database at all, the cycle deletes just that file (and its
  journal files), starts it empty, and says so once in its warnings. A cache
  that is only busy or locked is left alone. `brain doctor` never rebuilds or
  writes the cache; it only reads it.

### Changed

- **`brain doctor` reads cached embeddings in one batch.** The near-duplicate
  check used to ask the embedding cache once per note; it now asks once for
  the whole brain. Findings are unchanged.
- **One way to open a database read-only.** The index, the dashboard's
  readers and the near-duplicate cache each built their own read-only SQLite
  connection; they now share one helper. Nothing they do has changed.

## [0.7.4] - 2026-09-25

### Fixed

- **`fact-conflict` no longer reads a name as a slot.** Two facts that
  start with the same name and "is" — "590 Hempstead LLC is a New York
  company" and "590 Hempstead LLC is member-managed" — were reported as a
  conflict whenever the name had two or more words. On one brain all 193
  `fact-conflict` findings were of this kind, and none was a real
  contradiction. Now "is" marks a slot only after a possessive or "of"
  ("Acme's plan is", "the plan of Acme is"), and not when the words before
  it are the page's own title or one of its aliases. `:` and `=` still mark
  a slot as before. A curly apostrophe and a straight one in a name are
  treated as the same character, so a name quoted either way is still
  recognized and exempted. A known trade-off: an attribute written without
  "'s" or "of" ("Acme CEO is …") is no longer reported either — write it as
  "Acme's CEO is …" to keep it checked.

### Changed

- **A note and its declared parent are no longer near-duplicates.** A note
  whose `up:` names another note overlaps it on purpose — an "Earlier
  history" page under its subject, for example — so doctor no longer
  reports that pair. Notes under the same parent are still compared with
  each other. On one brain this removed more than half of the `dup-near`
  groups.
- **Near-duplicate findings go to the admins only.** Deciding whether two
  notes should be merged needs a person, so `dup-near` no longer appears in
  an agent's doctor digest. The admins' digest, the dashboard and the health
  snapshot still count them.

## [0.7.3] - 2026-09-24

### Fixed

- **Agents can build spreadsheets.** hermes' bundled `xlsx` skill runs its
  scripts with hermes' own Python, which had no `openpyxl`, so every request
  for a spreadsheet failed on the first import. The agents-box image now
  installs `openpyxl==3.1.5` into that Python at build time.

## [0.7.2] - 2026-09-23

### Changed

- **Near-duplicate notes in the same space are reported as groups, not
  pairs.** `brain doctor` reported every pair of near-duplicate notes, so 90
  notes made from one template came out as about 4,000 findings, and one
  person's doctor digest grew to 1.37 MB with 5,167 lines of them. Now each
  group of notes in one space that are near-duplicates of each other is one
  `dup-near` finding and one line,
  giving the number of notes, the folder they share and a few of their
  names, for example "90 notes are near-duplicates of each other in
  Clients/acme/Reports: 2026-01.md, 2026-02.md, 2026-03.md, and 87 more —
  merge them, or if they share a template on purpose, make them distinct".
  A group of two still reads the way a pair always did, and a match between
  notes in two different spaces is still reported as a pair, so one shared
  template never pulls everyone's notes into a single group. Groups keep the
  rule pairs had: notes someone can read together are a warning, and notes
  in spaces no one shares are information only. The dashboard, the
  digests and the health snapshot's `dup-near` counts shrink to match,
  since they now count groups. Identical notes (`dup-exact`) and clashing
  titles (`stem-collision`) are still reported in pairs.

### Fixed

- **`brain doctor` is much faster on a large brain.** On a brain of about
  10,000 notes, a `brain cycle` that runs every 5 minutes took about 20
  minutes, and 19 of them went to the doctor pass inside it. Three quarters
  of the cycle was spent looking for near-duplicate notes, mostly by working
  out a short summary of every note on every run, and another seventh by
  comparing every fact with every other fact. Now the cycle remembers each
  note's summary in `_meta/cache/dedup.db`, next to the embedding cache and
  `health.json` and kept out of git the same way, so only new and edited
  notes get a new one. Facts are compared only with facts about the same
  thing, and the check for notes with similar meaning does less arithmetic
  per pair. On a test brain of 3,550 notes, doctor went from about 44
  seconds to about 7. The findings are the same as before. The first cycle
  after upgrading is still slow, because it fills the cache; the ones after
  it are fast. A damaged cache file is rebuilt by the next cycle. Only `brain cycle` and `brain triage` write the cache;
  `brain doctor` and the dashboard read it when it exists and never write
  it. A master whose `.gitignore` does not cover `_meta/cache/` gets no
  cache and runs as it did.

## [0.7.1] - 2026-09-23

### Added

- **`brain_search` finds a space by its name.** A search for a client's
  name now returns the notes in that client's folder even when none of them
  mentions the name, which is what the crowded-folder line in `AGENTS.md`
  tells agents to do. The first `brain index` (or `brain cycle --index`) after
  upgrading rebuilds each index once, because the search index gains a column
  (schema 5). Its embeddings come from the embedding cache, so the rebuild
  normally makes no embedding calls.

### Changed

- **A crowded folder now names its read-only spaces when those are the few.**
  Since 0.7.0 a folder with more than 20 readable spaces takes one line in
  `AGENTS.md`, followed by the person's writable spaces there when there are
  20 or fewer. Someone who could write most of such a folder got no names at
  all, so nothing in their vault said which spaces were off-limits, and one
  write to them got their whole write-back rejected. When more than 20 are
  writable and 20 or fewer are read-only, the read-only ones are now listed
  by name instead. Vaults without a crowded folder are unchanged.

### Fixed

- **Approving an "append" promotion into a note with a stray non-UTF-8 byte
  now works.** The approval read the shared note as text, so one pasted
  Windows smart quote made `brain promotions approve` fail with a traceback,
  and a lead's approval from their own vault was skipped on every cycle. The
  new text is now appended to the note's raw bytes, so everything already in
  it stays exactly as it was.

## [0.7.0] - 2026-09-23

### Changed

- **A crowded folder now takes one line in each person's `AGENTS.md`.**
  The protocol used to list every space a person can read, so it grew with
  the brain: one real vault reached 93.7% of the 50,000-character limit,
  most of it a list of 668 spaces. A top-level folder with more than 20
  readable spaces now shows as a single line with its counts ("668 spaces:
  12 writable, 656 read-only"), followed by the writable ones by name when
  there are 20 or fewer. Vaults without a crowded folder are unchanged, byte
  for byte. Every space is still in the vault, and `brain_search` still
  searches them all.
- **`brain compile` keeps going when one person's vault fails to build.**
  It used to stop at the first failure, and a protocol over the size limit
  stopped every compile after it, every cycle. Now that person keeps their
  last good vault, everyone else is refreshed, `brain compile` names each
  failure and exits 1, and `brain cycle` still indexes, triages and writes
  its health snapshot. The cycle lists each failure in a new
  `compile_failures` field and reports `ok: false`, and the health snapshot
  counts them as `error:compile-failed`, so monitoring that watches either
  one sees it.

### Added

- **`brain doctor` measures every person's generated protocol**
  (`protocol-size`): a warning at 80% of the limit, an error at 95%.
  These findings, and `protocol-stale` warnings, now reach the admins'
  inbox digest; before, `protocol-stale` warnings reached nobody.

### Fixed

- **A stray non-UTF-8 byte in a note no longer stops every compile.** One
  Windows smart quote pasted into a shared note crashed the compile for
  everyone after the first person who could read it. The note now
  compiles; people who can only read it see a replacement character (�)
  where the byte was. The note's owner keeps the original bytes.

## [0.6.9] - 2026-09-22

### Fixed

- **The Graph tab now actually uses the 1,000-node default that 0.6.6
  announced.** 0.6.6 raised the server's default cap from 300 to 1,000, but
  the tab still asked for 300 explicitly on every load, and the server
  honours a cap it is given. So 0.6.6's entry described a fix the default
  view never got: grown vaults kept showing well-linked pages cut off from
  their neighbors. The tab now sends no cap and the server's default
  applies. The static `brain dashboard --html` snapshot stays at 300 on
  purpose: its simpler layout compares every pair of nodes, so 1,000 nodes
  would be about 11 times the work.
- **Full graph asks the server for its maximum instead of carrying its own
  copy of the number** (`GET /api/graph?full=1`), so a future change to the
  maximum reaches the button too. The full view now also survives live
  updates; it used to snap back to the default size on the next refresh.
- **A live update that leaves the graph unchanged no longer restarts the
  layout.** At 1,000 nodes, re-settling an identical graph on every refresh
  cost seconds of main-thread work each time.

## [0.6.8] - 2026-09-18

### Fixed

- **`doc2text` no longer reports a scan as an empty document.** A PDF with no
  text layer printed one newline and exited 0, so an agent "read" a scanned
  permit or insurance notice and found nothing in it. It now exits **3**
  ("needs OCR") whenever it has no text to give, and pypdf is tried only when
  `pdftotext` fails, not when it correctly finds nothing.

### Added

- **Local OCR for scans and photos.** The agent image now ships tesseract
  (English). A PDF with under 25 characters of text per page is rendered with
  `pdftoppm` and OCR'd on the box — first 10 pages, one thread, inside the
  same 60 s limit — and PNG/JPG/TIFF attachments are read the same way. OCR'd
  output starts with an `[OCR: …]` line so an agent checks figures before
  acting on them. Nothing is uploaded anywhere. `--no-ocr` skips it.

## [0.6.7] - 2026-09-18

### Added

- **Agents can read the documents their mail carries.** The agent image now
  ships `doc2text <file>`, which prints the text of a PDF, XLSX/XLSM, XLS,
  DOCX, CSV or TXT attachment (spreadsheets as one tab-separated line per row,
  per sheet). hermes' own Python has no document libraries and no pip, so an
  invoice amount or a payables schedule was unreadable to a skill. PDFs go
  through poppler's `pdftotext -layout` (pypdf as a fallback); the Python
  readers live in their own pinned venv at `/opt/doctools`, beside
  brainkit's. Attachments come from outside senders, so the command refuses
  files over 50 MB, stops after 60 s, and caps output at `--max-chars`
  (default 40,000). Exit 2 means unsupported or unreadable.

## [0.6.6] - 2026-09-16

### Fixed

- **The Graph tab's default view no longer strands well-linked pages that
  merely aren't top-300.** Node selection is by degree, so a fixed default
  cap covers a shrinking slice of the vault as it grows. A real vault that
  tripled from ~3,900 to ~9,472 pages left pages with real degree 14-20
  (dozens of times better-linked than a typical page) with almost all their
  neighbors pruned from the default 300-node view — the one surviving edge
  was often to another similarly-stranded page, rendering as an isolated
  pair floating off the main graph even though both are solidly connected
  in the underlying data. Default cap raised from 300 to 1,000, verified
  against a real large vault to restore full connectivity for its
  moderately-linked pages at the default view (no change needed to the
  2,000 max).

## [0.6.5] - 2026-09-16

### Fixed

- **The root protocol no longer hard-fails once a vault's entities pile up.**
  `## Spaces in this vault` renders one line per second-level entity
  directory — every Property, every Company — so the file's length scales
  with a vault's entity count, not just its charter and corrections. A real
  vault with 664 Properties pushed the root protocol past the 20,000-char
  `ROOT_LIMIT`, and every compile for that person raised `ValueError` before
  writing anything: the cron cycle died silently every run, the compiled
  vault froze at its pre-growth state, and the dashboard kept serving a
  stale page count indefinitely with no error surfaced anywhere in the
  chain. `ROOT_LIMIT` is now 50,000 — still a small fraction of Hermes's own
  dynamic context-file cap (20K floor, 500K ceiling, scaled to the model's
  real context window), so this stays well inside that headroom rather than
  sitting at its floor.

## [0.6.4] - 2026-09-16

### Fixed

- **Agent brain search on the agents box uses vectors again.** Every agent's
  own `brain_search` ran keyword-only, on every search, with no warning: the
  semantic leg was lost on all agents even though the container held a working
  embedding provider. hermes starts stdio MCP servers with a filtered
  environment (HOME, PATH, TMPDIR, plus the server stanza's own `env:` block),
  and the `mcp_servers.brain` stanza that `03-brain-first-boot` writes had no
  `env:` block, so `brain mcp` never saw `BRAIN_EMBED_*`. The stanza now
  carries all four as `${VAR}` placeholders, which hermes resolves from its own
  environment when it starts the server — `config.yaml` holds no key. New
  agents get it at first boot. **Existing agents heal on their next boot after
  the upgrade:** the boot script adds only the missing keys, through
  `hermes config set`, and leaves the file alone when they are already there or
  when the agent has no `brain` server.
- **A search that runs keyword-only by accident now says so.** When no
  embedding provider resolves but the index was built with vectors,
  `brain search` and the MCP tool warn `no embedding provider configured —
  searching keyword-only against an index that has vectors` (counted as
  `vector-degraded` in `retrieval-stats.json`). An index built keyword-only,
  or an explicit `--keyword-only`, stays quiet.
- **An unresolved `${VAR}` placeholder in `BRAIN_EMBED_*` counts as unset.**
  An MCP client that interpolates `env:` leaves the literal text when the
  variable is missing; brainkit used to take `${BRAIN_EMBED_BASE_URL}` as a
  URL, which would have made every search fail instead of falling back to
  keyword-only.

### Removed

- **`retrieval-stats.json` no longer carries `raw_log` or `raw_log_since`.**
  Both were only rewritten when a search ran, so they went stale for as long
  as nobody searched after capture was switched on or off — in production
  that showed three agents as not recording for nine days while they
  actually were. Both values are fully derivable from the sentinel file,
  `.brain/retrieval-log.on`: its existence is on/off, and its mtime is since
  when. Fleet now reads the sentinel directly (fleet #456, #458) instead of
  these fields, and a matching fleet change removes fleet's last read of
  them. `schema` stays `1` — fleet's parser treats any other value as "not
  reporting" for every agent on every company, and the one remaining consumer
  no longer reads these two keys, so removing them is compatible for it. Everything
  else in the payload, including `raw_log_wrapped` and `raw_truncated`, is
  unchanged. See [issue #178](https://github.com/joedanz/brainkit/issues/178).

## [0.6.3] - 2026-09-11

### Changed

- **Embedding requests to the Vercel AI Gateway now ask for non-training
  upstreams only** (`providerOptions.gateway.disallowPromptTraining`). The
  gateway can route one model to several upstreams, and by default it may pick
  one that trains on prompts; with this option it refuses such an upstream
  (HTTP 400) instead. Nothing changes for `voyage/voyage-4`: its one upstream
  already does not train, and the request costs the same (measured). Other
  OpenAI-compatible endpoints do not get the field, because they can reject a
  field they do not know. No re-embedding: the model and the cache key stay
  the same.

## [0.6.2] - 2026-09-06

### Fixed

- **`brain dashboard --vault` now seeds `retrieval-stats.json` on startup
  instead of waiting for the first search.** The file is written lazily by
  every search, so a newly onboarded agent nobody has queried yet had no
  file at all — indistinguishable, to a fleet consumer, from a broken or
  unreachable one. The user lens now calls `retrieval.ensure()` once at
  server start, which writes a real, verified `searches: 0` record if none
  exists yet and never touches a vault that already has one.

## [0.6.1] - 2026-09-06

### Fixed

- **The phone graph toolbar no longer clips Settings at the right edge.**
  At narrow phone hosts, `.ge-top` never wrapped, so `.ge-toolbar` (search,
  2D/3D, Settings — Fit/Full graph are already `.ge-desktop-only`) held its
  full intrinsic width against `flex-shrink: 0` and spilled past the host's
  right edge, where `.ge`'s own `overflow: hidden` clipped the Settings
  button to a sliver. `.ge-phone .ge-top` now wraps, `.ge-phone .ge-toolbar`
  claims the full row on its own line below the note, and its search input
  can shrink (`min-width: 0`) instead of holding a fixed width. Measured
  live at a 390px phone width with a narrowed host reproducing the clip
  (230px): before, the Settings button's right edge sat 21px past the
  host's; after, every toolbar control's `getBoundingClientRect()` falls
  fully inside the host, and `.ge-top`/`.ge-legend`/the canvas stay
  vertically disjoint. Desktop (1280px) is unchanged.
- **The phone graph settings popover no longer opens on top of the
  toolbar.** `.ge-settings` was `position: absolute; top: 44px` relative to
  `.ge`, tuned for a one-line `.ge-top` — once the top row wraps to two
  lines on phone (the truncation note, "Showing the N most-connected
  pages.", is the common case), that fixed offset opened the popover over
  the toolbar line instead of below it. `.ge-phone .ge-settings` now drops
  out of absolute layout (`position: static`) so DOM order decides its
  place — after `.ge-top` and `.ge-legend`, before `.ge-surface` — and it
  sits in flow below the legend, pushing the canvas down while open.
  Measured live at 390px with the truncation note present: before, the
  popover overlapped the toolbar's search/2D3D/Settings rects; after, the
  popover rect sits fully inside the host and intersects none of them.
  Desktop is unchanged.

## [0.6.0] - 2026-09-03

### Added

- **A shared graph engine, `/assets/js/graph/engine.js`.** One ES module
  (`mountGraph(host, options)`, `ENGINE_VERSION = 1`) owns the canvas, legend
  chips with page counts, toolbar (search, 2D/3D, Fit, Full graph, settings),
  hover tooltip, focus mode and the persisted view preferences, so the agent
  portal can load the same graph through its `/brain/assets/*` proxy instead
  of carrying a drifted copy. 2D moved from SVG to a canvas (d3-force for
  layout), which keeps glow and per-space regions cheap at 2,000 nodes.
  Light theme draws a territory map (space names at each centroid, tinted
  regions); dark theme a constellation (glow). Node size is inbound links.
  Labels have three stops — hubs, more, all — under a spacing rule that never
  overlaps names. Orphans (dashed rings) and dead ends are highlighted on
  request. No WebGL falls back to 2D with a note. Pure helpers
  (`graph/layout3d.js`, `labels.js`, `hull.js`, `health.js`) are tested from
  node.
- **Pages tab** in both lenses, after Overview: a folder tree with page counts
  beside the note reader on a desktop, a breadcrumb listing on a phone.
  Opening a page writes `#page=<path>`; the reader is the Query tab's note
  view (Markdown, wikilinks, backlinks), now shared in `js/note-view.js`.
- **`GET /api/tree`** (lens-scoped like `/api/notes`): the folder tree built
  from the sqlite index's `files` table — nothing walks the filesystem, so
  the readable set is exactly what the index holds; an empty root without an
  index.

### Changed

- The graph engine carries its own styles as a constructable stylesheet
  (`document.adoptedStyleSheets`, one per document), so the portal loads no
  brainkit stylesheet. The dashboard's CSP (`default-src 'self'`) is
  unchanged: CSSOM insertion is outside `style-src`, and the engine writes
  no `style=` attribute.
- `tabs/graph3d.js` and `tabs/graph-controls.js` are gone; the Graph tab now
  renders only its node card and mounts the engine. The 3D layout's
  displacement cap (`step = 50 * alpha + 1`) moved verbatim to
  `graph/layout3d.js`.
- Graph preferences are keyed `brain-graph-engine:<lens>`; the old
  `brain-graph:<lens>` keys are ignored (defaults apply once).

## [0.5.5] - 2026-09-02

### Fixed

- **A period in a note title no longer breaks the links to it.** Link
  targets were keyed by `PurePosixPath(...).stem`, which treats the last
  period as a file extension: a link to `Amendment No. 3` became
  `amendment no` and never matched the file `Amendment No. 3.md`, whose own
  stem keeps the period. Titles hold periods routinely (`v.`, `No.`, `Inc.`).
  The key now strips only a trailing `.md`, on both the file and the link
  side, in the compiler, indexer, doctor, graph rank and vault map. Measured
  on one production vault: five links to existing pages were dead for this
  reason. No vault layout or `_meta` change; a re-index picks the links up.

## [0.5.4] - 2026-09-02

### Fixed

- **The root protocol no longer routes Intel in one company's vocabulary.**
  Every compiled `AGENTS.md` told every agent to "route destination, provider,
  event, or trend intel to `Company/Intel/`" — Embark's subjects, a thousand
  characters below the relevance test, and the only concrete list an agent had
  to calibrate against. #167 fixed the brain-protocol skill; this sentence in
  `contextgen` survived it and was live in a real-estate company's vaults
  (measured 2026-09-02, `AGENTS.md:137`). It now reads "outside intel on the
  subject above" when a charter is set and "outside intel that passes the
  admission tests above" when none is. Compiled slices pick it up on the
  next cycle; the master's own `AGENTS.md` never carried the sentence.

- **The `brain-protocol` skill no longer ships one company's taxonomy to
  every agent.** Its Intel step told every agent to file under
  `Destinations/<Place>.md`, `Providers/`, `Events/` and `Trends/` — the very
  folders 0.4.7 removed from the scaffold for shipping a stranger's business
  into each new vault. The scaffold was fixed; the skill was not, and a
  real-estate company's agents were still being pointed at `Destinations/`
  (measured in both of its containers, 2026-08-27). The step now routes to
  `<shared space>/Intel/<Subject>.md` and defers to the vault's own
  `Memory.md` "Where knowledge lives" map for the folders and entity types
  the company keeps. Re-provision with `install-brain-skill.sh` (the fleet's
  upgrade-brainkit job does this on every roll).

### Added

- **Doctor reads the taxonomy map.** Two checks for the defect that let two
  taxonomies coexist in one vault for a week at zero errors. `taxonomy-map`
  warns when `Company/Memory.md`'s "Where knowledge lives" names a path that
  does not exist (root- or shared-relative; placeholders like `<Name>` are
  skipped) — agents read that map before they file anything. `entity-vocabulary`
  warns when pages use an `entity:` type that is neither the config's entity
  word nor named, singular or plural, in that section. Both warn-only.

## [0.5.3] - 2026-08-21

### Fixed

- **`install-brain-skill.sh` no longer destroys a local edit without saying
  so.** It was a bare `cp -R`. The destination sits in a directory named
  `company-skills`, so the file reads as the company's own and sooner or later
  somebody edits it there; the next run replaced it with no warning and no copy
  kept. That is a footgun today and an automatic one the moment a fleet job
  calls this after every image roll.

  Each install now records an md5 per installed file beside the skill. A later
  run recomputes it: unchanged means the copy is still ours and may be
  replaced, changed means a human edited a brainkit-owned file and the script
  **refuses** (exit 2), naming the diverged, added and deleted files and both
  ways out — commit it to the repo and take ownership, or `--force`. Either
  path keeps a timestamped backup, as does the first guarded run on an
  already-provisioned box, where no record exists yet and nothing can tell a
  stock copy from an edited one.

  Detection rather than the 3-way merge SOUL.md gets: SOUL.md is genuinely
  co-authored (the fleet writes a name declaration into every agent's copy), so
  merging there is routine. Nothing is supposed to co-author this file, so the
  honest answer to a local edit is to stop and say so.

## [0.5.2] - 2026-08-21

### Added

- **Note deep links in the dashboard.** `#note=<url-encoded rel_path>` opens
  that note on the Query tab, and opening a note writes the same hash, so a
  note's URL can be copied, bookmarked, or cited. The tab grammar (`#query`,
  `#graph`, …) is unchanged.
- **Agents cite their vault sources with links.** When the agent container
  has `BRAIN_VAULT_PUBLIC_URL` set (the URL its person's dashboard is published
  at — the fleet running the box owns the domain), `03-brain-first-boot`
  maintains a `## Sources` block in SOUL.md: a reply that drew on vault notes
  ends with a `Sources:` line of `[title](<url>/#note=<rel_path>)` links, and
  a reply that read no note carries nothing. The block is withdrawn when the
  variable goes away. It rides the same managed-block machinery as the
  scratch-path block (stripped from the SOUL fingerprint and the image merge),
  now generalised so both blocks are re-applied in one pass.

## [0.5.1] - 2026-08-21

### Added

- **`duration_ms` in the health snapshot and `CycleReport`.** A cycle
  outgrowing its own cron interval is a slow failure: one fleet's went 13m,
  then 20m, then 30m26s as its index outgrew the box's RAM, and the first
  anyone knew was five overlapping `*/5` runs and the box in 1.8 GB of swap.
  None of that climb was recorded anywhere.

  It rides in the snapshot rather than only in the cycle's JSON stdout because
  the snapshot is the file a fleet already fetches off the box; stdout goes to
  a log nobody parses. Monotonic, so a clock adjustment mid-cycle cannot yield
  a negative duration for a value that gets compared against a cron interval.
  Omitted rather than zeroed when unmeasured.

### Fixed

- **`doctor` no longer reports a compile in flight as a crashed one.** A cycle
  creates one `.<id>.building` per person as it works, each alive 20-60
  seconds, so doctor running on a `*/5` box saw them most of the time and
  raised an **error** — which sets `ok: false` in the health snapshot and makes
  a healthy brain render red for the length of its own compile.

  A young tomb now says nothing, because both explanations are live. One
  untouched for `TOMB_GRACE_SEC` (15 minutes, several cron intervals) is still
  an error, and now says how long it has been untouched — the recovery its own
  message promises is evidently not happening, which is when a human should
  look.

## [0.5.0] - 2026-08-21

### Changed

- **A shared `entity:` type no longer links every page of that type to every
  other.** `entity_edges` built an all-pairs clique, which is quadratic in the
  size of a type. That was harmless while a type held a handful of pages, which
  is what the relation was designed for.

  In a vault with 2,148 `provider` pages the clique was **2,439,781 pairs**, and
  with their mirrors those edges were **4.88M of the index's 4.89M rows** —
  1,354 MB of a 1,649 MB `index.db`, against 60 MB of actual vectors. The index
  stopped fitting in the host's RAM, so every compile fell to disk: **30m26s**
  for a cycle with nothing changed, at 47% CPU, peaking at 1.04 GB on a 1.6 GB
  box. Two cycles could not coexist, so a five-minute cron drove it into swap.

  The edges bought nothing for that cost. A page whose `same` neighbours are the
  other 2,147 providers has learnt only that it is a provider, which its own
  frontmatter already says, and no reader can browse a list that long.

  Groups larger than `MAX_ENTITY_GROUP` (25) now contribute no pairs. Smaller
  groups are unchanged. **If you rely on `same` edges between more than 25 pages
  of one type, they are gone** — and an existing `index.db` keeps its old size
  until it is `VACUUM`ed, because SQLite frees the pages without shrinking the
  file.

### Added

- **`entity_groups`**, reporting a type's membership whether or not the pairs
  are materialised. `doctor`'s unlinked-notes check reads it instead of the
  edges, so a capped group does not turn every one of its pages into an
  `unlinked-notes` warning.

## [0.4.11] - 2026-08-21

### Added

- **`raw_log_wrapped` in `.brain/retrieval-stats.json`.** `raw_truncated`
  changed meaning between releases: on 0.4.5-0.4.8 it meant "the raw log hit a
  5 MB cap and capture stopped," and from 0.4.9 it means "the segment set is
  full, the next rotation discards the oldest — capture continues." Same field
  name, opposite operational meaning, so a consumer had to parse
  `brainkit_version` to know which one it was reading. `raw_log_wrapped`
  carries the same value under an unambiguous name: its presence alone says
  "0.4.9-or-later semantics," no version parsing required. `raw_truncated` is
  unchanged and kept for old fleet consumers still reading it; it is
  deprecated and removable once nothing on the fleet reads it.

## [0.4.10] - 2026-08-20

### Fixed

- **The 3D graph rendered an empty frame on any vault past ~160 notes.** The
  layout integrator placed no limit on how far a node may travel in one pass,
  so it ran away: measured against a real 300-note vault, reach reached 1.2e47.
  Every value stayed FINITE, so `layout()`'s own non-finite guard never fired
  and nothing appeared in the console — but three.js narrows positions to
  float32 for the GPU, where anything past 3.4e38 becomes `Infinity`, and 850
  of 900 coordinates did. A per-pass displacement cap now bounds the layout by
  construction, whatever the graph and whatever the forces.
- **The 2D graph settled outside its own frame.** `forceCenter` moves the
  centroid to the middle and says nothing about spread, so 120 of 300 notes sat
  outside the edges with no way to see them but scrolling blind. The view now
  fits itself to the drawn extent, hands control back the moment you scroll or
  drag, and a new **Fit** button takes it back. The fit measures the controls
  overlay and settles the graph clear of it, so the densest part of a vault no
  longer lands underneath the panel.
- **Labels rendered at three pixels.** They are world-space text inside a
  zoomed group, so a fixed 10px shrank with the view; once the graph fits
  itself they were technically drawn and completely unreadable. The size is now
  a CSS variable the graph holds constant on screen, and the clearance above a
  node is counter-scaled with it rather than sitting at three pixels.
- **Every label drew at once**, overlapping into unreadable text. Names now
  appear as notes spread apart ON SCREEN rather than past a fixed zoom, with
  the busiest dozen always labelled. The threshold was previously absolute
  zoom, which the fit above would have turned into "no labels at all" — a
  fitted 300-note vault lands below the old fade-in floor.
- **3D nodes merged into one mass.** Radius came from the camera distance,
  which says nothing about whether two spheres touch; it now comes from the
  median distance between neighbours. The camera also sat further back than it
  needed to (2.4x the extent where 2.0x is the geometric minimum at a 60
  degree field of view), leaving the graph filling barely a third of the frame.

## [0.4.9] - 2026-08-19

### Added

- **`deploy/agents-box/install-brain-skill.sh`** — provisions the
  `brain-protocol` skill into a company skills repo checkout, which is what
  makes 0.4.8's deferral usable. The skill is brainkit's, so it is deployed
  *from* brainkit rather than hand-maintained in the company's repo: the script
  copies it in and adds `brain-protocol/` to the checkout's
  `.git/info/exclude`. Provisioned, not committed — the pull job runs `fetch`
  and `reset --hard` and never `git clean`, so an untracked directory survives
  every pull, and the exclude keeps `git status` clean so nobody reads it as a
  stray edit. Re-run after upgrading brainkit on the box, then recreate the
  containers once so the boot hook drops the copies it had seeded. The payoff:
  a protocol change becomes a file write that every running agent sees at once,
  with no image rebuild and no restart.

### Changed

- **The retrieval raw log now keeps the newest searches, not the oldest.** It
  used to stop appending at a 5 MB cap, which meant a long-running capture held
  only its opening window — the least useful part for understanding how
  retrieval is being used. It now rotates into seven gzipped segments, holding
  roughly four times as many searches in less disk than the old cap consumed.
- **`raw_truncated` now means "the log has wrapped"** — the segment set is full
  and the next rotation discards the oldest — rather than "capture stopped".
  Capture no longer stops.

## [0.4.8] - 2026-08-19

### Changed

- **A company skills repo now outranks the image's copy of a skill.** Agent
  containers refresh `skills/` from the image on every new build, which meant a
  skill the image ships won forever: each roll re-copied its version into
  `/opt/data/skills`, where it shadows anything a company distributes, so a push
  to a company skills repo would silently never take effect. Mount one
  read-only at `/opt/company-skills` (override with `COMPANY_SKILLS`), one
  `<skill>/SKILL.md` or `<category>/<skill>/SKILL.md` per directory, and the
  image stops seeding any skill it names — `brain-protocol` included. That
  turns a protocol change from "pull, rebuild, recreate every container" into
  one push landing on the next pull, with no restart and no dropped
  conversation. Migration is automatic and conservative: an already-seeded copy
  is removed only when byte-identical to the image's, which identifies a copy
  the hook wrote and nobody edited; anything else is somebody's own work and is
  left in place, still shadowing, as a locally-authored skill is meant to.

## [0.4.7] - 2026-08-19

### Changed

- **`brain init` scaffolds `Intel/` flat, and ships no industry taxonomy.** The
  scaffold created `Intel/Destinations/`, `Intel/Providers/`, `Intel/Events/`
  and `Intel/Trends/`, and `Intel/Home.md` carried a heading for each — one
  company's subjects installed into every company's vault. Worse, that list sat
  about a thousand characters below the protocol's relevance test and was the
  only concrete subject vocabulary an agent had to calibrate "what belongs
  here" against, so a vault with no charter set inherited a stranger's
  business. `Intel/` is now a single flat page per subject, mapped from
  `Intel/Home.md`, and a folder appears only when a subject outgrows the map.
  **Existing vaults are unaffected** — nothing is moved or deleted, the
  subfolders keep working, and `doctor` still walks the whole tree.

- **The protocols name what is *not* Intel.** Intel is what the company has
  read about the world: distilled on the way in, the source never entering the
  vault, so every claim cites a URL and a date. What someone knows from
  actually working with a supplier, a place, or a partner has no URL — it is
  first-party knowledge, it cites the episode that established it
  (`[source:: [[the note]]]`), and it belongs in whichever space the company
  names for it. Without that distinction "Intel" reads as "all shared
  knowledge", and the citation rule quietly filters out the knowledge a company
  cannot look up anywhere else.

### Fixed

- **The scaffolded `Company/Home.md` shipped a stem collision.** It linked the
  company overview as a bare `[[Memory]]`, but every person's space holds a
  `Memory.md`, so in every compiled vault that link resolved first-match-wins —
  the exact ambiguity `doctor`'s `stem-collision` check exists to report. It
  now links by full path, as the neighbouring `Intel/Home` link already did.

### Added

- `Company/Memory.md` scaffolds a **"Where knowledge lives"** heading, inviting
  a deployment to record its own taxonomy in one place an agent will read. The
  routing rules in `AGENTS.md` stay generic; this is where the specifics go.

## [0.4.6] - 2026-08-19

### Changed

- **The admission gate now asks what a fact changes, not who it is about.**
  The Relevance test read "it bears on the work, a client, a colleague, or how
  we operate" — a subject list, which any durable fact about any colleague
  satisfies. "Dana is moving to Portland" passed all four tests and was routed
  to `Memory.md`. It now reads "it changes how we work: with a client, with a
  colleague, or as a company", and points at the space list rendered directly
  above it, so a vault with no charter set still has a subject to test
  relevance against. The Durable test stopped asserting "it will still be true
  next month", which rejected exactly the in-flight operational facts a brain
  exists for — a paused rollout, a slipped deadline — and contradicted the
  `[until::]` fact grammar further down the same file. And the Attributable
  test's claim form ("X believes Y") is now scoped to a position someone took
  on the work, rather than serving as a compliant wrapper for a rumour that
  the fact grammar then forbids ever deleting. All three changes apply to the
  per-person protocol, the master assistant protocol, and the agent-box
  `brain-protocol` skill, so an agent reading any two of them learns one
  boundary rather than two.

- **The routing rules are a destination table, not a standing order.** The
  heading read `## Routing rules (apply when processing new information)` — a
  trigger, meaning always — directly above 5,500 characters of imperative
  bullets. It now reads `## Routing rules (where a fact that passed goes)`.
  In the master's transcript pipeline, "Extract decisions, action items, and
  context updates" became "changes to what the brain already says", and a new
  step 3 re-invokes the gate ("Admit each item against the tests above, then
  route what passed") at the point where the assistant turns from reading to
  writing.

- **Raw transcripts are deleted after processing, not archived.** Both
  protocols told the agent to move each processed transcript into
  `People/<id>/Sessions/`. Nothing in brainkit ever prunes a vault, and the
  compiler does a full rebuild every cycle, so an agent-fed vault accumulated a
  verbatim record of every exchange its human ever had and re-copied all of it
  into the compiled vault on every run — growing with total conversation
  history, permanently. What the episode leaves behind is now its summary
  alone, which is bound to the admission tests (what was decided and what
  passed, not a retelling) and is what a fact line's `[source::]` cites, so
  attributability is unchanged. The transcript is deleted last, so an
  interrupted routing loses nothing. No code writes or deletes these files —
  the agent does, and `brain writeback` permission-checks a delete exactly as
  it does an edit.

- **`Sessions/` is no longer indexed.** It holds one summary per episode, which
  restates in narrative form what the same routing pass already filed as facts,
  actions and decisions — so indexed, one episode's content sits in the index
  twice, and the two copies double-vote in rank fusion, the failure `doctor`'s
  `dup-near` check exists to name. The files stay on disk,
  stay readable, and stay linkable by path or Obsidian wikilink; they stop
  being search results, backlink sources, and nodes in the typed-relation
  graph. A wikilink into `Sessions/` — a fact line's `[source:: [[the note]]]`,
  for instance — now records as unresolved, exactly as any other target the
  index does not hold. Vaults indexed before this change drop their session
  rows on the next `brain index`; no `--full` is needed.

- **Session summaries and archived transcripts defer to the gate.** Both were
  unconditional, so a meeting where nothing passed still produced a written
  summary and a verbatim retained transcript — in a space that is indexed and
  permanently exempt from duplicate detection. A summary now carries what was
  decided and what passed the tests, not a retelling of the conversation, and
  the archive is explicitly not a place to file things to be found later.
  Retention itself is unchanged: the archive is what a fact line's `[source::]`
  points at.

- **Creating a space needs something to keep in it.** A named third party
  "you work with or track" mints a space with permissions, an `AGENTS.md`, and
  a `Map.md` entry — on a mention. Both protocols now say a name that merely
  came up is not yet a client, and writes into a client space you already own
  carry the tests too: the page holds what we need in order to work with them,
  not everything true about them.

- **`brain doctor` reports a stale master protocol at error, not warn, when
  the admission gate is what drifted** (or when `AGENTS.md` is missing
  entirely). A reworded sentence elsewhere is still a warn — the fix
  overwrites a file an admin may have edited, so it stays a human's call — but
  an out-of-date gate is fail-open, and no other check will ever notice, since
  doctor reads structure and never subject matter. **This can turn `brain
  doctor` red on an existing vault that has not run `brain refresh-protocol
  --write`.** If deploy tooling gates on doctor's exit code, refresh the master
  protocol before upgrading. Compiled per-person vaults are unaffected: they
  regenerate on every compile.

- **The master `AGENTS.md` no longer tells a non-client vault that its
  subjects are paying customers.** `Types in use: family (a paying customer)`
  rendered for any vault with a configured entity noun. The gloss is gone —
  the noun is self-describing in context — and the vocabulary now asks for an
  existing type over a near-synonym, because the relation miner treats each
  new type as a new group.

- The shared Intel section lost its travel-supplier examples ("hotels, DMCs,
  outfitters, villas, cruise, aviation, guides"), which sat a thousand
  characters below the relevance test and were the only concrete subject
  vocabulary an agent had to calibrate against. The folder names are unchanged.

### Added

- **`brain refresh-protocol` prints the diff** when run without `--write`.
  "Differs from the shipped protocol" could not tell an admin whether the
  admission gate had moved or a sentence had been reworded, which are the two
  ends of this command's urgency.

- **`brain doctor` names the charter lever once, at info level**, when
  `_meta/config.yaml` sets no charter, and `brain init` prints the same hint
  on success. Neither is a prompt and neither blocks: `brain init` runs in
  scripts and container builds, and an unset charter is a deliberate default,
  not a defect — relevance falls back to the vault's own space list. The
  `--charter` help text now shows the shape wanted (a subject, not a mission
  statement).

## [0.4.5] - 2026-08-19

### Added
- **Retrieval telemetry.** Every search now records what it returned to
  `<vault>/.brain/retrieval-stats.json`: how many searches ran, how many came
  back empty, which search mode served them, and whether the vector backend was
  degraded. Counts only — never the query text and never a path. Fleet reads
  this to answer a question nothing could answer before: when an agent searches
  its brain, does it get anything back?
- **An opt-in raw query log** for retrieval design work. Off by default. Create
  `<vault>/.brain/retrieval-log.on` to switch it on for one person, and delete
  it to switch it off. While on, each search appends its query and the paths it
  matched to `<vault>/.brain/retrieval.jsonl`, capped at 5 MB. The switch's
  state and age are reported in the stats file so it cannot be left on
  unnoticed.

### Notes
- `.brain/` is gitignored in every compiled vault, skipped by write-back, and
  carried across recompiles, so none of this enters git or a person's vault.

## [0.4.4] - 2026-08-19

### Added

- **Standing corrections: `People/<id>/Corrections/`.** When someone tells
  their agent it got something wrong, the agent writes the correction as a
  file whose `rule:` is one imperative sentence. Every compile renders those
  rules into that person's generated `AGENTS.md`/`CLAUDE.md`, above the
  routing rules, so the agent loads them on every turn instead of having to
  think to search for them. Corrections are personal — they reach only the
  vault of the person who made them; one worth sharing goes to
  `Company/Playbook/` through the existing promotion queue. The rendered
  block is capped at 4,000 characters and a rule renders whole or not at all.
  Running out of room cascades — every rule after the first that does not fit
  is left out too, so what renders depends on the order stated rather than on
  which rules happen to fit — but a rule longer than the whole budget is left
  out on its own and reported separately, never taking healthy rules with it.
  Anything left out, any record missing a `rule:` or a usable `from:` date,
  any the OS will not hand over, and any file misfiled where the loader will
  never see it (another extension, or a subfolder) is reported by `brain
  doctor` as `corrections-budget` and routed to the person who wrote it,
  because a correction that silently fails to take is worse than one never
  made. A correction that is not valid UTF-8 — a smart quote pasted out of a
  document — still renders, with a replacement character where the byte was,
  rather than failing the compile.

## [0.4.3] - 2026-08-18

### Added

- **A health snapshot Fleet can read: `<master>/_meta/cache/health.json`.**
  Every `brain cycle` now writes this file — `brain doctor`'s findings reduced
  to `severity:check` counts, plus the cycle's tamper tallies, the brainkit
  version that produced them, and a UTC timestamp. Counts ONLY: messages and
  paths are dropped at the source (`triage.count_findings`), because finding
  text carries restricted client names and file paths. It lives under
  `_meta/cache/`, which `brain init` gitignores, and a master whose
  `.gitignore` does not cover that path (one predating the 2026-07-21
  template) gets NO file rather than a committable one — `brain cycle` now
  says so in `health_warnings`, as it does for a write that failed or a cycle
  whose triage crashed. A control plane reading the file's absence should read
  it as "cannot say", never as "no findings". **This is the release that
  starts publishing it**: an older brainkit publishes nothing, so a box that
  reads as not-reporting is answered by upgrading it.

### Changed

- `brain cycle --json` and `brain doctor --json` now emit compact,
  single-line JSON instead of indented output. Both are appended to files
  named `.jsonl` by the reference deployment's crons, and indented output
  made those files unparseable line by line. Piping either through `jq .`
  restores the old readability.

## [0.4.2] - 2026-08-18

### Added

- **Documented what a revoke does not undo.** Removing someone from a space
  takes it out of their next compile, but each compiled vault is a git repo:
  notes they could read while granted stay in its history, and a fresh clone
  carries that history. This was true from the start and stated nowhere —
  a gap worth closing precisely because the other limits are spelled out, so
  "revokes apply immediately" was easy to over-read. Now a Limitations bullet
  and a
  [What a revoke does not undo](https://brainkit-docs.vercel.app/concepts/spaces-and-permissions#what-a-revoke-does-not-undo)
  section, both naming the remedy: rotate anything whose value survives being
  read, and purge the server's copy by deleting that person's compiled vault
  and recompiling (the rebuild starts a fresh repo). A clone already on their
  laptop is beyond reach by construction. Behaviour unchanged; a new test pins
  both the limit and the remedy.

### Fixed

- **`brain mcp` now names the argument a caller left out.** A `tools/call`
  missing a required argument used to run the tool anyway with an empty
  string, so the client got whatever that produced downstream —
  `not in index: ` for `brain_links`, `refused: '' is not inside any readable
  space` for `brain_read` — naming neither the argument nor the mistake. Bad
  arguments are now refused before dispatch as JSON-RPC `-32602`, the same
  code an unknown tool already returned, with a message that names the missing
  argument. The check is derived from the `required` list each tool publishes
  through `tools/list`, so it cannot drift from the advertised schema and a new
  tool inherits it. A present-but-blank value is refused the same way; tools
  that require nothing (`brain_recent`, `brain_facts`) are unaffected.

- **`npm ci` now works in `docs/`.** The committed lockfile had drifted from
  `package.json` — `@emnapi/runtime` was pinned where `@emnapi/wasi-threads`
  was required — so `npm ci` exited `EUSAGE` and only `npm install` could
  build the docs. That kept the docs out of any lockfile-respecting build.
  Regenerating preserves every platform-gated dependency (204 Linux-scoped
  entries before and after); a clean `npm ci && npm run build` now succeeds.

### Changed

- **The scaffolded assistant protocol now describes promotions, not just
  shares.** A new vault's protocol documented the delegated-decision path for
  space shares in full while saying nothing about the promotion equivalent
  added in 0.4.0 — including the rule that promotions into the shared space
  are decided at the dashboard and never in-vault. Existing vaults are
  unaffected; the protocol is written once at scaffold time, so this reaches
  new vaults only. The behaviour it documents was already live: a pending
  promotion's decision recipe is generated into the decider's `Shares.md`
  regardless.

## [0.4.1] - 2026-08-18

### Changed

- **`brain status --master --json` / `/api/stats`: two payload fields removed,
  one added.** `promotions_pending` entries gain `eligible_approvers` — the
  person ids `may_approve` admits for *that* item — and `people` entries lose
  `roles` and `teams`, which existed only to let the dashboard re-derive that
  same rule in JavaScript and have no remaining consumer.

  **Upgrading:** nothing to do unless you script against those payloads.
  `roles`/`teams` shipped in 0.4.0 only and were never documented; if you were
  reading them to work out who may approve something, read
  `eligible_approvers` instead — it is the answer rather than the inputs.
  `promotions_pending`'s full field list is now documented in the
  [CLI reference](https://brainkit-docs.vercel.app/reference/cli).

### Fixed

- **The dashboard no longer keeps its own copy of the approval rule.**
  `may_approve` was encoded twice — once in Python, once as a regex in
  `admin.js` — with nothing able to hold the two in sync, and no JavaScript
  suite in which a divergence could be caught. Eligibility is now resolved
  server-side per pending item and served in the payload; the dropdown filters
  on that list. The server always enforced on `approve()`, so a drift would
  have surfaced as a refused approval the UI had already offered — a
  confusing way to learn about a bug.

  This also corrects the empty-state message, which asked whether the org had
  *any* admin. That was the right question when only admins could approve and
  the wrong one afterwards: an org with leads and no admin can still clear its
  `Teams/` items, but was told nothing could be approved.

### Added

- **Working cron jobs for both human gates**, replacing the prompt drafts that
  shipped in 0.4.0. `deploy/agents-box/cron-jobs/brain-decisions-digest.py`
  runs per person under `hermes cron --no-agent`;
  `deploy/brain-box/brain-queue-digest.sh` runs on the brain box from host
  cron. Both print nothing when nothing is pending, so nothing is delivered —
  silence is mechanical rather than an instruction a model has to remember,
  which is what stops a daily digest becoming noise people filter.

  The prompts they replace could not have worked as written: the admin one
  called `brain promotions list --master` from an agent container, and agents
  hold no master access by design. Verified against a live container,
  including a real scheduler-driven run; the README's install steps are now
  the commands that were actually run. Two hermes gotchas are documented
  there — `--script` resolves `$HOME/scripts/` rather than the
  `~/.hermes/scripts/` its `--help` claims, and `hermes` is not on `PATH`
  under `docker exec`.

## [0.4.0] - 2026-08-18

### Changed

- **Who may approve a promotion is now a permission rule, and it moved twice.**
  Approval used to accept any person id in `_meta/org.yaml`; it now accepts
  only someone entitled to approve *that* promotion — an admin for any target,
  or a `lead` on team T for a `Teams/T/…` target. The shared space and entity
  spaces stay admin-only. One function, `may_approve` in `brain/promotions.py`,
  is the whole rule; the CLI, the dashboard API, and the in-vault seam all
  inherit it.

  **Upgrading:** if a non-admin has been approving promotions, either give them
  `roles: [admin]` in `_meta/org.yaml`, or — if their approvals were all into
  one team's space — give them `roles: [lead]` with that team in their `teams`.
  Already-approved notes are untouched. Nothing changes for an org where an
  admin has always approved.

- **New vault-layout convention: `People/<pid>/PromotionApprovals/`.** A
  person's own space gains a second decision folder beside the existing
  `Approvals/` (which remains shares-only). Promotion ids and share ids are
  both free-form slugs and can collide, so they get separate folders rather
  than a shared one with a discriminator key. No migration: the folder is
  created by whoever first writes a decision into it, and a vault without one
  behaves exactly as before.

### Added

- **Team leads approve promotions into their own team's space, from their
  own vault.** `may_approve` routes `Teams/<team>/` targets to anyone with
  `role: lead` on that team, mirroring how share requests already route.
  Leads get a **Promotions awaiting your decision** section in `Shares.md`
  showing what would be published (body, or a diff for `patch`), and decide by
  writing `People/<lead>/PromotionApprovals/<promo-id>.md`; `brain cycle`
  applies it after re-checking eligibility. Company-wide promotions are never
  decidable in-vault — they stay at the dashboard where the diff and audience
  warning are visible. `brain doctor` surfaces delegated promotion decisions
  for 30 days. New `brain cycle --json` fields: `promotion_decisions_applied`,
  `promotion_decisions_refused`, `promotion_tampering`.

- **Two ready-made cron prompts for the human gates**, in
  `deploy/agents-box/cron-prompts/`. Both gates are *pull* — `Shares.md` is
  always current, but nothing tells anyone to open it. A per-person nudge
  reports what is waiting and records the decision its human gives; an admin
  queue nudge reports depth and age and deliberately refuses to decide, so
  company-wide publishing stays at the dashboard where the diff and audience
  warning are visible. Both stay silent when nothing is pending. Prompts only —
  no code, no new authority.

### Fixed

- **Promotion approval now requires `role: admin`.** The docs have always said
  approval is an admin's call — "unlike promotions, that approval isn't always
  an admin's call" is how the shares routing table draws the contrast — but
  `approve()` only ever checked that the approver appeared in
  `_meta/org.yaml`. Any colleague could be recorded as `approved-by` on a
  promotion publishing to the whole company; the intended rule was enforced
  purely by who could reach the master box.

  The check now lives in `may_approve(person, target_path, shared)`, the
  promotions counterpart to `shares.may_decide`, and the core `approve()` call
  is the single place it runs — so the CLI, the dashboard API, and any future
  caller inherit it rather than reimplementing it. See **Changed**, above, for
  the resulting rule and what to do about it.

- **The in-vault decider section leaked content from spaces a lead cannot
  read.** The section listing a lead's decidable promotions filtered on
  `may_approve` — role and team membership — and never on read access. Where an
  exact `spaces.yaml` rule shadowed the `Teams/*` wildcard (exact beats
  wildcard), a lead was shown the current bytes of a file absent from their own
  compiled vault, carried in by the `patch` diff. Now intersected with
  `can_read`, failing closed, with a cross-vault regression test. Found in
  review before release; no shipped version was affected.

- **A promotion body containing a code fence could break out of it.** The body
  is rendered into the lead's `Shares.md` inside a fenced block; a body
  carrying its own ``` sequence closed the fence early and bled into the note's
  structural markdown — including the recipe telling an agent how to record a
  decision. Fence length is now derived from the content.

- **Docs claimed an approval story the code no longer told.** The HTML
  explainers described the dashboard's approver dropdown as listing "the
  company's people," and named the admin as the identity who approves shares —
  which had already been untrue since share decisions began routing to
  recipients and team leads. One also promised that an employee's agent tells
  them when a share goes live; nothing did, and that sentence now describes
  what the vault actually records.

## [0.3.6] - 2026-08-14

### Fixed

- **SOUL.md is three-way merged on an image upgrade, not overwritten.** Four
  agents lost their names to the previous behaviour.

  The re-sync is a dpkg-conffile pattern — overwrite from the image only when
  the live file still matches what we shipped — but the sentinel recorded the
  *live* hash after every re-sync, including on the branch that had just
  decided the file was locally modified. A customised SOUL therefore became
  its own baseline, and on the next image change was declared unmodified and
  replaced. It survived exactly one upgrade and died on the second.

  Recording the image's hash would have stopped the loss while freezing every
  shipped SOUL improvement, because the fleet customises every agent's SOUL.
  So instead `.company-brain-soul.base` now keeps the exact SOUL.md the image
  last installed, and an upgrade merges (last-shipped → now-shipped) into the
  live file with `git merge-file`. Both sides survive.

  A conflict **keeps the local file** and logs where to reconcile, rather than
  writing conflict markers into a file the agent reads as instructions — so a
  conflicting shipped change is not applied until somebody acts on the log.

  Agents upgrading from 0.3.5 or earlier have no recorded base; the first
  upgrade after this falls back to the old comparison and records one.

## [0.3.5] - 2026-08-14

### Added

- **CLI for Microsoft 365 in the agent image** (`@pnp/cli-microsoft365`,
  pinned). This is how an agent reaches Outlook mail and calendar, OneDrive
  and Teams. Installing it here rather than from the job that connects an
  account makes the version a property of the image, so upgrading it is a
  brainkit release rather than a per-agent step.

  Installed to the default global prefix, deliberately **not** `/opt/data` —
  that is the runtime volume, and a build-time write there is masked when the
  volume mounts.

  `CLIMICROSOFT365_NOUPDATE=true` is set alongside it. The CLI's update notice
  prints on stdout, and the device-code prompt is parsed out of that stream
  when an agent signs in; a nag arriving mid-output is a parse failure with no
  obvious cause.

  **Migrating an agent that had this hand-installed:** the runtime `PATH` puts
  `/opt/data/.local/bin` ahead of `/usr/local/bin`, so a copy on the volume
  shadows the image's indefinitely. Remove the hand-installed copy, or the
  pinned version is a fiction.

## [0.3.0] - 2026-07-31

The shared space stops being called `Company`. A household runs `Family/`, a
solo brain runs `Home/`, and a company keeps exactly what it had — the name is
now a per-vault setting rather than a hardcoded path.

**Nothing to do for existing vaults.** The `shared:` key is written only when
it is not the default, so a default vault's `config.yaml`, compiled manifests,
and `brain init` output are byte-for-byte what 0.2.1 produced (the scaffold's
git tree hash is pinned by a test).

The name is fixed at `brain init --shared` and has no rename command — unlike
the entity tree, whose `brain rename-entities` counterpart still exists. Pick
it at the start.

### Added

- `brain init --shared` names the shared top-level space (default `Company`) —
  a household can run `Family/`, a solo brain `Home/`. The name is fixed after
  init. New optional `shared:` key in `_meta/config.yaml`; compiled-vault
  manifests carry a `shared` key only when it is not the default.
- `docs/guides/family-brain` — running brainkit for a household.

### Changed

- `_meta/config.yaml` schema: new optional `shared:` key. **Nothing to do for
  existing vaults** — a missing key means `Company`, and every output
  (scaffold, compiles, doctor) is byte-identical to before.

### Fixed

- Sharing a subfolder of the shared space is now refused at request time under
  any shared name (previously a silent no-op grant under a renamed top).
- Share grants and revokes on a vault with a non-default `shared:` no longer
  fail against the default name. A revoke was the worse half: it was refused
  inside the sweep's per-request guard, so it left the access in place with no
  outcome, no inbox note, and no log entry, every cycle.
- `brain rename-entities` no longer drops a non-default `shared:` key from
  `_meta/config.yaml`.

## [0.2.1] - 2026-07-29

Stops agents paging their users about our maintenance. Nothing here changes a
vault layout, a `_meta` schema, or a permission rule.

### Changed

- **Gateway lifecycle notifications are off by default** for `telegram` and
  `email` in the company-brain profile. The hermes gateway broadcasts
  "Gateway shutting down" / "Gateway online" to each platform's home channel on
  every restart — but on a managed fleet a restart is always an operator action
  (image roll, compose regen, box reboot), so the person on the other end gets
  paged about a maintenance window they can do nothing with.

  Pinned per platform at the **top level** of `config.yaml`, not under
  `gateway.platforms` — that nested path is the headline case of hermes #34067,
  written without complaint and then never read. A block naming only this key
  does not enable the platform; enablement still comes from `TELEGRAM_BOT_TOKEN`
  or the four `EMAIL_*` vars.

  One tradeoff worth knowing: the same flag silences the per-active-session
  "your task was interrupted, message me and I'll resume" note. Hermes has no
  separate control for the two.

### Fixed

- **First boot heals the flag on agents that already exist.** The profile
  template alone only ever reaches a new volume, because `config.yaml` is never
  re-synced — hermes rewrites it at runtime and regenerating would discard live
  settings, including the model an operator chose. Without the heal, every agent
  provisioned before this release would keep pinging forever, as would any
  restore from an older backup.

  The heal uses `hermes config set` (a real YAML merge; a shell append would
  produce a duplicate top-level key and an unparseable file) and fires **only
  when the key is unset**, so an operator who deliberately turns notifications
  back on is not overridden on the next boot — the same "only replace what we
  know we wrote" rule `SOUL.md` already follows.

## [0.2.0] - 2026-07-27

Makes the package publishable to PyPI, and makes a deployment able to say what
it is running. The minor bump is for `brain --version`; nothing here is
breaking, and no vault layout, `_meta` schema, or permission rule changed.

### Added

- **`brain --version`**, which answers "what is this box running?" over ssh or
  `docker exec` — the version was previously reachable only through the MCP
  `initialize` handshake. It reports the installed version, plus the commit when
  the version alone would not identify the code: a git install records its
  resolved revision under [PEP 610](https://peps.python.org/pep-0610/), so a box
  provisioned from `git+…` describes itself with nothing stamped in by hand. A
  released install reports no revision, correctly — the version already
  identifies the code exactly. See
  [Knowing what is deployed](https://brainkit-docs.vercel.app/guides/reference-deployment#knowing-what-is-deployed).
- **A tag-driven release workflow** (`.github/workflows/release.yml`). Pushing
  `vX.Y.Z` builds, verifies, publishes to PyPI via
  [Trusted Publishing](https://docs.pypi.org/trusted-publishers/), and attaches
  the artifacts to a GitHub release. No API token is stored anywhere; PyPI trades
  a short-lived GitHub OIDC token for an upload token scoped to this repo and
  workflow, and signs [PEP 740](https://peps.python.org/pep-0740/) attestations
  with it. `workflow_dispatch` runs the same path against TestPyPI. The runbook,
  including the one-time PyPI setup, is in
  [CONTRIBUTING.md](https://github.com/joedanz/brainkit/blob/main/CONTRIBUTING.md#cutting-a-release).
- Four release gates, each for a failure that is unfixable after upload — a PyPI
  version number can be yanked but never reused: the git tag must match the
  packaged version, the sdist must not have swallowed a build tree, the vendored
  fonts must ship their license, and the long description must render.
- `tests/test_packaging.py` guards the PyPI-facing surface, which nothing else
  exercised.

### Changed

- **The agents-box image installs brainkit from git rather than copying the
  working tree.** Nothing outside `deploy/agents-box/` crosses into the image
  now, so a container is traceable to a commit anyone can fetch — and it is what
  lets the image describe itself, since a VCS install records its revision where
  `brain --version` reads it. Build a specific one with
  `REF=<sha|tag|branch> deploy/agents-box/build-image.sh`. Operator-facing only;
  no change to what runs inside the container.

### Fixed

- **A new agents-box image did not reach the agents running on it.** First boot
  gated on the mere existence of `/opt/data/.company-brain-installed`, so the
  company-brain profile was copied once and never again: a newer image could
  land, the container be recreated onto it, and `SOUL.md` and `skills/` stay at
  whatever the original build shipped, with nothing recording *which* build had
  been applied so nothing could detect the drift. The sentinel now records the
  build (`brain --version` in full, so this keeps working once the image installs
  a release, which has no revision to report) and re-syncs when it differs.
  What re-syncs is deliberately narrow: `skills/` is refreshed, `SOUL.md` only
  when untouched since we wrote it — the hash we shipped is recorded, so an edit
  someone meant is preserved and the refusal logged — and `config.yaml` never,
  because hermes rewrites it at runtime and regenerating it would discard live
  settings including the operator's chosen model. A `SOUL.md` that is *missing*
  rather than edited is restored on the next boot, so a partial backup restore
  heals itself. **If you run the agents box, roll your containers onto a fresh
  image** — this is the release that starts propagating profile changes.

- **The package metadata was almost empty.** The published 0.1.1 wheel carried a
  name, version, summary, license, and dependencies — and nothing else. With no
  `readme` key the PyPI project page would have shown a single summary line above
  a blank body, with no link to the docs, the repo, or this changelog, and no
  classifiers to be found by. Now sets `readme`, `authors`, `keywords`, twelve
  classifiers, and five project URLs.
- **README images would have been broken on PyPI**, which does not resolve
  relative paths the way GitHub does. All nine relative references — the demo
  GIF, both dashboard screenshots, and six file links — are now absolute.
- `brain mcp` no longer restates its version in a second place. `SERVER_INFO`
  reads it from installed metadata, so a release cannot report a version its
  artifact doesn't have; a test asserts the two agree.

## [0.1.1] - 2026-07-24

A licensing fix and the documentation 0.1.0 should have shipped with. No
behavior changes.

### Fixed

- **The vendored fonts now carry their license.** `src/brain/assets/vendor/fonts/`
  redistributes eight `.woff2` binaries under the SIL Open Font License 1.1,
  whose section 2 permits redistribution only "provided that each copy contains
  the above copyright notice and this license". The 0.1.0 wheel and sdist
  shipped the fonts without it. `OFL.txt` now sits beside the binaries, carrying
  the license text and the copyright notices for all three families, and is
  present in both build artifacts. **If you are redistributing 0.1.0, upgrade** —
  this is the only reason to.
- The docs homepage was titled `brainkit — brainkit`, because the site composes
  `{page title} — {site name}` and both were the same word.
- Corrected a claim in the vendored-assets README: none of the three font
  families reserve a font name, so the OFL's Reserved Font Name clause
  constrains nothing about their use here.

### Added

- **A Limitations section in the README.** It previously said its limits were
  "spelled out below rather than hidden"; they were not spelled out anywhere.
  Every entry is measured or read out of the code — disk amplification,
  last-write-wins on concurrent edits, the dashboard's lack of authentication,
  what the embedding provider sees, and where scale has actually been tested.
- Three operator questions that were undocumented, each placed where someone
  already looks for it:
  - **Disk sizing** ([reference deployment](https://brainkit-docs.vercel.app/guides/reference-deployment#sizing)) —
    disk scales with readers × shared content, not with master size. Measured:
    1 MB of master content and ten people compiles to 9.2 MB, or 13.8 MB
    indexed. `.git` is 57% of a vault. Includes a warning that a compiled vault
    is *not* a disposable artifact — it is the git remote its owner pushes to.
  - **Concurrent edits** ([spaces & permissions](https://brainkit-docs.vercel.app/concepts/spaces-and-permissions#two-people-one-file)) —
    two people writing one file in a shared writable space is last-write-wins,
    with no merge and no warning. Personal spaces cannot collide.
  - **Index schema upgrades** ([retrieval](https://brainkit-docs.vercel.app/concepts/retrieval#upgrading-across-a-schema-change)) —
    an older index rebuilds itself fully; a newer one refuses to open and names
    the fix.
- The README command table lists all 18 subcommands. `graph`, `triage`, and
  `rename-entities` were missing.

### Changed

- `aiohttp` floor raised to 3.14.3 (the 3.14.1 floor remains a security bound —
  see the note in `pyproject.toml`).
- Docs toolchain: `react`, `react-dom`, and `vite` patch/minor bumps. Cleared
  every fixable npm advisory; the three that remain are documented with why
  taking them would mean downgrading Holocron past a working deploy.
- CI runs a lint gate (pinned `ruff`), a 3.12/3.13/3.14 matrix, and a packaging
  check that builds with build trees present and asserts the sdist did not
  absorb them.

## [0.1.0] - 2026-07-24

First tagged release. Everything below already worked; this marks the point it
became something you can pin.

### Added

**The compiler and its guarantee.** A deterministic `(master commit, person) →
filtered vault` build. Each person's copy holds only the spaces they may read,
links to notes they can't see are stubbed rather than dangling, and the build
fails closed — a bug can only ever show *less*. Vaults swap into place in two
phases, so a crash mid-run leaves every vault either wholly refreshed or wholly
previous, never half-written, and the next run repairs the tombstone.

**Spaces and permissions.** `_meta/spaces.yaml` decides who reads and writes
what, by person, team, or role, with wildcards bound to the reader's own
identity. Third-party spaces are deny-by-default.

**Write-back.** Edits made in a person's vault are validated server-side against
their write scope before touching master. One out-of-scope path rejects the
whole change set. A manifest of post-processing hashes keeps per-person link
stubbing from registering as phantom user edits.

**Promotions.** The only route from a private space to a shared one, with a
human approving every publish. `create`, `append`, and `patch` modes; `patch`
fails closed if the target moved since the draft was queued.

**Shares.** People request read or write access to spaces they own via their own
vault, and the share's decider approves — the recipient for a person-share, a
team lead for a team-share, an admin for company-wide. Revokes apply
immediately.

**Intake.** `brain ingest` is the safe server-side primitive that can only write
into one person's Inbox; `brain webhook` serves it over signed HTTP with
Standard Webhooks HMAC verification, replay dedup, and per-source rate limits.

**Retrieval.** Per-vault hybrid search — keyword, optional semantic, and
Personalized PageRank over the note graph — built only from that vault's own
compiled slice, so search inherits the compiler's boundary by construction.
Reached from the CLI or over MCP.

**MCP server.** A dependency-free stdio server exposing six read-only tools
(`brain_search`, `brain_read`, `brain_links`, `brain_graph`, `brain_recent`,
`brain_facts`) to any MCP client.

**Typed relations and facts.** Five frontmatter relations (`up`/`down`, `same`,
`prev`/`next`) with derived inverses, plus structure mined from folders, date
sequences, and shared entity types. Fact lines carry `[from::]`/`[until::]` and
a source, so the vault can answer what was true on a date — and what it believed
on a date.

**Operations.** `brain cycle` runs the whole loop on a schedule; `brain doctor`
checks integrity across 20+ checks; `brain triage` routes findings into people's
inboxes; `brain status`, `brain dashboard`, and a generated `Map.md` per vault
answer "what's in here?".

**18 subcommands** in all, documented with their flags and exit codes in the
[CLI reference](https://brainkit-docs.vercel.app/reference/cli).

[Unreleased]: https://github.com/joedanz/brainkit/compare/v0.6.2...HEAD
[0.6.2]: https://github.com/joedanz/brainkit/compare/v0.6.1...v0.6.2
[0.5.1]: https://github.com/joedanz/brainkit/compare/v0.5.0...v0.5.1
[0.5.0]: https://github.com/joedanz/brainkit/compare/v0.4.11...v0.5.0
[0.4.11]: https://github.com/joedanz/brainkit/compare/v0.4.10...v0.4.11
[0.4.10]: https://github.com/joedanz/brainkit/compare/v0.4.9...v0.4.10
[0.4.9]: https://github.com/joedanz/brainkit/compare/v0.4.8...v0.4.9
[0.4.8]: https://github.com/joedanz/brainkit/compare/v0.4.7...v0.4.8
[0.4.7]: https://github.com/joedanz/brainkit/compare/v0.4.6...v0.4.7
[0.4.6]: https://github.com/joedanz/brainkit/compare/v0.4.5...v0.4.6
[0.4.5]: https://github.com/joedanz/brainkit/compare/v0.4.4...v0.4.5
[0.4.4]: https://github.com/joedanz/brainkit/compare/v0.4.3...v0.4.4
[0.4.3]: https://github.com/joedanz/brainkit/compare/v0.4.2...v0.4.3
[0.4.2]: https://github.com/joedanz/brainkit/compare/v0.4.1...v0.4.2
[0.4.1]: https://github.com/joedanz/brainkit/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/joedanz/brainkit/compare/v0.3.6...v0.4.0
[0.3.6]: https://github.com/joedanz/brainkit/compare/v0.3.5...v0.3.6
[0.3.5]: https://github.com/joedanz/brainkit/compare/v0.3.4...v0.3.5
[0.3.4]: https://github.com/joedanz/brainkit/compare/v0.3.3...v0.3.4
[0.3.3]: https://github.com/joedanz/brainkit/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/joedanz/brainkit/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/joedanz/brainkit/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/joedanz/brainkit/compare/v0.2.1...v0.3.0
[0.2.1]: https://github.com/joedanz/brainkit/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/joedanz/brainkit/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/joedanz/brainkit/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/joedanz/brainkit/releases/tag/v0.1.0
