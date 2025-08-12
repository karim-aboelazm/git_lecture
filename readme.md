# Comprehensive Lecture: Using All Git & GitHub Features

## 1. Setup & Configuration

| Command                                            | Explain (English)                              | Explain (Egyptian Arabic)                             |
| -------------------------------------------------- | ---------------------------------------------- | ----------------------------------------------------- |
| `git config --global user.name "Your Name"`        | Sets your global Git username for all commits. | بيحط اسمك اللي هيظهر في أي كوميت هتعمله على أي مشروع. |
| `git config --global user.email "you@example.com"` | Sets your global Git email for all commits.    | بيحدد الإيميل اللي هيتربط بالكوميتات بتاعتك.          |
| `git config --list`                                | Shows all your Git configuration settings.     | بيعرضلك كل الإعدادات اللي انت ظابطها في Git.          |

---

## 2. Creating & Cloning Repositories

| Command                | Explain (English)                       | Explain (Egyptian Arabic)             |
| ---------------------- | --------------------------------------- | ------------------------------------- |
| `git init`             | Initializes a new local Git repository. | بيعملك مشروع Git جديد على جهازك.      |
| `git clone <repo_url>` | Creates a local copy of a remote repo.  | بيحمل نسخة من المشروع من GitHub عندك. |

---

## 3. Basic File Operations

| Command                   | Explain (English)                                 | Explain (Egyptian Arabic)                       |
| ------------------------- | ------------------------------------------------- | ----------------------------------------------- |
| `git status`              | Shows the current state of the working directory. | بيقولك ايه الملفات اللي اتغيرت أو محتاجة تترفع. |
| `git add <file>`          | Stages a file for commit.                         | بيجهز الملف عشان يتسجل في الكوميت الجاي.        |
| `git add .`               | Stages all changes in the current directory.      | بيضيف كل الملفات اللي اتغيرت للكوميت.           |
| `git commit -m "message"` | Records staged changes to repo history.           | بيسجل التغييرات في المشروع مع رسالة توضح.       |

---

## 4. Branching & Merging

| Command                    | Explain (English)                           | Explain (Egyptian Arabic)               |
| -------------------------- | ------------------------------------------- | --------------------------------------- |
| `git branch`               | Lists all branches in the repo.             | بيعرض كل الفروع في المشروع.             |
| `git branch <branch_name>` | Creates a new branch.                       | بيعمل فرع جديد.                         |
| `git checkout <branch>`    | Switches to the specified branch.           | بينقلك لفرع تاني.                       |
| `git checkout -b <branch>` | Creates and switches to a new branch.       | بيعمل فرع جديد وينقلك عليه.             |
| `git merge <branch>`       | Merges another branch into the current one. | بيدمج تغييرات فرع تاني في الفرع الحالي. |

---

## 5. Remote Repositories

| Command                       | Explain (English)                            | Explain (Egyptian Arabic)                           |
| ----------------------------- | -------------------------------------------- | --------------------------------------------------- |
| `git remote -v`               | Shows all linked remote repositories.        | بيعرض الريموتات اللي مربوطة بالمشروع.               |
| `git remote add origin <url>` | Links local repo to a remote repo.           | بيربط المشروع المحلي باللي على GitHub.              |
| `git push origin main`        | Uploads local commits to remote main branch. | بيرفع التغييرات بتاعتك على الفرع الرئيسي في GitHub. |
| `git pull origin main`        | Fetches and merges changes from remote.      | بيجيب التغييرات من GitHub ويدمجها.                  |
| `git fetch`                   | Downloads changes but doesn’t merge.         | بيجيب التغييرات من غير ما يدمجها.                   |

---

## 6. Undoing Changes

| Command               | Explain (English)                                        | Explain (Egyptian Arabic)                            |
| --------------------- | -------------------------------------------------------- | ---------------------------------------------------- |
| `git reset <file>`    | Unstages a file from commit.                             | بيشيل الملف من التجهيز للكوميت.                      |
| `git reset --hard`    | Resets repo to last commit, discarding changes.          | بيرجع المشروع لآخر كوميت ويمسح أي تعديلات.           |
| `git revert <commit>` | Creates a new commit undoing changes from a past commit. | بيرجع التغييرات اللي حصلت في كوميت قديم بكوميت جديد. |

---

## 7. Tags & Releases

| Command                  | Explain (English)                     | Explain (Egyptian Arabic)            |
| ------------------------ | ------------------------------------- | ------------------------------------ |
| `git tag v1.0.0`         | Creates a tag for the current commit. | بيحط علامة (Tag) على الكوميت الحالي. |
| `git push origin v1.0.0` | Pushes the tag to the remote repo.    | بيرفع الـ Tag ده على GitHub.         |

---

## 8. Collaboration

| Command            | Explain (English)                                                | Explain (Egyptian Arabic)                                 |
| ------------------ | ---------------------------------------------------------------- | --------------------------------------------------------- |
| `git pull request` | Not a direct Git command, done via GitHub UI to propose changes. | دي مش أمر Git، بتعملها من GitHub عشان تقترح دمج تغييراتك. |
| `git fork`         | Done via GitHub UI to copy a repo to your account.               | برضه مش أمر Git، بتاخد نسخة من المشروع على حسابك.         |

```Python
print('My Name Is Ezzat')
```