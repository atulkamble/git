# Git Concept Diagrams

Visual reference for Git and DevOps training. Diagrams use GitHub-native Mermaid.

## 1. Git architecture

```mermaid
flowchart TD
 W[Working directory] -->|git add| S[Staging area]
 S -->|git commit| L[Local repository]
 L -->|git push| R[Remote repository]
 R -->|git fetch| L
 R -->|git pull: fetch and integrate| W
```

## 2. Centralized vs distributed VCS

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

```mermaid
flowchart LR
 U[Untracked] -->|git add| S[Staged]
 S -->|git commit| C[Unmodified]
 C -->|Edit| M[Modified]
 M -->|git add| S
 S -->|git restore --staged| M
```

## 4. Branching

```mermaid
gitGraph
 commit
 commit
 branch feature/login
 checkout feature/login
 commit
 commit
 checkout main
 commit
```

## 5. Merge vs rebase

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

```mermaid
flowchart TD
 subgraph Reset
 A1[A] --> B1[B] --> C1[C: HEAD after reset]
 C1 -. former tip .-> D1[D]
 end
 subgraph Revert
 A2[A] --> B2[B] --> C2[C] --> D2[D] --> E2[E: undo D, HEAD]
 end
```

## 7. Stash

```mermaid
flowchart TD
 W[Uncommitted tracked changes] -->|git stash| S[Stash storage]
 W --> C[Clean working directory]
 S -->|git stash pop| R[Restored changes]
 C --> R
```

## 8. Cherry-pick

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

```mermaid
flowchart TD
 A[Create feature branch] --> B[Develop and commit] --> C[Push] --> D[Open pull request] --> E[Review and CI checks] --> F{Approved?}
 F -->|Yes| G[Merge into main]
 F -->|No| B
```

## 12. Git in DevOps

```mermaid
flowchart TD
 A[Developer] --> B[Git] --> C[GitHub or Azure Repos] --> D[Jenkins or Azure Pipelines] --> E[SonarQube quality checks] --> F[Docker build] --> G[Container registry] --> H[Kubernetes deployment] --> I[Prometheus and Grafana]
```
