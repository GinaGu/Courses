# Setting up Courses on a new machine + syncing two computers

The repo holds **course content** (versioned, read-only at runtime). Your
**learner state** — `progress.md` and the dated `lessons/` journals — lives
OUTSIDE the repo at `${COURSES_DATA_DIR:-$HOME/Documents/Courses-data}` and is
**not in git**. Migrating = bringing that state over and keeping it in sync.

---

## 1. What to copy from the old computer

The repo itself is already on this machine (`~/Documents/GitHub/Courses`), so the
only thing you must hand-carry is your data directory:

```
~/Documents/Courses-data/        # copy this ENTIRE folder
```

Inside it, per course you've actually worked on:

```
~/Documents/Courses-data/<course>/progress.md
~/Documents/Courses-data/<course>/lessons/YYYY-MM-DD.md   (all of them)
```

To see exactly what exists, run this **on the old Mac** and copy whatever it lists:

```bash
find ~/Documents/Courses-data -type f \( -name progress.md -o -name '*.md' \) \
  | sort
```

(If you set `COURSES_DATA_DIR` to something custom on the old Mac, point the
command at that path instead.)

### Also push two uncommitted repo bits from the old Mac
On the old machine the repo had local work that never reached GitHub:
- a modified `README.md`
- the untracked `room-acoustics/IRs/` audio files

Those are already present on THIS machine too, but to keep GitHub authoritative,
commit + push them once (see step 4).

---

## 2. Choose where Courses-data lives, then sync via COURSES_DATA_DIR

`COURSES_DATA_DIR` is the single seam the system reads. Point both Macs at a
**synced** copy of the data and progress follows you automatically.

### Recommended: a private Git repo (conflict-proof, matches the architecture)
Best fit since you already use GitHub. Per-day lesson files almost never collide;
`progress.md` is the one shared file and git will flag a conflict instead of
silently clobbering it.

On the OLD Mac (one time, to seed it):
```bash
cd ~/Documents/Courses-data
git init && git add -A && git commit -m "seed learner state"
# create an EMPTY private repo on GitHub named Courses-data, then:
git remote add origin https://github.com/GinaGu/Courses-data.git
git push -u origin main
```

On EACH Mac:
```bash
git clone https://github.com/GinaGu/Courses-data.git ~/Documents/Courses-data
echo 'export COURSES_DATA_DIR="$HOME/Documents/Courses-data"' >> ~/.zshrc
source ~/.zshrc
```

Daily habit: `git pull` before a lesson, `git add -A && git commit -m "lesson" &&
git push` after. (I can wire these into the `/lesson` command so it happens
automatically — just say the word.)

### Simpler alternative: iCloud Drive / Dropbox
Zero effort, fully automatic, but risks a silent "conflicted copy" if you ever run
both Macs the same day before sync finishes.
```bash
# move the folder into iCloud (or Dropbox) once, then on BOTH Macs:
echo 'export COURSES_DATA_DIR="$HOME/Library/Mobile Documents/com~apple~CloudDocs/Courses-data"' >> ~/.zshrc
```
One rule: let it finish syncing, and don't run a lesson on both machines at once.

**Either way:** since the data dir now lives at a custom location, `/lesson`
resolves it through `COURSES_DATA_DIR` automatically — no code changes needed.

---

## 3. Install prerequisites on the new Mac

- **Claude Code** (the courses run inside it): `npm install -g @anthropic-ai/claude-code`
- Per-course tooling as needed (e.g. ai-foundations wants Python + PyTorch). The
  first `/lesson` interview confirms your environment.

To take a course:
```bash
cd ~/Documents/GitHub/Courses/<course>
claude
/lesson
```

---

## 4. Push the unpushed repo work (optional but tidy)

```bash
cd ~/Documents/GitHub/Courses
git add README.md room-acoustics/IRs
git commit -m "Sync local edits: README + room-acoustics IRs"
git push
```

---

## 5. Daily reminder (set up, NOT yet activated)

A launchd plist is ready at:
```
ai-foundations/.tools/com.ginagu.courses.ailesson.plist
```
It fires `notify.sh` at 11:00 daily (a dialog that offers to open Terminal in the
course folder). It is **not loaded**, so nothing runs yet.

When you want it on:
```bash
cp ~/Documents/GitHub/Courses/ai-foundations/.tools/com.ginagu.courses.ailesson.plist \
   ~/Library/LaunchAgents/
launchctl load ~/Library/LaunchAgents/com.ginagu.courses.ailesson.plist
```
To turn it off later:
```bash
launchctl unload ~/Library/LaunchAgents/com.ginagu.courses.ailesson.plist
```
(The old Slack-DM reminder, if you used one, was a separate remote setup and would
need re-wiring independently.)
