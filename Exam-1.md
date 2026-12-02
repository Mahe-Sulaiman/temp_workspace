# Exam-Solutions

---

## Section A — Basic Linux commands

### Q1. Display your current working directory

```bash
pwd
```

### Q2. List all files, including hidden files, with permissions, sizes, and ownership

```bash
ls -lah
```

- `-l`: long format, including permissions, owner, group, and size.
- `-a`: include hidden entries (names beginning with `.`).
- `-h`: show sizes in human-readable units.

### Q3. Create the directory structure with one command

```bash
mkdir -p robot_ws/src/{navigation,localization} robot_ws/{config,logs}
```

`-p` creates parent directories as needed. Bash brace expansion creates the two subdirectories in each group.

### Q4. Create three empty files with one command

```bash
touch main.cpp config.yaml README.md
```

### Q5. Copy the entire `robot_ws` directory into `backup`

```bash
mkdir -p backup && cp -a robot_ws backup/
```

This creates `backup/robot_ws`. `-a` preserves the directory structure and file metadata as far as possible.

### Q6. Rename `config.yaml` to `robot_config.yaml`

```bash
mv config.yaml robot_config.yaml
```

### Q7. Display the last 20 lines of `system.log`

```bash
tail -n 20 system.log
```

### Q8. Display the absolute path of the Python 3 executable

```bash
readlink -f "$(command -v python3)"
```

`command -v` asks the shell to locate the command; `readlink -f` resolves the path to its canonical absolute path.

### Q9. Explain the four `cd` commands

| Command | Meaning |
|---|---|
| `cd /` | Change to the filesystem root directory. |
| `cd ~` | Change to the current user's home directory. |
| `cd ..` | Change to the parent of the current directory. |
| `cd -` | Return to the previous working directory and print its path. |

### Q10. Display the manual and usage information for `chmod`

```bash
man chmod
chmod --help
```

`man chmod` opens the manual page; `chmod --help` prints a shorter usage summary.

---

## Section B — Intermediate Linux commands

### Q11. Find all `.cpp` files inside the home directory

```bash
find "$HOME" -type f -name '*.cpp' -print
```

### Q12. Search recursively for `ERROR` in all `.log` files, ignoring case

```bash
grep -Rin --include='*.log' 'ERROR' /path/to/directory
```

Replace `/path/to/directory` with the directory to search.

- `-R`: search recursively.
- `-i`: ignore letter case.
- `-n`: show line numbers.
- `--include='*.log'`: search only files ending in `.log`.

### Q13. Count lines containing `WARNING` in `robot.log`

```bash
grep -c 'WARNING' robot.log
```

This counts matching lines, not the total number of occurrences if a line contains `WARNING` more than once.

### Q14. Explain `>` and `>>`

```bash
echo "Robot started" > robot.log
echo "Robot started" >> robot.log
```

- `>` redirects standard output to the file, creating it or **overwriting/truncating** its previous contents.
- `>>` redirects standard output by **appending** to the end of the file without removing existing contents.

### Q15. Save standard output and standard error separately

```bash
python3 navigation.py > output.log 2> errors.log
```

`>` redirects standard output (file descriptor 1). `2>` redirects standard error (file descriptor 2).


### Q18. Display available disk space and the total size of `robot_ws`

```bash
df -h
du -sh robot_ws
```

`df -h` reports filesystem capacity and free space. `du -sh` reports the total size of the specified directory.

### Q19. Compress and extract `robot_ws`

Create the compressed archive:

```bash
tar -czf robot_backup.tar.gz robot_ws
```

Extract it in the current directory:

```bash
tar -xzf robot_backup.tar.gz
```

`-c` creates an archive, `-z` uses gzip compression, `-x` extracts, and `-f` specifies the archive filename.

### Q20. Explain the symbols

| Symbol | Purpose | Example |
|---|---|---|
| `\|` | Pipe: send one command's standard output to another command's standard input. | `ls -l | less` |
| `&&` | Run the next command only if the previous command succeeds (exit status 0). | `mkdir test && cd test` |
| `\|\|` | Run the next command only if the previous command fails (nonzero exit status). | `mkdir test || echo "Could not create directory"` |
| `&` | Run a command in the background. | `sleep 60 &` |
| `*` | Shell wildcard matching zero or more characters in filenames. | `ls *.cpp` |
| `$` | Begin variable expansion; it is also used in command substitution syntax such as `$(...)`. | `echo "$HOME"` |

---

## Section C — Advanced Linux commands

### Q21. Find regular files larger than 500 MB under `/home`, suppressing permission errors

```bash
find /home -type f -size +500M -print 2>/dev/null
```

`2>/dev/null` discards standard error, including permission-denied messages. On GNU `find`, `M` is a binary-size unit.

### Q22. Display active robot names with battery levels greater than 70

```bash
awk -F',' '$2 == "active" && $3 > 70 { print $1 }' robots.txt
```

`-F','` sets the comma as the field separator. `$2` is the status, `$3` is the battery level, and `$1` is the robot name.

Expected output:

```text
robot1
robot3
```



### Q25. Symbolic links, hard links, and inodes

After these commands:

```bash
touch original.txt
ln original.txt hardlink.txt
ln -s original.txt symlink.txt
rm original.txt
```

- `hardlink.txt` still works and refers to the same inode and file data as the original file did.
- `symlink.txt` remains as a directory entry, but it is a dangling/broken symbolic link because its stored target path, `original.txt`, no longer exists.
- Removing `original.txt` removes one name (directory entry). The file's inode and data remain available through the hard link while at least one hard link still refers to that inode and the file is not otherwise held open.
- A hard link is another name for the same inode. A symbolic link is a separate file containing a path to its target; it does not share the target's inode.

### Q26. Network troubleshooting commands

Replace `<remote-ip>` with the other computer's IP address.

```bash
ip address show
ip link show
ping -c 4 <remote-ip>
ip route show
ss -tuln
```

- `ip address show`: displays local IP addresses.
- `ip link show`: displays network interfaces and their link state.
- `ping`: tests basic IP reachability using ICMP. A failed ping alone does not prove the host is offline because ICMP may be blocked.
- `ip route show`: displays the routing table.
- `ss -tuln`: lists listening TCP and UDP sockets with numeric addresses and ports.

To include process information (often requiring elevated privileges):

```bash
sudo ss -tulpen
```

### Q27. Find `.log` files older than seven days, then delete them

First preview the matches:

```bash
find "$HOME/robot_ws/logs" -type f -name '*.log' -mtime +7 -print
```

After checking the list, delete the matches with a separate command:

```bash
find "$HOME/robot_ws/logs" -type f -name '*.log' -mtime +7 -delete
```

The `-mtime +7` form is the conventional `find` answer for files more than seven whole 24-hour periods old; GNU `find` rounds the age down to whole days. Always run the preview command before the deletion command.

### Q28. Identify system resource usage while Gazebo is running

CPU usage per process:

```bash
ps -eo pid,comm,%cpu --sort=-%cpu | head
```

RAM usage per process:

```bash
ps -eo pid,comm,%mem,rss --sort=-%mem | head
```

Available memory:

```bash
free -h
```

NVIDIA GPU utilization:

```bash
nvidia-smi
```

Disk space:

```bash
df -h
```

The size of a particular directory, if needed:

```bash
du -sh /path/to/directory
```

The five processes using the most memory (one header line plus five processes):

```bash
ps -eo pid,comm,%mem,rss --sort=-%mem | head -n 6
```

### Q29. Bash script to back up `robot_ws` if it exists

Save as `backup_robot_ws.sh`:

```bash
#!/usr/bin/env bash

if [[ -d "robot_ws" ]]; then
    date_stamp=$(date +%Y%m%d_%H%M%S)
    archive="robot_ws_backup_${date_stamp}.tar.gz"
    tar -czf "$archive" robot_ws
    echo "Backup created: $archive"
else
    echo "Error: robot_ws directory does not exist." >&2
    exit 1
fi
```

Run it with:

```bash
chmod +x backup_robot_ws.sh
./backup_robot_ws.sh
```

The date-and-time suffix makes each archive filename unique. The script exits with status 1 if the directory is missing.

### Q30. Explain `ps aux | sort -nrk 3 | head -n 5`

```bash
ps aux | sort -nrk 3 | head -n 5
```

- `ps aux`: lists running processes in user-oriented format, including processes without a controlling terminal.
- `|`: passes the output to the next command.
- `sort`: sorts the lines.
- `-n`: sorts numerically.
- `-r`: reverses the order, giving the largest values first.
- `-k 3`: sorts using the third whitespace-separated field. In the usual `ps aux` output, this is `%CPU`.
- `head -n 5`: prints the first five lines. Because the header is a line, this may show the header and only four process rows.

To sort by memory instead, use field 4:

```bash
ps aux | sort -nrk 4 | head -n 6
```

A more explicit alternative is:

```bash
ps -eo pid,comm,%mem --sort=-%mem | head -n 6
```

---

## Section D — Linux permissions and ownership

### Q31. Understand `-rwxr-x---`

The first character `-` means this is a regular file.

| Class | Permission | Meaning | Numeric value |
|---|---|---|---:|
| Owner (`ahmed`) | `rwx` | Read, write, execute | 7 |
| Group (`robotics`) | `r-x` | Read and execute, but not write | 5 |
| Others | `---` | No permissions | 0 |

Answers:

- **a.** `r` means read, `w` means write, and `x` means execute.
- **b.** A member of `robotics` cannot modify the file because the group has no write permission.
- **c.** A user outside the group cannot execute it because others have no execute permission.
- **d.** The numeric permission is **750**.

### Q32. Convert numeric and symbolic permissions

| Numeric permission | Symbolic permission |
|---:|---|
| `755` | `rwxr-xr-x` |
| `644` | `rw-r--r--` |
| `700` | `rwx------` |
| `640` | `rw-r-----` |
| `770` | `rwxrwx---` |
| `640` | `rw-r-----` |
| `555` | `r-xr-xr-x` |
| `600` | `rw-------` |

### Q33. Set the requested permissions on `controller.py`

The requested permissions are owner `rwx`, group `r-x`, and others `r--`.

**a. Numerical form:**

```bash
chmod 754 controller.py
```

**b. Symbolic form:**

```bash
chmod u=rwx,g=rx,o=r controller.py
```

### Q34. Modify existing permission `644` using symbolic permissions

Starting permission: `644` = `rw-r--r--`.

```bash
chmod u+x file
chmod o-r file
chmod g+w file
```

The resulting permissions are:

- Owner: `rwx` = 7
- Group: `rw-` = 6
- Others: `---` = 0

Final numeric permission: **760**.

### Q35. Change ownership and group membership

Change only the owner:

```bash
sudo chown developer robot_ws
```

Change only the group:

```bash
sudo chgrp robotics robot_ws
```

Change owner and group recursively:

```bash
sudo chown -R developer:robotics robot_ws
```

Add `developer` to `robotics` without removing existing supplementary groups:

```bash
sudo usermod -aG robotics developer
```

Verify membership:

```bash
id developer
groups developer
```

The user may need to log out and back in for the new group membership to apply to a new login session.

### Q36. Why can a group member not `cd` into `workspace`?

The directory permissions are:

```text
drwxr--r-- ahmed robotics workspace
```

The group has read permission (`r`) but not execute/search permission (`x`). A user needs execute/search permission on a directory to traverse it or use `cd` to enter it. Therefore, a member of `robotics` receives `Permission denied`.

Directory permissions differ from regular-file permissions:

- **Read (`r`) on a directory:** list the names of entries in it.
- **Write (`w`) on a directory:** create, delete, or rename directory entries; this normally needs execute permission too.
- **Execute (`x`) on a directory:** traverse/search it and access entries when their names are known.

For a regular file:

- **Read (`r`):** read its contents.
- **Write (`w`):** modify its contents.
- **Execute (`x`):** execute it as a program or script, subject to other requirements.

### Q37. Set permissions recursively by file type

```bash
find robot_ws -type d -exec chmod 755 {} +
find robot_ws -type f ! -name '*.sh' -exec chmod 644 {} +
find robot_ws -type f -name '*.sh' -exec chmod 755 {} +
```

These commands apply to nested directories and files at any depth. The final command treats files ending in `.sh` as shell scripts; adjust the pattern if the project uses another naming convention.

`chmod -R 755 robot_ws` is inappropriate because it gives execute permission to every regular file, including source code and YAML configuration files that should not normally be executable. It also gives all users read and directory-traversal access, which may be more access than intended.

### Q38. Understand `umask 027`

The usual base creation mode is `666` for regular files and `777` for directories. The umask removes permission bits.

With:

```bash
umask 027
touch test.txt
mkdir test_dir
```

- **a.** `test.txt`: `666` with `027` masked out gives **640** (`rw-r-----`).
- **b.** `test_dir`: `777` with `027` masked out gives **750** (`rwxr-x---`).
- **c.** Directories need execute/search permission for traversal, so their normal base mode is `777`; ordinary files normally start from `666`, without execute bits.
- **d.** Use:

```bash
umask 077
```

This gives new ordinary files mode `600` and new directories mode `700` under the stated assumptions, so only the owner has access.

### Q39. Special permissions

| Permission | Numeric value | Purpose |
|---|---:|---|
| SUID | `4000` | On an executable file, the process runs with the effective user ID of the file's owner. |
| SGID | `2000` | On an executable file, the process runs with the file's group as its effective group. On a directory, new entries normally inherit the directory's group. |
| Sticky bit | `1000` | On a shared writable directory, users are restricted from deleting or renaming files they do not own (except the directory owner or root). |

Permission outputs:

- `-rwsr-xr-x`: regular file with SUID set; the owner's execute position displays `s`.
- `drwxrwsr-x`: directory with SGID set; the group's execute position displays `s`.
- `drwxrwxrwt`: directory with sticky bit set; the others' execute position displays `t`.

`/tmp` is normally mode `1777`: everyone can create temporary files there, but the sticky bit prevents ordinary users from deleting or renaming other users' files.

### Q40. Create a shared engineering workspace

The following assumes the three accounts already exist and that you have authorized `sudo` access.

Create the group if it does not already exist:

```bash
sudo groupadd -f robotics
```

Add all three users to it:

```bash
sudo usermod -aG robotics ahmed
sudo usermod -aG robotics omar
sudo usermod -aG robotics sara
```

Create the shared directory with `robotics` as its group and SGID enabled:

```bash
sudo install -d -o root -g robotics -m 2770 /opt/robot_project
```

Set access and the default ACL:

```bash
sudo setfacl -m u::rwx,g::rwx,o::---,m::rwx /opt/robot_project
sudo setfacl -d -m u::rwx,g::rwx,o::---,m::rwx /opt/robot_project
```

Verify ownership, mode, and ACL:

```bash
ls -ld /opt/robot_project
getfacl /opt/robot_project
```

Explanation:

- All three users are members of `robotics`.
- Mode `2770` gives owner and group full directory access, gives others no access, and sets SGID so new entries inherit the `robotics` group.
- The default ACL is inherited by new files and subdirectories. With ordinary file creation modes, new ordinary files are group-writable but do not gain execute permission just because the default ACL contains `rwx`; new directories can inherit group execute permission.
- Users may need to start a new login session before their supplementary group membership takes effect.

---

## Section E — Git and real-world troubleshooting

### Q41. Explain the four Git areas and the commands between them

| Area | Meaning | Main command |
|---|---|---|
| Working directory | The checked-out files being edited. | Edit files; inspect with `git status` and `git diff`. |
| Staging area (index) | The proposed snapshot for the next commit. | `git add <file>` |
| Local repository | The commit history stored on this computer. | `git commit -m "message"` |
| Remote repository | A repository hosted elsewhere, such as GitHub. | `git push` |

Typical sequence:

```bash
git status
git add <file-or-directory>
git commit -m "Describe the change"
git push origin main
```

### Q42. Initialize an existing project and connect it to GitHub

```bash
cd ~/robot_ws
git init
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
git add -A
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/USERNAME/REPOSITORY.git
git push -u origin main
```

Replace the name, email, username, and repository with your own values. If `origin` already exists, inspect it with `git remote -v` and update it with `git remote set-url origin <URL>` instead of adding it again.

### Q43. Create, push, merge, and delete a feature branch

Starting from the project repository:

```bash
git switch -c feature/localization
```

Make the feature changes, then stage and commit them:

```bash
git add .
git commit -m "Add localization feature"
```

Push the feature branch and set its upstream:

```bash
git push -u origin feature/localization
```

Switch to `main` and synchronize it before merging:

```bash
git switch main
git pull --ff-only origin main
git merge feature/localization
```

Push the updated `main` branch:

```bash
git push origin main
```

Delete the local feature branch after the merge succeeds:

```bash
git branch -d feature/localization
```

The supplied exam contains some duplicated/misaligned Git command lines immediately before Q43; the workflow above answers the stated task.

### Q44. Resolve a Git merge conflict

**a. What happened?** Two branches changed the same part of `controller.cpp`, and Git could not automatically decide which change to keep.

**b. What does `HEAD` represent?** In this conflict, `HEAD` identifies the version from the branch currently checked out (the branch into which the merge is being performed). The other side is labeled `feature/navigation`.

**c. Resolve it with the required value.** Edit `controller.cpp` so the final code contains:

```cpp
double max_speed = 1.5;
```

Remove all conflict marker lines (`<<<<<<<`, `=======`, and `>>>>>>>`).

**d. Complete the merge:**

```bash
git add controller.cpp
git merge --continue
```

If Git opens an editor for the merge commit message, save and close it. In a normal merge, `git commit` after staging the resolved file can also complete the merge.

**e. Abort before completing the merge:**

```bash
git merge --abort
```

### Q45. Compare `git reset` and `git revert`

Assume `HEAD` points to the latest commit and each command is run independently.

| Command | Commit history / HEAD | Staging area | Working directory |
|---|---|---|---|
| `git reset --soft HEAD~1` | Moves the current branch/HEAD back one commit. The removed commit is no longer at the branch tip. | Keeps the changes from that commit staged. | Keeps the file changes. |
| `git reset --mixed HEAD~1` | Moves the current branch/HEAD back one commit. | Resets the index to the new HEAD, so the changes become unstaged. | Keeps the file changes. |
| `git reset --hard HEAD~1` | Moves the current branch/HEAD back one commit. | Resets the index. | Resets tracked files to the target commit and discards conflicting uncommitted tracked changes. |
| `git revert HEAD` | Adds a new commit that reverses the changes introduced by the current commit; it does not remove the old commit from history. | The inverse change is staged as part of creating the revert commit. | Updated to reflect the revert. |

When commit D has already been pushed to a shared branch, **`git revert` is generally preferable**. It preserves the shared history and publishes a new commit that undoes the change instead of rewriting history that other collaborators may already have based work on.

### Q46. Save unfinished work, fix a bug on `main`, and restore the work

From `feature/slam`:

```bash
git status
git stash push -u -m "WIP: unfinished SLAM work"
git switch main
git pull --ff-only origin main
```

Fix the bug, then commit and push it:

```bash
# Edit the required bug-fix files
git add <bug-fix-files>
git commit -m "Fix bug"
git push origin main
```

Return to the feature branch and restore the unfinished work:

```bash
git switch feature/slam
git stash list
git stash pop
```

`-u` includes untracked files in the stash (but not ignored files).

- `git stash apply` restores the saved changes but keeps the stash entry.
- `git stash pop` restores the saved changes and, if the application succeeds, removes that stash entry.

If conflicts occur while restoring, resolve them and inspect the result with `git status`.

### Q47. Git merge versus rebase

The supplied exam refers to a commit diagram “above,” but no diagram is present in the supplied file. The following is a generic example where `main` and `feature` have diverged from commit `B`.

**Starting history:**

```text
      D---E  feature
     /
A---B---C    main
```

**Scenario A — merge:**

```bash
git switch main
git merge feature
```

If the branches have diverged, Git creates a merge commit with both branch tips as parents:

```text
      D---E---+
     /        \
A---B---C------M  main
         \      /
          \----+
```

The original feature commits remain unchanged. If a fast-forward is possible, Git may move the branch pointer without creating a merge commit.

**Scenario B — rebase:**

```bash
git switch feature
git rebase main
```

Git replays the feature changes on top of `main`, producing new commit IDs:

```text
A---B---C---D'---E'  feature
        ^
        main
```

Rebasing rewrites the feature branch's commit history because the replayed commits have new parents and new IDs. Rebasing a branch that other people are already using can cause duplicated/divergent histories and force collaborators to reconcile their work. Avoid rebasing shared published branches unless the team has agreed on the workflow.

### Q48. GitHub authentication and permissions

**a. Possible causes of HTTP 403:**

- The authenticated GitHub account is not a collaborator or member with write access.
- The wrong GitHub account or cached credentials are being used.
- The personal access token is expired, revoked, or lacks the required repository permissions.
- Organization SSO authorization is required for the token or SSH key.
- Repository rules or branch protection prevent the attempted push.
- The remote URL points to a repository where the account lacks write access.

**b. Authentication versus authorization:**

- **Authentication** verifies which account or identity is connecting.
- **Authorization** determines what that authenticated identity is allowed to do.

**c. Verify the remote URL:**

```bash
git remote -v
```

**d. Can you use your GitHub account password for Git over HTTPS?**

No. GitHub does not accept the normal account password for Git HTTPS authentication. Use a personal access token (PAT) or an approved credential manager.

**e. Configure HTTPS with a PAT or SSH:**

For HTTPS, use the repository's HTTPS URL and authenticate when prompted using a PAT (preferably stored securely through Git Credential Manager or another approved credential helper). Do not paste a token into source code or commit it to the repository.

For SSH, create a key pair:

```bash
ssh-keygen -t ed25519 -C "you@example.com"
```

Add the public key (for example, `~/.ssh/id_ed25519.pub`) to your GitHub account, then test:

```bash
ssh -T git@github.com
```

Change the remote to the SSH URL:

```bash
git remote set-url origin git@github.com:company/robotics.git
```

**f. Does successful authentication automatically grant write access?**

No. The account must also be authorized for write access to that repository, and repository rules may impose additional restrictions.

**g. Would `sudo git push` solve it?**

No. `sudo` changes the local operating-system user context; it does not grant GitHub repository permissions. It may also use root's separate Git configuration or credentials and create root-owned files in the working tree.

### Q49. Recover commits after `git reset --hard HEAD~3`

**a. Find the commit hashes:**

```bash
git reflog
```

You can also inspect commit history and references with:

```bash
git log --all --reflog --oneline --decorate
```

**b. Recover the commits safely:**

Identify the hash of the commit you want to recover, then create a rescue branch pointing to it:

```bash
git branch recovery <commit-hash>
```

Inspect it:

```bash
git switch recovery
git log --oneline
```

You can later merge or cherry-pick the needed commits into the intended branch.

**c. Can Git recover uncommitted changes discarded by `git reset --hard`?**

Usually not. Git's commit and reflog mechanisms track commits and reference movements, not ordinary uncommitted file contents. Check editor local history, backups, filesystem snapshots, or other recovery tools, but do not assume Git can restore those uncommitted changes.

**d. `git log` versus `git reflog`:**

- `git log` shows commit history reachable from the selected commit or references.
- `git reflog` shows the local history of updates to references such as `HEAD`, including where a branch or `HEAD` pointed before a reset. Reflog entries are local and expire according to Git's maintenance settings.

### Q50. Final troubleshooting challenge

The commands below assume the `robotics` group exists, the current user is authorized to administer the project, and the remote account already has the required write access.

#### 1. Fix ownership and permissions without `chmod 777`

If the current user must collaborate through the `robotics` group:

```bash
sudo usermod -aG robotics "$USER"
sudo chown -R "$USER":robotics robot_ws
sudo find robot_ws -type d -exec chmod 2770 {} +
sudo find robot_ws -type f -perm /111 -exec chmod 770 {} +
sudo find robot_ws -type f ! -perm /111 -exec chmod 660 {} +
```

Start a new login session (or run `newgrp robotics`) so the supplementary group membership is active. The directory mode `2770` gives the owner and group access, blocks others, and sets SGID for group inheritance. The file commands give group members read/write access while retaining executable status for files that were already executable.

#### 2. Make the startup script executable

```bash
chmod 770 robot_ws/scripts/start.sh
```

This grants execute permission to the owner and the `robotics` group without granting access to others.

#### 3. Synchronize local `main` with the remote without losing local work

Enter the repository and inspect its state:

```bash
cd robot_ws
git status
git branch --show-current
git remote -v
```

Add ignore rules for the generated ROS workspace directories:

```bash
cat >> .gitignore <<'EOF'

/build/
/install/
/log/
EOF
```

The patterns ignore these directories at the repository root. Then save the current tracked and non-ignored untracked work before synchronizing:

```bash
git stash push -u -m "Save local work before syncing main"
```

Because the ignore rules have been added, the untracked `build/`, `install/`, and `log/` directories are ignored and are not included as ordinary untracked files in this stash.

Ensure you are on `main`, fetch the remote state, and rebase the local branch on the remote:

```bash
git switch main
git fetch origin
git pull --rebase origin main
```

Restore the saved work:

```bash
git stash pop
```

If the rebase or stash restoration reports conflicts, inspect `git status`, edit the conflicted files, stage the resolutions with `git add <file>`, and continue the rebase with `git rebase --continue` if the rebase is still in progress. If the rebase must be abandoned, use `git rebase --abort` before restoring work again.

#### 4. Confirm generated directories are ignored

```bash
git check-ignore -v build install log
git status --short
```

If any of those paths were already tracked in Git before the ignore rules were added, remove them from the index while keeping the local files:

```bash
git rm -r --cached build install log
```

Only run that command for paths that are actually tracked.

#### 5. Stage only the intended changes, review, commit, and push

The startup script's executable bit is included because it is an intentional project fix. Stage only the intended files:

```bash
git add .gitignore config/params.yaml scripts/start.sh
git diff --cached --check
git diff --cached
git status
```

Review the staged diff carefully. If it contains only the intended configuration, ignore-rule, and startup-script changes, commit and push:

```bash
git commit -m "Fix project setup and ignore generated files"
git push origin main
```

If the remote rejects the push again, stop and inspect the branch/remote state and repository permissions; do not immediately force-push.

#### 6. Why not use `sudo` for every command or force-push to `main`?

- Running Git as root can use different credentials and configuration and can create root-owned files that later block normal development.
- `sudo` does not grant authorization on GitHub.
- `git push --force` can overwrite commits already published by teammates and disrupt their branches.
- A normal fetch/pull and rebase or merge preserves the remote work. Use force-pushing only when history rewriting is deliberately agreed upon and the team understands the consequences; `--force-with-lease` is safer than plain `--force`, but it is still inappropriate as a routine fix on a shared `main` branch.

---

## End of answer key
