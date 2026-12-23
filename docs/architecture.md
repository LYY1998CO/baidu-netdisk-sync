# Architecture Draft — baidu-netdisk-sync

## Overview
A one-way (remote -> local) incremental sync engine designed for reliability under rate limits and intermittent connections.

## Core Modules
1. **Auth Layer (`auth`)**
   - Manages OAuth2 credentials / refresh tokens.
   - Never logs secrets; stores tokens locally with restricted file permissions (`0600`).
2. **Provider Interface (`provider`)**
   - Abstracts `List(path, cursor)`, `Stat(path)`, and `Download(fileRef, offset, writer)`.
   - Initial adapter: Baidu Netdisk API.
3. **State Store (`state`)**
   - Local SQLite database tracking remote `fs_id`, `path`, `size`, `md5`, `server_mtime`, `local_path`, and `sync_status`.
   - Enables fast incremental diffs and resumable downloads.
4. **Transfer Engine (`transfer`)**
   - Bounded worker pool with configurable concurrency.
   - Writes to temporary `*.part` files and atomically renames on completion + checksum verification.
   - Exponential backoff on HTTP `429` / `5xx` and transient network errors.
5. **Sync Planner (`sync`)**
   - Compares remote snapshot with local state to produce a plan: `DOWNLOAD`, `UPDATE`, `SKIP`, `DELETE` (opt-in only).
   - Supports `--dry-run` and glob-based include/exclude filters.
6. **CLI / Daemon (`cmd`)**
   - Single-shot `sync` command for cron, plus optional daemon mode with periodic polling.

## Open Decisions
- Implementation language (Go vs. Rust vs. Python)
- Official Open Platform API vs. alternative adapter boundaries
- Conflict / deletion policy (never delete local by default vs. mirror with trash folder)
