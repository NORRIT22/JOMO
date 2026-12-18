# FREECALL

**A local-first desktop assistant built around explicit permission and user control.**

FreeCall is an experimental Windows desktop assistant for guided computer tasks. Its design is deliberately simple: describe a task, review what the assistant is asking to access, approve or reject the request, watch the session, and stop it whenever needed.

The project is inspired by the open-source [Freefall](https://github.com/walidboulanouar/freefall) computer-use engine and is being developed with a Tauri desktop shell, a React interface, and a Rust integration layer.

> **Development status:** FreeCall is not a release-ready application yet. This repository has been repurposed from the earlier JOMO AI project. The previous JOMO version is preserved in the `archive/jomo-ai-2026-12-18` branch.

## Design principles

- **Permission first:** screen context must not be shared with the engine until the user approves the request.
- **Visible sessions:** task state, consent requests, and engine logs belong in the interface.
- **User-controlled cancellation:** stopping a task signals the running session to cancel cooperatively and release input.
- **Local-first architecture:** the desktop bridge starts and communicates with a local Freefall brain service. This does not yet mean every future model or integration will be fully offline.
- **Honest status:** experimental, incomplete, or unverified functionality is identified as such.

## Current implementation status

The current working integration on the developer's Windows machine has reached these milestones:

| Area | Status |
| --- | --- |
| Tauri / React application shell | Existing FreeCall 0.2.0 base |
| Vendored Freefall Rust and Python components | Integrated in the local working copy |
| Rust engine bridge and task lifecycle commands | Stage 1 backend integration; local `cargo check` passed |
| Task execution panel and consent dialog | Stage 2 script prepared; local application build still pending user validation |
| Cooperative cancellation and input release | Present in the integration path; end-to-end testing pending |
| Bundled Freefall runtime and standalone installer | Not completed |
| Public release | Not available |

**Important:** the full Tauri desktop source has not yet been committed to this GitHub repository. At present, this repository contains the FreeCall project page and technical documentation. The validated desktop source must be synchronized from the local integration project before this repository can serve as the complete buildable application repository.

## Architecture

- **Desktop shell:** Tauri
- **Interface:** React and TypeScript
- **Integration layer:** Rust
- **Computer-use engine:** [Freefall](https://github.com/walidboulanouar/freefall), vendored in the local integration workspace
- **Local brain:** the Python runtime supplied by Freefall

See [Architecture](docs/ARCHITECTURE.md) and [Development status](docs/STATUS.md).

## Development direction

1. Finish and validate the task execution interface.
2. Test consent rejection, consent approval, task completion, and cancellation.
3. Package the Freefall executable and Python runtime with the desktop application.
4. Test clean installation on a Windows machine without a separate Freefall installation.
5. Prepare a documented, reproducible Windows release.

## Security and privacy

Never commit API keys, access tokens, passwords, private environment files, personal screenshots, or captured desktop data. Keep secrets in local environment variables or an appropriate secure store. Review every permission boundary before enabling a new capability.

FreeCall is experimental software. Do not use it to perform sensitive, financial, destructive, or safety-critical operations.

## License

The repository does not yet declare a project-wide license. Freefall is a separate upstream project; consult its [license](https://github.com/walidboulanouar/freefall) for the terms that apply to its code. Do not assume that the upstream license automatically covers FreeCall's own code or assets.

---

Built by [NORRIT22](https://github.com/NORRIT22).
