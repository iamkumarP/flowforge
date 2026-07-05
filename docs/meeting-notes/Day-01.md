# FlowForge Developer Journal

# Day 1

**Date:** 05-Jul-2026

**Sprint:** Sprint-0

**Phase:** Project Foundation

---

# Goal of the Day

- Initialize FlowForge repository.
- Learn Git fundamentals.
- Understand GitHub authentication.
- Configure SSH.
- Prepare the project for development.

---

# Tasks Completed

## TASK-001

Created GitHub Repository

Repository Name

flowforge

Visibility

Public

Description

Enterprise Workflow Platform powered by a configurable State Machine architecture.

---

## TASK-002

Cloned repository locally.

Command

```bash
git clone <repository-url>
```

### What happens internally?

Git performs multiple operations:

1. Downloads repository
2. Creates local folder
3. Creates hidden `.git` directory
4. Configures remote origin
5. Checks out default branch

---

## TASK-003

Verified repository status.

Command

```bash
git status
```

Output

```
On branch main

No commits yet

nothing to commit
```

### Learned

Repository has no commits.

Branch is `main`.

No tracked files exist yet.

---

## TASK-004

Explored hidden Git directory.

Command

```powershell
Get-ChildItem -Force
```

Observed

```
.git
```

### Learned

`.git` contains the complete Git database.

---

## TASK-005

Created project folder structure.

```
flowforge
│
├── docs
│   ├── architecture
│   ├── adr
│   ├── api
│   ├── database
│   ├── diagrams
│   ├── meeting-notes
│   └── references
│
├── backend
├── frontend
├── deployment
├── postman
├── scripts
└── .github
```

---

## TASK-006

Created files

- README.md
- LICENSE
- .gitignore

---

## TASK-007

Added files to Git staging area.

Command

```bash
git add .
```

### Learned

Files moved from

Untracked

↓

Staging Area

Git now knows these files should become part of the next commit.

---

## TASK-008

Created first commit.

Command

```bash
git commit -m "chore(repository): initialize FlowForge repository structure"
```

### Learned

A commit is **not saving files**.

A commit is an immutable snapshot of the project.

---

## TASK-009

Generated SSH Key Pair.

Command

```bash
ssh-keygen -t ed25519 -C "github-email"
```

Generated

```
id_ed25519
id_ed25519.pub
```

---

# Git Concepts Learned

## Git vs GitHub

Git

- Version Control Software
- Works locally
- Tracks changes

GitHub

- Cloud platform
- Hosts Git repositories
- Collaboration platform

Git works without GitHub.

GitHub uses Git.

---

## Distributed Version Control System

Git is called a DVCS because every developer owns a complete copy of the repository, including its history.

Even if GitHub disappears, the local repository still exists.

---

## Working Directory

Files currently being edited.

Git detects modifications but does not save them.

---

## Staging Area

Intermediate area between Working Directory and Repository.

Purpose

Allows developers to decide which changes become part of the next commit.

---

## Repository

Contains commit history.

Stored inside

```
.git
```

---

## Git Lifecycle

```
Working Directory

↓

git add

↓

Staging Area

↓

git commit

↓

Local Repository

↓

git push

↓

GitHub
```

---

## Tracked vs Untracked Files

Untracked

Git has never seen the file.

Tracked

Git is managing the file.

---

## Why Git doesn't automatically track files

Developers often create files that should never enter version control.

Examples

- logs
- passwords
- IDE settings
- temporary files
- build artifacts

Therefore Git waits for explicit tracking.

---

## Why Git doesn't track empty folders

Git tracks content.

Folders themselves contain no content.

Empty folders are ignored.

Industry convention

```
.gitkeep
```

---

# SSH Concepts Learned

SSH

Secure Shell

Purpose

Secure communication using public-key cryptography.

---

## Public Key

Can be shared.

Uploaded to GitHub.

Example

```
id_ed25519.pub
```

---

## Private Key

Never share.

Stored only on local machine.

Example

```
id_ed25519
```

---

## Authentication Flow

GitHub

↓

Creates Challenge

↓

Laptop signs challenge

(using Private Key)

↓

GitHub verifies

(using Public Key)

↓

Authentication Successful

Private key never leaves the laptop.

---

## Why stealing Public Key is harmless

Public key cannot generate signatures.

Only the private key can.

---

# Git Commands Learned

```bash
git clone

git status

git add .

git commit

git log --oneline

git remote -v

git remote set-url

git push
```

---

# Architecture Discussions

Discussed

- Modular Monolith
- CQRS Lite
- Kafka vs CQRS
- Workflow Engine
- Task Groups
- Event Driven Architecture

No implementation yet.

Only architecture planning.

---

# Engineering Principles Learned

One logical change = One commit.

Understand concepts before memorizing commands.

Read error messages carefully.

Debug root cause instead of guessing.

Architecture before implementation.

Documentation before coding.

---

# Interview Questions Covered

Q.

Difference between Git and GitHub?

Q.

Why is Git a Distributed Version Control System?

Q.

Why doesn't Git track empty folders?

Q.

What is the Staging Area?

Q.

What is SSH?

Q.

Difference between Public Key and Private Key?

Q.

Why can GitHub verify identity without seeing the private key?

---

# Realizations

A commit is a snapshot, not a save.

Git has three important areas:

Working Directory

↓

Staging Area

↓

Repository

SSH authentication uses digital signatures.

GitHub stores only the public key.

Private key never leaves the developer machine.

---

# Current Sprint Status

Repository

✅

Folder Structure

✅

Git Fundamentals

✅

SSH

✅

Authentication

Almost Complete

Architecture

Starting Tomorrow

---

# Tomorrow's Plan

- Configure SSH with GitHub
- Push first commit
- Create ADR-001
- Write Architecture Blueprint
- Design FlowForge modules
- Design Workflow Engine
- Begin Domain Modeling

---

# Personal Notes

Today's biggest learning:

Git is not GitHub.

A commit is not a save.

SSH is based on asymmetric cryptography.

Architecture decisions should be documented before coding.
