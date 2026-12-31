# Gitflow Release Strategy

This document defines the standardized Gitflow branching strategy and monthly release cycle targeting a **25th-of-the-month production release**.

## Branching Strategy

### Long-Lived Branches
| Branch | Purpose |
| :--- | :--- |
| `main` | Production-ready code reflecting the live environment. |
| `qa` | Dedicated branch for integration testing, penetration testing, and pre-release verification. |
| `dev` | Primary integration branch where active release code is consolidated and sanity-checked by developers. |

### Short-Lived Branches
| Branch | Naming Convention | Purpose |
| :--- | :--- | :--- |
| **Release** | `release<monthyear>` *(e.g., `release012027`)* | Collects all features and changes scoped for the upcoming monthly release. |
| **Bugfix** | `bugfix<issuenumber>` *(e.g., `bugfix104`)* | Resolves defects discovered during Phase 2 QA testing. |
| **Hotfix** | `hotfix<monthyear>` *(e.g., `hotfix122026`)* | Resolves critical issues discovered in production after the release. |

---

## Monthly Release Cycle

The release cycle is divided into three phases each month:

### Phase 1: Active Feature Development *(Up to the 18th)*
* Developers commit and complete all scoped features in the `release/<monthyear>` branch.
* **17th of the month:** Merge `release/<monthyear>` into `dev`. Developers verify code functionality and perform initial sanity checks.
* **18th of the month:** Code freeze for the current release begins so QA has a dedicated testing window.

### Phase 2: QA and Testing *(18th – 23rd)*
* Merge `dev` into `qa`.
* The QA team executes **integration testing** and **penetration testing** on `qa`.
* The development team may begin working on the next month's `release<monthyear>` branch.
* **Defect Handling:**
  * Create a `bugfix<issuenumber>` branch to fix any issues found during testing.
  * Once resolved, merge the `bugfix<issuenumber>` branch into both `qa` and `dev` immediately.
* **23rd of the month:** QA completes verification and provides formal **sign-off**.

### Phase 3: Production Release *(25th)*
* **25th of the month:** Merge `qa` into `main` to deploy to production.
* The QA team performs post-deployment checks in production.
* **Production Issue Handling:**
  * If a bug is found in production, create a `hotfix<monthyear>` branch.
  * Once resolved and verified, merge the `hotfix<monthyear>` branch into both `main` and `dev` (and backport to `qa` if needed to keep environments aligned).

---

## Release Timeline Summary

| Date | Milestone | Action |
| :--- | :--- | :--- |
| **1st – 17th** | Active Development | Code in `release/<monthyear>` |
| **17th** | Dev Integration | Merge `release/<monthyear>` → `dev`; developer verification |
| **18th** | QA Handoff / Code Freeze | Merge `dev` → `qa`; begin integration & penetration testing |
| **18th – 23rd** | Bug Fixing | Create `bugfix/<issuenumber>` → merge to `qa` and `dev` |
| **23rd** | QA Sign-Off | Final approval for production release |
| **25th** | Production Release | Merge `qa` → `main`; post-release checks & hotfixes if needed |
