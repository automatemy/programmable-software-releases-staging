# Programmable staging releases

Test builds of Programmable, for checking a release before it goes to everyone. Not for everyday use: download
Programmable from https://programmable.software instead.

A staging copy of the app reads updates only from this repository, and accepts only builds marked for staging. A
normal copy of Programmable never reads from here. Each build is signed with Programmable's Apple Developer ID and
notarized by Apple, with its signed log (`release-log.jsonl`) and file list (`release-manifest.json`) beside it.

This repository holds release files only. It has no source code.
