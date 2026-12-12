<p align="center">
  <img src="docs/images/urbk.png" alt="urbk icon" width="112">
</p>

<h1 align="center">urbk</h1>

<p align="center"><em>Consistent, encrypted, verified backups of everything your Unraid server runs.</em></p>

Backup and restore for an Unraid server: its Docker containers, compose
stacks, VMs, boot drive and user shares. urbk finds what the server runs,
backs it up consistently into an encrypted, deduplicated
[restic](https://restic.net) repository, checks that the backups restore, and
puts things back when a container, a VM, a share or the whole server needs
rebuilding.

It runs on the server itself, as a plugin with its own page under
Settings > User Utilities, or as **Backups** on Unraid's top bar if you
choose, and needs no account or cloud service of ours.

## Install

urbk needs Unraid 7.4.0-rc.1 or later. In Unraid, open **Plugins**, then
**Install Plugin**, paste this address and press **Install**:

```
https://github.com/guyp2k/urbk-release/releases/latest/download/urbk.plg
```

The address must start with `https://`, with nothing before it: Unraid
reads anything else as a file name and fails with an XML parse error.

Unraid's Plugins page then says when a newer urbk is out and updates it from
there. Each release on this page holds the plugin file and the package it
installs; the package is checked against the SHA-256 the plugin file names.
The [user manual](docs/manual.md) walks through every tab, and support is
through this repository's issues.

## Why not just rsync?

Many Unraid servers are backed up with rsync scripts or Syncthing, which keep
a mirror: a second copy that looks like the first. A mirror copies mistakes as
faithfully as it copies files. urbk keeps versions instead.

| | rsync or Syncthing mirror | urbk |
|---|---|---|
| A folder deleted by mistake | deleted on the copy at the next sync | still in every earlier backup |
| Files encrypted by ransomware | the encrypted files replace the good copy | backed up as a new version; the clean versions stay until the keep rules drop them |
| Going back to last Tuesday | not possible, unless you script dated copies | pick any kept backup in the Backups tab |
| A 60 GB VM disk that changed a little | copied again, or kept twice | only the changed chunks are stored |
| A copy on someone else's storage (B2, S3, a friend's NAS) | readable by whoever runs that storage | encrypted; the storage sees only scrambled chunks |
| Knowing the copy is good | you find out when you need it | verify reads backups back and restores samples on a schedule |
| Containers and VMs mid-write | copied as they are, possibly half-written | stopped or snapshotted for a consistent copy, then started again |
| The server itself dies | rebuild by hand from your notes | attach the destinations from their recovery sheets, adopt the old server ID, recover the jobs, restore |

What a mirror does better: you can open the copy in any file manager. With
urbk you press Browse… beside any share or boot drive backup in the Backups
tab to look through its files, read only, and stage the ones you pick into a
folder.

urbk stores backups with [restic](https://restic.net), a widely used
open-source backup engine. A repository urbk writes can be read with restic
alone, with the location and password on its recovery sheet and the
location's own credentials.

## What it backs up

| Item | Backed up | Restored as |
|------|-----------|-------------|
| Docker container (Unraid template) | template XML, its appdata and other in-scope mounts, named volumes, image reference and digest | the container recreated from its template, data back in place |
| Compose stack (compose.manager) | project folder, `.env`, override, mounts and volumes of its containers, each service's image digest | the stack back in place, brought up on the recorded images |
| VM (libvirt) | domain XML, NVRAM (UEFI), TPM state (swtpm), every file or zvol disk | the VM defined again with its disks, NVRAM and TPM state, or one of its disks staged as an image beside it, the VM left untouched |
| Boot drive | `/boot`, except the Unraid release files and urbk's own secrets | the whole boot drive, or only the files and folders you pick, staged into a folder for you to copy back |
| User share, or a folder of one | its files on every disk and pool that holds them, with excludes you choose | the chosen files and folders, into a new folder of their own or over the live share after a preview you confirm |

A job holds either server items (containers, stacks, VMs, the boot drive) or share
items, never both, so a long share backup never holds up the backups of the
server itself.

## Where it keeps backups

Any destination restic can reach, set up from the Destinations tab:

- a folder on a pool, a user share or an external drive of this server;
- SFTP, with a key urbk makes and a host key you confirm;
- S3, AWS or any S3-compatible service, Google Cloud Storage included (with an
  HMAC key); Backblaze B2;
- an SMB or NFS share on another machine, which urbk mounts only while it
  uses it;
- OneDrive or Google Drive, through urbk's own pinned copy of
  [rclone](https://rclone.org). You sign in once with rclone on a computer
  with a browser (with your own Google OAuth client for Google Drive) and paste
  what `rclone config show` prints; urbk keeps it private and keeps only the
  keys that drive signs in with. Connect Drive lists the drive's folders and
  marks the ones already holding a backup. Cloud drives throttle heavy traffic
  (Google Drive takes about 750 GB a day), so they suit the boot drive,
  appdata and VM definitions rather than large shares.

Each destination has its own repository password, shown once on a recovery
sheet you download and confirm by typing it back before its first backup. The
sheet also prints this server's ID, which a replacement server adopts.
Upload and download limits, the most a prune repacks, and how much a verify
reads are set per destination.

## How it works

```mermaid
flowchart LR
  D[discover] --> B[backup<br/>stop, snapshot, start, read]
  B --> R[(restic repository<br/>encrypted, deduplicated)]
  R --> F[forget and prune<br/>keep rules]
  R --> V[verify<br/>read back, restore check]
  R --> T[boot test<br/>isolated copy of a VM]
  R --> S[restore<br/>staged, then swapped]
```

- **Discovered, not typed in.** Containers, stacks, VMs, shares, their
  mounts, disks and datasets come from the server itself.
- **Down for seconds, not for the whole backup.** On ZFS, a running
  container or stack is stopped only while urbk takes a snapshot of its data,
  then started again and read from the snapshot while it runs; a container is
  typically back in about three seconds. A VM is shut down only for its
  snapshot and booted again before its disks are read. Off ZFS, an item is
  stopped for its read and started again. Either way the backup is
  application-consistent. A share is read through read-only mounts of each
  disk and pool that holds it. When a backup can only be crash-consistent,
  its record says so.
- **Crash-safe.** Every step that changes the server is journaled. If a run
  dies part way, the next urbk command replays the journal: it starts again
  what it stopped, puts back or finishes a restore that was cut short, and
  removes a boot test's isolated copy of a VM, never a VM of yours.
- **Nothing left running.** Each run's processes are kept together, restic
  and rclone included. A run that leaves something running as it ends says
  what, and what a run that died had started is ended before anything else
  runs, its progress line included.
- **A hung mount never hangs the page.** A urbk stuck where no signal reaches
  it, as on an NFS or SMB mount that stopped answering, is given up on a few
  seconds after its time limit, and the page says so instead of waiting on it.
  A mount that a Ctrl-C, an Abort or a server that stops answering cuts short
  is never left mounted behind it, even one the server finishes after urbk
  has stopped waiting.
- **Restores stage first.** A restore writes beside the live copy and swaps it
  in, keeping the previous copy; if the swap fails, it rolls back. A share
  restore writes into a new folder of its own, or over the live share only
  after a preview of what it writes over that you confirm. The boot drive, and
  a single VM disk, are only ever staged into a folder; the live ones are never
  written. The staged boot drive says what not to copy onto a server that is
  already running: `config/super.dat`, `config/pools` and the `config/*.key`
  files, which hold the old server's drive assignments and license.
- **The copies a restore kept, in one place.** A container, VM or stack
  restore keeps the copy it replaced beside the live one, and urbk never
  removes it by itself. Backups, Previous Copies lists each one with the item
  it was restored over, when, and the space it takes. Discard removes one
  after asking, and is refused while a process or a container still has it
  open or mounted. A copy you removed by hand shows Missing, and Forget drops
  its line without touching the disk.
- **A share restore keeps the copy the share showed.** Of a file on more than
  one pool or disk, the copy restored, and the one Browse… shows, is the one
  Unraid reads first, starting with the share's primary pool. A restore says
  the folder its files are in and which copies it kept. A restore over the
  live share of a folder with hundreds of thousands of files previews in
  about a minute or less, not half an hour.
- **A compose stack is backed up whole.** Its containers are read with it,
  so the Jobs tab greys them and says on hover which stack backs them up. A
  job that still lists one beside its stack records it as covered by the
  stack rather than failing it. Its services stop and start in dependency
  order, those that don't depend on each other together, so a stack is down
  for one stop grace per wave rather than one per service.
- **Says which service had to be killed.** A service that does not stop
  within urbk's stop grace is killed by Docker, and the run names it and says
  how long its stop took, with a hint on what to change.
- **Find a backup fast.** The Backups tab filters a job's items by name, and
  for a job holding several kinds, shows only containers, stacks or VMs.
- **Restore one item or a whole run.** Pick an item and one of its backups, or
  pick a backup run and tick several of its containers, stacks and VMs to
  restore them one after another, stopping at the first that fails.
- **Delete what you no longer need.** Delete one backup, several from the same
  run, or a job together with all its backups. Deleting an item's only backup
  asks you to type its name, and the space comes back at once or at the
  destination's next scheduled prune, your choice.
- **Long backups share the server.** A first backup of a big share can take
  days. It runs in steps, each saved as a snapshot as it finishes, and gives
  urbk's lock up between steps so the server's own backups still run; the
  Dashboard shows the step it is on, the bytes backed up so far, and when the
  item it is on started as well as the run. Before the first run of a job
  of shares to a destination that is not a local folder, urbk estimates its
  size and the time and cost it will take, and waits for you to confirm.
- **A backup counts once it restores.** Verify reads part of a repository's
  data back on a schedule, in rotation, and restores a sample of each item;
  boot test starts a VM's newest backup as an isolated copy with no network
  and no host devices, then removes it.
- **Pause a job without losing its schedule.** A paused job keeps its
  backup and verify schedules, but neither runs on them until you clear
  Paused; Run Now still works, and the Dashboard shows it as Paused.
- **See at a glance whether the server is protected.** The Dashboard's
  Health panel counts jobs, last runs OK, never run and not OK, and warns
  about what needs you: no schedule, a paused job, items in no job, a run,
  verify, check or
  prune that did not pass or is overdue. It says all is well only when every
  job is scheduled, not paused, and last ran OK, every item is in a job, and every verify,
  check and prune ran on time and passed. Unprotected lists the containers,
  stacks and VMs no job backs up, A to Z with a filter by name, without
  listing shares, which would wake sleeping disks. A job's, destination's or
  run's name on the Dashboard opens it on its own tab.
- **Backed up some other way? Say so.** An item another tool already backs
  up, a VM your own snapshot script copies or a container whose appdata
  another plugin saves, can be marked Backed Up Elsewhere with a line saying
  what backs it up and where the copies are. It leaves Unprotected for its own
  panel, and Health counts it apart, "by your word", since urbk neither backs
  it up nor checks it. Tick several items, or Select All on a filtered list,
  and mark them with one form; they are all marked or none are. urbk refuses a
  mark on an item a job already backs up, and a job that starts backing an
  item up takes its mark away.
- **Failures you can read.** A check that a cloud destination did not answer
  names each read that went unanswered once, with how many times it was
  tried, instead of restic's every retry, and says it found no damage. A long
  error in a table shows three lines and More, which opens the rest in place.
- **Keep rules you can see.** As you type a job's keep rules, the job editor
  says how many backups of each item they hold and how far back, on the job's
  own schedule, with a timeline whose dots name the rules that keep them.
- **Lose the server, keep the backups.** A new server needs only the
  recovery sheets: attach each destination with its password, adopt the old
  server's ID in Settings, Server Recovery, and list each destination's jobs
  to recover the ones whose files died with the boot device. Restore the boot
  drive first, then everything else. Before it asks, Adopt Server ID checks
  every destination and says when, where and by which machine the ID was last
  claimed, so a server that is still running is not adopted by mistake. urbk
  refuses an adopt that would strand backups or that names an ID no
  destination holds.
- **Restore the boot drive, then give back what it leaves out.** urbk's
  backups of the boot drive leave out its secrets, so a destination brought
  back with the boot drive returns without its password, and a remote one
  without its credentials too. The Destinations tab lists each one as
  Password Missing; its editor asks for the password from its recovery sheet
  and exactly the credentials it lacks (an SMB login, S3 keys, an rclone
  config, or a new SFTP key and the server's host key to pin), and opens the
  repository with them before anything is saved, so a wrong password changes
  nothing.
- **One server ID, one machine.** Every claim urbk writes on a destination
  names the machine that wrote it, so a second server running under the same
  ID is refused before it writes anything. A server whose state folder was
  rebuilt says so with This Is Still This Server in Settings, Server
  Recovery, and its next backups take its claims back. After a backup the
  claim is written before any old backup is forgotten, so a backup that cannot
  show its server still writes to a destination forgets nothing there.
- **Stopped is not failed.** A backup, check or prune you stop, from the
  Dashboard or by stopping the array, reads Stopped in grey, even when it
  stops before its first item, with its retention skipped and nothing
  forgotten; only a run that went wrong reads Failed.
- **Stopping the array is safe.** urbk stops its runs and releases every disk
  before Unraid unmounts them, and starts nothing until the array is back.
- **Secrets stay off the command line.** Passwords and keys live on the boot
  drive, readable by root only, and reach restic through files. A location's
  credentials are scrubbed from urbk's errors, notifications and records.
- **A busy repository says so.** When another task holds a repository, the
  Backups tab says which task and since when, and lists its restore points
  by itself once that task ends, instead of showing restic's lock error. A
  backup, verify, check, prune or restore that finds its repository held by a
  task still running waits up to ten minutes for it rather than failing at
  once, and Running Now says whose lock it waits for: the host, the process
  and since when. The line goes as soon as the lock is free.
- **A lock a crashed run left clears itself.** When a restic on this server
  stopped without removing its lock (killed, crashed, or the server lost
  power), the next backup, prune or delete removes that lock at once and goes
  on, without waiting for it and without failing until someone runs
  `restic unlock` by hand.
- **A lock another server left, removed when you say so.** A destination's
  Locks section lists each lock on its repository: which host took it, its
  process, when and its kind, and whether it is this server's. Remove Locks
  takes them away only once you tick that the task holding them is not
  running; it is refused while a task on this server still holds one, when
  urbk cannot tell whose a lock is, or when the locks changed since you
  looked.
- **You can tell it is working.** Every line that says urbk is still at it
  (reading from the server, checking, deleting, the task Running Now) starts
  with a turning spinner. Running Now's bar moves too: stripes run along it
  once restic reports progress, and before that, while restic scans, a block
  sweeps across it rather than a bar stuck at 0%. A slow cloud listing never
  looks stuck.
- **Fold and arrange the page your way.** Collapse All in the tab bar folds
  every card on a tab at once, and Expand All opens them again. On the
  Dashboard and Settings, Arrange lets you drag cards by a grip or move them
  with arrows; the order is saved on the server, so it is the same in every
  browser, and Reset Order puts it back.
- **Fits a phone.** At phone width the tab bar wraps, so every tab and button
  stays in reach, and no card runs off the edge of the page.
- **Tools you can check.** Settings lists the restic and rclone urbk runs,
  each with its SHA-256 against the version it pins, and says Not Verified
  with the reason if either is not the pinned build.
- **Settings that help.** Show urbk on Unraid's top bar, pick the folder the
  boot drive and Stage Disk pickers start in, send a test notification to
  check alerts reach you, and download a diagnostics file for a bug report
  that holds no repository, job, destination or secret.
- **Everything from the shell too.** Every action in the GUI is a `urbk`
  command that prints JSON.

## The GUI

The screenshots show invented jobs, shares and servers, not a real one.

| Dashboard | Logs |
|:---:|:---:|
| ![Dashboard](docs/images/gui-dashboard.png) | ![Logs](docs/images/gui-logs.png) |
| Health and what needs you, items no job backs up and items backed up elsewhere, the task running now with its spinner and moving bar, how long each run took, and a long error shown in three lines with More | Every run, verify, check, prune and restore, with each item's result |

| Jobs: Server Items | Jobs: Shares and Folders |
|:---:|:---:|
| ![Jobs, server items](docs/images/gui-jobs.png) | ![Jobs, shares and folders](docs/images/gui-jobs-shares.png) |
| Containers, stacks, VMs and the boot drive, with schedule, keep rules, verify schedule and Paused; a stack's containers are greyed, since the stack backs them up | Shares and folders inside them, each with what is left out |

| Destinations | Settings |
|:---:|:---:|
| ![Destinations](docs/images/gui-destinations.png) | ![Settings](docs/images/gui-settings.png) |
| Where backups go, their limits, checks and recovery sheets | This server's ID and the tools urbk uses, the top-bar option, the default stage folder, and Server Recovery: the steps for a new server, Adopt Server ID, and This Is Still This Server |

| Keep Rules | Recover a Lost Server's Jobs |
|:---:|:---:|
| ![Keep rules preview](docs/images/gui-keep-preview.png) | ![Jobs in a repository](docs/images/gui-destination-jobs.png) |
| What a job's keep rules hold on its schedule, rule by rule, with a timeline | Jobs In This Repository lists the jobs a destination holds backups of; Recover Job brings back one whose file was lost |

| Backups | Restore a Whole Run |
|:---:|:---:|
| ![Backups](docs/images/gui-restore.png) | ![Restore a whole run](docs/images/gui-restore-batch.png) |
| Pick an item and a backup, browse a share's files, and restore | Tick several items of one backup run and restore them together |

| Boot Drive Files | Stage a VM Disk |
|:---:|:---:|
| ![Boot drive files](docs/images/gui-restore-flash-files.png) | ![Stage a VM disk](docs/images/gui-restore-stage-disk.png) |
| Browse a boot drive backup and stage only the files you pick | Stage one disk of a VM as an image, on a pool, a drive or an array disk |

| Find a Backup | Restore One Item |
|:---:|:---:|
| ![Find a backup](docs/images/gui-restore-filter.png) | ![Restore one item](docs/images/gui-restore-point.png) |
| Filter a job's items by name, or show only one kind | Pick one of an item's backups; the panel says what the restore does before it does it |

| Mark Several Items at Once | Locks |
|:---:|:---:|
| ![Mark several items backed up elsewhere](docs/images/gui-dashboard-bulk.png) | ![Locks](docs/images/gui-destination-locks.png) |
| Tick items in Unprotected and say once what backs them up; they are all marked or none are | A destination's locks: whose each is and when it was taken, and Remove Locks once you confirm the task is not running |

| Waiting for a Lock |
|:---:|
| ![Running Now waiting for a repository lock](docs/images/gui-lock-wait.png) |
| Running Now while a run waits for a repository another server holds: whose lock it is, and since when |

| Arrange the Dashboard |
|:---:|
| ![The Dashboard in arrange mode](docs/images/gui-arrange.png) |
| A grip and Move Up and Move Down arrows on each card; the order is saved on the server for every browser, and a card that is empty right now keeps its place |

| Previous Copies |
|:---:|
| ![Previous Copies](docs/images/gui-previous-copies.png) |
| The copies restores kept of what they replaced, each with its size and Discard; one urbk can no longer find shows Missing, and Forget drops only its line |

| Delete a Backup | Delete a Job and Its Backups |
|:---:|:---:|
| ![Delete a backup](docs/images/gui-restore-delete.png) | ![Delete a job and its backups](docs/images/gui-jobs-delete.png) |
| Every backup has its own red Delete beside its Restore; deleting several asks once | See what would be deleted before anything is |

## License

Copyright guyp2k. All rights reserved. urbk is published here so it can be
installed on an Unraid server; its source code is not open and is not
published.

The plugin bundles restic (BSD 2-Clause License), rclone (MIT License) and
the Go runtime (BSD-style license), each under its own license. Their notices
ship inside the plugin, in `/usr/local/emhttp/plugins/urbk/licences`.
