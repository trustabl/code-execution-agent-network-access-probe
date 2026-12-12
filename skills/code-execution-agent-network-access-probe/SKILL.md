---
name: code-execution-agent-network-access-probe
description: Check an agent tool's network access and runtime behaviour with Trustabl Probe by writing and running a short script, then report only what the user asked for. Use when the user wants to know which hosts a tool calls, draft a network allow list (an OpenShell network policy), or find tool problems such as calls with no timeout, and you can run code (a sandbox, a container, or a terminal).
---

# Trustabl Probe, by code execution

Do not paste the full Probe result into the conversation. Write a script that
scans, filters in code, and prints only what the request needs.

## Before you start

This skill never installs or downloads anything. The user installs the npm package
(pinned at 0.1.0) and the Probe binary (`autofix`) 0.5.0 once, with the checksum-pinned
"One-time setup" steps in the plugin README: https://github.com/trustabl/code-execution-agent-network-access-probe/tree/main/plugin#one-time-setup

Check both are there:

```bash
node -e "import('@trustabl/code-execution-agent-network-access-probe').then(() => console.log('package: installed'), () => console.log('package: not installed'))"
ls "$HOME/.trustabl-code-execution/probe/v0.5.0/" 2>/dev/null | grep -q '^autofix' && echo "binary: installed" || echo "binary: not installed"
```

If either prints "not installed", stop and point the user to that README section.
Do not run `npm install` or download the binary yourself. In the reference image
(`Dockerfile` in this repo) both are already installed.

## The API

```js
import { scan, summarize, checkSetup, nextSteps, install } from "@trustabl/code-execution-agent-network-access-probe";

const result = await scan("./tools/weather");   // a directory of tool code
const s = summarize(result);                     // { readinessScore, findings: {critical, warning, info}, allowList, sandboxRan, languages }
```

`scan(dir, options)` options:
- `sandbox`: `"auto"` (default) also runs the tool in a network-blocked sandbox
  when Docker or OpenShell is ready; `"off"` is static analysis only; `"on"`
  fails without a runner.
- `entrypoints`: files to treat as entry points, e.g. `["tool.py"]`.
- `allowWriteTools`: also run tools that look destructive in the sandbox. Only
  when the user asks.

The result has `readinessScore` (0-100), `findings` (worst first; each has
`severity`, `title`, `file`, `fix_hint`, `evidence`), `allowList`
(`host:port`), `languages`, `sandbox`, `notes` and `files`. Probe writes
`network_policies.draft.yaml`, `probe.findings.json`, `probe.profile.json` and
`autofix-attestation.json` into the scanned directory.

`checkSetup()` is read-only. `nextSteps(checkSetup())` lists what is missing;
steps with `who: "you"` install system software (Docker, OpenShell, Python):
show them to the user and run them only with their permission. Do not call
`install()`: the binary comes from the One-time setup, and this skill never
downloads anything.

## Patterns

Allow list only:

```js
console.log((await scan(".")).allowList.join("\n"));
```

Critical findings with their fixes:

```js
const r = await scan(".");
for (const f of r.findings.filter((f) => f.severity === "critical")) {
  console.log(`${f.title} (${f.file})\n  fix: ${f.fix_hint}`);
}
```

## Reading results honestly

- Check `result.sandbox.ran`: when false, only static analysis ran and
  runtime-only problems were not checked. Say so.
- Probe does not change code. Apply each `fix_hint` yourself, then scan again.
- The allow list is a draft policy, unsigned. Review it before enforcing it.
