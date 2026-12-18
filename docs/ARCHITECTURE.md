# Architecture notes

## Current shape

FreeCall is being developed as a Windows desktop application with four main parts:

1. **Tauri shell** — owns the desktop window and exposes native commands to the frontend.
2. **React interface** — collects a task request, shows session status and logs, and presents consent requests.
3. **Rust engine bridge** — manages the task lifecycle, consent hand-off, and cooperative cancellation.
4. **Freefall engine** — provides the computer-use runner and the local Python brain service.

## Frontend-to-backend contract

The current integration defines these Tauri commands:

- `freecall_start_task` — start a task with its text and duration.
- `freecall_stop_task` — request cancellation of the active task.
- `freecall_respond_consent` — accept or reject a pending consent request.

The bridge emits these events:

- `freecall:engine-log`
- `freecall:consent-request`
- `freecall:engine-finished`

These command and event names describe the current local integration work. They should be kept consistent when the desktop source is synchronized into this repository.

## Consent and cancellation

The engine bridge stores pending consent requests and waits for a UI decision. A rejected or cancelled consent request must not proceed to the protected screen-context step.

Task cancellation is cooperative. The frontend requests a stop; the bridge sets a cancellation flag; the runner checks that flag and releases input after leaving its wait loop. Additional end-to-end testing is required to confirm behavior across every startup and execution state.

## Runtime packaging

The local integration currently locates the Freefall runtime from the working project or an existing Freefall installation. The standalone FreeCall bundle is not finished. Packaging must include the required Windows executable, Python runtime, Freefall package files, and other runtime dependencies. A clean-machine installation test is required before claiming the application is self-contained.

## Upstream dependency

Freefall is maintained separately at https://github.com/walidboulanouar/freefall. Keep upstream changes isolated and retain its license and notices when vendoring its source. FreeCall's own license still needs to be decided.
