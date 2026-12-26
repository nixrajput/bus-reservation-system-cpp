# AI agent guidelines

## Project

**bus-reservation-system-cpp**: a console app in C++ for booking bus tickets, built to practise classes and file handling.

This is an old project. Keep it working and safe. Do not modernize or restructure it unless the owner asks.

## Checks

Run these commands before you call a change done. The job `build` in `ci.yml` runs the same steps on Linux, after a secret scan of the whole history.

```bash
cmake -B build
cmake --build build
ctest --test-dir build --output-on-failure
```

The only test is `test/smoke.sh`. It drives the app with scripted input and needs `python3` and `timeout`. When you change a prompt or a menu, change the script too.

## Good to know

- Compile only `src/main.cpp`. It includes `Bus.cpp` and `Reservation.cpp`.
- The app reads and writes `../data/`, relative to the folder that you start it from.
- The app writes its objects to the data files byte by byte. If you change a field of `Bus` or `Reservation`, old files no longer load. Convert them on start, as the app does for tickets from 1.1.x.
- `VERSION` holds the version, and CMake reads it. A PR that changes the app or its README must raise it and add an entry to `CHANGELOG.md`. CI fails without the higher version.
- A merge into `master` that raises `VERSION` creates the tag and the GitHub release.
- The project uses only the C++ standard library, so CI has no vulnerability scan.

## CI

- Pin each action to a full commit SHA, with the version in a comment.
- Give each workflow `permissions` and a `concurrency` group. Give each job `timeout-minutes`.
- Set `persist-credentials: false` on each checkout, unless a later step pushes.
- Never use `pull_request_target`.
- When you add a package manager, add an entry to `.github/dependabot.yml`.

## Conventions

- Write Conventional Commits. Use the imperative, at most 50 characters and no trailing period. `.gitmessage` has the format.
- `master` changes only through a squash-merged PR. The PR title becomes the commit message.
- Write one line per paragraph and per list item in Markdown. Never wrap a paragraph at a fixed column.
- Never use an em dash. Use a hyphen or two sentences.
- Write comments that explain why, not what.
