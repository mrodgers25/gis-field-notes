# A .gitignore that wasn't named .gitignore

*Worked on: November 2026*

I keep the code for a client's delivery notebook in a private Git repo. The notebook reads a config file with credentials in it, and that file was supposed to be ignored. It wasn't. It got committed.

## What went wrong

The ignore file was there, and the rules in it were correct. The trouble was its name: it had been saved as `gitignore`, without the leading dot. To Git, `gitignore` is just another file in the repo. Git only reads ignore rules from a file named exactly `.gitignore`, so the rules were never applied, and the config file went into a commit like everything else.

This one is easy to miss. You look at the folder, you see a file called gitignore with the right lines in it, and you assume you're covered. Some file browsers and editors hide dotfiles, which makes a file with the dot look less "normal" than one without it, so it's an easy slip to make when creating it.

## The fix

First, rename the file so Git actually uses it. Using `git mv` keeps the rename in history as a rename:

```bash
git mv gitignore .gitignore
```

Renaming alone doesn't help the file that's already committed. **Ignore rules don't apply to files Git already tracks.** A tracked file stays tracked no matter what `.gitignore` says. So the config file has to be taken out of the index, while leaving the local copy on disk so the notebook still works:

```bash
git rm --cached config.json   # stop tracking, keep the local file
git commit -m "Rename ignore file and untrack config"
```

Then I confirmed it instead of assuming it:

```bash
# Which rule (and which file/line) is ignoring this path?
git check-ignore -v config.json

# Show ignored files explicitly; the config should be listed here
git status --ignored
```

`git check-ignore -v` is the useful one. It prints the ignore file, the line number, and the pattern that matched. If it prints nothing, the path isn't ignored, which is exactly the check that would have caught the misnamed file in the first place.

## The part the fix doesn't cover

Untracking the file stops future commits from including it. It does nothing about the past. Anything that was pushed stays in the repo's history, and anyone with access to the repo (or a clone of it) can still check out the old commit and read the credentials. Even in a private repo, I don't treat that as contained.

Rewriting history to scrub the file is possible, but it's disruptive and it doesn't reach copies that already exist. The safe follow-up is to **rotate the exposed keys**: issue new credentials, update the local config, and revoke the old ones. Once the old keys are dead, what's left in history is harmless.

## Takeaway

- The ignore file must be named exactly `.gitignore`. A file called `gitignore` does nothing.
- `.gitignore` only affects untracked files. If something sensitive is already committed, `git rm --cached` it.
- Verify with `git check-ignore -v <path>` and `git status --ignored` rather than trusting what the folder looks like.
- If credentials were ever pushed, rotate them. Untracking hides the file going forward; rotation is what actually closes the exposure.
