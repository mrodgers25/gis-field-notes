# iCloud Desktop sync was reverting files in my Git repos

*Worked on: November 2026*

I keep my project repos on my Mac and use GitHub Desktop to commit and push. For a while I'd been seeing something I couldn't explain: files I wrote into a repo, like a config file or a README, kept reverting to older versions within seconds. I'd save a change, and shortly after, the old content was back. On top of that, some notebooks in the same folder showed as stored only in iCloud, not on the disk.

## What was going on

The repos lived under my Desktop folder, and macOS "Desktop & Documents Folders" syncing was turned on. That puts those folders in iCloud Drive.

That's a known bad mix with Git. iCloud doesn't understand that a repo is a set of files that need to stay consistent with each other. It can restore old copies of files, create "file 2" duplicates when it thinks there's a conflict, and even damage the `.git` folder itself. The reverting files and the iCloud-only notebooks were both iCloud doing what it does.

## The fix

I moved the repos somewhere iCloud doesn't touch. The order mattered, because I didn't want to lose anything along the way:

1. **Commit and push everything** in every repo, so GitHub had a clean copy of all current work.
2. **Quit GitHub Desktop**, so it wasn't watching the folders while they moved.
3. **Move the repos** to a non-synced `~/Code` folder.
4. **Reconnect each one** in GitHub Desktop with Locate, pointing it at the new path.
5. **Check for " 2" duplicates**, the files iCloud creates when it decides there's a conflict.

```bash
mkdir -p ~/Code
mv ~/Desktop/my-repo ~/Code/

# find iCloud conflict copies like "README 2.md"
find ~/Code -name "* 2*" -not -path "*/.git/*"

# confirm the repo is intact
cd ~/Code/my-repo && git status && git fsck
```

Any " 2" files need to be compared against the real ones before deleting. Usually they're stale copies, but it's worth a look.

## Takeaway

- Don't keep Git repos in folders that iCloud (or any sync service) manages. That includes Desktop and Documents when "Desktop & Documents Folders" is on.
- Signs of trouble: files reverting on their own, "file 2" duplicates, and files that show as stored only in the cloud.
- Before moving repos, commit and push everything and close any Git client that's watching them.
- After moving, reconnect the repos in your Git client and check for duplicate files.
- Git and GitHub are already your backup and sync for code. You don't need iCloud doing it too.
