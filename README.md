# Sterling V2 — dormant recovery archive

Owner instruction: suspend all V2 development and use. This archive is a recovery reference, not a release, build, or integration branch. Its tree intentionally contains no executable code or workflows. All 22 captured branch histories are parents or ancestors of this commit; exact identities and the ten draft PRs are recorded in archive-manifest.json. The original source remains in Git history and original branch refs. No secrets or runtime data were copied.

To restore later, unarchive the repository if required, inspect archive-manifest.json, create a branch at the desired recorded SHA, and independently validate before any integration. Do not merge this manifest-only archive into main. Reopen a historical PR only after verifying head/base identity. No live or production authority is implied.

Earlier pruned historical refs may exist in the previously generated encrypted recovery bundle; this manifest captures current remote refs only.
