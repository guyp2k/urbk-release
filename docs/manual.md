# urbk User Manual

urbk backs up an Unraid server: its Docker containers, compose stacks, VMs,
boot drive and user shares, into encrypted restic repositories, and restores
them. This manual walks through the page urbk adds to Unraid, tab by tab, and
says what each panel, field and button does. It describes urbk 2026.11.13a.

Names in **bold** are what the page shows, word for word.

## Contents

1. [Getting Around](#1-getting-around)
   - [Installing, updating and removing](#installing-updating-and-removing)
   - [Arranging the sections](#arranging-the-sections)
2. [The Dashboard](#2-the-dashboard)
   - [Health](#health)
   - [Needs Attention](#needs-attention)
   - [Unprotected](#unprotected)
   - [Backed Up Elsewhere](#backed-up-elsewhere)
   - [Running Now](#running-now)
   - [Jobs](#jobs)
   - [Destinations](#destinations)
   - [Recent Activity](#recent-activity)
   - [Queue](#queue)
3. [Jobs](#3-jobs)
   - [What a job backs up](#what-a-job-backs-up)
   - [The settings](#the-settings)
   - [A plain copy of the newest backup](#a-plain-copy-of-the-newest-backup)
   - [Keep rules](#keep-rules)
   - [Confirming a job's size estimate](#confirming-a-jobs-size-estimate)
   - [How a share is read](#how-a-share-is-read)
   - [Backing up another tool's restic repository](#backing-up-another-tools-restic-repository)
   - [Running and deleting a job](#running-and-deleting-a-job)
4. [Destinations](#4-destinations)
   - [Kinds of destination](#kinds-of-destination)
   - [The other settings](#the-other-settings)
   - [Creating it, and the recovery sheet](#creating-it-and-the-recovery-sheet)
   - [Checking a destination](#checking-a-destination)
   - [When a check or verify finds damage](#when-a-check-or-verify-finds-damage)
   - [Jobs In This Repository](#jobs-in-this-repository)
   - [Locks](#locks)
   - [Credentials](#credentials)
   - [Deleting a destination](#deleting-a-destination)
5. [Backups](#5-backups)
   - [Finding a backup](#finding-a-backup)
   - [Picking where](#picking-where)
   - [Restoring a container, stack or VM](#restoring-a-container-stack-or-vm)
   - [Searching a backup](#searching-a-backup)
   - [Restoring a folder several items use](#restoring-a-folder-several-items-use)
   - [Restoring several items of one run](#restoring-several-items-of-one-run)
   - [Restoring files from a share](#restoring-files-from-a-share)
   - [Making a share exactly as it was](#making-a-share-exactly-as-it-was)
   - [Looking through a backup](#looking-through-a-backup)
   - [Restoring the boot drive](#restoring-the-boot-drive)
   - [Staging chosen files of a container, stack or VM](#staging-chosen-files-of-a-container-stack-or-vm)
   - [Staging a VM disk](#staging-a-vm-disk)
   - [Staging a VM's definition](#staging-a-vms-definition)
   - [Deleting backups](#deleting-backups)
   - [Recent Restores](#recent-restores)
   - [Previous Copies](#previous-copies)
6. [Logs](#6-logs)
   - [Runs](#runs)
   - [Run Detail](#run-detail)
7. [Settings](#7-settings)
   - [This Server](#this-server)
   - [Tools urbk Uses](#tools-urbk-uses)
   - [Top Menu](#top-menu)
   - [Default Stage Folder](#default-stage-folder)
   - [Configuration](#configuration)
   - [Server Recovery](#server-recovery)
   - [Help](#help)
8. [Recovering a Server](#8-recovering-a-server)
   - [1. Install Unraid, set up its pools, then install urbk](#1-install-unraid-set-up-its-pools-then-install-urbk)
   - [2. Attach each destination](#2-attach-each-destination)
   - [3. Adopt the server ID](#3-adopt-the-server-id)
   - [4. Recover the jobs](#4-recover-the-jobs)
   - [5. Restore](#5-restore)
9. [The Command Line](#9-the-command-line)
   - [Looking](#looking)
   - [Backing up and checking](#backing-up-and-checking)
   - [Restoring and recovering](#restoring-and-recovering)
   - [Configuring](#configuring)
   - [Used by urbk itself](#used-by-urbk-itself)

## 1. Getting Around

urbk has one page. It opens from Unraid's **Settings**, under User Utilities,
or, once **Show In Top Menu** is turned on in urbk's Settings tab, from
**Backups** on Unraid's top bar instead.

The page has six tabs:

| Tab | What it is for |
|---|---|
| **Dashboard** | Whether the server is protected, what is running, and what ran last |
| **Jobs** | What to back up, where to, and when |
| **Destinations** | Where backups are kept, and the health of each repository |
| **Backups** | Every backup urbk can restore, and the restore itself |
| **Logs** | Every run, check, prune, verify, restore and delete, with its details |
| **Settings** | This server's identity, the tools urbk runs, notifications, and server recovery |

**Refresh** at the top right reads the open tab again. The Dashboard also
keeps itself up to date while it is open. The list of the server's
containers, stacks and VMs that Unprotected uses is read again when you come
back to the Dashboard, at most every five minutes, so a container added a
moment ago can take that long to appear there.

Each section of a tab has a heading with a small arrow. Clicking the heading
folds the section away, and the page remembers that in this browser. A
section whose only content is an error opens even if you folded it, so an
error is never hidden.

On a tab with two or more sections, **Collapse All** in the tab bar, beside
Refresh, folds every section at once, and then reads **Expand All**, which
opens them all again. Each fold is remembered as if you had clicked that
section's heading. A section showing only an error is left open and is not
counted, so it never keeps the button from turning.

### Installing, updating and removing

urbk needs Unraid 7.4.0-rc.1 or later. To install it, open Unraid's
**Plugins**, then **Install Plugin**, paste this address and press
**Install**:

```
https://github.com/guyp2k/urbk-release/releases/latest/download/urbk.plg
```

The address must start with `https://`, with nothing before it: Unraid
reads anything else as a file name and fails with an XML parse error.

urbk needs at least one pool, where it keeps its run history and logs. On a
server with none the first install is refused and says so.

The plugin file downloads urbk's package and checks it against the SHA-256
the plugin file names; a package that does not match is refused and nothing
changes.

Unraid's Plugins page says when a newer urbk is out, and updates it from
there, showing what changed. urbk's entry on that page links to its GitHub
page for support. An install or update is refused while a urbk run holds
urbk's lock, saying so: install again once the run ends. Jobs, destinations
and passwords are kept across updates.

An older urbk cannot restore what a newer one backed up when the newer one
changed what a backup records, and refuses it. The release that brought external
drives and copies did: no urbk before it restores any backup made since, of a
container or anything else. So update every server that restores from the same
destination together, and install the newest urbk on a server you recover onto.

Removing urbk from the Plugins page removes the program and its schedule
file, and, like an install, is refused while a run holds the lock. Its jobs,
destinations and passwords in `/boot/config/plugins/urbk`, its state folder
and every repository are kept, so installing it again picks up where it left
off. Deleting `/boot/config/plugins/urbk/secrets` removes the repository
passwords too; without them the backups cannot be read, so keep each
destination's recovery sheet first.

### Arranging the sections

![The Dashboard in arrange mode: a grip and arrows on each section, and the arrange bar](images/manual-arrange.png)

The Dashboard and Settings tabs have **Arrange** in the tab bar. It turns on
arrange mode: a bar at the top of the tab, and on each section a grip and
**Move Up** and **Move Down** arrows. Drag a section by its grip, or move it
with the arrows. Each move is saved at once on the server, in urbk.cfg, so
the order is the same in every browser; the bar says Order saved, or why it
could not be saved. **Reset Order** puts the tab back in its default order,
and **Done** ends arrange mode, as does leaving the tab.

A section that appears only when it has something to show keeps its place,
and in arrange mode it shows by its name so it can be moved too. On the
Settings tab, This Server and Tools urbk Uses move together as one row. A
section added in a later version of urbk appears after the section it
follows by default, so a saved order is never scrambled.

A line that says urbk is still at something, such as reading the server,
checking, or deleting, starts with a turning spinner, so slow work never
looks stuck.

## 2. The Dashboard

The Dashboard answers two questions: is everything on this server backed up,
and did the last runs work. Its sections, from the top unless you arranged
them, are Health, Needs Attention, Unprotected, Backed Up Elsewhere, Running
Now, Jobs, Destinations, Recent Activity and Queue. Needs Attention, Unprotected,
Backed Up Elsewhere, Running Now and Queue appear only when they have
something to show.

### Health

![The Health section: five counts and the notes that need you](images/manual-health.png)

Five counts, then a row of short notes.

| Count | Means |
|---|---|
| **Jobs** | Jobs you have set up |
| **Last Run OK** | Jobs whose last run finished and backed up every item |
| **Never Run** | Jobs that have not run yet |
| **Not OK** | Jobs whose last run did not finish OK |
| **Destinations** | Destinations you have set up |

When urbk cannot read its run records, the run counts read **?** instead of a
number, since a count it cannot see is unknown, not zero.

The notes say what needs you, each with how many it concerns. Amber notes
are problems:

- **No jobs: nothing on this server is backed up.** and **No destinations:
  there is nowhere to back up to.**
- **No job runs on a schedule.**, or **Jobs that run only by hand: N.**
- **Items in no job: N.** These are listed under Unprotected.
- **Jobs whose last run did not finish OK: N.**, **Jobs never run: N.**
- **Jobs whose last run finished OK with warnings, as for files it could not
  read or a copy it did not make: N.** The Jobs list says which jobs, and the
  run in Logs says what.
- **Jobs whose last verify did not pass: N.**, **Jobs overdue for a verify:
  N.**
- **Paused jobs, whose schedules do not run: N.** A paused job's verify is
  never counted as overdue.
- **Destinations whose last check did not pass: N.**, **Destinations whose
  last prune did not finish OK: N.**
- **Destinations with no check scheduled: N.**, **Destinations with no prune
  scheduled: N.**, **Destinations overdue for a check: N.**, **Destinations
  overdue for a prune: N.**
- **Run records or job and destination files that could not be read: N.**
- **Copies urbk kept aside when a restore replaced them or a replay undid a
  restore, which urbk never removes by itself: N. They are listed below;
  discard the ones you no longer need in Backups, Previous Copies.** A
  container, VM or stack restore moves the appdata, disk image or stack folder
  it replaces aside as `<name>.urbk-prev-<run>` rather than deleting it, and a
  replay sets aside the restored copy of a restore a shutdown cut short as
  `<name>.urbk-orphan-<run>`. A stack's folder is kept in a folder named
  `.urbk-prev`, so compose.manager does not list the copy as a stack; when a
  replay cannot put it there, it stays beside the stack's folder, where
  compose.manager may list it as a stack: do not start that one. Below the
  notes, each copy still there is listed by its path, with the item it was
  restored over and when. Discard the ones you no longer need under Backups,
  [Previous Copies](#previous-copies); the note goes once none is left. When
  urbk cannot read its list of them, the note reads **Which copies urbk kept
  aside when a restore replaced them or a replay undid a restore is unknown:**
  and the reason.
- **The boot drive is exported over SMB, so urbk's repository passwords
  and keys on it can be read over the network; set its SMB Export to No
  under Main, Boot Device.** When Unraid says which security the export
  has, the note names it after "SMB", such as *with Public security*. urbk
  keeps each destination's password and keys on the boot drive, so an SMB
  export of it hands them to anyone who can reach the share. When urbk
  cannot tell, the note reads **Whether the boot drive, which holds urbk's
  repository passwords and keys, is exported over SMB is unknown, so
  whether they can be read over the network is unknown; check its SMB
  Export under Main, Boot Device.**
- **Unraid Connect backs up the boot drive, urbk's repository passwords and
  keys included, to Unraid's cloud; to keep them on this server only, turn
  that backup off under Settings, Management Access, Unraid API Settings.**
  Unraid Connect's flash backup copies the boot drive to Unraid's servers,
  and the files it leaves out are Unraid's own, never urbk's. urbk only
  warns: whether to keep that backup is yours to decide. When urbk cannot
  tell whether it is set up, the note reads **Whether Unraid Connect backs
  up the boot drive, which holds urbk's repository passwords and keys, to
  Unraid's cloud is unknown; check its backup under Settings, Management
  Access, Unraid API Settings.**

A grey note, **Backed up elsewhere, by your word: N.**, counts the items on
this server you have marked as backed up by something else (see Unprotected
below). It is
neither a warning nor an all-clear.

The green note appears only when there is nothing amber to say:

> **Every job runs on a schedule and last ran OK, every item is in a job, and
> every verify, check and prune is current and passed.**

When some items are marked as backed up elsewhere, it says "every item is in
a job or backed up elsewhere by your word" instead, so it never claims urbk
backs up something it does not.

### Needs Attention

What urbk could not read, and what is waiting for you, one line each:

- urbk's run records, or which tasks are running, could not be read: the
  line in red gives the reason.
- A job or destination file urbk refused, or a run record it could not read:
  each named by its file, with the reason. This is what the Health note
  **Run records or job and destination files that could not be read: N.**
  counts.
- A destination whose recovery sheet you have not confirmed yet: its name
  and **Sheet Not Confirmed**. Confirm it in the Destinations tab before the
  destination's first backup.
- A job of shares, to a destination that is not a local folder, whose size,
  time and cost estimate is waiting for you to confirm it: its name and
  **Estimate Not Confirmed**.

When urbk's status cannot be read at all, Needs Attention gives the reason,
and Health, Unprotected, Backed Up Elsewhere, Running Now, Jobs, Destinations
and Queue are hidden until it can be read again (Unprotected stays while you
are marking an item in it or typing in its filter).

### Unprotected

![Unprotected: one card per kind, each item with Mark Elsewhere](images/manual-unprotected.png)

The containers, compose stacks and VMs no job backs up, and the boot drive
when no job holds it, one card per kind. Each card lists its items A to Z,
ignoring case, with numbers in number order. A container whose compose stack
a job backs up counts as covered and is not listed. Shares are not listed,
since listing them can wake sleeping disks.

**Filter by Name** narrows every card to the items whose name, or id, holds
what you type. Each card's heading then says how many of its items it shows, as in
**Containers (9 of 67)**, and **No item matches the filter.** shows when none
does.

![Unprotected filtered by name: each card says how many of its items it shows](images/manual-unprotected-filter.png)

To say an item is backed up by something other than urbk, such as a VM your
own snapshot script copies:

1. Press **Mark Elsewhere…** beside it.
2. Under **Where It Is Backed Up**, write what backs it up and where the
   copies are, in one line, so you or someone after you can find them.
3. Press **Mark Backed Up Elsewhere**, or **Cancel** to leave it.

The form opens above the cards and warns that urbk will not back the item up
or check those backups: it leaves Unprotected on your word alone.

To mark several items at once, tick them, or tick a card's box beside its
heading to tick every item the filter shows in that card, then press **Mark
Selected Elsewhere… (N)**, where N is how many are ticked. When the filter
hides some of them, the button says how many are not shown. One form names
them all and takes one line for all of them. urbk marks them all or none:
if any is refused, nothing is marked and the form says which and why. Ticks
stay while the page refreshes, and while you change the filter.

![Mark Selected Elsewhere: three ticked items named in one form](images/manual-mark-selected.png)

urbk refuses a mark on an item a job already backs up, on a container whose
compose stack a job backs up or is marked, and on any item while a job file
cannot be read, since whether a job holds it is then unknown. The line must be
visible text: a line break, a control character, or an invisible or
right-to-left override character is refused and named. The invisible tag
characters that spell England's, Scotland's and Wales's flags after a black
flag are kept, so those three flags can be written; anywhere else, a tag
character is refused and named too.

When the server's containers, stacks or VMs cannot be read, Unprotected says
which, rather than listing nothing. When the marks cannot be read, it lists
every item in no job and says the marks are unknown.

### Backed Up Elsewhere

![Backed Up Elsewhere: an item marked as backed up by something else, with Unmark](images/manual-elsewhere.png)

The items you marked, with **Item**, **Kind**, **Where It Is Backed Up** and
when each was **Marked**. **Unmark** puts an item back in Unprotected.

Marking a compose stack covers its containers: they leave Unprotected with it,
and a mark one of them had goes, so the stack is listed alone. To say something
else of each container, unmark the stack and mark them one by one.

An item a job starts backing up loses its mark, since urbk now backs it up,
and so do the containers of a stack it starts backing up. A marked item the
server no longer has is still listed, by its id, and says it is not on this
server any more, until you unmark it.

### Running Now

![Running Now: a long share backup on its step, with Abort](images/manual-running.png)

What urbk is doing this minute: the task, the item it is on, since when, how
long it has run (**Running for 2.1 H**), and for a long share backup the step
it is on and how much it has backed up so far. A prune, also one that a delete
of backups ends with, says what it is doing and for how long, as **Repacking
the Data Still in Use: 48 Min**. restic gives no percent for a check or a
prune, so neither shows one. A spinner turns before the task, and the bar
under it moves: once restic gives a percent, stripes slide along the filled
part, and before that a block sweeps across it, so a scan with no percent yet
never looks stalled. A run waiting for a repository another task holds says
so, as **Waiting for the repository lock,** then whose lock it is and since
when; the line goes as soon as the lock is free. **Abort**, shown when the
task belongs to a run, asks first (**Abort run ...? It stops at its next safe
point. If it was already asked to stop from somewhere else, such as another
page or urbk abort, this ends it at once.**), then stops it. Once Abort on any
page, or urbk abort, has asked the run to stop, every page's Abort asks again
(**Abort run ... again? It was already asked to stop, so this ends it at once,
wherever it is. The next urbk command finishes or undoes what it left half
done, or says why it cannot.**). A run asked once to stop while a VM shuts
down for its backup, or is paused, waits for the VM, up to its Shutdown Wait,
and starts it again before it ends. When the VM is not off by then, the array
is stopping, or a second Abort ends the run at once, the next urbk command
starts it instead, once it is off; one still paused, or that crashed, it
leaves as it is and says so, and urbk replay starts it once you have shut it
off. Every step urbk takes that changes the server is
written to its journal first, so the next urbk command starts again a
container or VM it had stopped for the backup, and puts back or finishes a
restore cut short. What it cannot settle it leaves as it is, a container it
had stopped still stopped, and says why; urbk replay tries again. When it says
to stop a container that was made again since a restore was cut short, stop
that one first: it may be using the files urbk would move.

### Jobs

![The Dashboard's Jobs: last run, next run and last verify of each job](images/manual-dashboard-jobs.png)

One row per job with its **Last Run**, **Next Run** and **Last Verify**.
Under Last Run, the run's status says how long it took (**Under 1 Min**,
**12 Min** or **3 H**) and how many of its items it finished, as **5 of 6
Items**. A run that failed shows its error under it. A job that runs only by hand
shows **Not Scheduled** under Next Run, and a paused job shows **Paused**;
hover over it for what that means. A job whose verify schedule has
fired twice since its last verify shows **Overdue** under Last Verify; hover
over it for why. A verify that found damage shows **What To Do About
Damage** under its error, which opens [When a check or verify finds damage](#when-a-check-or-verify-finds-damage). **Run Now** starts the job at once.

A job's name opens it on the Jobs tab, with its settings showing, and the
destination named under it opens that destination on the Destinations tab.

Ticking jobs and pressing **Delete Selected** deletes those jobs. It asks
first, and their backups stay in their destinations' repositories: delete
backups from the Backups tab.

### Destinations

![The Dashboard's Destinations: a failed check's error clamped to three lines with More](images/manual-dashboard-destinations.png)

One row per destination with its **Last Check** and **Last Prune**, and an
**Attention** column that says **No Check Scheduled**, **No Prune Scheduled**,
**Check Overdue** or **Prune Overdue** when it applies. A check or prune that
is overdue also shows **Overdue** under Last Check or Last Prune. Hovering
over No Prune Scheduled says that forgotten backups free no space until a
prune runs; hovering over an overdue note says its schedule has fired twice
since it last ran. A check that found damage shows **What To Do About
Damage** under its error, which opens [When a check or verify finds damage](#when-a-check-or-verify-finds-damage). **Check Now** checks the
destination's repository at once.
A destination's name opens it on the Destinations tab.

**Delete Selected** deletes the ticked destinations. Their repositories and
password files are kept, and a destination a job still uses is not deleted.

### Recent Activity

![Recent Activity: the five latest runs and tasks](images/manual-activity.png)

The five latest runs and tasks: **Subject**, **Task**, when it **Started**, and its
**Status**. A long error shows three lines and **More**, which opens the rest
in place and turns into **Less**. A check or verify that found damage also
shows **What To Do About Damage**. A run's name opens its details on the
Logs tab. **Open Logs** goes to the Logs tab, which has every record and its
details.

**Delete Selected** deletes the ticked records. Only the log entries go;
every backup stays in its repository.

### Queue

Tasks waiting for urbk's lock while another runs, such as a scheduled check
that fired during a backup. Each runs in turn.

## 3. Jobs

A job says what to back up, where to, and when. The Jobs tab lists your jobs
on the left; picking one opens it in the editor beside the list, and **New
Job** opens an empty one.

### What a job backs up

**What It Backs Up** switches a job between **Server Items** and **Shares and
Drives**. A job backs up one or the other, never both, so a long backup of
shares never holds up the backups of the server itself. To switch a job that
already has items, clear every item first.

**Server Items** lists the server's **Containers**, **Compose Stacks**, **VMs**
and the **Boot Drive**, as urbk finds them; tick the ones the job backs up. A
container that belongs to a compose stack is greyed: the stack backs it up
whole, so pick the stack instead. Point at any greyed item to see why it
cannot be picked.

A stack in compose.manager can use files outside its folder there: an indirect
folder or compose file, an env file, or additional compose files, also those
that `COMPOSE_FILE` in its env file names. They are backed up with the stack
and must be inside the appdata location, or the stack cannot be backed up. A
backup is also refused while one of them is missing.

A project you started with `docker compose` in a terminal, not through
compose.manager, is listed under **Compose Stacks** by its project name. Its
backup holds the whole folder you started it from, with what its services
mount. That folder, and any compose or env file you started it with from
elsewhere, must be inside the appdata location, or the project cannot be
backed up. A file its compose files name outside that folder, such as an
`env_file`, is not in the backup. urbk finds the project by its containers, so
leave them stopped rather than take it down: after `docker compose down` it is
not listed, and a job that holds it fails it. A project with a container that
has an Unraid template is not listed as a stack; its containers are items of
their own. Nor is one with the name or folder of a compose.manager stack. One
whose compose files urbk cannot read is listed and says so, but cannot be
backed up.

An app that runs in a container, such as Portainer, can keep a project's files
in a folder inside that container, which is not on this server. Such a project
is not listed as a stack either: its containers are items of their own, each
with what to do to have them backed up as a stack.

Once an item is backed up, urbk looks again at each container it started, at
least 10 seconds after the start. One that no longer runs, or that Docker keeps
restarting, fails the item, by name and with its exit code: its log says why it
ended. The error says when the backup is **stored whole and can be restored**;
only the app needs you then.

A container or stack that ZFS or btrfs takes no snapshot of, as on a full pool,
is read while it is stopped, so it is down for longer. Logs and the
notification say why.

A running VM keeps running through its backup when the QEMU guest agent in it
answers, all its disks are on ZFS, and it has no TPM. Its guest writes out
what it holds and pauses its disk writes for the moment the snapshot takes. A
database in it is read as it was on disk at that moment, and recovers from its
own log when the backup is started. A filesystem the guest agent cannot pause,
such as ZFS inside the VM, is read as after a power cut. When the guest cannot
be paused, or does not stay paused until the snapshot is done, the VM is shut
down for its backup instead, and Logs and the notification say why. If urbk is
killed during the pause, the guest is let go again about 30 seconds after it
began. Should that fail, an Unraid alert names the VM: restart it if it does
not respond.

A VM whose guest something else has paused fails its backup and is left as it
is, since it may not be able to shut down: run `virsh domfsthaw` with its
name, or restart it.

Any other running VM is shut down for its backup and started again
afterwards.
**VM Shutdown** lists each VM the job holds, one row each. It opens folded,
with a line saying every VM keeps the defaults, or how many have settings
of their own; press its name to open it. It opens by itself when a VM has a
setting of its own, and otherwise opens as you last left it. Each row has:

- **Shutdown Wait**: how long it has to shut down, from 30s to 30m, such as
  `5m`. Empty is 2m. A VM still running then fails its backup and is left
  running, unless:
- **Force Off If Still Running** is ticked: the VM is then forced off, like
  pulling its power cord, read, and started again. Its guest does not shut
  down cleanly, so that backup of it is crash consistent, and Logs and the
  notification say it was forced off. Leave it unticked for a VM whose guest
  holds a database, unless a crash-consistent backup is better than none.

A restore over a running VM waits as long as its **Shutdown Wait** too. It
replaces the VM's disks, so it forces off one still running after that,
whether the box is ticked or not.

A guest that is slow to shut down usually says why in its own log; installing
the QEMU guest agent in the VM gives it a cleaner way to be asked, and may
spare it the shutdown.

To tell whether a VM was started while it was read, urbk reads every `.log`
in libvirt's VM log folder, `/var/log/libvirt/qemu`. If an entry there ends
in `.log` but cannot be read as a file, urbk cannot tell, so every VM's
backup fails before a running VM is shut down, so the guest keeps running,
and the error names the entry: "whether ... is started during
its read cannot be told: <entry> in libvirt's VM log folder ...". A folder
adds "is not a regular file"; a link to a file that is gone adds "no such
file or directory". Remove that entry, or rename it so it no longer ends in
`.log`, and back up again.

**Backup Order** lists the items a job holds, once there are two. A run backs
them up one at a time, from the top of the list down; move one with its
arrows. An item goes last when you pick it.

**Commands Before and After** runs shell commands of yours around the backup
of a container or stack, such as a database dump. Press its name to open it,
pick an item under **Add Commands To...**, and fill in either field or both:

- **Before It Is Stopped** runs while the item still runs. To dump a database,
  write the dump into the item's own appdata folder, so that it is in the
  backup:
  `umask 077; docker exec mariadb sh -c 'mariadb-dump --all-databases -uroot -p"$MARIADB_ROOT_PASSWORD"' > /mnt/user/appdata/mariadb/dump.sql`
  Use the variable your container sets: some images have `MYSQL_ROOT_PASSWORD`.
- **After It Is Started Again** runs once the item is back up, for example to
  delete that dump: `rm -f /mnt/user/appdata/mariadb/dump.sql`. With `-f` it
  does not fail when the dump is not there.
- **Back Up Even If The First Command Fails**: unticked, an item whose first
  command fails is left running and is not backed up, and its run fails.
  Ticked, it is backed up all the same, its backup is marked crash-consistent,
  and Logs and the notification say why the command failed.

The commands run as root on the server, not inside the container, and each may
take an hour; one that runs longer is ended. Both run only for an item that is
running when its backup starts.

- What `docker exec` started in a container goes on there even after urbk ended
  the command.
- A command fails when its exit code is not 0. Of `a | b` only `b` counts, so
  write a dump to a file rather than through a pipe.
- Let the command leave the item running: one that stops it fails its backup.

The second command also runs when the first one failed, and when the backup is
aborted, when it has 5 minutes to finish. If urbk or the server went down in
between, the next urbk command starts the item again and then runs it, in rare
cases a second time, so write one that can be repeated. When it fails, the item
is reported as failed, but its backup is complete and can be restored; when it
fails after such a break, a notification says so, since it is not tried again.

Keep passwords out of the commands: they are saved in the job file, which is
on the boot drive and in the config export. The example reads the password
inside the container.

**Shares and Drives** lists the server's shares and, under **External
Drives**, the drives Unassigned Devices mounts. A drive that is not mounted is
greyed, and a network share mounted there is never offered. A run whose drive
was unplugged meanwhile fails that item, rather than back up an empty folder.
A drive is known by the name of its folder under `/mnt/disks` alone: another
drive mounted under the same name is backed up as the same item, so give each
drive a name of its own.
Tick a whole share or drive, or press **Add a Folder** to back up only a folder
inside one:

1. Under **Share or Drive**, pick it.
2. Under **Folder**, open the folders inside it one level at a time. **Folder
   to Add** shows where you are, and **Up One Level** goes back.
3. Press **Add This Folder** to add the one shown, or **Cancel**.

The appdata share can be ticked too, or a folder inside it. Of it, urbk backs
up **only the folders no container or stack uses**, such as those of an app
you removed. A folder in use stays out even when no job backs up its
container, since a database read while it is written is damaged in the backup:
back the container up as an item of its own. **Unprotected** on the Dashboard
lists those in no job. A container that is stopped still uses its folders; one
you delete does not, and its folders are in the next run. urbk knows a stack
that is down only when it is in Compose Manager: one brought down in another
app, such as Portainer or Dockge, has no containers left, so its folders count
as unused.

The appdata share is greyed, with the reason when you hover over it, and a run
that holds it fails that item, while urbk cannot tell which folders are in use:

- Docker is off, or does not answer;
- Docker's settings do not give the share as the appdata location;
- a compose stack is down and its compose files cannot be read, or its project
  name is not settled in Compose Manager; the reason names the stack.

A folder inside it that a container uses cannot be an item of its own either:
the run fails that item and says whose folder it is.

**Left Out** says what the job skips in a share, drive or folder; pick which one
under **Item**:

- **Always Left Out**: every urbk repository and urbk's state folder wherever
  the share or drive holds one, a dataset's `.zfs` folder, and urbk's own staging
  folders, which are never backed up; and anything other items already back
  up, such as a container's appdata kept in the share.
- **Junk, Left Out by Default**: common cache and junk patterns, each shown
  as a chip, and folders marked as caches by a `CACHEDIR.TAG` file. Remove
  one to back it up after all. A share or folder you have just added gets
  these defaults when the job is saved, and can be changed after that.
- **Your Own Patterns for** the item: patterns of your own, one per line.
- **Restic Repositories To Back Up in** the item: a folder laid out as a
  restic repository, such as one another backup tool writes into the
  share, is left out unless you name it here, by its path inside the item,
  one per line (for example `os-restic`). Name one to keep an off-site copy
  of it, and back it up while that tool is not writing to it: only a run whose
  **Consistency** in Logs is **snapshot** backed it up as it was at one moment ([How a
  share is read](#how-a-share-is-read)). urbk's own repositories are never
  backed up, even when named, and the run's warning says so. A name that
  matches no repository shows as a warning on the run, and **Estimate
  Size** says which repositories are backed up and which are left out.

![Left Out for a share: always left out, the junk defaults, your own patterns and the restic repositories to back up](images/manual-job-left-out.png)

### The settings

![The job editor](images/manual-job-editor.png)

| Field | What it takes |
|---|---|
| **Name** | What the job is called on every page |
| **Job ID** | The job's id in urbk's files and commands. For a new job it follows the name; it cannot change once saved. |
| **Destination** | Where the job's backups go. A destination that no longer exists shows as **Not Found on This Server**. |
| **Also Copy To** | More destinations to copy this job's backups to after each run (below). Shown once there is more than one destination. |
| **Keep a Plain Copy of the Newest Backup** | Tick it and pick a folder: each run keeps every item's newest backup there as ordinary files ([A plain copy of the newest backup](#a-plain-copy-of-the-newest-backup)). |
| **Schedule** | Five cron fields, such as `0 2 * * *` for every day at 02:00. Leave it empty to run the job only by hand. |
| **Verify Schedule** | When to verify this job, in the same form. Leave it empty to verify it only by hand. |
| **Forget Incomplete Runs After** | A duration such as `168h`. An incomplete run older than this is forgotten once its item has a newer complete one. |
| **Run Window** | For a job of shares or drives: the time of day it may read in, **From** and **To**, on this server's clock. Leave both empty for any time. |
| **Keep** | The keep rules (below) |
| **Notify on Success** | Send a notification when a run succeeds too. A failure always notifies. |
| **Paused** | Stop the job's schedules without losing them. A paused job keeps its Schedule and Verify Schedule, but neither its backup nor its verify runs on them until you clear Paused and save. While Paused is ticked, both schedule fields say *Paused: this schedule does not run until Paused is cleared.* in place of their next runs. **Run Now** still works. A run already going is not stopped. |

A job with a **Run Window** reads in steps. Once the window closes it finishes
the step it is in, then waits for the window to open again while other tasks
run. A run you start by hand waits for it too. A window such as 22:00 to 06:00
runs past midnight.

With destinations ticked under **Also Copy To**, each run copies the job's
backups to them once its own backup and keep rules are done, so each holds the
same backups:

- Nothing is read from the server or stopped again; the backups are read from
  the job's own destination. That counts as a download when it is a cloud one.
- The first copy brings every backup the keep rules hold, newest first, and may
  take long. After 30 minutes it lets other tasks go first and then goes on. No
  size estimate is asked for before it.
- The job's next backup still runs. When it is due while copies are made, they
  end, after 30 minutes at the earliest, and that run goes on with them once its
  own backup is made. The run before it is shown as **Ended**, and you are
  notified about that once a day until the copy is finished.
- Until the copy is finished, a prune of its destination removes nothing, since
  it would delete what was already sent. If the copy sends nothing more for 32
  days, prunes go on. `urbk prune --force` does not wait.
- A copy that fails fails the run, and the notification names it. The backup
  itself is kept, and the next run copies what is missing.
- The job's **Run Window** does not hold copies back. Bandwidth limits do:
  the upload limit of the destination copied to and the download limit of the
  job's own, each in its own hours. With hours set in **Limit Only Between**, a
  restic command already under way when they begin or end keeps the speed it
  started with, and a large copy can run for hours. To keep copies slow at all
  times, leave those hours empty.
- Untick a destination, and the next run copies nothing there. The backups
  already on it stay: the keep rules no longer remove old ones, **Read From**
  no longer offers them, deleting the job leaves them, and an unfinished copy
  no longer holds off prunes. To reach them again, tick the destination again;
  the next run goes on from what is there. To be rid of them, tick
  **Paused** and let a run under way end, so that none copies them back, delete
  them with **Read From** set to that destination, then untick the destination
  and clear **Paused**.
- Once the job itself is deleted, a new job with the same **Job ID** and that
  destination as its own lists them again, and **Delete Job and Its Backups**
  then deletes them. It need not run for that.
- The job's verify reads its own destination only, so no schedule reads a copy's
  data back. A check schedule on the other destination checks that its index and
  records are whole, not the data itself. To read that, press **Read All Data**
  in that destination's editor from time to time, or restore something with
  **Read From** set to it.
- Two S3-compatible destinations that need different keys or regions cannot
  copy to each other, nor can two where only one has a CA certificate of its
  own, nor two rclone destinations. Saving the job says so.

Under **Schedule** and **Verify Schedule**, a line says when the schedule
runs next, such as *Runs next: Nov 16, 02:00 AM · Nov 17, 02:00 AM · Nov
18, 02:00 AM.*, worked out by urbk itself by this server's clock and time
zone, as it will fire, and shown, like every time on this page, in your
browser's time zone. It changes a moment after you stop typing. A schedule urbk refuses
shows urbk's reason in red instead, and an empty one shows nothing. A
schedule that never fires, such as `0 0 31 2 *`, is refused when you save, and
so is one that sets both the day of the month and the day of the week, which
Unraid never runs. A paused job may keep one, and is refused when you resume
it. Hover
over the field's name for what each of the five cron fields means, with
examples.

**Save** keeps the job; **Cancel** leaves it as it was. A new job whose id
another job already has is refused.

### A plain copy of the newest backup

A backup lies in a repository only urbk and restic can open. With **Keep a
Plain Copy of the Newest Backup** ticked, each run also makes a folder hold the
newest backup of each of the job's items as ordinary files, which any file
manager, or another computer on the network, can open.

Pick a folder that is already there, on a pool, a share, an external drive or a
mounted network share. The place must keep who owns each file, as ext4, XFS,
ZFS and btrfs do; exFAT, FAT, an NFS share that maps root to another user and
many SMB shares do not, and urbk refuses them. urbk makes a folder
`urbk-mirror-` and the job's ID in it, with one folder for each item:

- a share or an external drive: its files, as the share or the drive showed
  them;
- a container, stack or VM: each of its folders and disk files at its full path
  on the server, so `/mnt/user/appdata/plex` is in the folder `container-plex`.

What to know before you turn it on:

- **The files are not encrypted.** Whoever can read the folder can read the
  backup. The folders urbk makes can be opened, but not written in, by whoever
  may open the folder you picked, over the network too. The backup's own files
  and folders keep their owner and permissions, so one only its app may read
  stays closed to others. System folders outside `/mnt`, such as Docker's
  volumes, can be opened by root only.
- **It is urbk's folder.** What is changed or added in an item's folder is put
  back or deleted by the next run, but for a file changed so that its size and
  time stay the same: a plain copy is no proof against tampering. urbk refuses
  to use a folder of that name it did not make.
- **In a container, map it read only**, and map the folder you picked, or the
  `urbk-mirror-` one in it, rather than an item's folder or one deeper: each
  run puts a new item's folder in the place of the old one, and a container
  that maps the old one no longer sees the files.
- A folder named `.urbk-old-` and the item, beside the item's, is what a run
  replaced and could not delete. The next run tries again and fails while it
  cannot; delete it yourself then.
- It holds one version. Older ones are in the backups, and a restore never
  reads the plain copy.
- It takes as much room as the items do. Only what changed is written, but the
  first run writes everything, and every other task, a restore or a verify too,
  waits for urbk until it is done.
- A VM's disk on a ZFS volume is not a file, so it is left out, and the run's
  detail says so.
- Pick the folder in its share, not on one pool, when Unraid's mover moves that
  share: files it moved away would be in the share twice.
- The folder must be outside everything the job backs up, by whichever path you
  pick it (`/mnt/cache/Media` is in the share Media), outside every repository
  and urbk's state folder, and outside another plain copy. Leave it out of your
  other jobs too, or they back it up again.

It is brought up to date after the job's backups and before they are copied to
other destinations. An item whose backup failed keeps the plain copy it had.
When a plain copy fails, for want of room for example, the run is **Failed**
and says why, and the backup itself is good. The files it had not begun to
write can still be opened. One that was cut short has a file named
`INCOMPLETE-` and the item beside its folder, until the next run finishes it.
The run's detail in Logs lists each plain copy with its folder.

**When a file could not be read.** The backup goes on without it, and the file
in the plain copy may then be the last one that opens. So urbk leaves the whole
plain copy as it was, and the run is **Failed**, when bringing it up to date
would delete or write over such a file. The error names what could not be read
and up to three files in the plain copy, with how many more there are. For each
one, do one of these, then run the job again:

- open the file in the plain copy, and when it is whole, put it back into the
  share from there;
- delete it from the share, when you no longer need it.

A backup names only so many of the files it could not read. When there were
more, urbk cannot tell which files in the plain copy matter, and deletes none.

Unticking it, taking an item out of the job or deleting the job leaves the
files where they are. Delete the folder yourself when you no longer want it.

### Keep rules

**Keep** takes a number for each rule. Every backup that at least one rule
keeps stays; the rest are forgotten after each run.

| Rule | Keeps |
|---|---|
| **Last** | The newest N backups, whatever their dates |
| **Daily** | The newest backup of each of the last N days that had one |
| **Weekly** | The newest backup of each of the last N weeks, Monday to Sunday, that had one |
| **Monthly** | The newest backup of each of the last N months that had one |
| **Yearly** | The newest backup of each of the last N years that had one |

As you type, **What These Keep** works out what the rules hold on the job's
own schedule: how many backups of each item, how far back, and a timeline
whose dots name the rules that keep them.

![What These Keep: how many backups the keep rules hold, and a timeline](images/manual-keep-preview.png)

A backup can lack files that urbk could not read, as on a failing disk. The run
is then **OK** with a warning, and the notification names each item with how
many. While an item's newest backup lacks some, urbk also keeps its newest one
that has none recorded, whatever the rules say, and the notification gives its
date. A backup made by an urbk that did not count such files yet has none
recorded, though it may lack some. Once a newer backup lacks none, the rules
alone decide again.

urbk places each snapshot by its tags. One whose tags are missing or cannot
be read, such as one changed by hand with restic, could belong to any backup
its other tags fit: with its item known but not its run, every backup of that
item; with its run known but not its item, every item's backup of that run;
with neither, every backup of the job; with both, that one backup. The keep
rules leave those backups alone and none of them ages out. The run warns of it
and names up to five such snapshots, each with why. Look at one with `restic snapshots ID`. It may be a piece of a backup you
still want, which cannot be restored whole without it. Once you are sure you
do not need that backup, remove the snapshot with `restic forget ID`, and the
next run applies the rules again.

### Confirming a job's size estimate

Before the first run of a job of shares to a destination that is not a local
folder, and again after you save it with a change to what it reads from
shares, urbk works out its size and waits for you. The job shows **Estimate
Not Confirmed** on the Dashboard and in the Jobs list until you do:

1. Open the job and press **Estimate Size**. urbk reads each share or folder
   and says how many files and how much data it holds, its largest folders,
   and anything it left out.
2. Enter your **Upload Rate (Mbit/s)** and, if you like, the destination's
   **Price Per TB-Month** in your own currency; the panel works out the time
   and monthly cost. When a backup to this destination uploaded enough in the
   last 30 days to tell a rate, the fastest is filled in, saying when it was
   reached. One you typed is never replaced.
3. Press **Confirm Estimate**. The next run may then start. If the job was
   saved from elsewhere after you opened it, even with only its name changed,
   it says so and opens the job again: the estimate is of the job as you
   opened it, so estimate it again.

The confirmation is for that job, destination and repository, and for what the
job reads: its shares and folders, and each one's excludes, cache rule and the
restic repositories it names. Saving the job with any of those changed, such
as a share or folder added, an exclude removed or a repository named, asks
again before its next run, and so does pointing the destination at another
repository. A change to its name, schedule or keep rules does not, and
neither does listing the same shares, excludes or repositories in another
order.

### How a share is read

urbk reads a share from each pool and array disk that holds a part of it:

- **On a pool or array disk that is ZFS or btrfs**, from a snapshot taken when
  the read starts, so a file that changes meanwhile is backed up as it was
  then. The snapshot is deleted once it is read. A first backup read in steps takes a new one for each step,
  and ends by reading what changed since from the last.
- **On any other disk, such as XFS, and on an external drive**, as it is. A
  file that is being written then can be backed up half old and half new. The next run backs it up again.

The run's detail in Logs says **snapshot** under **Consistency** when every part
of the share was read from one, and **live** when any part was not.

A part on ZFS or btrfs is read as it is too when another dataset or subvolume
lies inside the share there, since a snapshot would leave that one out, and
when the snapshot cannot be taken, as on a full pool or when btrfs fails. Only
in the second case has the run a warning, which says why, and only when it
happens in the last read: that one reads again what changed since the earlier
steps.

While a snapshot is kept, what is deleted or changed on that dataset or btrfs
subvolume, often the whole pool, still takes its old space, in every folder
there and not the share's alone. On btrfs a VM's disk is also copied once as it
is written to. A smaller step size keeps each step of a first backup short, but
the last read, which looks at every file, keeps its snapshot until it is done.
Leave room on the pool for what changes in that time.

### Backing up another tool's restic repository

A share or folder can hold a restic repository that another tool writes,
for example a VM that backs itself up into a share. urbk leaves any such
repository out unless you name it, so its own repositories are never
backed up into themselves. To keep an off-site copy of it:

1. **Notice what was left out.** After a run, **Logs**, then the run, shows
   under the item, in amber, *the restic repository at ... holds no urbk
   marker and was left out*, or *... holds another server's urbk marker and
   was left out*. When urbk could not read whether a folder is a repository,
   or what its marker says, it says so and leaves it out too. **Browse…** on that backup shows the same in an
   amber box, and a folder that holds only the repository looks empty.
2. **Name it.** Open the job. In **Left Out**, pick the item under **Item**:
   the panel shows one item at a time, so pick the share or folder that
   holds the repository, not the first one listed. Type the repository's
   path inside that item in **Restic Repositories To Back Up in** the item,
   one per line, for example `os-restic`, and press **Save**.
3. **Check the size.** While the job's estimate is not yet confirmed,
   **Estimate Size** now says *Backed up, since this item's options name it,
   although it is laid out as a restic repository*, and counts it. Naming a
   repository asks for the job's estimate again before its next run, so
   **Estimate Size** is shown after you save, unless the destination is a
   local folder; `urbk estimate --job JOB` on the server prints the same.
4. **Keep the two tools apart.** Where the share is not read from a snapshot
   ([How a share is read](#how-a-share-is-read)), urbk reads the repository as it is, file by
   file. If the other tool writes to it during the read, the copy can hold
   its newest snapshot without the data that snapshot needs; the next run
   fills that in. Set the job's **Schedule** so it reaches this item after
   the other tool has finished for the night. The times the repository's
   files were last changed show when that tool writes.
5. **Check the next run.** In **Logs**, the item shows no amber line about
   the repository, and **Browse…** lists it. If a warning says the name
   *lies in* a folder that stays out, that *none is there*, or that *it is
   not laid out as one*, the warning
   says why or quotes the name exactly as typed, so a stray space or a
   wrong folder shows.
6. **Keep the other tool's password off the server.** The copy stays
   encrypted with the other tool's own restic password. urbk never holds
   that password, and this destination's recovery sheet does not carry it,
   so without it the copy cannot be opened. Keep it somewhere that does not
   depend on this server, for example beside the recovery sheet.

A save from an editor opened before the job was changed somewhere else,
such as from the command line, is refused and nothing is written. It says
the job *changed since it was opened, so it was not saved: open it again to
see the change, then make yours*; that it *was deleted since it was opened*;
or, when urbk cannot read the job's file, that *whether it changed since it
was opened is unknown*.

### Running and deleting a job

![Delete Job and Its Backups: what would be deleted, and the name to type](images/manual-job-delete.png)

**Run Now** starts the job at once. **Delete Job** deletes only the job, after
asking: its backups stay in its destination's repository. **Delete Job and
Its Backups** deletes the job and every backup it made, on the destinations
it is copied to as well: it first shows what
would be deleted, then asks you to type the job's name under **Type the
Job's Name to Confirm** before **Delete It and Its Backups** does anything.

Two kinds of backup stay, and the form and the notification say so:

- **On a destination the job used before.** urbk knows them from the records of
  the job's runs, and names them. When there are no records, or when their
  number or the job's backups show that some are gone, it says that there may
  be others. A destination that was pointed at another repository is not among
  them.
- **Taken under another host name**, as before this server's state was rebuilt.
  They are counted, or said to be unknown when they cannot be listed.

Until that deletion ends, or while it waits its turn, the job's **Run Now**,
**Save** and **Delete Job** are greyed out, and hovering over them says
why.

## 4. Destinations

A destination is where backups are kept: one restic repository, its
password, and how often it is checked and pruned. The Destinations tab lists
your destinations; picking one opens it in the editor beside the list, and
**New Destination** opens an empty one.

### Kinds of destination

**Type**, chosen when the destination is made, is one of:

| Type | Where the repository is |
|---|---|
| **Local Folder** | A folder on a pool, a share or an external drive of this server |
| **SFTP Server** | A folder on another machine, reached over SFTP with a key urbk makes |
| **Amazon S3** | A bucket in Amazon S3 |
| **Backblaze B2** | A Backblaze B2 bucket |
| **Other S3-Compatible** | A bucket on any S3-compatible service, Google Cloud Storage included |
| **SMB Share** | A share on another machine, which urbk mounts only while it uses it |
| **NFS Export** | An NFS export on another machine, mounted the same way |
| **OneDrive or Google Drive (rclone)** | A folder on a cloud drive, through urbk's own copy of rclone |

Each type asks for where the repository is:

- **Local Folder**: a folder picked from this server's storage, or typed
  under **Repository**. A new one on Unraid's boot drive, or in urbk's own
  folder in the system share, is refused. So is one reached by a link to a
  share whose folder is on several disks: give the share's own path.
- **SFTP Server**: **Host**, **Port**, **User** and **Path**. The host is a
  name or an IP address, IPv6 included, with or without brackets. An address
  with a zone, such as `fe80::1%eth0`, is not taken.
- **Amazon S3**, **Backblaze B2** and **Other S3-Compatible**: a **Region** or
  **Endpoint**, **Bucket**, **Prefix**, **Access Key ID** and **Secret Access
  Key**. **Other S3-Compatible** takes a **Region** too, only for a store that
  needs one: leave it empty unless the store's own pages name a region to
  use, such as `us-east-1`.
- **SMB Share**: **Host**, **Share**, **Path**, **User Name**, **Password**
  and **Domain**.
- **NFS Export**: **Host** and **Export Path**.
- **OneDrive or Google Drive (rclone)**: **Remote**, **Folder** and **Rclone
  Config**.

Keys and passwords are kept in urbk's secrets folder on the boot drive,
readable by root only on this server, and never shown again. urbk's own
boot drive backups leave that folder out, but any other copy of the boot
drive, such as Unraid's flash backup download, also carries them. The rest of
the boot drive's configuration is in urbk's backup, the server's own secrets
with it, such as its users' password hashes: whoever has the repository and its
password can read them.

A boot drive exported over SMB serves everything on it to the network, urbk's
secrets folder included, and so does an export of Yes (hidden): set its SMB
Export to No under Main, Boot Device. A Health note on the Dashboard warns
while it is exported.

Once a destination is made, its **Repository** is shown but cannot be
changed: give a new repository its own destination.

An **SFTP Server** needs two steps before the destination can be made:

1. **Prepare Key** makes a key for this destination and shows one line. Add
   it to the authorized_keys file of that user on the server; it lets urbk
   use SFTP there and nothing else.
2. **Scan Host Keys** reads the server's host keys. **Pin** the one whose
   fingerprint matches what `ssh-keygen -lf` shows for the server's own host
   key file, and nothing if none matches. urbk then refuses the server if its
   key ever changes.

For **OneDrive or Google Drive (rclone)**: on a computer with a browser, run
`rclone config` and add a remote for the drive, signing in when asked, then
run `rclone config show` with the remote's name and paste what it prints under **Rclone Config**.
**Connect Drive** lists the drive's folders under **Folders On The Drive**;
pick one, or a new folder and type its name in **Folder**. When the folder in
**Folder** is not on the drive, **Create** asks before it makes a new, empty
repository there, so a typo does not start a second one. Google Drive needs
your own OAuth client ID, and takes about 750 GB a day per account, so a
first backup can take days. Cloud drives throttle heavy traffic, so they suit
small items such as the boot drive, appdata and VM definitions rather than
large shares.

The editor also says what each kind needs to work:
- A Local Folder on a pool or user share is lost with this server, so it
  cannot recover a lost boot drive; an external drive or a remote
  destination can.
- A Local Folder under `/mnt/user` is the share as Unraid shows it: every
  pool and array disk holding a folder of the share's name, merged into one.
  A second copy of the repository under the same share name, such as a sync
  tool's mirror on another pool, is merged into it too, and restic takes
  that copy's files for its own: files a prune deletes come back from it,
  and the index ends up naming packs that are gone. Keep any such copy in a
  share of its own name, or give the destination the pool's own folder,
  such as `/mnt/cache/backup/urbk`, when the share lives on that pool only.
  Every task on such a destination warns when a pool holds such a copy,
  starting with what to move; urbk does not look in array disks, which that
  would wake, so a copy on an array disk goes unseen.
- An NFS export must be exported with `no_root_squash`, to this server's
  address only: urbk writes as root, and an export that maps root to
  another user is refused.
- An S3 bucket must keep no old versions and leave Object Lock off, or
  pruning frees nothing.
- An S3-compatible server whose certificate comes from a private authority,
  as a MinIO on your own network often has, needs that authority's
  certificate in **Private Authority Certificate**: paste it in PEM, or
  choose its file, and never its private key. urbk asks the server for its
  own certificate and refuses one that this authority did not sign, that has
  expired, or that is not for the address you gave, such as an IP address
  it does not name. Keep a copy of the file off the server: a destination
  whose credentials were lost with the boot drive needs it again.

### The other settings

![A destination in the editor: its settings, Recovery Sheet, Jobs In This Repository and Locks](images/manual-destination-editor.png)

| Field | What it takes |
|---|---|
| **Name** | What the destination is called on every page |
| **Destination ID** | Its id in urbk's files and commands |
| **Region** | Shown for an S3 destination that already names one, or whose endpoint is not an Amazon S3 or Backblaze B2 one urbk reads the region from (Amazon's China endpoints are not): the region's code, such as `us-east-1`, when the store needs one. Empty is none. |
| **Check Schedule** | When to run restic check on the repository, in cron form. Empty checks it only by hand. |
| **Prune Schedule** | When to prune the repository and free the space forgotten backups held. Empty prunes it only by hand. |
| **Upload Limit (KiB/s)**, **Download Limit (KiB/s)** | Whole KiB per second, for every task on this destination. Empty is no limit. |
| **Limit Only Between** | The time of day those limits hold, on this server's clock, such as 08:00 to 23:00 to leave the line free for a nightly upload. Leave both empty for always. A command that is running when the time comes keeps the speed it started with. |
| **Max Repack Size** | The most one prune repacks, such as `50G`. Empty is no bound. |
| **Check Budget** | The most one verify reads of this destination's data, and of each share or drive, such as `100G` (G is GiB). Empty is the default, 50,000,000,000 bytes. |

**Check Schedule** and **Prune Schedule** show when they run next, and
explain cron on hover, as a job's schedules do (The settings, in chapter 3).

### Creating it, and the recovery sheet

**Create** makes a new password for the destination and its repository; for
a remote repository this can take a few minutes. When a repository is
already at that location, urbk says so instead and offers **Use the Existing
Repository**: type the **Password from the Recovery Sheet** of that
repository, and urbk opens it before anything is saved, so a wrong password
changes nothing. **Pick Another Folder** goes back to choose somewhere else.
When a destination deleted with the same id left its password behind, no
password is asked for: **The password of a destination deleted with this id
was kept, so the repository can be opened without typing one.**

A new destination's password exists only on this server until you keep it
somewhere else. Under **Recovery Sheet**:

1. **Download Recovery Sheet**. It holds the destination's location, its
   Region when it names one, its password, and this server's ID, which a
   replacement server adopts. It does not hold the credentials that reach a remote destination, such as an
   S3 access key or an SMB user's password: keep those too, or be able to
   make new ones.
2. Keep it somewhere other than this server.
3. Type its password back under **Password from the Recovery Sheet** and
   press **Confirm**.

Backups to the destination wait until then: each scheduled run of a job
that uses it is refused and sends an alert that it could not run, every
time, until the sheet is confirmed. Until then the Dashboard's Needs
Attention, and the destination's row in the Destinations list, say **Sheet
Not Confirmed**.

### Checking a destination

**Check Now** runs restic check on the repository at once, and the editor
shows how it went. It is greyed while the editor holds unsaved changes:
**Save the destination first: a check runs its saved settings, not these
edits.** A check reads the repository's structure; a verify, set per job,
reads the backups' data back.

**Read All Data**, beside it, runs restic check and also reads every pack of
the repository back in full, after asking: it takes as long as downloading
the whole repository, may be charged as downloads from a cloud destination,
and every backup on this server waits until it ends. urbk stops a read still
running after 24 hours, and it then has no verdict. Use it to learn whether a
repository is damaged and how badly: its error counts the problems and names
the first five. It is greyed with unsaved changes, as Check Now is.

### When a check or verify finds damage

A check or verify whose error says the repository contains errors, such as
`pack ... does not exist`, has found damage: the repository's index names
data that is not on the destination, or that does not read back as it was
written. The Dashboard and the Logs tab show **What To Do About Damage**
under such an error, which opens this section. urbk changes a repository
only through restic: backups add to it, and forget and prune remove only
data no remaining backup uses. Data a backup still uses goes missing from
outside: the destination's disk or
filesystem, a tool that cleans up or syncs that folder, another program
writing to the repository, or a network destination that accepted a write
and did not keep it. A sync tool may copy a repository folder elsewhere only
one way, from this server: in Syncthing, **Send Only** here and **Receive
Only** on every other device, with no ignore patterns. Never run restic
against such a copy.

The backups that do not use the damaged data still restore.

Before the next backup to that destination:

1. Pause every job that uses it, and stop anything else that writes to the
   repository, such as another server or program. In the destination's
   editor, note its **Check Schedule** and **Prune Schedule**, empty both
   and save. Wait until **Running Now** on the Dashboard is empty, and copy
   the repository folder somewhere safe if there is room. If a task warned
   that another pool's copy of the repository is mixed into it, move that
   copy out of the share first, then check again: repairing through the
   merged view makes the damage worse. Then, for any
   destination type, **Read All Data** in its editor reads every pack back
   and shows how badly the repository is damaged: its error counts the
   problems and names the first five. It takes as long as downloading the
   whole repository and may be charged as downloads from a cloud
   destination.
2. A pack's file name is the SHA-256 of its contents. If a copy of a missing
   pack is anywhere else, such as another copy of the folder or a sync tool's
   old versions, put it back under the repository's `data` folder (for a
   repository written `local:/path`, the folder is `/path`), in the
   subfolder named for its first two characters, under its own name, and
   check that `sha256sum` on it prints that name. That pack needs nothing
   more.
3. Otherwise, from a terminal on this server, `urbk repair` runs each
   repair step through the connection urbk sets up for the destination,
   whatever its type, holding urbk's lock, and prints restic's own output.
   Put the destination's ID, from its editor, in place of `ID`, and a pack's
   full ID, as the check step names it, in place of `PACK`. In order:

   1. Read every pack back and list every one that is missing or damaged.
      This changes nothing. Run it even after **Read All Data**, whose error
      names only the first five:

      ```
      /usr/local/emhttp/plugins/urbk/bin/urbk repair --destination ID --step check
      ```

   2. If that list names packs that are there but damaged, keep the intact
      data from them in new packs and remove them, with a `--pack` for each.
      Skip this when every pack it names does not exist:

      ```
      /usr/local/emhttp/plugins/urbk/bin/urbk repair --destination ID --step packs --pack PACK
      ```

   3. Write the index again from the packs that are there:

      ```
      /usr/local/emhttp/plugins/urbk/bin/urbk repair --destination ID --step index
      ```

   4. Press **Run Now** on each job that uses the destination, leaving it
      paused: data the missing packs held that is still on this server is
      backed up again. A run backs up and then forgets by the job's keep
      rules; it does not prune or verify.
   5. List each older backup that still names missing data:

      ```
      /usr/local/emhttp/plugins/urbk/bin/urbk repair --destination ID --step snapshots-dry-run
      ```

      When the new backups put back everything the missing packs held,
      which is usual when the files are still on this server, it ends **no
      snapshots would be modified**: skip to the last step. Otherwise
      rewrite each such backup without that data and remove the old one:

      ```
      /usr/local/emhttp/plugins/urbk/bin/urbk repair --destination ID --step snapshots
      ```

      This cannot be undone. A file whose data was lost comes back from a
      rewritten backup empty or cut short, or not at all, so do not restore such
      a backup over files that are still good: restore it into a new folder and
      compare. The Backups tab marks it **Repaired**, and marks a copy of it on
      another destination too. If this step says that the repaired backups could
      not be marked, run it again. The space the removed data held is freed by
      the next prune, once the **Prune Schedule** is back.
   6. **Read All Data** in the destination's editor, or the check step
      again, which should now find no errors. Then unpause the jobs, and
      put the destination's **Check Schedule** and **Prune Schedule** back.

   A check that finds errors can leave restic's lock behind. When a step
   says the repository is locked by a process that is no longer running,
   the unlock step removes the locks of this server whose process is gone, and
   any lock its task has not renewed for 30 minutes, another server's too. A
   running task renews its lock every 5 minutes, so its lock is left alone; see
   [Locks](#locks):

   ```
   /usr/local/emhttp/plugins/urbk/bin/urbk repair --destination ID --step unlock
   ```

   The find step lists the backed-up files that used a pack:

   ```
   /usr/local/emhttp/plugins/urbk/bin/urbk repair --destination ID --step find --pack PACK
   ```

   A container's or VM's files are listed under
   `/run/urbk/stage/<hex>/`, where `<hex>` is the item's name written in
   hexadecimal, which this prints, such as `container:Plex`:

   ```
   php -r 'echo hex2bin($argv[1]), "\n";' <hex>
   ```

   A `<hex>` of exactly 32 digits that prints nonsense belongs to an item
   whose name is too long to write out: it is the start of the name's
   SHA-256, which `php -r 'echo substr(hash("sha256", $argv[1]), 0, 32), "\n";' 'container:NAME'`
   prints for a name you suspect.

### Jobs In This Repository

**List Jobs** reads the backups in the repository and lists the jobs this
server has backups of there, read from the backups themselves. A job whose
file is gone, after its server was lost, shows **Recover Job**, which writes
the job's file back. When the repository also holds backups of another
server, it says so: if this server replaces that one, adopt its server ID in
Settings, Server Recovery, and list the jobs again.

### Locks

![Locks: another server's lock, with the warning and the box to tick before Remove Locks](images/manual-destination-locks.png)

A repository is locked while a task changes it. urbk removes a lock that a
task on this server left when it stopped. A lock that another server left
stays until you remove it. You can do that here, however old the lock is. The
unlock step of a repair removes it too, but only once it was not renewed for
30 minutes; a task that still runs, and reaches the repository, renews its
own.

**Show Locks** lists each lock with the host and process that took it, when,
its kind, and whether it is this server's. Removing a lock a running task
holds can damage the repository, so **Remove Locks** works only once you tick
**The Task That Took These Locks Is Not Running**, and is refused while a
task on this server still holds the repository, or when whose the locks are
is unknown. A lock taken in the last 30 minutes is said to be possibly still
running. **Remove Locks** removes every lock listed, so first make sure that
nothing runs on any server they name. When urbk goes on saying that a
repository is busy, a lock that a stopped task on another server left is the
likely cause, however old it is. An exclusive one stops every task. A shared
one lets a run write its backups and stops what needs the repository to itself:
a check, a prune, and the removal of old backups at the end of a run, which
then ends as failed.

### Credentials

![Credentials: the fields for new keys and a private authority's certificate, and Replace Credentials](images/manual-destination-credentials.png)

For an S3, SMB or rclone destination, **Replace Credentials** gives it new
keys, a new user and password, or a new rclone config, as after you rotate a
key, change a share's password or sign in to a drive again. What is stored is
never shown.

An S3 destination also takes a new **Private Authority Certificate**, alone or
with the keys, as when its server's authority changes; one left empty stays
as it is. It can be replaced but not removed: when the server moves to a
public certificate, give the certificate of that public authority.

urbk waits up to a minute for a running task, then opens the repository with
the new credentials, and gives up after 5 minutes in all. Press the button
again once a long backup has ended. The new ones replace the old ones only
when the repository opens; otherwise the old ones stay, the message says why,
and what you typed stays in the form so you can correct it. If the answer is
lost on the way, the message says that whether they were replaced is unknown;
replacing them again is safe. Opening the repository shows that the
credentials can read it, not that they can write to it.

An SMB or rclone destination being browsed refuses, and keeps the old ones,
until the browsing ends. An SFTP destination's key is its own, and an NFS or
local one needs none, so those show no **Credentials**; nor does one whose
password file is missing or cannot be used, which the editor says.

### Deleting a destination

**Delete Destination** deletes the destination after asking. Its repository
and password file are kept, and a job that uses it, or copies to it, must be
changed first.
**Cancel** on a new destination's form deletes the credentials or key that
form handed urbk, such as an SFTP key made before **Create** or the share
password of a create that failed, unless the destination was created. When one
cannot be deleted, the form stays open and says why. A destination prepared
but never created, as when the page was closed mid-form, is listed under
**Prepared, Not Created**, where **Delete** removes its stored credentials or
key; no repository is touched.

## 5. Backups

The Backups tab lists every backup urbk can restore, and restores it. Pick a
job under **Jobs** on the left, and its backups appear under **Restore
Points**; a backup picked there opens beside the list.

### Finding a backup

When a job is also copied to other destinations, **Read From** under its name
picks which one to list, browse, restore and delete its backups on. It starts
at the job's own. Pick another when that one is lost or cannot be reached.

**Restore Points** lists the job's backup runs, newest first: when each was
made, the first eight characters of its id, and how many items it holds. Click
one to open **Items in This Run**, which lists them, each with its own
**Restore…**, and boxes to [restore several at
once](#restoring-several-items-of-one-run).

To see every backup of one item, type its name, or part of its id, in **Filter
by Name**. When the filter leaves one item of a run, or the run only ever held
one, the run shows as that item's backup: a button with the item's name ending
in **Restore…**, which opens its restore at once. When its name is part of
another item's, as **sonarr** is of **sonarr-4k**, type its whole id, such as
`container:sonarr`, which finds it alone. A run with several items left says
how many, and opens with those. For a job holding several kinds, **Show**
picks one kind: **Everything**, **Containers**, **Compose Stacks**, **VMs**,
**Boot Drive** or **Shares**. **No item matches the filter.** shows when none
does.

![Restore Points filtered by an item's name: each of its backups with Restore, Browse and Delete](images/manual-backups-points.png)

Beside each backup of an item, here and in the list of a run, are:

- **Browse…** to look through what the backup holds;
- **Stage Disk…** for a VM, to stage one of its disks as an image;
- **Stage Definition…** for a VM, to stage its XML;
- **Delete…** to delete that backup.

When another task holds the repository, Restore Points says so instead of
listing it, and reads the list again by itself every 20 seconds until it
can.

### Picking where

Wherever urbk writes a restore or a staged copy, **Location** picks a place on
this server, such as a pool, a user share, an external drive or an array
disk, depending on what is being restored, or **Other (Type a Path)** to type
one. **Folder** then picks a folder already there or **The Location Itself**.
A folder picked that has folders in it shows them under **Folder Inside It**,
one level at a time; leave that at **The Folder Itself** to use the folder
picked. Hidden folders and links are not listed; **Other (Type a Path)** takes
a folder's full path.
A share restore into a folder cannot pick a pool (**The mover could move
files of a restore written to a pool while it runs, so pick the share under
User Shares.**), and staging cannot pick a pool or an array disk itself,
only a folder inside it. What urbk writes always goes into a new folder of
its own there, and nothing already there is touched.

### Restoring a container, stack or VM

Clicking a backup opens **Restore This Backup**, which names the item and
when the backup was taken, and says what the restore does:

- A container: **The container is stopped and its appdata is swapped for the
  backup's; the live appdata is kept beside it, and a removed container is
  recreated from its template.**
- A compose stack: **The stack's services are stopped and its folder and
  pieces are swapped for the backup's; the live ones are kept beside them. A
  removed stack is put back from the backup and brought up.**
- A VM: **The VM is shut down and its disks, NVRAM and TPM state are swapped
  for the backup's; the live ones are kept beside them.**

![Restore This Backup for a container, saying what the restore does, with its two choices and what it puts back](images/manual-backups-restore.png)

A container restore also offers two choices, and a stack restore only the
second:

- **Use the Template's Tag**: if the container was removed, recreate it from
  the image its template names, by tag or by digest, rather than the one
  recorded at backup time.
- **Keep the Images It Runs Now**: restore onto the images running now when
  they differ from those at backup time, or when what a service would have run
  then is unknown, rather than refusing. A backup made by 2026.12.23b
  or an older version says nothing of a service that had no container then, so
  its image is not checked at all.

Once a stack is restored, when its restored compose files differ from the
ones its services were started with, or when a service that ran at backup time
has no container, urbk brings it up on those files, with compose.manager's own
settings for the stack. It brings up the services that ran at backup time, and no
service just because another depends on it, and never pulls or builds an image
for that. When an image the restored files name is not on the server, or is
another one than the backup recorded (with Keep the Images It Runs Now, than
the service runs now; a service with no container is still checked against the
recorded one), when the backup recorded no image for a service (as an older
backup may not), or when it cannot read the restored files, it brings nothing
up and says why. Check the images, then bring the stack up yourself with Compose
Up in compose.manager. If the bring-up itself fails, the restore stays done and
says so; bring the stack up the same way.

A project you started with `docker compose` outside compose.manager is restored
like any stack. urbk brings it up with `docker compose` and the files you
started it with, and where this chapter says to bring a stack up in
compose.manager, run the `docker compose` command the restore's message gives.
When the project's folder was left as it is, because another item uses it too,
and a compose or env file in it has changed since the backup, urbk does not
bring the project up and says so. A variable you set only in the shell you started the
project from is not in the backup: keep it in an env file. After
`docker compose down` it is restored by its name, as a stack removed from
compose.manager is (below), but its folder goes back where it was, not into
compose.manager's projects folder, and nothing is added to compose.manager. A
folder still there is kept beside the restored one. When urbk refuses the
restore because it cannot read the project's compose files, take the project
down that way first, with `docker compose -p <project> down`.

A stack removed from compose.manager can be restored the same way, from its
backups under **Restore**: its folder comes back in compose.manager's projects
folder with its compose files and settings, its data is put back, and it is
brought up as above. The restore is refused, before anything is touched, when
a folder of that name is in the projects folder again, or when another stack
or container here uses its compose project name; remove or rename that one
first.

A container, stack or VM that was removed is put back only where nothing on
the server uses its folders now. The restore is refused, naming what does,
when a container, stack or VM here, running or not, uses one of them, or a
folder or file inside one. It is refused too when urbk cannot tell, as when a
stack's compose files cannot be read or Docker is off, and says why: settle
that, or remove the stack if you no longer use it, and restore again.

Under **What This Restore Puts Back**, the panel lists what the restore would
do, read from the backup by the same checks the restore makes, without
touching anything: the run it restores from, each piece under **Put Back At**
with where the live copy would be kept under **Live Copy Kept As**, and what
it would leave out and why. It says when it was read; the restore checks it
all again when it starts. For a removed container it names the image it is
recreated from, and for a stack which services it starts again, which have no
container now and which compose files differ. Those are what the bring-up
above takes up; whether the images check out is known only when the restore
runs, so the plan says on what condition, not whether. Ticking a choice lists
it again.

- **In amber, asking again every 20 seconds:** another task holds the
  repository for itself, or a run is still going.
- **In red:** every other refusal, with why. That includes runs that died and
  are still to be finished, which it names and lists nothing for, since
  finishing them changes what the restore finds (**Restore** finishes them
  first), and a run whose liveness is unknown or whose journal cannot be
  read.

For a removed container, the image is pulled first when it is not on this
server, so when it cannot be had, nothing has been changed. A removed VM comes
back with its autostart as it was; when its backup does not say, it is off, and
the result says so.

**A folder that is not on this server.** A container, stack or VM removed from
this server may have kept its pieces in a folder that is gone. urbk makes that
folder again when it was in a share's folder that is still on the same pool or
array disk, or inside a folder you mapped it to, with the owner and
permissions of the folder it goes in. Docker makes a Docker volume that is
gone. A restore that fails removes again what it
made, unless something is in it.

Data on a ZFS dataset of its own comes back as that dataset, with the settings
recorded in the backup, and is made again when it is gone. It comes back as a
plain folder when you map it elsewhere, when a folder with something in it is
in its place now, when the folder that held it is gone and is made again, or
when an old backup does not say which dataset it was and none is there now. An
old backup of a dataset that is still there takes its settings from that one.
Snapshots you took of the dataset stay with the previous copy. A dataset that
ZFS shares over NFS or SMB is shared again once it is back. When ZFS does not
share it, the restore still finishes, and its result says why.

Some restores of a dataset are refused before anything is stopped, naming what
to change:
- another dataset is mounted in its place, or it is here but not mounted there
  and nothing is in its place;
- an earlier restore of the same backup kept the copy it replaced, whose name
  ends in `.urbk-prev-` and the backup's run. Discard it under
  [Previous Copies](#previous-copies) once you no longer need it;
- a restore of the same backup that did not finish left a copy, whose name ends
  in `.urbk-restore-` and the backup's run. Check the name, then remove that
  copy with `zfs destroy`;
- its settings would not mount it where it was;
- it is the pool's top dataset;
- it has datasets or zvols under it, which the backup does not hold;
- it was encrypted with a key of its own that urbk cannot read from a file now,
  or the dataset it goes in is not encrypted as it was at the backup;
- ZFS on this server does not take one of its settings, such as a value that
  only a newer ZFS knows; the refusal gives ZFS's own reason;
- the pool has no room for a second copy.

One refusal can come later: urbk never unmounts a dataset by force. When an
open terminal or another program still uses a file in it, the restore fails
once its app is stopped, puts everything back as it was and starts the app
again. Close what uses the dataset, then restore again.

**When a folder or disk of the item is gone.** A container, stack or VM that is
still here, but lost one of its folders or disks, is restored in place, and
what is gone is made again where its backup had it. This works only while it is
sure to be gone. The restore is refused, and says why, while:

- a pool or array disk is not mounted, since what is missing may be on it:
  mount it. A pool you no longer have is still in Unraid's settings: remove it
  there;
- a link that led to the folder is gone: make it again;
- something else uses the same folder, or urbk cannot tell whether it does.

Nothing is ever put on a pool or array disk that is not mounted, also when a
folder of its name is there.

When the pool itself is gone or not mounted, or the share has no folder on it,
as after a server was rebuilt with other pools, the plan is refused, in red,
naming that folder, and under **Map a Folder That Is Not Here** the panel asks
for the **Folder That Takes Its Place**: pick it on a pool or array disk, or
type its full path. A user share is greyed, with why on hover. **Map Folder**
reads the plan again with every piece in or under the old folder put at the
same place under the new one. Another folder that is gone is asked for the
same way.

Some refusals say what to do first instead:
- A ZFS dataset that goes where something is put back is not mounted, such as
  one that is still locked. Mount it, then restore again. Otherwise it would
  hide the restored files when it is mounted later. Any restore of a
  container, stack or VM checks this, not only that of a removed one.
- Docker still lists a volume whose folder is gone. When the message says to
  remove the volume, do so with `docker volume rm`, then restore again.
- Docker has the volume at another place than it was backed up from, or makes
  it there, as when Docker's storage was moved. Do not remove a volume Docker
  has there: it can hold data in use. The restore goes on only with Docker's
  storage back where it was.

The ones about volumes come only once the restore has started, since the plan
does not ask Docker about its volumes. The restore then undoes what it did.

The mapped folders are listed under **Mapped Folders**, **Backed Up At** and
**Restored At**, each with **Remove**, which reads the plan again without it.
The plan says the template or the stack's override file is written, or the VM
defined, with the mapped folders, lists each path it moves, and shows the file
itself under **Show the Rewritten File**. **Restore** uses the same mappings.

A stack's compose file is put back as it was backed up. The mounts that move
get their new place in its override file, `docker-compose.override.yml`, with
any variable in them filled in, so change those mounts there from then on. When
the stack had an override file, what it says stays in it, though without its
comments, and the original is kept beside it as
`docker-compose.override.yml.before-mapping`; mapping the stack again later
keeps that first one.
Five kinds of stack are refused, with why; make the old folder again and
restore those without a mapping:

- one that names the old folder anywhere but as a mount, such as in an
  environment variable or an env file of one of its services;
- one whose override file uses `!reset` or `!override`, which would be lost;
- one whose compose file, or an env file it reads, is outside its folder in
  compose.manager or not in the backup, or that adds compose files besides its
  override;
- one whose containers had a mount its compose files no longer give them, such
  as when they were edited and the stack was not brought up again;
- a project started outside compose.manager.

A mapped piece goes only where nothing is yet: when anything is at its mapped
place, the plan is refused, and so is the restore if something appears there
while the pieces are staged; nothing there is set aside. When the container
cannot be recreated afterwards, its pieces stay at the mapped places, and the
error names them: move them out of the way before restoring again. The boot
drive and share items take no mapping.

**Restore** asks once more, naming the item and the backup, and starts it.
The panel follows the restore until it ends and says how it went: for a
restore into a folder, **The files are in** and the folder, then any note,
**The restore ended with these warnings.** with each warning, and **The
restore left these out, each with why.** with each one. A restore that was
killed, cut short by a restart, or could not write how it ended ends as
**The restore ended as Died.**, in red, with why.

A container is taken as started once it has stayed up for ten seconds, and one
that ends before that is started twice more. When it still does not stay up,
its live data is put back. No restore has a time limit: one that runs for days
sends a notice each day with how far it is, and **Abort the Running Task** ends
it. After you abort the restore of a running VM, look at the VM in Unraid's VMs
tab: one that was asked to shut down and went down only later may still be off.
The next urbk command starts it if it is off by then or goes down while that
command waits for it; otherwise start it yourself.

What the restore kept beside the item is listed under
[Previous Copies](#previous-copies) until you discard it.

When a task holds urbk's lock, Restore is greyed and the panel names the
task; when it belongs to a run, **Abort the Running Task** stops it first.

### Searching a backup

![Restore Files searched for beach: each file and folder found, by its path in the backup, one of them ticked](images/manual-backups-search.png)

Once a backup's files are listed, by **Choose Files…** or **Browse…**,
**Search the Whole Backup by Name** looks through all of it, whatever folder
is open. Type part of a file or folder name and press **Search** or Enter.
Capitals do not matter, `*` and `?` stand only for themselves, and a `/` is
refused, since names hold none. Each find is listed by its path, in a
container's, stack's or VM's backup its path on the server, and a folder found
opens when pressed. Where files can be ticked, so can finds, and what you
ticked stays ticked. **Clear Search** goes back to the folder that was open.
Each page of finds reads the backup's whole list of files, so one with
millions of them takes a while, and one not read in 2 minutes ends with an
error. For a backup that needs longer, `urbk browse` with `--search` in a
terminal waits up to 10.

### Restoring a folder several items use

A folder that a container or stack shares with another container, stack or VM is
left out when you restore it, so that the others do not lose what they wrote
since. **What This Restore Puts Back** lists it as shared, with **Restore This
Folder…** beside it. That opens **Restore A Shared Folder**, which puts the
folder back on its own, from the backup you had open, for all of them:

1. Read the list. It names every container, stack and VM that uses the folder
   now, the containers that are stopped and started again, and where the
   folder as it is now is kept.
2. Shut down any VM on the list yourself, and switch its **Autostart** off on
   Unraid's VMs page until the restore is done. urbk refuses while one runs or
   would start on its own, naming it: it changes no VM for another item's
   restore.
3. Press **Restore** and confirm the list. urbk stops the containers, a
   stack's all together, swaps the folder and starts the ones that ran.
   **Back** returns to the item's own restore.

**What the backup does not hold is not in the restored folder.** That goes for
everything added since, and for a folder inside it that another item uses and
this backup left out. It is only in the copy of the folder as it was, which is
kept where the list said: copy what you need back from there, and start the
item that uses it again.

urbk looks again at what uses the folder before it stops anything, and ends
there when that has changed or cannot be read. When a container does not start
on the restored folder, or one that others wait for is not healthy in time, the
live one is put back and every container started as it was. urbk does not wait
for the health of the others, so look at them once it is done.

It is refused, before anything is touched, when what uses the folder cannot be
read, and when the item the backup is of runs another image than it did then;
**Keep the Images It Runs Now** allows that. The other items' images at that
time are not in the backup, so check those that keep a database in the folder
yourself.

On a rebuilt server, do this before you restore the containers and stacks that
use the folder. The item the backup is of need not be there yet.

### Restoring several items of one run

![Items in This Run: three containers ticked, with Restore Selected and Delete Selected](images/manual-backups-batch.png)

Click a run under **Restore Points**. **Items in This Run** lists its items
with a box each, a **Filter by Name**, and a box in the heading that ticks
every container, stack and VM shown. Tick two or more of them and press
**Restore Selected**. Items ticked stay ticked while you search in this list
for more, and the question asked before anything starts names every one.
Opening the run again unticks those the filters above hide. Every item also
has its own **Restore…** in the list; the boot drive, shares and external
drives can only be restored that way. Each ticked item is stopped, replaced
from the backup and started again, one after another, and the restore stops at
the first that fails. One batch takes at most 500 items: past that, this
list's **Restore Selected** and **Delete Selected** say **One batch takes at
most 500 items; untick some.**

When the run holds a container or stack, two choices apply to the whole
restore: **Use the Template's Tag** and **Keep the Images It Runs Now**. Both
are offered even when the run holds only stacks.

### Restoring files from a share

A drive's backups restore the same way as a share's, with **Over the Drive** in
place of **Over the Live Share**; the drive must be mounted, and you type its
name.

Clicking a share's backup opens **Restore Files**:

![Restore Files for a share: Choose Files, then Restore Where](images/manual-backups-share.png)

1. **Choose Files…** lists what the backup holds. Open folders by name, page
   through long folders with **Next Page** and **Previous Page**, and tick
   the files and folders to restore. The ticked ones show as chips; pressing a
   chip unticks it. To find a file without knowing its folder, use
   [Search the Whole Backup by Name](#searching-a-backup).
2. Under **Restore Where**, pick one:
   - **Into a New Folder**: pick where. **Restore** asks once more and
     starts it.
   - **Over the Live Share**: this writes over the live share, and nothing it
     writes over can be put back, so urbk asks for three things first. Press
     **Preview**, which says how many entries the restore would write over
     and how much it would write. Then type the share's name under **Type the
     Share Name** and that count under **Type the Count of Entries to Write
     Over**. **Restore Over the Live Share** works only then, and only while
     the ticked files are still the ones you previewed. A file whose content
     is as backed up is not written, so this does not put back owners,
     permissions, times or extended attributes changed since the backup,
     except on a folder it writes something in. It may put them back on
     every file, uncounted, when it has more than 5,000 entries to write from
     one pool or disk, writes an entry whose name holds a line break or
     another character restic's pattern files cannot hold, or writes under a
     folder that is a link or a file on the live share. Where the live share
     has a file or a link at a path the backup holds as a folder, the
     restore removes it and puts the backup's folder there, and **Preview**
     counts it among the entries it writes over.
     To also remove what was added since, tick **Also Delete What the Backup
     Does Not Have**; see [Making a share exactly as it
     was](#making-a-share-exactly-as-it-was).

Restoring into a new folder first is the safe way.

A share can hold the same file on more than one pool or disk, for example
when Unraid's mover stopped halfway. urbk takes the copy on the share's
primary pool, then the other pools by name, then the array disks by number,
the order Unraid reads a share's pools in. A restore keeps that copy, and
the restore says so, as in **p/x was on data and vms; of each file there on
more than one, the copy from vms, restored last, was kept**, under **The
restore ended with these warnings.**; in Logs it is in the record's **What
urbk Printed**. A backup records the share's primary pool, and warns when it
cannot read it; the restore then takes the pools by name. Where that decided
between copies on two pools or more, as with a backup from before urbk
recorded the primary pool, the restore says so: **which pool Unraid looks in
first for this share was not recorded when it was backed up, so of a file on
more than one pool the copy kept goes by pool name and may not be the one the
share showed**. A restore over the live share shows that with its **Preview**,
before you confirm it. A pool beating an array disk is no guess, so a copy
on one pool and a disk does not say this.

### Making a share exactly as it was

A restore over the live share leaves files the backup does not have. With
**Also Delete What the Backup Does Not Have** ticked, it deletes them from the
folders you ticked once everything is restored, so those folders hold what they
held then. **What is deleted cannot be put back**, and that includes everything
added since the backup. Files outside the ticked folders are never touched.

**Preview** then also says how many files, links and folders it deletes and how
much the files hold, and **What It Deletes** lists the first 200 by path. Type
that count too, under **Type the Count of Entries to Delete**. If anything it
would delete changes before you confirm, urbk refuses and asks for a new
preview. A file that changes while the restore runs is left, with a warning.

It never deletes what the backup would not have held, and the preview counts
what it leaves:

- anything the job left out of the share: its patterns, junk files and folders
  tagged as caches;
- urbk's repositories and state folder, and any folder with an urbk
  repository's marker;
- the data folders of the containers, VMs and stacks on this server, those urbk
  would back up with them. A media folder an app only reads or fills, such as a
  movie library, is not one: files added there since the backup are deleted;
- files the backup says it could not read, and sockets.

A folder is deleted only when everything in it is, so one that holds any of
these stays.

It is refused, with the reason, when the backup may lack a file the share had:
the mover ran during that backup, or more files could not be read than it
names. It is refused when urbk cannot tell which containers, VMs and stacks keep
their data in the share. It is also refused for an external drive, since some
drives treat **Photo.jpg** and **photo.jpg**, or two ways to write an accent, as
one file.

### Looking through a backup

**Browse…** on any backup opens **Browse This Backup**: what the backup holds,
as it was backed up, read only. A container's, stack's or VM's backup lists,
at its top, one entry for each folder or file urbk backed up for it, named by
where it lives on this server, such as `/mnt/user/appdata/plex/`; open one to
look inside it. A VM disk on a ZFS volume is not listed: it is backed up as
one stream, and **Stage Disk…** stages it. Nothing is restored from there; its
**Restore…** starts a restore of that backup. When the run that made the
backup recorded warnings for the item, an amber box above the listing names
them, so a folder that looks empty because a repository in it was left out
says so. The same box shows on a share's **Restore…** and on **Choose
Files…**.

A file the backup holds on more than one pool or disk shows once, as the
copy the share shows, with a marker beside its name. Hovering the marker says
where the others are, as in **Another copy is on data, hidden by the
share.**

### Restoring the boot drive

The live boot drive is never written: **The boot drive is staged in a folder
of its own, ready to copy to a new drive; the live boot drive is never
written. Onto a server that is already running, do not copy config/super.dat,
config/pools or the config/*.key files: they hold the lost server's drive
assignments and license.** Clicking a boot drive backup asks where to stage
it, under **Stage the Boot Drive In**, somewhere with room for it. Then
either:

- **Restore** stages the whole boot drive; or
- under **Choose Files to Stage**, **Choose Files…** lists the backup's files.
  Tick the ones you want and press **Stage Chosen Files** to stage only
  those.

![Restore This Backup for the boot drive: where to stage it, Restore, and Choose Files to Stage](images/manual-backups-flash.png)

### Staging chosen files of a container, stack or VM

![Choose Files to Stage for a container: one file ticked inside its appdata, and the folder to stage it in](images/manual-backups-pieces.png)

To get back a few files, such as one config file from a container's appdata,
without restoring the whole item, click its backup and, under **Choose Files
to Stage**, press **Choose Files…**. It lists the backup the same way
**Browse…** does. Tick the files and folders you want, pick where under
**Stage the Chosen Files In**: a folder that already exists inside a share,
pool or drive under `/mnt`, not a pool's own top folder, with room for them.
Then press **Stage Chosen Files**.

They are staged in a new folder of their own inside it, each at its path on
this server, so `/mnt/user/appdata/plex/Preferences.xml` from that backup
lands under the new folder at that same path. The container, stack or VM keeps
running and nothing of it is changed; copy the files where you want them
yourself. A file or folder ticked inside another ticked folder is staged once,
with that folder. Staging the same backup into the same place a second time is
refused, since its folder is already there. Two ticked top-level entries that
lie one inside the other on this server, such as an appdata folder and a
folder mapped inside it, are refused with that reason: stage them one at a
time. **Restore** in the same panel still restores the whole item in place, as
above.

### Staging a VM disk

![Stage a Disk From This Backup: the VM's disks, two of them stageable, and where to stage](images/manual-backups-stage-disk.png)

**Stage Disk…** on a VM backup opens **Stage a Disk From This Backup**. The
disk is staged as an image in a new folder of its own; the VM and its disks
are not changed. Pick the **Disk**; a disk that cannot be staged is greyed,
and says why when you point at it. Pick where under **Stage the Disk In**:
somewhere with room for the image on a pool, an external drive or one array
disk, not a user share. Then press **Stage Disk**. The empty parts of the disk
take no room in the image until something writes to them, but the place must
have room for the disk's full size all the same, and 5% of it (1 GiB at least)
to spare.

### Staging a VM's definition

![Stage the Definition From This Backup: how to use it, and where to stage it](images/manual-backups-stage-definition.png)

**Stage Definition…** on a VM backup opens **Stage the Definition From This
Backup**. The VM's whole libvirt definition, as it was at that backup, is
staged as an XML file, named after the VM and the backup's run, in a new
folder of its own; the VM is not changed. Pick where under **Stage the
Definition In**, a user share, or a folder inside a pool or another drive,
then press **Stage Definition**. A pool itself cannot be picked: the picker
opens on it, so pick a folder in it first.

Copy what you need from it into the VM's XML view on Unraid's VMs page, or run
`virsh define` on the file, which replaces the definition of the VM with the
same UUID, or adds that VM when there is none; its disks are not in the file.
The file may hold the VM's display password, so it is made readable by root
only, where the drive keeps file permissions: open it in the server's
terminal, and delete its folder when you are done.

### Deleting backups

![Delete This Backup, with Free Space Now](images/manual-backups-delete.png)

**Delete…** beside a backup opens **Delete This Backup**. **Delete Backup**
asks once more and deletes it, and when it is the item's only backup, asks
you to type the item's name too.

In **Items in This Run**, tick several items and press **Delete Selected**,
under **Delete the Ticked Backups**. urbk lists them, says which are an
item's newest or only backup, and asks you to type how many there are.

Either way, **Free Space Now** prunes the destination right away to free the
space; otherwise its next scheduled prune frees it. While a job's copy to that
destination is unfinished, that prune frees no space, and the page says why: a
prune after the copy is finished frees the space.

A backup is deleted only on the destination picked under **Read From**, which
the question before it names. One deleted from a copy alone is copied there
again by the next run, while the job's own destination holds it and the keep
rules keep it. One deleted from the job's own destination stays on the copies
until the keep rules forget it.

### Recent Restores

The latest 50 restores and stages, with the **Item**, when each **Started**
and its **Status**. A restore of several items of one run is listed in Logs,
as **Batch Restore**, not here. **Delete Selected** deletes the ticked
records; the backups stay.

### Previous Copies

Each copy urbk keeps aside, with the **Copy**'s path, the **Item** it belongs
to, when it was **Kept** and its **Size**: a copy a container, VM or stack
restore kept of what it replaced (`<name>.urbk-prev-<run>`), and a restored
copy urbk set aside when it undid a restore a shutdown cut short
(`<name>.urbk-orphan-<run>`), which the app may have written to. A zvol or a
dataset is listed by its ZFS name, with no mount point. urbk never removes one
by itself. A size urbk cannot read shows as unknown, with why on hover.

To look inside a kept dataset, mount it read-only at an empty folder of its
own:

```
mkdir /mnt/look
mount -t zfs -o ro,zfsutil NAME /mnt/look
```

`umount /mnt/look` ends it. Never use `zfs mount` for it: a kept dataset can
have the same mount point as the live one, and would then cover it, with the
app reading and writing the old copy.

Every copy urbk noted is listed, including one urbk can no longer find, for
example after it was removed by hand. Such a copy shows **Missing** in place
of its size, with a **Forget** button in place of Discard. A copy whether it
is there is unknown, as on a pool zfs cannot list, shows **Unknown** with why
on hover, and has neither button.

**Discard** asks first, **Discard /mnt/.../app.urbk-prev-...? It is a copy
urbk kept aside when a restore replaced it or a replay undid a restore, and
once it is gone it cannot be brought back.**, then removes it. urbk refuses,
saying why, a copy a process or a container still has open or mounted, one
with a mount inside it, one whose use it cannot read in time, and anything not
on its list of copies kept aside or not named as one; the copy stays listed
and Discard can be pressed again.

**Forget** asks first, **Forget /mnt/.../app.urbk-prev-...? urbk can no longer
find it, so only its line in this list goes; nothing on disk is touched.**,
then drops the copy's line from the list. urbk refuses, saying why, a copy
that is there again or whose state it cannot read; the copy stays listed and
Forget can be pressed again. With none left, the section reads **No copy is
kept aside.**

To discard several at once, tick each copy's box, or the box in the heading
for all, and press **Discard Selected**. It asks once, **Discard the N
selected copies? Each is a copy urbk kept aside when a restore replaced it or
a replay undid a restore, and once they are gone they cannot be brought
back.**, or for one copy **Discard the selected copy? ...** in the same words,
then discards each in turn and lists again; one urbk refuses is named with
why, and the rest still go. A copy that is missing or unknown, or a zvol or
dataset with snapshots or whose snapshots are unknown, has no box: its own button names
everything it removes.

## 6. Logs

The Logs tab lists what urbk has done: every backup run, check, prune,
verify, boot test, restore and delete. Picking one shows its detail
beside the list.

### Runs

![Runs: every record with its task, subject, status and duration, and the three filters](images/manual-logs-runs.png)

**Runs** has one row per record: **When** it started, the first eight
characters of its **Run** id, its **Task** (**Backup**, **Check**,
**Prune**, **Verify**, **Boot Test**, **Restore**, **Batch Restore**,
**Delete Backup** or **Delete Backups**), its **Subject**, its **Status**,
and how long it took under **Duration**. A failure shows its error under the
status, three lines with **More** when it is long, and a check or verify that
found damage adds **What To Do About Damage**, which opens
[When a check or verify finds damage](#when-a-check-or-verify-finds-damage).
A backup that ended OK but warned of something says so in amber, counting the
items that completed with warnings and the warnings of the run itself; its
detail has them in full.
A restore shows **Running** from when it holds urbk's lock until it ends. One
whose process is gone while its record still says running, because it was
killed, the server restarted, or it could not write how it ended (it said so
then), shows **Died** with why, and its detail has no **Finished**; **Unknown** means urbk could not tell whether it still runs.

Three lists above the table narrow it: **All Tasks**, **All Jobs and
Destinations** and **All Statuses** each pick one task, subject or status
from those in the list. Clicking a column's heading sorts the table by it,
and clicking it again reverses the order.

Only the newest 200 runs are listed, and a note below the table says so
when there are more; `urbk runs --limit 1000` on the server lists up to
1000.

A record urbk cannot read is a row too, with the status **Record Not
Readable**, its file and why; its time, task, subject and duration read
**Unknown**. It can be ticked and deleted like any other. One whose file name
is not a run id has no box, since urbk cannot delete it: remove that file, at
the path the row shows, on the server. Nor has one with the same id as a
record urbk can read, since deleting it would delete that one too.

Ticking records and pressing **Delete Selected** deletes them after asking.
Only those log entries go; every backup stays in its repository.

### Run Detail

![Run Detail for a backup: each item, a service stopped by force, an item covered by its stack, and retention](images/manual-logs-detail.png)

Clicking a row, or pressing Enter on it, opens **Run Detail**: the task, the
job or subject and the run id, its status, when it **Started** and
**Finished**, and its **Duration**. When it failed, its error is shown in
full. A failure urbk refused for a known reason, such as a claim on the
destination, reads as a short sentence instead, with urbk's whole message
when you point at it. A check or verify that found damage ends with **What
To Do About Damage**.

A run that waited for a repository lock says so in amber, once per wait:
*Waited 2 min for the repository lock (forget), held by …*, naming the
restic command that waited and who held the lock. When the record does not
say how long the wait was, it reads *Waited an unknown time for the
repository lock (forget), held by …*.

For a backup run, a table lists each **Item**, its **Status** and its
**Consistency**. When the job copies its backups, **Copied To** lists each of
those destinations, whether its copy is complete and how many backups it
brought over. Under an item's status:

- **Backed up by** names the compose stack that covers a container listed
  with it;
- a line such as *Stopped by force after 60 s: plex did not stop within its
  stop grace.* names a service Docker killed when its stop grace ran out, so
  that backup of it is crash-consistent; point at it for why, and what to
  change if the service ignores its stop signal;
- a line such as *Forced off after 300 s: it did not shut down within its
  shutdown wait.* says a VM was forced off because its job's **Force Off If
  Still Running** is ticked, so that backup of it is crash consistent; point
  at it for why, and what may let it shut down in time;
- in amber, each warning the item was kept despite, such as:
  - a restic repository in the share left out;
  - files that could not be read;
  - the mover starting during the read;
  - a repository the item's options name that stays out, and why;
  - a container's folder in the share whose own item no job holds, so it
    was read live;
  - a VM's disk that is not in its backup, such as a drive passed through to
    it, on every run;
  - a step that takes longer than the shortest gap between this server's
    scheduled tasks.

  The first five are shown, then how many more **Download Record** holds.
  An item can read **Complete**, and the run **OK**, while a warning says
  something was left out, so read them;
- an item that failed, or that a stop interrupted, shows its error;
- **Steps**, folded, lists what urbk had done to back the item up, in order,
  with how long each took: **Ask The Guest Agent**, **Shut Down The VM**,
  **Stop** and **Start** with the container's name, **Snapshot**, **Mount**,
  **Back Up** with the folder or file, **Run A Command** for a command you set
  before or after the backup, and the like. One that failed is in red with
  why, so for a backup that failed the last steps say how far it got. An
  answer the backup goes on without, such as a guest agent that is not there,
  is in red too. Point at a step for when it began. A command's own text is
  not kept, since it can hold a password. A share read in many steps keeps
  its first 50 and its last 50.

Below the table, in amber, is anything the run itself had to say, such as
an unmount of the destination's share that had to be forced. Then it says
what retention did: how many backups it kept and
how many it forgot, or that retention was not run and why, so no backups
were forgotten, or that it failed after the backups.

For every other task, **What urbk Printed** shows what urbk recorded it
printing.

For every task, **Download Record** saves the whole record as one `.json`
file.

## 7. Settings

The Settings tab says what urbk is running on and with, and holds the few
settings urbk has, and Server Recovery.

### This Server

![This Server and Tools urbk Uses](images/manual-settings-server.png)

- **urbk Version**: the version installed.
- **Server ID**: the id that names this server in every snapshot it writes
  and that every recovery sheet prints.
- **State Folder**: where urbk keeps its journals, run records and restic
  cache.
- **Configuration Folder**: where its jobs, destinations and settings are.

A value urbk could not read shows why, in red, rather than a guess.

### Tools urbk Uses

**restic** and **rclone** each show the file urbk runs, whether it is
**Verified**, its **SHA-256**, and the version and SHA-256 urbk is
**Pinned** to. A tool that is not the pinned build reads **Not Verified**,
with the reason.

**Unraid Notifications** says whether Unraid's notify script is **Present**
or **Missing**. urbk's failure alerts go through it, so they reach whatever
Unraid sends notifications to. **Send Test Notification** sends a test alert
at the importance urbk's failure alerts use; if it does not arrive, Unraid's
Settings > Notification Settings chooses where alerts go.

### Top Menu

**Show In Top Menu** puts Backups on Unraid's top bar, after Docker, in
place of urbk Backup under Settings > User Utilities. The page moves there
as soon as the box is changed.

### Default Stage Folder

Where the boot drive, Stage Chosen Files, Stage Disk and Stage Definition
start their folder pickers; each stage can still pick another folder. Pick a
place and a folder inside it, at any depth, then **Save Default**; **Clear
Default** goes back to starting at the first place listed. Save Default stays
greyed, and says why when you point at it, until a place from the list is
picked and, on a pool or disk, a folder inside it. A default in a user share is
used by every stage but Stage Disk, which never stages in a user share.

### Configuration

![Configuration: Restore Config listing what it would write](images/manual-settings-config.png)

**Download Config** saves every job and destination, with Show In Top Menu,
the default stage folder and the card order, as one `.json` file. It holds
no password, key or credential: nothing from urbk's secrets folder, and a
destination's location never carries one. A job or destination file urbk
cannot read is left out, and the page names it and why in amber. Restore
it with **Restore Config**: `urbk config import` on the server takes the
file `urbk config export` prints, and refuses one holding these settings.

**Restore Config** reads such a file, on this server or another, and lists
each destination and job in it before anything is written:

- **New**: not on this server; it is added.
- **Changed**: on this server with other settings; the file's replace them.
- **Unchanged**: on this server as the file has it.
- **Conflict**: it cannot be restored, with why.

A destination conflicts when:

- its location here is another one;
- another destination here uses its location;
- its id holds a password that a deleted destination kept.

A job conflicts when:

- its destination, or one its copies go to, is in neither the file nor this
  server;
- urbk cannot copy between its destination and one its copies go to;
- it adds a container that a compose stack backs up.

Either conflicts when a file or password it needs on this server cannot be
read, or when one of its schedules (a job's schedule or verify, a
destination's check or prune) never fires, or sets both the day of the month
and the day of the week. Such a schedule is let through in a paused job, and
in a job or destination that this server already has with the same settings.
When the server the file is from is gone, correct the schedule in the file.

**Restore These** writes the new and changed ones and the file's settings.
It stays greyed while anything conflicts, or when there is nothing to write.
A setting the file does not hold, as in a file from an older urbk, is left
as it is here; a file holding a setting this urbk does not know, from a
newer one, is refused with which.
A changed job that reads other shares, excludes or repositories waits for
its size estimate again, as after a save. If a write fails partway, what
was written stays: restore the same file again to write the rest.
A destination restored without its password reads **Password Missing**, here
and under Destinations: attach it there with the password from its recovery
sheet, and the credentials it lacks, as after a boot drive restore (step 2
of Recovering a Server, in chapter 8). Its jobs run once it is attached.

### Server Recovery

![Server Recovery: the five steps, Replace a Lost Server and Same Server, Rebuilt State Folder](images/manual-settings-recovery.png)

What to keep for a lost server, and the five steps to recover it, as the
section lists them:

1. Install Unraid on the new server, set up its array and pools, start the
   array, then install urbk, which needs a pool.
2. In Destinations, add each destination at the location on its sheet and
   attach it with the sheet's password.
3. Here, adopt the server ID from the sheet, before the new server runs any
   backup.
4. In Destinations, open each destination and press List Jobs; Recover Job
   opens each missing job to review and save.
5. In Backups, restore the boot drive item first if the boot device was
   lost, then everything else.

**Replace a Lost Server** takes the **Server ID To Adopt** from the recovery
sheet. **Adopt Server ID** stays greyed until a whole id is typed, and says
on hover how many of its 32 characters are typed so far. Pressing it checks
every destination for that id's backups and claims, which for a remote
repository can take a few minutes, then asks whether to make it this
server's id, saying when, on which destination and, when known, by which
machine the id was last claimed, or that no destination holds a claim of it.
**Adopt** makes it so; **Cancel** leaves it. urbk refuses when this server's
own id already has backups, or when no destination holds backups of the id
typed. Once adopted, download each destination's recovery
sheet again.

**Same Server, Rebuilt State Folder** is for a server that is not lost, but
whose state folder was rebuilt because the pool that held it was replaced:
its backups are then refused because another machine wrote its claims.
**This Is Still This Server** asks to confirm, and **Confirm** makes its next
backups take its claims back. Never use it for a second running server that
uses this server's id.

### Help

**README** opens urbk's public page, with what urbk backs up and restores,
how it works, and screenshots of every tab. **User Manual** opens this
manual there. Both open in a new tab. **Download Diagnostics** saves
one `.json` file for a bug report: urbk's version, its own folders, restic
check and notify setting, the settings urbk writes, your jobs and
destinations, the newest 50 runs, checks and other tasks with their errors,
what is running now, and the files urbk refused or could not read. It holds
no password or key.

In it each job, destination and item is named by its kind and a number, such
as **job 1** or **container 3**, the same one throughout the file; the boot
drive is **flash**. The jobs and destinations you have now are numbered first,
in the order of their IDs, so you can still tell which is which; ones only an
old run names come after them. Of a destination's location it
says only the kind, such as `sftp`.

In an error, a job, destination or item has the same name as elsewhere in the
file. Of the rest, these stay: the words that urbk's own messages and those of
the tools it runs, such as restic, are written in, numbers, dates, and IDs such
as a snapshot's. Every other word is replaced with `<withheld>`: locations,
addresses, host names, folders and any name. A path keeps only where it starts,
such as `/mnt/user/<withheld>`, but a system path that holds nothing you
named, such as one in `/usr`, stays whole. Times are in UTC, and a schedule shows its days but
not its time. A name that is also an ordinary word can still be there, so read
the file before you post it. `urbk report` on the server prints
everything in it except urbk's version, folders and settings.

## 8. Recovering a Server

Each destination's recovery sheet holds what opens a lost server's backups
on a new one: the destination's location, its Region when it names one, its
password and the lost server's ID. An S3, SMB, SFTP or rclone destination
also needs its own credentials, which the sheet does not hold: step 2 below
names them. Keep every sheet somewhere other than the server (see Creating it,
and the recovery sheet, in chapter 4).

Settings, **Server Recovery**, lists the five steps below.

### 1. Install Unraid, set up its pools, then install urbk

With the same disks, read all of this step before the new boot drive's first
boot, and do not start the array until every drive is back in its old slot.

Install Unraid on the new boot drive and set up the array and pools, creating
them if the disks are new. Once the array is started, install urbk (Installing,
updating and removing, in chapter 1), whose first install is refused on a
server with no pool.

With the same disks, every drive must go back into its old slot before the
array is first started: a data disk assigned to a parity slot is overwritten
by the parity sync that follows. urbk cannot help before the array is
started, and the recovery sheet does not record the slots. The safe way is
Unraid's own: before the new boot drive's first boot, restore the backup's
`/boot/config` onto it from another computer with restic and the recovery
sheet's password, so Unraid starts with the old assignments. A boot drive
backup is read while the server runs, so its disk assignments may be from a
moment before the last change. Its `config/*.key` is the old drive's
license, which is not valid on the new one: keep the new drive's own key, or
do Unraid's license transfer, before starting the array.

On the other computer, restic needs the **Repository**, **Password** and
**Server ID** from the destination's recovery sheet (for a remote
destination, also that service's own access keys, which the sheet does not
hold). The boot drive's backups are that server's snapshots tagged
`urbk-item=666c617368` (urbk writes item names in hex; this is `flash`) and
`urbk-piece=files`.

The `AWS_DEFAULT_REGION` line below is for an S3 destination only: leave it
out for any other. The region is the one the sheet gives, else the one in the
endpoint's name: `us-east-005` in `s3.us-east-005.backblazeb2.com`. restic
alone does not read it from a Backblaze B2 name. If neither gives one, leave
the line out: restic then asks the store, which the key must be allowed
(`s3:GetBucketLocation`).

An S3 server whose certificate a private authority signed needs that
authority's certificate too, which the sheet does not hold: save it on that
computer and add `export RESTIC_CACERT='<its file>'`.

This restores the newest one's `config` folder, leaving out the old license
key:

```
export RESTIC_REPOSITORY='<the sheet's Repository>'
export RESTIC_PASSWORD='<the sheet's Password>'
export AWS_DEFAULT_REGION='<the region>'
restic restore 'latest:/boot/config' --host '<the sheet's Server ID>' \
  --tag urbk-item=666c617368,urbk-piece=files \
  --target /tmp/config --exclude '/*.key'
```

Then copy what is in `/tmp/config` into the new boot drive's `config`
folder; the new drive's own key stays. `latest` is the newest snapshot that
matches the host and tags; `restic snapshots` with the same `--host` and
`--tag` lists them all, and an older one's ID can take the place of
`latest`.

With the same disks and that `/boot/config` in place, urbk finds its own
state folder on the pool again, with the lost server's ID in it: it is the
same server, and step 3 is not needed.

### 2. Attach each destination

With a file from **Download Config**, choose it under Settings, **Restore
Config**, before attaching anything, only to read it: its list names each
destination's id, and nothing is written until **Restore These**. Press
**Cancel**, and give each destination attached below the **Destination ID**
the file names for it. The file itself is restored at step 4: restored now,
its jobs would run on their schedules before step 3, and a backup under
this server's own ID makes **Adopt Server ID** refuse.

In **Destinations**, add each destination at the location on its sheet.
urbk finds the repository already there and offers **Use the Existing
Repository**: type the **Password from the Recovery Sheet**. The repository
is opened with it before anything is saved; a wrong password changes
nothing. Once attached, urbk says how many backups the repository holds.

With the backup's `/boot/config` in place (step 1, same disks), the
destinations and jobs are already there, but not their passwords: urbk's
boot drive backups leave out its secrets folder. Each destination is listed
in **Destinations** as **Password Missing**, its jobs are left out of
**Jobs**, and the Dashboard lists each one urbk refuses. Open each
destination: under its settings, below **Save**, it says its password file
is missing and asks for the **Password from the Recovery Sheet**. A remote
destination also asks for the credentials it lacks, which the sheet does not
hold: **User Name**, **Password** and **Domain** for SMB, **Access Key ID**
and **Secret Access Key** for S3, with the **Private Authority Certificate**
if its server has one, the **Rclone Config** for rclone; for
SFTP, press **Prepare Key**, add the line it shows to the server's
`authorized_keys`, then **Scan Host Keys** and **Pin** the server's key, as
when it was created. Type the password and press **Use the Existing
Repository**: the credentials are saved for that destination's own location,
then the repository is opened with the password before it is kept, and a
wrong password changes nothing. Its jobs return to **Jobs** once it is
attached.

Type the password by hand, or paste it from the sheet into an empty field:
a password the browser fills in on its own is not the sheet's.

### 3. Adopt the server ID

Under Settings, **Server Recovery**, **Replace a Lost Server**, type the
**Server ID To Adopt** from the sheet and press **Adopt Server ID**, before
the new server runs any backup. urbk checks every destination for that ID's
backups and claims, which for a remote repository can take a few minutes,
then asks once more, saying when, on which destination and, when known, by
which machine the ID was last claimed. If that server is still running,
stop: two running servers with one ID write over each other's backups.
urbk refuses when this server's own ID already has backups, or when no
destination holds backups of the ID typed. Once adopted, download each
destination's recovery sheet again.

**This Is Still This Server** is for another case: the server is not lost,
but its state folder was rebuilt (the pool that held it was replaced), and
its backups are refused because another machine wrote its claims.

### 4. Recover the jobs

In **Destinations**, open each destination and press **List Jobs**. It lists
the jobs this server has backups of there, read from the backups themselves
(Jobs In This Repository, in chapter 4). **Recover Job** opens each one whose
file is missing, to review and save.

With a file from **Download Config**, choose it under **Restore Config**
instead (Configuration, in chapter 7). Each destination attached under the
id the file names reads **Unchanged** or **Changed**, and **Restore These**
writes every job at once.

### 5. Restore

In **Backups**, restore the boot drive first if the boot device was lost
(Restoring the boot drive, in chapter 5), then shared folders (Restoring a
folder several items use, in chapter 5), then
containers, stacks and VMs, so nothing starts against a shared folder that
is not back yet. A target whose original pool or share is gone is refused
until it exists again, except for a removed container, stack or VM, whose folder
can be mapped to one that is here (Restoring a container, stack or VM, in
chapter 5).

The boot drive is staged into a folder for you to copy from by hand. Onto a
server that is already running, do not copy `config/super.dat`,
`config/pools` or the `config/*.key` files: they hold the lost server's drive
assignments and license. Leave out urbk's own folder,
`config/plugins/urbk`, too: it holds the destinations, jobs and secrets you
have just set up.

## 9. The Command Line

The urbk page runs these commands for you; the command line is for scripts
and for looking closer. The program is
`/usr/local/emhttp/plugins/urbk/bin/urbk`, which is not on the path, and it
runs as root. With no command, or a command used wrongly, it prints its full
usage: every command with its flags and what each does. Most print their
result as JSON.

### Looking

| Command | What it does |
|---|---|
| `discover` | Prints the containers, compose stacks, VMs and flash configuration this server has; with `--shares`, also its user shares, which can wake a sleeping disk, and the external drives that are mounted. Its `schema_version` goes up only when an older reader could not handle the output. |
| `storage` | Prints the places urbk can write to now: each pool, user share, external drive and array disk, with its free and total bytes; with `--folders`, the folders in one of those places, in a folder at any depth in one, or in a folder of a share or drive item. |
| `estimate` | Estimates what each share or drive of a job would read, metadata only, writing nothing. |
| `info` | Prints what urbk uses on this server: its version, folders, this server's ID and the restic it runs. |
| `status` | Prints what urbk has done and will do next: each job's schedules, next fires and newest run, verify and boot test, each destination's newest check and prune and whether its recovery sheet is confirmed, who holds urbk's lock and which tasks are queued or running, the copies urbk kept aside, and whether the flash drive, which holds urbk's secrets, is shared over SMB. It never takes a lock, and what it cannot read it says is unknown. |
| `runs` | Prints the recorded runs, newest first: 100 by default, up to 1000 with `--limit`, narrowed with `--job`, `--destination` or `--kind`; with `--run`, one run's full record. `runs delete` removes run records, never a backup. |
| `browse` | Lists one folder of a backup of a share, an external drive, the boot drive, a container, a stack or a VM, a page at a time; with `--search`, the files and folders anywhere in it whose name contains a text. A container's, stack's or VM's backup lists its pieces at the top, each named by its id with its path on this server. |
| `keep-preview` | Prints what keep rules hold for one item once a schedule has run long enough to fill every rule. |
| `next-runs` | `--schedule` prints the next times that schedule fires, 3 by default and up to 10 with `--count`; a schedule urbk refuses prints its reason and exits 1. |
| `version` | Prints the urbk version. |

### Backing up and checking

| Command | What it does |
|---|---|
| `run-job` | Runs a job from urbk's configuration, as its schedule and **Run Now** do. |
| `backup` | Backs up one container, VM, compose stack, share, external drive or the boot drive to a repository. |
| `verify` | Verifies a job, bounded: reads one part of its repository's data back, in rotation, then restores one of its items' newest backups into a scratch folder, or samples a share or drive item, within the destination's **Check Budget**. |
| `boot-test` | Boot-tests a VM's newest complete backup on demand. |
| `check` | Runs restic check on a destination's repository metadata, under urbk's lock, and alerts through Unraid's notify when it fails. |
| `prune` | Removes the data no backup uses any more from a destination's repository, under urbk's lock, and alerts when it fails. It first forgets the step snapshots of share reads no job on the destination holds any more, once they are 7 days old. While a job's copy to the destination is unfinished it does only that and frees no space, unless given `--force`. |
| `repair` | Runs one restic step that repairs a damaged repository, through the connection urbk sets up for the destination, under urbk's lock: see [When a check or verify finds damage](#when-a-check-or-verify-finds-damage). |
| `forget` | Applies a job's keep rules to each item's backups in a repository. |
| `forget-point` | Deletes chosen backups by hand. |

### Restoring and recovering

| Command | What it does |
|---|---|
| `restore` | Restores a container, VM, compose stack, share, external drive or the boot drive, one at a time or several of one run as a batch. `--list` prints a job's complete backups, newest first. A share or drive item restores into a new folder with `--to`, or over the live share or drive with `--live`: `--preview` first counts what it would write over and gives a token the restore must quote back, and what it writes over cannot be put back. For a share, `--exact`, given with `--preview` and again with the restore, also deletes what the backup does not have, and the restore then takes the count to delete with `--confirm-delete`. `--plan` prints what a container, VM or stack restore would put back, where it would keep each live copy and what it would leave out, touching nothing; it is for one of those restored in place, or with `--shared`, and is refused with a share or drive item, the boot drive, a batch, `--list`, `--check`, `--disks` or a staging flag. `--shared PATH`, with a container or stack, restores one path that other items use too, which their own restores leave out: with `--plan` it lists every item that uses it now, and without it each of those, the item itself included even when it is not on this server yet, is given back with `--user ITEM` to confirm that its containers are stopped for the swap. `--map FROM=TO`, with a removed container, stack or VM, puts each piece in or under the folder FROM, and each path its template or definition names or its compose files mount there, at the same place under TO; give it once for each folder. `--item ITEM --to DIR --path P` stages chosen files of a container, stack or VM from `--run`, or its newest complete backup, each path a piece's id as `browse` lists it or a path inside one, in a new folder in DIR, each at its path on this server; the item is not stopped or changed. `--destination ID` reads the job's backups from a destination they are copied to; `browse` and `forget-point` take it too. `--vm UUID --definition --to DIR` stages a VM's definition from `--run`, or its newest complete backup, as an XML file only root can read where the drive keeps file permissions in a new folder in DIR, the VM untouched. A restore prints what it could not do cleanly under `warnings`. |
| `kept` | Lists every copy urbk kept aside, of what a restore replaced or a replay undid, each with its state (there, missing, or unknown with why) and, when there, the space it takes. `--discard PATH` removes one, refusing a copy a process has open or mounted; `--forget PATH` drops a missing one from the list, touching nothing on disk. |
| `adopt-server-id` | Makes a lost server's ID this server's, on a server that replaces it. |
| `confirm-identity` | Says this machine is still the server its ID names, only when its state folder was rebuilt. |
| `release-claim` | Releases a server's claim on a destination's repository, so this server may write to it again. |
| `replay` | Undoes what runs that died left half done, such as a stopped container or a half-swapped restore. |
| `abort` | Stops the urbk holding the lock for a run, a run waiting for it, or a task waiting in the queue. |

### Configuring

| Command | What it does |
|---|---|
| `job` | `save` saves a job read as JSON once it passes every check a run makes of it, and refuses a share, drive or stack's container added to it that cannot be its item, which it asks the server for up to 15 seconds; with no answer by then it saves the job without that check and says so; `show` prints one, with its file's `revision`; `delete` deletes one, and with `--with-backups` also deletes its backups; `confirm-estimate` records the size estimate a share job's next run to a remote destination waits for, given the revision `show` gave when the estimate was read as `--expect`, and refuses once the job file no longer has it. |
| `destination` | `create` makes a destination and its repository, and `attach` one from a repository already at its location; `save`, `show` (with its file's `revision`) and `delete`; `sheet` prints the recovery sheet and `confirm` takes its password typed back; `jobs` lists the jobs the repository holds backups of; `locks` and `unlock` list and remove restic's locks; `s3-prepare`, `smb-prepare`, `rclone-prepare`, `rclone-folders`, `ssh-prepare` and `ssh-trust` set up a remote destination's credentials before it is created; `credentials` replaces an S3, SMB or rclone destination's once its repository opens with the new ones. |
| `elsewhere` | Lists, marks or unmarks what is backed up by something other than urbk. |
| `config` | `export` prints every job and destination as one document, with nothing from the secrets folder, naming each file it left out; `import` reads such a document, lists each job and destination as new, changed, unchanged or conflict, and writes the new and changed ones, or with `--dry-run` nothing. Nothing is written while anything conflicts. |
| `schedule` | Writes urbk's cron file from the job and destination files and applies it. |
| `init` | Creates a restic repository. |

`job save` and `destination save` take `--expect REV`, the `revision` that
`show` printed: 64 lowercase hex digits. `job save --new` never takes it.
With it, the save is refused, and nothing written, when the file changed
since: *job nightly changed since it was opened, so it was not saved: open
it again to see the change, then make yours*. When the file was deleted
since, the refusal says it *was deleted since it was opened, so it was not
saved*. This is how the editors on the page keep a save from writing over
a change made somewhere else.

### Used by urbk itself

`unmounting-disks` is what the plugin runs before Unraid unmounts the disks
and pools, and `stream` is the helper restic runs to read a VM's zvol disk.
Neither is for running by hand.
