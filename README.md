# baidu-netdisk-sync

Self-hosted, open-source sync tool to incrementally mirror files from Baidu Netdisk to local storage.

## Goals
- Replace paid cloud sync/backup tools with a lightweight, self-hosted alternative.
- Incremental sync based on remote file metadata (`fs_id`, `md5`, `mtime`, size).
- Resumable, chunked downloads with retry and rate-limit backoff.
- Pluggable storage/provider abstraction so additional sources (e.g. WebDAV, other cloud drives) can be added later.

## Planned Architecture
See [docs/architecture.md](docs/architecture.md).

## Roadmap
- [ ] Decide implementation language & runtime (Go / Rust / Python)
- [ ] Auth & token management (OAuth2 / local encrypted token store)
- [ ] Remote directory indexer & local SQLite state tracker
- [ ] Chunked, resumable downloader with concurrency & retry limits
- [ ] Incremental sync engine (`pull`, `--dry-run`, ignore patterns)
- [ ] Scheduling (cron / daemon mode) & Docker packaging
- [ ] Optional lightweight Web UI

## Getting Started (Local Development)
This repository is initialized without a remote. To connect it to a Git remote later:

```bash
git remote add origin <your-repo-url>
git push -u origin main
```

## License
MIT (feel free to change before publishing).
