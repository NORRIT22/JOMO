# Development status

Last updated: 18 December 2026

FreeCall is in early development. The items below distinguish what has been checked locally from what is still pending.

## Completed in the local integration workspace

- A copy of the FreeCall 0.2.0 source was prepared for integration.
- Freefall Rust and Python components were vendored into the local integration workspace.
- A Tauri Rust bridge was added for starting tasks, stopping tasks, and returning consent decisions.
- The bridge emits task log, consent request, and task-finished events.
- The Stage 1 backend passed a local `cargo check`.
- The cancellation path in the vendored runner checks the cancellation flag and releases input after the wait loop.

## Prepared, not yet validated

- The Stage 2 PowerShell script adds the task execution panel, session log, consent dialog, and frontend event listeners.
- The same script repairs identified text-encoding issues and adds cancellation checks around brain startup and the first screen capture.
- The script still needs to be run on the developer's Windows machine.
- A successful frontend build and Tauri check after Stage 2 have not yet been reported.

## Remaining work

1. Run Stage 2 and inspect its build output.
2. Open the Tauri app and test a harmless dry-run.
3. Verify that declining consent shares no screen context with the task runner.
4. Verify that an approved session can be stopped and that input is released.
5. Test session completion, timeout, and brain startup failure.
6. Bundle the Freefall executable, Python runtime, and required packages with FreeCall.
7. Test the packaged application on a clean Windows installation.
8. Prepare release documentation and a reproducible installer.

## Repository sync note

This repository currently contains the FreeCall project page and documentation. The complete Tauri desktop source remains in the local integration workspace and has not yet been committed here. Do not treat this repository as a complete buildable desktop application until that source is synchronized and verified.
