# KnowledgeBase

Private notes and knowledge base for personal use.

> **⚠️ IMPORTANT**: This directory contains **private notes**. The dotfiles repository is public, so **only this README.md and the `.gitignore` file are committed** to the repository. All other contents in this folder are git-ignored and must never be pushed.

## Purpose

This space is for writing personal notes, documentation, and knowledge that should not be shared publicly. It is a local-only area for private information.

## Rules

- **Only `README.md` and `.gitignore` are committed** — everything else is git-ignored
- **Never commit** any notes or other files from this directory to git
- **Never symlink** this directory via GNU Stow
- **Never reference** the contents of this directory for AI context unless explicitly requested by the user
- The KnowledgeBase may contain many notes — referencing it for context would overload the AI context window

## Structure

```
KnowledgeBase/
├── README.md          # This file (committed)
├── .gitignore         # Ignores everything except README.md and itself (committed)
└── ...                # Your private notes go here (git-ignored)
```

Organize notes into subdirectories as needed (e.g., `work/`, `personal/`, `projects/`, etc.). All subdirectories and files are git-ignored by default.

## Git Ignore Strategy

The `KnowledgeBase/.gitignore` file uses a whitelist approach:

```
# Ignore everything in this directory by default
*

# But keep the README.md and this .gitignore file committed
!README.md
!.gitignore
```

This means:
- The `KnowledgeBase/` folder itself is committed to the repository
- `README.md` and `.gitignore` are committed
- **All other files and subdirectories** are ignored and never committed

## Stow Ignore

This directory is excluded from GNU Stow symlinking via `.stow-local-ignore`:

```
# Private notes - never symlink
^KnowledgeBase$
```

