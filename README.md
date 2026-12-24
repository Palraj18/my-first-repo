# First Git contribution

Practice the difference between editing, staging and committing a file. The examples use [notes.txt](notes.txt). [intro.txt](intro.txt) introduces the project owner, and [my-contribution.txt](my-contribution.txt) is an earlier contribution.

## Make a local change

With Git installed, run these commands in a terminal:

```sh
git clone https://github.com/Palraj18/my-first-repo.git
cd my-first-repo
git switch -c practice/notes
```

Open `notes.txt` in a text editor, add a new line describing one Git command you learned, and save. Avoid putting private information in the file.

```sh
git diff -- notes.txt
git add notes.txt
git diff --cached -- notes.txt
```

The first diff shows unstaged changes. After staging, the same edit appears in the cached diff. To unstage it while keeping your text, run `git restore --staged notes.txt`, then stage it again when ready.

## Check your commit

```sh
git commit -m "Add a note about Git"
git show --stat HEAD
git status --short
```

The commit summary should list only `notes.txt`. A clean working tree gives no output from the last command. The commit stays local until you push.
