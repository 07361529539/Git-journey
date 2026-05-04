# A Personal Git & GitHub Guide

*For learning Python, machine learning, and personal projects*

This guide is meant to be **worked through**, not just read. Open a terminal alongside it. Every section has hands-on steps. Skipping the "Try this" blocks and just reading is the most common reason people feel like they "don't get Git" — the concepts only stick once your fingers have typed the commands.

Plan to spend roughly one to two hours on each part. You don't need to do it all in one sitting. By the end of Part 5 you'll already be productive; the rest is polish.

---

## Part 1 — The Mental Model (read this twice)

Before any commands, you need a clear picture of what Git actually *is*. Most beginner confusion comes from skipping this and memorizing commands instead.

### What Git really is

Git is a system for taking **snapshots** of a folder over time. That's it. Each snapshot is called a **commit**. A commit captures the state of every file in the folder at the moment you made it, along with a message describing what changed.

Imagine you're writing an essay and every time you finish a paragraph you save the file as `essay_v1.docx`, `essay_v2.docx`, `essay_v3.docx`. Git automates that idea, but cleverly: it only stores what changed between snapshots, it lets you label each snapshot with a description, and it lets you jump back to any previous snapshot at any time.

### The three places code lives

When you work with Git, your files exist in three "areas." Understanding these is the single biggest unlock:

1. **Working directory** — the actual files in your folder. What you see in your file explorer.
2. **Staging area** (also called the "index") — a holding pen for changes you've decided to include in the *next* snapshot.
3. **Repository** — the permanent history of all snapshots you've taken.

The flow is always: edit a file (working directory) → stage it (`git add`) → commit it (`git commit`). The staging area exists so you can group related changes into one meaningful snapshot, even if you've been editing multiple files chaotically.

### Where GitHub fits in

Git lives on your computer. **GitHub is a website that hosts copies of Git repositories** so you can back them up, share them, and collaborate. They are two separate things. You can use Git without GitHub. You can't really use GitHub without Git.

Other similar services exist (GitLab, Bitbucket), but GitHub is the dominant one and what you'll want for personal projects and an ML portfolio.

### One more concept: the branch

A **branch** is a line of development. By default every repo has one called `main`. You can create new branches that diverge from `main`, work on them independently, then **merge** them back. For solo learning projects you'll mostly stay on `main`, but understanding branches is essential.

That's the whole mental model. Snapshots, three areas, and branches. Everything else is commands that act on these concepts.

---

## Part 2 — Setup (do this once)

### Install Git

- **Windows:** Download from [git-scm.com](https://git-scm.com). The installer includes "Git Bash," which gives you a Linux-style terminal — use that for following along.
- **macOS:** Open Terminal and type `git --version`. If it's not installed, macOS will offer to install it. Or use Homebrew: `brew install git`.
- **Linux:** `sudo apt install git` (Ubuntu/Debian) or your distro's equivalent.

Verify it worked:

```bash
git --version
```

You should see something like `git version 2.43.0`. The exact number doesn't matter.

### Configure Git with your identity

Git stamps every commit with your name and email. Set them once, globally:

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

Use the same email you'll use for GitHub — this links commits to your account so they show up on your profile.

While you're at it, set `main` as the default branch name for new repos (older Git versions used `master`):

```bash
git config --global init.defaultBranch main
```

### Create a GitHub account

Go to [github.com](https://github.com) and sign up. Pick a username you'd be happy putting on a CV — it'll be in the URL of every project (`github.com/yourname/project`).

### Connect your computer to GitHub (SSH keys)

You need a way to prove to GitHub that pushes from your computer are really you. The modern approach is SSH keys.

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Press Enter to accept the default location. You can leave the passphrase blank for now (or set one for extra security).

Then display the public key:

```bash
cat ~/.ssh/id_ed25519.pub
```

Copy the entire output. On GitHub, go to **Settings → SSH and GPG keys → New SSH key**, paste it in, and save.

Test it:

```bash
ssh -T git@github.com
```

You should see something like `Hi yourname! You've successfully authenticated...`. If you see that, you're set.

---

## Part 3 — Your First Repository (hands-on)

Time to actually create something. We'll make a small Python project and put it under Git.

### Step 1: Create a project folder

```bash
mkdir learning-git
cd learning-git
```

### Step 2: Initialize Git

```bash
git init
```

This creates a hidden `.git` folder inside `learning-git`. That folder is the repository — the database of all your snapshots. Don't ever delete or edit it manually.

Run `git status`. You'll see "On branch main" and "No commits yet." This is your new mantra: **`git status` is the most important command in Git.** Run it constantly. It tells you exactly where you are and what Git thinks is going on.

### Step 3: Create a file

Make a simple Python file:

```bash
echo "print('Hello, Git!')" > hello.py
```

Run `git status` again. You'll see `hello.py` listed under "Untracked files." Git has noticed the file exists but isn't watching it yet.

### Step 4: Stage the file

```bash
git add hello.py
```

Run `git status` once more. Now `hello.py` is under "Changes to be committed." It's staged. You're saying: "Yes, include this in the next snapshot."

### Step 5: Make your first commit

```bash
git commit -m "Add hello.py with a print statement"
```

The `-m` flag is the commit message. **Good commit messages are a skill.** Write them in the imperative mood ("Add feature" not "Added feature"), keep the first line under ~50 characters, and describe *what changed and why*, not how.

Bad: `"stuff"`, `"update"`, `"changes"`
Good: `"Add hello.py with a print statement"`, `"Fix off-by-one error in batch loop"`

Run `git log`. You'll see your commit, with its author, date, and message. You also have a long hexadecimal **commit hash** — that's the unique ID for that snapshot.

### Step 6: Make a second commit

Edit `hello.py` to add another line. Then:

```bash
git status         # see what changed
git diff           # see the actual changes line by line
git add hello.py
git commit -m "Add a second print statement"
git log            # now you'll see two commits
```

**You've just done the entire core Git loop.** Edit → status → diff → add → commit. You will do this thousands of times. It will become muscle memory within a week.

### 🎯 Exercise

Create three more files (`notes.txt`, `experiment.py`, anything) and make a few commits — sometimes adding one file at a time, sometimes multiple files in one commit. After each step run `git status` and `git log`. Get comfortable with how the staging area separates "edited" from "ready to commit."

---

## Part 4 — Connecting to GitHub

Your local repo is great, but it lives only on your machine. Let's back it up.

### Create a remote repository

On GitHub, click the **+** icon in the top right and choose **New repository**. Give it the same name as your folder (`learning-git`). Important: **leave "Initialize this repository with a README" unchecked** — your local repo already exists, and pre-initializing the GitHub one would create a conflict.

GitHub will then show you a page with a section titled "…or push an existing repository from the command line." Copy those commands. They'll look like this:

```bash
git remote add origin git@github.com:yourname/learning-git.git
git branch -M main
git push -u origin main
```

What each line does:

- `git remote add origin <url>` — tells your local repo about a remote copy. `origin` is just a conventional nickname for "the main remote." You could call it anything.
- `git branch -M main` — ensures your local branch is named `main` (renames it if needed).
- `git push -u origin main` — uploads your commits to GitHub. The `-u` sets `origin/main` as the default upstream, so future pushes can just be `git push`.

Refresh the GitHub page. Your code is there.

### The remote loop

From now on, your daily flow with a GitHub-backed project is:

```bash
# make some edits
git status
git add <files>
git commit -m "describe the change"
git push
```

If you change something on GitHub directly (edit the README in the browser, for example), pull the changes down:

```bash
git pull
```

A useful rule of thumb: **pull before you start working, push when you're done.** This minimizes conflicts when you eventually work across multiple machines.

### 🎯 Exercise

Edit a file locally, commit, and push. Then edit a different file directly on GitHub (use the pencil icon), commit it there. Then run `git pull` locally and confirm the change shows up. Now you've round-tripped a change through both ends.

---

## Part 5 — `.gitignore`, especially for Python and ML

You don't want to commit *everything* in your project folder. Compiled Python files, virtual environments, dataset CSVs, model checkpoints, secrets — all of these should stay out of Git.

### How `.gitignore` works

Create a file named exactly `.gitignore` in the root of your repo. Each line is a pattern. Anything matching gets invisibly skipped by Git.

### The standard Python `.gitignore`

Here's a solid starter — put this in `.gitignore` for any Python/ML project:

```gitignore
# Byte-compiled / cache
__pycache__/
*.pyc
*.pyo

# Virtual environments
venv/
env/
.venv/

# Jupyter notebook checkpoints
.ipynb_checkpoints/

# Distribution / packaging
build/
dist/
*.egg-info/

# IDEs
.vscode/
.idea/

# OS files
.DS_Store
Thumbs.db

# Environment variables and secrets
.env
*.key

# ML-specific: data and models
data/
*.csv
*.parquet
*.h5
*.pkl
*.pt
*.pth
*.onnx
models/
checkpoints/
wandb/
mlruns/
```

The ML section is the one most beginners miss. Datasets and trained models are often hundreds of MB or several GB — Git is built for code, not for that. Trying to commit large binaries will eventually slow your repo to a crawl and may hit GitHub's 100 MB per-file hard limit.

If you genuinely need to version large files, look up **Git LFS** (Large File Storage) or **DVC** (Data Version Control) — but only after you're comfortable with regular Git. For now, just keep big files out.

### A note on Jupyter notebooks

Notebooks (`.ipynb` files) are technically JSON, so Git can track them, but their diffs are messy because outputs and execution counts change every time you run a cell. Two options:

1. **Simple:** Run "Restart kernel and clear all outputs" before committing. Diffs become clean.
2. **Better, later:** Tools like `nbstripout` automate this. Worth setting up once you're using notebooks daily.

### 🎯 Exercise

Add the `.gitignore` above to your `learning-git` repo, commit it, push it. Then create a fake `data/` folder with a junk file inside, and create a `__pycache__/` folder. Run `git status` — they should not appear. That's the file working.

---

## Part 6 — Branching (the real superpower)

Up to now everything has been on `main`. Branches let you experiment without breaking your working code.

### The mental picture

A branch is just a movable label pointing at a particular commit. When you make a new commit on a branch, the label moves forward. `main` is just a branch like any other, with no special powers.

When you "create a branch," you're saying "start a new line of commits diverging from where I am now." When you "merge" it back, you're combining its commits into another branch.

### Try it: a feature branch

Inside `learning-git`:

```bash
git status                          # make sure you're on main and clean
git switch -c add-greeting          # create and move to a new branch
```

You're now on `add-greeting`. Edit `hello.py` to add a function:

```python
def greet(name):
    print(f"Hello, {name}!")

greet("World")
```

Then:

```bash
git add hello.py
git commit -m "Add greet() function"
```

Notice what happened: the new commit only exists on `add-greeting`. `main` is untouched. Confirm:

```bash
git switch main
cat hello.py        # the function is gone — main hasn't changed
git switch add-greeting
cat hello.py        # the function is back
```

This is the magic. You can experiment freely on a branch and your "good" code on `main` is safe.

### Merging

Once you're happy with the branch, merge it back:

```bash
git switch main
git merge add-greeting
```

Now `main` has the new commit too. You can delete the branch (the work is preserved in main):

```bash
git branch -d add-greeting
```

### Handling merge conflicts

Sometimes Git can't auto-merge — usually when two branches changed the same line of the same file. You'll see something like:

```
CONFLICT (content): Merge conflict in hello.py
```

Open the file. Git inserts markers showing both versions:

```
<<<<<<< HEAD
print("Hello from main")
=======
print("Hello from feature")
>>>>>>> add-greeting
```

You manually edit the file to be what you actually want (delete the markers and pick or combine the versions), then:

```bash
git add hello.py
git commit
```

Conflicts feel scary the first time and trivial the tenth time. The key is: don't panic, just edit the file to be correct.

### 🎯 Exercise

1. Create a branch called `experiment`, make two commits on it, merge it into main, delete the branch.
2. Create two branches that both edit the same line of the same file. Merge one in, then try to merge the other — you'll hit a conflict. Resolve it manually. Once you've done this once, conflicts will never scare you again.

---

## Part 7 — The GitHub Side

Git is the engine; GitHub adds collaboration, hosting, and project management features around it.

### README.md

Every repo should have a `README.md` at its root. This is what people (including future-you) see when they visit the repo page. Markdown is easy — headers with `#`, code with backticks, links with `[text](url)`. A good README answers: what is this project, how do I install/run it, and what's an example?

For a learning repo, even a few sentences is fine:

```markdown
# Learning Git

This is my personal repo for learning Git and GitHub
while working on Python and machine learning projects.
```

Commit it, push it, refresh GitHub. It now displays on your repo's main page.

### Issues

GitHub's **Issues** tab is a to-do list attached to your repo. Even on solo projects this is genuinely useful — write down ideas, bugs, and TODOs as issues instead of in a separate notes app, and you'll have a record of what you were thinking next time you come back to the project after a break.

### Pull requests (and why they matter solo)

A **pull request** (PR) is a formal way of saying "I want to merge branch X into branch Y, please review the changes first." On collaborative projects, a teammate reviews and approves. On solo projects, the reviewer is you — but the PR view on GitHub gives you a beautiful side-by-side diff that often catches mistakes a quick `git diff` would miss.

The flow:

```bash
git switch -c new-feature
# make changes, commit
git push -u origin new-feature
```

Then go to GitHub. It'll show a yellow banner: "Compare & pull request." Click it, write a description, create the PR. Review the diff. If you're happy, click "Merge pull request." Then locally:

```bash
git switch main
git pull
git branch -d new-feature
```

This habit — branch → push → PR → merge — is exactly the workflow used in real software teams. Practicing it on your personal projects builds the muscle memory.

### Forking

Forking creates your own copy of someone else's repo on GitHub. This is how you contribute to open source: fork the project, clone your fork, make changes on a branch, push to your fork, open a PR to the original. Don't worry about doing this yet — but know the word.

### 🎯 Exercise

Add a `README.md` to your repo via a feature branch. Push the branch. Open a PR on GitHub. Review your own diff. Merge the PR. Pull the changes back locally. You've now done the full professional workflow.

---

## Part 8 — Undoing Mistakes

You will mess up. Everyone does. The good news: Git almost never truly loses anything. Here's a survival kit.

### "I haven't committed yet and want to throw away my changes"

```bash
git restore <file>           # discard changes in one file
git restore .                # discard all unstaged changes
```

### "I staged something I didn't mean to"

```bash
git restore --staged <file>  # unstage, but keep the changes
```

### "My last commit message has a typo"

```bash
git commit --amend -m "Better message"
```

(Only do this on commits you haven't pushed yet — amending rewrites history.)

### "I want to undo the last commit but keep my changes"

```bash
git reset --soft HEAD~1
```

The commit disappears; your changes are back in the staging area as if you'd never committed.

### "I want to undo the last commit and throw away its changes"

```bash
git reset --hard HEAD~1
```

⚠️ Destructive. The changes from that commit are gone. Use carefully.

### "I pushed a bad commit and need to undo it on GitHub too"

```bash
git revert <commit-hash>
```

This makes a *new* commit that reverses the bad one. Safer than `reset` for shared history because it doesn't rewrite the past.

### "I lost work and I'm panicking"

```bash
git reflog
```

This shows every action Git has tracked recently — including commits you thought you deleted. Find the hash you want and `git reset --hard <hash>` to get back there. Reflog has saved many people from disaster. Remember it exists.

### `git stash`: the "I need to switch context right now" command

You're in the middle of editing, but you need to switch branches without committing the half-finished mess:

```bash
git stash             # tucks your changes away
git switch other-branch
# do stuff
git switch original-branch
git stash pop         # brings your changes back
```

---

## Part 9 — Putting It All Together: A Realistic Workflow

Here's what your day-to-day looks like once everything clicks. Say you're working on a small ML project — a sentiment classifier.

```bash
# Start of session: get latest, see where you are
git pull
git status

# Start a new piece of work on its own branch
git switch -c add-data-loader

# Edit, run, edit, run...
# When you've made a meaningful chunk of progress:
git status
git diff
git add data_loader.py
git commit -m "Add CSV loader with train/val split"

# Keep working, more commits
git add model.py
git commit -m "Add baseline logistic regression model"

# End of session: push the branch up
git push -u origin add-data-loader

# Open a PR on GitHub, review your own diff, merge it.

# Sync local main with the merged result
git switch main
git pull
git branch -d add-data-loader
```

Notice the rhythm: **small, focused commits with clear messages; branches for distinct pieces of work; a push at the end of each session.** That's it. That's the whole job.

---

## Part 10 — Cheat Sheet

Print this out or keep it open while you work.

### Setup (once)
```
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### Starting a repo
```
git init                    # new local repo
git clone <url>             # copy an existing repo
```

### The daily loop
```
git status                  # ALWAYS your first command
git diff                    # see what you changed
git add <file>              # stage a file
git add .                   # stage everything
git commit -m "message"     # snapshot the staged changes
git log --oneline           # see history compactly
```

### Remotes
```
git remote add origin <url>
git push                    # upload commits
git pull                    # download and merge new commits
```

### Branching
```
git switch -c <name>        # create and switch to a branch
git switch <name>           # switch to existing branch
git branch                  # list branches
git merge <name>            # merge <name> into current branch
git branch -d <name>        # delete a merged branch
```

### Undoing things
```
git restore <file>          # discard unstaged changes
git restore --staged <file> # unstage
git commit --amend          # fix last commit
git reset --soft HEAD~1     # undo last commit, keep changes staged
git revert <hash>           # safely reverse a pushed commit
git reflog                  # find lost commits
git stash / git stash pop   # park changes temporarily
```

---

## Suggested Schedule

If you're putting in roughly an hour a few times a week:

- **Days 1–2:** Parts 1–3. Mental model + first commits locally.
- **Days 3–4:** Parts 4–5. Push to GitHub, set up `.gitignore`.
- **Days 5–7:** Part 6. Branching is the conceptual leap; spend real time here.
- **Week 2:** Part 7. Practice the PR workflow on a real project.
- **Week 3:** Part 8. Practice undoing things — deliberately make mistakes and recover.
- **Week 4 onward:** Just *use* it. Every Python script, every notebook, every learning exercise goes into a Git repo. After a month of this, Git stops being something you think about and becomes infrastructure.

---

## Companion Resources

If you want extra material alongside this guide:

- **[Learn Git Branching](https://learngitbranching.js.org)** — interactive visual playground. Do this in week 2 alongside Part 6. It will make branches click instantly.
- **[Pro Git book](https://git-scm.com/book/en/v2)** — free, official, comprehensive. Read chapters 1–3 once you've finished this guide; you'll appreciate the depth.
- **GitHub's own docs** at [docs.github.com](https://docs.github.com) — best reference for the GitHub-specific features (PRs, Actions, Pages).

---

## A Few Final Pieces of Advice

1. **Run `git status` constantly.** Whenever you're unsure, it tells you exactly what's happening. There's no penalty for running it.

2. **Commit small and commit often.** A commit that touches 30 files and says "various changes" is useless. Five commits each touching one logical thing are gold.

3. **Don't be afraid to break things.** On a personal repo, you can't really do permanent damage. Try things. Make a "sandbox" repo whose only purpose is to do scary commands and see what happens.

4. **Read the error messages.** Git errors are unusually informative — they often tell you the exact command to fix the problem. Don't just paste them into a search; read them first.

5. **The first month feels awkward; the second month feels natural.** Push through the awkward part. Everyone goes through it.

Good luck. Once Git clicks, you'll wonder how you ever managed a project without it.
