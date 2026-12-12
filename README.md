# VX Client — public APK builds

This repository only holds the GitHub Actions workflow used to build and
publish the **VX Client** Android APK. The game source code is kept in a
private repository and is checked out by the workflow with a read-only
deploy key.

- Source: private (`venomxtreme-cs/source-engine-advanced`)
- Builds: free GitHub Actions minutes (public repository)
- Output: a signed universal APK attached to the latest release

Run a build from **Actions → Build VX Client → Run workflow**.
