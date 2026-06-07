# Graphite Engine

Graphite is a distributed version control system (DVCS) built from scratch in C++. It is designed to provide Git-like functionality while serving as a deep exploration of version control internals, object storage, commit graphs, hashing, branching, and repository management.

The Graphite Engine is the core component responsible for tracking file changes, storing repository history, managing branches, and synchronizing repositories.

---

## Features

### Repository Management

- Initialize repositories
- Track project files
- Maintain repository metadata
- Manage repository state

### Version Control

- Stage files and directories
- Create commits
- Browse commit history
- Restore previous versions

### Branching

- Create branches
- Switch branches
- Merge branches
- Maintain commit DAGs

### Storage Engine

- Content-addressable object storage
- SHA-256 based object identification
- Efficient object retrieval
- Repository integrity validation

### Future Features

- Remote repositories
- Push and pull operations
- Fetch and clone support
- Pack files
- Rebase
- Cherry-pick
- Stash
- Tags
- Partial clones
- Large file support

---

## Example Commands

```bash
graphite init
graphite status

graphite add .
graphite add src/main.cpp

graphite commit -m "Initial commit"

graphite log

graphite branch feature-auth
graphite checkout feature-auth

graphite merge feature-auth
```

---

## Architecture

Graphite follows a content-addressable storage model similar to modern distributed version control systems.

### Repository Structure

```text
.graphite
├── HEAD
├── config
├── description
├── gk
│   └── config
├── hooks
│   ├── applypatch-msg.sample
│   ├── commit-msg.sample
│   ├── fsmonitor-watchman.sample
│   ├── post-update.sample
│   ├── pre-applypatch.sample
│   ├── pre-commit.sample
│   ├── pre-merge-commit.sample
│   ├── pre-push.sample
│   ├── pre-rebase.sample
│   ├── pre-receive.sample
│   ├── prepare-commit-msg.sample
│   ├── push-to-checkout.sample
│   ├── sendemail-validate.sample
│   └── update.sample
├── index
├── info
│   └── exclude
├── logs
│   ├── HEAD
│   └── refs
│       ├── heads
│       │   └── master
│       └── remotes
│           └── origin
│               └── HEAD
├── objects
│   ├── info
│   └── pack
│       ├── pack-f37170f4689ef9b5b0b0e4e4ad1092fb47bba623.idx
│       ├── pack-f37170f4689ef9b5b0b0e4e4ad1092fb47bba623.pack
│       └── pack-f37170f4689ef9b5b0b0e4e4ad1092fb47bba623.rev
├── packed-refs
└── refs
    ├── heads
    │   └── master
    ├── remotes
    │   └── origin
    │       └── HEAD
    └── tags

```

### Object Types

#### Blob

Represents file contents.

```text
hello world
```

#### Tree

Represents directory structures.

```text
src/
 ├── main.cpp
 └── utils.cpp
```

#### Commit

Represents a repository snapshot.

```text
Author
Timestamp
Message
Parent Commit
Tree Reference
```

---

## Commit Graph

Graphite stores history as a Directed Acyclic Graph (DAG).

```text
A → B → C → D
```

Branching creates diverging histories:

```text
A → B → C
     \
      D → E
```

---

## Storage Strategy

Objects are stored using SHA-256 hashes.

Example:

```text
Content:
Hello World
```

```text
Hash:
a591a6d40bf420404...
```

Stored as:

```text
.graphite/objects/a5/91a6d40bf420404...
```

This provides:

- Deduplication
- Integrity verification
- Efficient lookup

---

## Tech Stack

### Core Engine

- C++20
- STL
- Filesystem Library

### Build System

- CMake

### Testing

- Google Test (planned)

---

## Project Goals

The primary goal of Graphite is to understand and implement the fundamental concepts behind modern version control systems, including:

- Content-addressable storage
- Commit graph management
- Branching and merging
- Repository synchronization
- Distributed version control architecture

Rather than being a Git replacement, Graphite is an educational and engineering-focused project aimed at exploring how version control systems work internally.

---

## Roadmap

### Phase 1

- [ ] graphite init
- [ ] graphite status
- [ ] graphite add
- [ ] graphite commit
- [ ] graphite log

### Phase 2

- [ ] graphite branch
- [ ] graphite checkout
- [ ] graphite merge

### Phase 3

- [ ] graphite remote
- [ ] graphite push
- [ ] graphite pull
- [ ] graphite fetch

### Phase 4

- [ ] Pack files
- [ ] Diff engine
- [ ] Tags
- [ ] Rebase
- [ ] Cherry-pick

---

## License

This project is currently under active development.
