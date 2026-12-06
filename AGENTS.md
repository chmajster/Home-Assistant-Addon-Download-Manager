# Repository release instructions

- Before handing off any completed code change, bug fix, or user-facing behavior change, increment the add-on patch version.
- Keep the version identical in `youtube_downloader/config.yaml`, `youtube_downloader/Dockerfile`, and the newest heading in `youtube_downloader/CHANGELOG.md`.
- Add a concise Polish changelog entry describing every change included in the new version. Never bump the version without documenting the actual changes.
- Prefer `youtube_downloader/scripts/bump_version.py` when it can complete successfully; otherwise update all three canonical version sources and verify their consistency manually.
- Run relevant tests after the version and changelog update.
- After a completed change passes its relevant checks, immediately create a focused Git commit containing only the files belonging to that change.
- Use a concise commit message that clearly describes the implemented behavior or fix. Do not include unrelated user changes in the commit.

## LIVE recording finalization invariants

- LIVE process supervision and result validation belong in `youtube_downloader/app/services/job_manager.py`; persisted transitions are enforced by `process_job_manager.py` and `job_state.py`. Reuse these paths instead of adding a second queue or finalizer.
- `downloading -> finalizing -> completed|error|interrupted` is the finalization lifecycle. A `100%` line for one stream, a missing trailing fragment, and `Deleting original file` do not independently mean the recording is complete. `Merging formats into` and an FFmpeg child process are finalization signals.
- `finalizing` is non-cancellable: freeze elapsed time, keep its queue slot, and do not expose stop/delete/retry actions. Watchdog thresholds (180 s without progress, 300 s end check, 900 s finalization diagnostic by default) log state; a timeout alone must not kill active FFmpeg.
- Complete only after checking a managed output owned by this run, stable nonzero file stats, and `ffprobe` audio/video streams. Check duration when available. Exclude `.part`, `.ytdl`, and yt-dlp `fNNN` source fragments. `--no-overwrites` protects earlier recordings. Valid output sets `completed`, 100% and no error; recoverable fragment/network/process messages use `warning_message` and the localized completion-with-warning label. Never auto-retry a LIVE finalization failure or a completed recording.
- On restart, retain persisted `finalizing` jobs and candidate paths. Monitor FFmpeg until it exits, validate a stable output, then complete; otherwise mark interrupted and preserve partial files. Do not auto-retry a successfully completed LIVE recording.
- Add LIVE regressions to `youtube_downloader/tests/test_app.py` and state transition coverage to `test_hardening.py`. Document behavior in `youtube_downloader/DOCS.md`, bump the synchronized patch version and changelog, run relevant tests after the bump, and commit only files for the change.
