# dsh-noca

An optional [NVIDIA NOCA](https://github.com/NVIDIA/NOCA) Lite desktop-control adapter for [DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness).

It exposes NOCA's route-allowlisted Lite controller commands as four DSH tools, with approval gates and attachment-backed screenshots. It does not install NOCA and does not replace DSH's native Computer Use provider.

**Status: experimental, and off until configured.** NOCA's current release (`v0.0.1`, 2026-12-16) still fails to link a sandbox on Linux; use a NOCA build containing [PR #104](https://github.com/NVIDIA/NOCA/pull/104) (merged to main 2026-12-22). The target must be X11; Wayland is not supported yet ([#81](https://github.com/NVIDIA/NOCA/issues/81)). NOCA's secure target credential path had unresolved delivery failures in testing ([#103](https://github.com/NVIDIA/NOCA/issues/103)).

## Requirements

- DSH `>=0.3.0-rc.4` (Node `>=24.22.3`).
- A NOCA build with the Linux sandbox-link fix, a running operator gateway, and a linked **Lite** sandbox.
- A target with an X11 desktop session. The plugin uses the NOCA CLI's existing operator configuration and credentials.
- Attachment storage in the DSH profile (for `noca_view`). The built-in profiles include it.

The plugin is configured for one NOCA Lite sandbox at a time.

## Install

From npm:

```sh
dsh plugin --profile web add dsh-noca
```

From GitHub:

```sh
dsh plugin --profile web add "github:gengwg/dsh-noca"
```

Or from a checkout:

```sh
git clone https://github.com/gengwg/dsh-noca
cd dsh-noca
dsh plugin --profile web add "$PWD"
```

The package declares a `dsh.bundle`, so `dsh plugin add` adds it to the profile's bundle stack. Restart DSH to load it.

## Configure

The bundle inserts an inactive row. It registers no tools until `sandbox` is set. Add the row override to `$DSH_HOME/cordis.patch.yml` (default `~/.dsh/cordis.patch.yml`):

```yaml
- id: dsh-noca
  config:
    sandbox: cua-1
    command: /opt/noca/bin/noca
```

Restart DSH after editing the patch. `command` may be omitted when `noca` is on `PATH`. The configuration replaces the row's config, so include every field you want; omitted fields use these defaults:

| Option | Default | Meaning |
|---|---|---|
| `sandbox` | `''` | Linked NOCA Lite sandbox name. Empty leaves the adapter off. |
| `command` | `noca` | NOCA CLI executable: a bare name on `PATH` or an absolute path. `~/` expands. |
| `timeoutMs` | `120000` | Default wait for ordinary CLI calls; view and request timeouts may extend it. |
| `maxOutputChars` | `30000` | Model-visible cap for JSON tool results. |

## Tools

| Tool | Behavior |
|---|---|
| `noca_tools` | Lists NOCA's controller routes for the sandbox (service, method, path, mutating flag, description). |
| `noca_view` | Captures the target desktop as a DSH image attachment and returns its `state_id` and dimensions. Starts a Lite session if none is running. |
| `noca_request` | Sends one request through `noca task send`. Available non-mutating routes run directly; mutating, unavailable, unknown, or unclassifiable routes ask first. Starts a session if none is running. |
| `noca_session` | Starts (idempotently), inspects, or terminates the Lite session. Termination asks first; it records a final status but does not undo actions or cancel controller work. |

Paths carry no query string; pass query parameters with `params`. Direct `GET /screenshot/` through `noca_request` is refused in favor of `noca_view`.

## Safety model

- Approval decisions read NOCA's live `sandbox tools` catalog on every call; a route classification is never cached. If more than one catalog route matches a path, the request asks unless every match is available and non-mutating.
- Paths, query parameters and JSON bodies are validated before execution. Parameters that look like CLI flags are refused, paths are restricted to route-safe characters, and limits apply (64 KiB body, 16 KiB parameters, 1,024-character path, 64 parameters, 600s service timeout).
- The approval reason includes a full-request SHA-256 plus bounded head/tail previews of the parameters and body. Different payloads cannot share an approval, and the reason stays under 10,000 characters for clients that persist approval keys.
- `noca_view` validates base64, caps a decoded screenshot at 20,000,000 bytes, and stores it as a DSH attachment instead of returning raw base64.
- All NOCA CLI calls for the sandbox are serialized; outputs and errors are bounded. There is no generic shell.
- The plugin trusts NOCA's `mutating` classification and does not audit controller side effects. Read routes can read target data; run against an isolated, trusted target. NOCA's packaged browser and terminal controllers bind `0.0.0.0` by default ([#100](https://github.com/NVIDIA/NOCA/issues/100)).

## Limitations

- NOCA `v0.0.1` cannot link sandboxes on Linux; use a main build or a later release containing PR #104.
- X11 target only; Wayland is not supported by NOCA's Linux visual adapter.
- NOCA's MCP and scoped external-client credentials are not available ([#97](https://github.com/NVIDIA/NOCA/issues/97), [#98](https://github.com/NVIDIA/NOCA/issues/98)); this adapter wraps the CLI instead of using a scoped token.
- Only one sandbox per plugin configuration; no generic NOCA Native-agent planning is exposed.
- NVIDIA NOCA is a separate project; this plugin is not affiliated with NVIDIA.

## Test

```sh
npm install
npm test
```

The tests use a fake NOCA CLI and cover configuration validation, the default-off path, route matching and approval decisions, path/parameter/body limits, session lifecycle, CLI failure handling, screenshot validation, and attachment storage. They do not install NOCA or need a live target. Live target verification and NOCA integration notes are in [dsh-linux's research note](https://github.com/gengwg/dsh-linux/blob/main/docs/research/2026-12-22-noca-integration.md).

## License

MIT
