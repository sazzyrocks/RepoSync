# RepoSync (MiniDrop) 📦
### A Multithreaded Client-Server & Single-User Remote Repository System in C (C11)

RepoSync (MiniDrop) is an operating-systems-level directory synchronization system built in C for Linux. It combines an autonomous real-time synchronization engine, a Git-like CLI, an embedded web dashboard with a live status card, and a traditional multi-client TCP socket daemon.

---

## 1. Codebase Architecture: Starting from `app/main.c`

The execution begins at `app/main.c` and flows through the modular system components:

```
                          ┌─────────────────────────┐
                          │       app/main.c        │
                          │ (Central Command Router)│
                          └────────────┬────────────┘
                                       │
         ┌─────────────────────────────┼─────────────────────────────┐
         ▼                             ▼                             ▼
   [CLI Commands]             [Background Auto-Sync]         [Embedded Web Server]
 (status, push, pull)       (repo_engine_start_autosync)       (http_server_run)
         │                             │                             │
         └─────────────────────────────┼─────────────────────────────┘
                                       ▼
                       ┌───────────────────────────────┐
                       │      common/repo_engine.c     │
                       │   (Coordinator & Diff Engine) │
                       └───────────────┬───────────────┘
                                       │
     ┌──────────────────┬──────────────┴─────┬──────────────────┐
     ▼                  ▼                    ▼                  ▼
common/metadata.c  common/checksum.c  common/protocol.c  common/logger.c
(Tree Diff Scan)   (SHA-256 Digest)   (32-Byte Framing)  (Thread-Safe Log)
     │                  │                    │
     ▼                  ▼                    ▼
[Local Workspace] ──> [Staging .tmp] ──> [Atomic rename()] ──> [Remote Storage]
```

---

### Component Breakdown

#### 1. `app/main.c` (Central Command Router & Switchboard)
- **Role**: The main entry point for the unified binary (`./bin/minidrop`).
- **What it does**:
  - Parses command-line inputs (`web`, `status`, `push`, `pull`, `prune`, `help`) and configuration flags (`--local`, `--remote`, `--port`).
  - Sets up signal handlers (`SIGINT`, `SIGTERM`) via `handle_sig()` for clean resource deallocation and ignores `SIGPIPE` to protect against sudden socket dropouts.
  - Initializes the shared logger (`logger_init()`) and repository engine (`repo_engine_init()`).
  - Routes execution:
    - `status` $\to$ calls `repo_engine_get_status()` to display modified/added/deleted files.
    - `push` $\to$ calls `repo_engine_push()` to stream local changes to the remote repository.
    - `pull` $\to$ calls `repo_engine_pull()` to download remote updates into the workspace.
    - `prune` $\to$ calls `repo_engine_prune()` to delete orphan files from the remote.
    - `web` $\to$ kicks off `repo_engine_start_autosync()` and starts `http_server_run()`.

#### 2. `bin/` & `build/` (Compilation Products)
- **`build/` (Intermediate Object Files)**: Holds individual `.o` binary objects (`build/app/main.o`, `build/common/checksum.o`, etc.) compiled via `gcc -c`. Enables fast incremental compilation so only modified files recompile.
- **`bin/` (Executable Binaries)**: Contains final linked machine-code executables:
  - `minidrop`: Unified CLI and web engine.
  - `minidrop-server`: Central multi-threaded daemon.
  - `minidrop-client`: Inotify-based continuous synchronizer.
  - `test_protocol`, `test_checksum`, `test_queue`: Unit test suites.

#### 3. `common/` (The Core Engine & Shared Libraries)
Shared between the client, server, and CLI tools:
- **`repo_engine.c` / `repo_engine.h`**: Orchestrates push, pull, and prune operations. Drives the autonomous auto-sync thread (polling every 1 second) and appends sync events to `.history.log`.
- **`metadata.c` / `metadata.h`**: Uses POSIX `opendir()`, `readdir()`, and `lstat()` to build directory manifests (`sync_manifest_t`). Calculates differential state (`repo_compute_diff()`) into `REPO_STATE_SYNCED`, `REPO_STATE_NEEDS_PUSH`, or `REPO_STATE_NEEDS_PULL`, and sanitizes paths against `../` directory traversal attacks.
- **`protocol.c` / `protocol.h`**: Implements the custom 32-byte packed binary framing protocol (`minidrop_header_t`). Manages Big-Endian network byte order conversion (`htons`, `htonl`, `ntohs`, `ntohl`) and stream-safe loop transfers (`minidrop_send_all()`, `minidrop_recv_all()`).
- **`checksum.c` / `checksum.h`**: Computes streaming cryptographic SHA-256 hashes using OpenSSL EVP APIs (`EVP_DigestInit_ex`, `EVP_DigestUpdate`, `EVP_DigestFinal_ex`) in 64 KB chunks.
- **`logger.c` / `logger.h`**: Mutex-protected (`pthread_mutex_t`) colored console logging (ANSI TTY) and microsecond-precision file log redirection.

#### 4. `server/` (Network Daemon, Storage Engine & Web Service)
The server subsystem receives files, isolates clients, writes atomically, and serves the Web UI:
- **`server/main.c`**: Entry point for the standalone `./bin/minidrop-server` daemon. Parses `--port`, `--storage`, `--token`, and `--verbose`, sets up `sigaction` signal traps for graceful teardown, and passes control to the network listener.
- **`server/server.c` & `server.h` (Master Listener)**: Creates a passive TCP socket (`AF_INET`, `SOCK_STREAM`), applies `SO_REUSEADDR` to eliminate port-binding stalls on restart, and runs a `poll()` loop with 500 ms timeouts on `accept()` to gracefully respond to `SIGINT`/`SIGTERM`.
- **`server/connection.c` & `connection.h` (Thread-per-Client Concurrency)**: For each accepted connection, spawns a dedicated worker thread (`pthread_create`) and detaches it (`pthread_detach`). Handles authentication handshakes (`MSG_AUTH_REQUEST`), replies with status codes, maintains session timeouts, and processes keepalive pings.
- **`server/storage.c` & `storage.h` (Atomic Staging & Security Jail)**:
  - **Path Sanitization**: Restricts all client operations within sandboxed directories (`./storage/clients/<client_id>/` or `./storage/repo/`), neutralizing path-traversal attacks (`../../etc/passwd`).
  - **Crash-Proof Atomic Staging**: Writes incoming byte streams into hidden temporary files (`.<filename>.tmp.<req_id>`). When transfer finishes, verifies the SHA-256 digest and performs an atomic POSIX `rename()` into the final destination, guaranteeing zero file corruption during power cuts or disconnects.
- **`server/receiver.c` & `receiver.h` (Protocol Dispatcher)**: Decodes 32-byte binary protocol headers and routes actions:
  - `MSG_FILE_TRANSFER_START` $\to$ Initializes staging target file.
  - `MSG_FILE_TRANSFER_CHUNK` $\to$ Writes raw byte buffer to staging file.
  - `MSG_FILE_TRANSFER_END` $\to$ Verifies hash and commits atomically.
  - `MSG_FILE_DELETE` $\to$ Unlinks target file (`unlink()`).
  - `MSG_FILE_RENAME` $\to$ Renames file within sandbox.
  - `MSG_DIRECTORY_CREATE` / `DELETE` $\to$ Creates (`mkdir -p`) or deletes directory hierarchies.
- **`server/http_server.c` & `http_server.h` (Embedded HTTP/REST & Web UI)**:
  - Embedded C web server running without external runtimes (zero Python/Node.js).
  - Serves single-page HTML5/CSS3/JavaScript dashboard (`GET /`).
  - Serves REST endpoints: `/api/status` (live JSON diff), `/api/history` (commit logs), `/api/file` (modal code inspector), and `/api/download` (octet-stream file download).

#### 5. `client/` (Inotify Background Synchronizer)
The client subsystem is an autonomous, multi-threaded directory synchronizer following the **Producer-Consumer** pattern:

```
[Local Watched Directory]
           │
           │ (Kernel Inotify Events: IN_CREATE, IN_CLOSE_WRITE, IN_DELETE, IN_MOVED_*)
           ▼
┌─────────────────────────────────────────────────────────────┐
│ 1. client/watcher.c (Watcher Producer Thread)               │
│    - Linux inotify_init1() & recursive inotify_add_watch() │
│    - Normalizes events into sync_event_t                    │
└──────────────────────────────┬──────────────────────────────┘
                               │ (Thread-Safe Push)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 2. client/queue.c (Thread-Safe Bounded Event Queue)         │
│    - Circular buffer (capacity: 512 events)                 │
│    - pthread_mutex_t (Mutual exclusion lock)               │
│    - pthread_cond_t cond_not_empty (Sleeps when idle)       │
│    - pthread_cond_t cond_not_full (Prevents queue overflow) │
└──────────────────────────────┬──────────────────────────────┘
                               │ (Thread-Safe Pop)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 3. client/sync_engine.c (Sync Coordinator & Worker Thread)  │
│    - Runs initial directory sync on startup                 │
│    - Worker thread dequeues events continuously             │
└──────────────────────────────┬──────────────────────────────┘
                               │ (Executes Transfer)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 4. client/transfer.c (Chunked File Streaming Engine)        │
│    - Reads files in 64 KB chunks                            │
│    - OpenSSL SHA-256 digest computed on the fly             │
│    - Sends MSG_FILE_TRANSFER_START -> CHUNKS -> END         │
└──────────────────────────────┬──────────────────────────────┘
                               │ (TCP Socket Send)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│ 5. client/client.c (Network Socket & Handshake)             │
│    - TCP connection bootstrap to server IP:port             │
│    - MSG_AUTH_REQUEST authentication token handshake        │
│    - MSG_PING / MSG_PONG keepalive management               │
└─────────────────────────────────────────────────────────────┘
```

- **`client/main.c`**: Entry point for the standalone `./bin/minidrop-client` binary. Parses flags (`--server`, `--port`, `--client-id`, `--directory`, `--token`, `--verbose`), masks `SIGPIPE`, registers `SIGINT`/`SIGTERM` handlers, and launches the synchronizer.
- **`client/watcher.c` & `watcher.h` (The Producer)**: Hooks into the Linux kernel via `inotify`. Recursively watches directory trees and detects file creation (`IN_CREATE`), modification (`IN_CLOSE_WRITE`), deletions (`IN_DELETE`), and rename operations via cookie correlation (`IN_MOVED_FROM` / `IN_MOVED_TO`). Translates kernel structures into normalized `sync_event_t` objects and pushes them into the event queue.
- **`client/queue.c` & `queue.h` (Bounded Circular Queue)**: Provides the thread-safe bridge between the watcher thread and the sync worker thread. Protected by:
  - `pthread_mutex_t`: Ensures only one thread accesses the circular buffer at a time.
  - `pthread_cond_t cond_not_empty`: Puts worker thread to sleep when no events exist (0% CPU idle).
  - `pthread_cond_t cond_not_full`: Blocks watcher if queue reaches capacity (512 items) to prevent memory exhaustion under burst workloads.
- **`client/sync_engine.c` & `sync_engine.h` (Worker Coordinator)**: Performs an initial directory crawl on startup to sync changes that occurred while offline. Runs the background consumer thread that continuously pops events from `queue.c` and calls `transfer.c`.
- **`client/transfer.c` & `transfer.h` (Chunked Streaming Engine)**: Avoids reading entire files into RAM. Reads in 64 KB buffers, updates the OpenSSL SHA-256 digest incrementally, and frames them as `MSG_FILE_TRANSFER_CHUNK` packets, followed by `MSG_FILE_TRANSFER_END` with the expected 64-char hash.
- **`client/client.c` & `client.h` (Socket & Handshake)**: Manages TCP socket lifecycle: connects to remote daemon, sends authorization token, and handles keepalive ping/pong frames.

#### 6. Support Folders
- **`workspace/`**: The local workspace monitored by RepoSync.
- **`storage/`**: Server-side storage holding repositories (`./storage/repo/`) and client sandboxes (`./storage/clients/`).
- **`config/`**: Server configuration parameters (`server.conf`).
- **`logs/`**: Persistent logs.
- **`scripts/`**: Convenience shell scripts (`start_repo_ui.sh`, `start_server.sh`, `start_client.sh`, `setup.sh`).
- **`tests/`**: Unit test suites (`test_protocol.c`, `test_checksum.c`, `test_queue.c`) and end-to-end bash test harness (`integration_test.sh`).

---

## 2. End-to-End System Workflow

Here is how a file change travels through the system from start to finish:

```
[User Saves File]
       │
       ▼
 1. Detection
    ├── Web/CLI Mode: repo_engine_start_autosync() polls repo_compute_diff()
    └── Daemon Mode:  inotify_read() catches IN_CLOSE_WRITE in watcher.c
       │
       ▼
 2. Manifest & Diff Evaluation (common/metadata.c)
    ├── Local & remote directory trees scanned via opendir() / readdir() / lstat()
    ├── SHA-256 hashes compared
    └── Differential categorized: REPO_STATE_NEEDS_PUSH
       │
       ▼
 3. Chunked Streaming & Hashing (common/repo_engine.c / client/transfer.c)
    ├── Source file read in 64 KB buffers
    └── OpenSSL EVP_DigestUpdate() computes incremental SHA-256 hash
       │
       ▼
 4. Safe Staging on Storage (server/storage.c / common/repo_engine.c)
    ├── Written to hidden temporary file: .<filename>.tmp.<req_id>
    └── Checksum computed on received data
       │
       ▼
 5. Verification & Atomic Commit
    ├── IF Checksums Match:
    │     POSIX rename(".<file>.tmp.<req_id>", "final_file")  <-- Atomic replace
    │     Event logged into .history.log
    └── IF Checksums Mismatch:
          unlink(".<file>.tmp.<req_id>") and error reported
       │
       ▼
 6. UI Update
    ├── Web Dashboard fetches /api/status
    └── Status transitions to [✓ REPOSITORY SYNCED]
```

---

## 3. How to Run the Project

RepoSync requires a Linux environment (Ubuntu 22.04/24.04 or **WSL 2** on Windows).

### Build Prerequisites
Ensure `gcc`, `make`, and `libssl-dev` are installed:
```bash
sudo apt update && sudo apt install -y build-essential libssl-dev
```

Compile all executables and run unit tests:
```bash
make clean && make all
```

---

### Execution Method 1: Web Dashboard & Autonomous Auto-Sync (Recommended)

Starts the embedded C HTTP server and the real-time background synchronization daemon:

```bash
# Using the convenience script:
./scripts/start_repo_ui.sh

# Or running the binary directly:
./bin/minidrop web --port 8080 --local ./workspace --remote ./storage/repo
```

> **Open in your browser:** [http://localhost:8080](http://localhost:8080)
>
> - **Live Hero Card**: Automatically shifts states between **`[✓ Repository Synced]`**, **`[⏳ Syncing...]`**, and **`[⚠ Offline]`**.
> - **Auto-Sync Engine**: Any file created or modified in `./workspace/` is automatically detected, verified, and replicated to `./storage/repo/` in real time.
> - **Interactive Explorer**: View local and remote file trees, inspect file sizes and SHA-256 hashes, view file contents in a modal, or download copies directly.

---

### Execution Method 2: Git-like Terminal CLI Commands

Run commands on demand directly from your terminal:

```bash
# 1. Check synchronization status and pending file diffs
./bin/minidrop status

# 2. Push all local workspace changes to the remote repository
./bin/minidrop push

# 3. Pull all updates from the remote repository down to the local workspace
./bin/minidrop pull

# 4. Prune files from the remote repository that were deleted locally
./bin/minidrop prune

# 5. Display CLI help and flag reference
./bin/minidrop help
```

---

### Execution Method 3: Classical Multi-Client Daemon (TCP Sockets)

For multi-client directory synchronization across machines or processes:

#### Step 1: Start Central Master Server
```bash
./scripts/start_server.sh
# Or directly:
./bin/minidrop-server --port 8080 --storage ./storage/clients --token minidrop_secret_key --verbose
```

#### Step 2: Start Inotify Client (in a separate terminal)
```bash
./scripts/start_client.sh
# Or directly:
./bin/minidrop-client --server 127.0.0.1 --port 8080 --client-id client01 --directory ./sync_folder --token minidrop_secret_key --verbose
```

Any files placed into `./sync_folder` will be automatically detected by `inotify` and synced to `./storage/clients/client01/` over TCP.

---

### Execution Method 4: Automated Testing

```bash
# 1. Run C Unit Tests (Protocol, SHA-256 Checksum, Multithreaded Queue)
make test

# 2. Run End-to-End Integration Test Harness
./tests/integration_test.sh
```

---

## 4. Running from Windows (PowerShell via WSL)

If you are using Windows, you can execute all commands through WSL:

```powershell
# Start Web Dashboard
wsl -d Ubuntu bash -c "cd /mnt/e/RepoSync && ./scripts/start_repo_ui.sh"

# Run CLI Status
wsl -d Ubuntu bash -c "cd /mnt/e/RepoSync && ./bin/minidrop status"

# Run CLI Push
wsl -d Ubuntu bash -c "cd /mnt/e/RepoSync && ./bin/minidrop push"
```
