# sys-scripts

macOS system maintenance scripts.

## Scripts

### `compact_transcripts.py`
Lossy compaction of Claude Code JSONL transcript files to reclaim disk space.

**Policy:**
- Per project dir under `~/.claude/projects/`: keep the 2 most recently modified transcripts intact.
- Skip files < 100 KB or modified within the last hour (active sessions).
- **Level A** (≥ 11 assistant turns): keep human-user lines + first/last 5 assistant turns; drop everything else.
- **Level B** (< 11 assistant turns): keep all human-user + all assistant lines; drop only `progress` and `tool_result` lines.
- Atomic: renames original to `.bak` before writing, deletes `.bak` on success.

```bash
# Preview what would be compacted (no changes made)
uv run python compact_transcripts.py --dry-run

# Execute compaction
uv run python compact_transcripts.py --execute

# Target a different base directory
uv run python compact_transcripts.py --execute --base /path/to/projects
```

**Typical result:** ~50% reduction across all transcripts; individual large files can reach 98%+ reduction.

---

### `disk_report.sh`
Quick macOS disk status: free space, local TM snapshots, key cache sizes (uv, npm, pre-commit, podman VM disk,
Chrome + DevTools MCP profile, CoreSimulator, Xcode DerivedData/DeviceSupport, DriveFS, ~/Documents/GitHub), and simulator
runtime images. Missing paths are skipped without aborting the report.

```bash
bash disk_report.sh
```

---

### `cleanup_snapshots.sh`
Delete all safe local Time Machine snapshots (skips `com.apple.os.update-*`).
APFS copy-on-write pins deleted bytes in snapshots — deletions don't reflect in `df` until snapshots are removed.

```bash
bash cleanup_snapshots.sh
```

---

### `disk_map.py`
Read-only map of what is using space. `scan` exports the Data volume with `ncdu` (compressed) to
`~/.local/share/disk-scans/`, outside this repo because scans list file and folder names. `report` builds a
tree of directories of 1 GB or more, with a verdict (keep, regenerable, stale, unknown) and evidence for each
entry. It never deletes anything. Requires `ncdu` and `zstd`.
It runs git read-only with repo-configured commands disabled. A repo whose git config sets a filter other
than stock git-lfs is reported as "unknown" instead of being checked.

```bash
uv run python disk_map.py scan
uv run python disk_map.py report --min-gib 1
```

---

### `eject_disk_images.sh`
Force-detach attached disk images (stale `.dmg` mounts, leftover iOS Simulator
runtime/volume images) with `hdiutil detach -force`. SIP-protected system
cryptexes (Metal toolchain, `/System/Cryptexes`) are detected and skipped —
they're held by `cryptexd`, return "Resource busy", and reattach on demand.
Dry-run by default.

```bash
bash eject_disk_images.sh              # preview (dry-run)
bash eject_disk_images.sh --execute    # detach
```

## Background: APFS snapshot pinning

On macOS, `df` free space does not immediately reflect deletions because local Time Machine snapshots pin the blocks (APFS is copy-on-write). After bulk deletions, run `cleanup_snapshots.sh` to realize the reclaim. `com.apple.os.update-*` snapshots are system-owned and must not be deleted.

## Background: uv cache hardlinks

uv's cache (`uv cache dir`; this machine also writes `~/.cache/uv`) hardlinks wheel content into `.venv` directories. `du` double-counts the bytes. Running `uv cache prune` removes unused entries; bytes still hardlinked into active venvs only free when those venvs are removed.
