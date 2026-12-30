# Git Concept Diagrams

Visual reference for Git and DevOps training, with definitions, commands, comparison tables and GitHub-native Mermaid charts.

**Git vs GitHub:** Git is the version control tool; GitHub is a repository hosting and collaboration platform.

## Quick command reference

| Command | Purpose |
|---|---|
| `git init` | Initialize a repository |
| `git clone <url>` | Clone a repository |
| `git status` | Inspect changes |
| `git log --oneline --graph --all` | Visualize commit history |
| `git remote -v` | List remotes |
| `git tag v1.0` | Mark a version |
| `git reflog` | Inspect local reference movements |

## 1. Git architecture

**Definition:** Git is a distributed version control system that records snapshots of project files.

| Concept / operation | Purpose | Command / example |
| --- | --- | --- |
| Working directory | Editable project files | `git status` |
| Index | Snapshot prepared for next commit | `git add .` |
| Local repository | Committed history | `git commit -m "Update"` |
| Remote | Shared repository | `git push` |
| Fetch | Download objects and update remote-tracking refs | `git fetch` |
| Pull | Fetch and integrate into current branch | `git pull` |

```mermaid
flowchart TD
 W[Working directory] -->|git add| S[Staging area]
 S -->|git commit| L[Local repository]
 L -->|git push| R[Remote repository]
 R -->|git fetch| L
 R -->|git pull: fetch and integrate| W
```

## 2. Centralized vs distributed VCS

**Definition:** CVCS stores authoritative history centrally; DVCS normally provides each clone with local history.

| Aspect | CVCS | DVCS |
| --- | --- | --- |
| History | Central server | Local clone |
| Offline commits | Generally unavailable | Supported |
| Example | SVN | Git |

```mermaid
flowchart TD
 subgraph CVCS
 C[Central server] --- A[Working copy A]
 C --- B[Working copy B]
 end
 subgraph DVCS
 R[Remote repository] <--> D[Full local repo A]
 R <--> E[Full local repo B]
 end
```

## 3. File lifecycle

**Definition:** Git distinguishes untracked files, modified tracked files, staged changes and clean tracked files.

| Concept / operation | Purpose | Command / example |
| --- | --- | --- |
| Untracked | New file | `git add file.txt` |
| Modified | Changed tracked file | `git diff` |
| Staged | Prepared snapshot | `git diff --staged` |
| Unmodified | Matches index and HEAD | `git status` |

```mermaid
flowchart LR
 U[Untracked] -->|git add| S[Staged]
 S -->|git commit| C[Unmodified]
 C -->|Edit| M[Modified]
 M -->|git add| S
 S -->|git restore --staged| M
```

## 4. Branching

**Definition:** A branch is a movable reference to a commit. HEAD normally points to the checked-out branch.

| Concept / operation | Purpose | Command / example |
| --- | --- | --- |
| List | Show local branches | `git branch` |
| Create and switch | Start feature work | `git switch -c feature/login` |
| Switch | Return to main | `git switch main` |
| Delete merged branch | Clean up | `git branch -d feature/login` |

```mermaid
gitGraph
 commit
 commit
 branch "feature/login"
 checkout "feature/login"
 commit
 commit
 checkout main
 commit
```

## 5. Merge vs rebase

**Definition:** Merge integrates histories; rebase replays commits on a new base, usually changing their IDs.

| Concept / operation | Purpose | Command / example |
| --- | --- | --- |
| Merge | Preserves existing commits | `git merge feature` |
| Rebase | Replays feature commits | `git rebase main` |
| Conflict resolution | Edit and stage resolved files | `git add file.txt` |
| Abort | Cancel operation | `git merge --abort / git rebase --abort` |

```mermaid
gitGraph
 commit id: "A"
 commit id: "B"
 branch feature
 commit id: "D"
 commit id: "E"
 checkout main
 commit id: "C"
 merge feature id: "M"
```

Rebase alternative: replay D and E on C, producing new commits D-prime and E-prime.

```mermaid
 gitGraph
 commit id: "A"
 commit id: "B"
 commit id: "C"
 branch feature
 commit id: "D-prime"
 commit id: "E-prime"
```

## 6. Reset vs revert

**Definition:** Reset moves the current branch tip when given a commit; revert creates a new commit reversing earlier changes.

| Concept / operation | Purpose | Command / example |
| --- | --- | --- |
| Soft reset | Keep index and working tree | `git reset --soft HEAD~1` |
| Mixed reset | Reset index, keep working tree | `git reset HEAD~1` |
| Hard reset | Reset index and tracked working files; destructive | `git reset --hard HEAD~1` |
| Revert | Preferred for undoing shared commits | `git revert HEAD` |

```mermaid
flowchart TD
 subgraph Reset
 A1[A] --> B1[B] --> C1[C: HEAD after reset]
 C1 -.-> D1[D: former tip]
 end
 subgraph Revert
 A2[A] --> B2[B] --> C2[C] --> D2[D] --> E2[E: undo D, HEAD]
 end
```

## 7. Stash

**Definition:** Stash temporarily saves tracked uncommitted changes; use -u to include untracked files.

| Concept / operation | Purpose | Command / example |
| --- | --- | --- |
| Save | Store changes | `git stash push -u` |
| List | Show entries | `git stash list` |
| Apply | Restore and retain entry | `git stash apply` |
| Pop | Restore and remove on success | `git stash pop` |

```mermaid
flowchart TD
 W[Uncommitted tracked changes] -->|git stash| S[Stash storage]
 W --> C[Clean working directory]
 S -->|git stash pop| R[Restored changes]
 C --> R
```

## 8. Cherry-pick

**Definition:** Cherry-pick applies the changes introduced by a selected commit onto the current branch.

| Concept / operation | Purpose | Command / example |
| --- | --- | --- |
| Find commit | Inspect history | `git log --oneline` |
| Apply | Select a commit | `git cherry-pick <sha>` |
| Abort | Cancel conflicted operation | `git cherry-pick --abort` |

```mermaid
gitGraph
 commit id: "A"
 branch feature
 commit id: "D"
 commit id: "E"
 commit id: "F"
 checkout main
 commit id: "B"
 cherry-pick id: "E"
```

## 9. Git Flow

**Definition:** A branching strategy using main, develop, feature, release and hotfix branches.

| Branch | Purpose | Lifetime |
| --- | --- | --- |
| main | Production releases | Long-lived |
| develop | Integration | Long-lived |
| feature | New functionality | Temporary |
| release | Release stabilization | Temporary |
| hotfix | Urgent production fix | Temporary |

```mermaid
gitGraph
 commit
 branch develop
 checkout develop
 commit
 branch feature
 commit
 checkout develop
 merge feature
 branch release
 commit
 checkout main
 merge release tag: "v1.0"
 checkout develop
 merge release
```

## 10. Trunk-based development

**Definition:** Developers integrate small changes frequently into a shared trunk, often through short-lived branches.

| Strategy | Branch model | Typical use |
| --- | --- | --- |
| Git Flow | Multiple long-lived branches | Scheduled releases |
| GitHub Flow | Main plus feature branches | Continuous delivery |
| Trunk-based | Main plus very short-lived branches | Frequent integration |

```mermaid
gitGraph
 commit
 branch feature1
 commit
 checkout main
 merge feature1
 branch feature2
 commit
 checkout main
 merge feature2
```

## 11. Pull request workflow

**Definition:** A pull request is a hosting-platform feature for proposing, reviewing and integrating changes.

| Concept / operation | Purpose | Command / example |
| --- | --- | --- |
| Push | Publish feature branch | `git push -u origin feature/login` |
| Review | Check quality and correctness | GitHub PR |
| CI checks | Automated validation | GitHub Actions |
| Merge | Integrate approved changes | Merge / squash / rebase |

```mermaid
flowchart TD
 A[Create feature branch] --> B[Develop and commit] --> C[Push] --> D[Open pull request] --> E[Review and CI checks] --> F{Approved?}
 F -->|Yes| G[Merge into main]
 F -->|No| B
```

## 12. Git in DevOps

**Definition:** Git provides versioned source and configuration that can trigger automated delivery pipelines.

| Stage | Purpose | Tool |
| --- | --- | --- |
| Source | Version control | Git / GitHub |
| CI | Build and test | Jenkins / Azure Pipelines |
| Quality | Static analysis | SonarQube |
| Package | Container image | Docker |
| CD | Deploy application | Kubernetes |
| Observe | Metrics and dashboards | Prometheus / Grafana |

```mermaid
flowchart TD
 A[Developer] --> B[Git] --> C[GitHub or Azure Repos] --> D[Jenkins or Azure Pipelines] --> E[SonarQube quality checks] --> F[Docker build] --> G[Container registry] --> H[Kubernetes deployment] --> I[Prometheus and Grafana]
```

## 13. Git troubleshooting decision chart

```mermaid
flowchart TD
 A{What do you need to do?} -->|Unstage changes| B[git restore --staged]
 A -->|Temporarily save work| C[git stash]
 A -->|Undo a shared commit| D[git revert]
 A -->|Recover a lost local commit| E[git reflog]
 A -->|Inspect remote updates| F[git fetch]
```

> Safety: avoid rewriting shared branch history and review `git status` before destructive operations. Never commit credentials or secrets.

## 14. Practical workflow

```bash
git clone <repository-url>
cd <repository-directory>
git switch -c feature/login
# Edit project files
git add .
git diff --staged
git commit -m "Add login feature"
git push -u origin feature/login
# Open a pull request and merge after approval
git switch main
git pull --ff-only origin main
```
