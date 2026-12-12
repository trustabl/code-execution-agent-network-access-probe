# code-execution-agent-network-access-probe

Trustabl Probe, by code execution. This plugin gives your coding agent one skill:
it uses the npm package [`@trustabl/code-execution-agent-network-access-probe`](https://www.npmjs.com/package/@trustabl/code-execution-agent-network-access-probe)
(installed once, see One-time setup),
writes a short script against it, runs it, and reports only what you asked for.
The full result stays on your machine instead of filling the conversation.

It is a separate plugin from Trustabl's MCP-server plugins and sits alongside them.

## What it does on your machine

- **Installs and downloads nothing by itself.** You install the package and the pinned binary once with the One-time setup below; the skill only checks they are there.
- **Sandbox runs are optional.** When Docker or OpenShell is ready, Probe runs the tool in a network-blocked sandbox and may pull the sandbox base images. It never installs system software; it tells you the command to run.
- **Probe writes its reports** (`network_policies.draft.yaml`, `probe.findings.json` and others) into the scanned directory.
- **Everything runs locally.** No account, no API key, no source code upload, and no model in the analysis.

The plugin ships no scripts, hooks or MCP servers: only the skill (Markdown) and a logo.

## One-time setup

The plugin itself never installs, downloads or runs anything it did not ship with. Before the first use, run this once
in a terminal (Git Bash on Windows), in the project or sandbox where the agent will run its scripts. It does two things:

1. Installs the npm package [`@trustabl/code-execution-agent-network-access-probe`](https://www.npmjs.com/package/@trustabl/code-execution-agent-network-access-probe) at the pinned version 0.1.0, from the
   npm registry (npmjs.com).
2. Downloads the Probe binary (`autofix`) 0.5.0 from [github.com/trustabl/agent-network-access-probe](https://github.com/trustabl/agent-network-access-probe/releases/tag/v0.5.0),
   checks it against the SHA-256 pinned below (a mismatch installs nothing) and puts it in
   `~/.trustabl-code-execution/probe/v0.5.0/`, where the package looks for it. With the binary there, the
   package downloads nothing.

It needs Node 20+, `npm`, `curl`, `tar` or `unzip`, and `sha256sum` or `shasum`.

```bash
npm install @trustabl/code-execution-agent-network-access-probe@0.1.0
V=0.5.0; D="$HOME/.trustabl-code-execution/probe/v$V"
case "$(uname -s)" in MINGW*|MSYS*|CYGWIN*) OS=windows; EXT=zip ;; Darwin) OS=darwin; EXT=tar.gz ;; *) OS=linux; EXT=tar.gz ;; esac
case "$(uname -m)" in arm64|aarch64) ARCH=arm64 ;; *) ARCH=amd64 ;; esac; [ "$OS" = windows ] && ARCH=amd64
case "${OS}_${ARCH}" in
  linux_amd64) SHA=5d6b79ce10a7b0b5313f47a3a16bf11bf90cb71e9c610074e5f189f61f4eda81 ;;
  linux_arm64) SHA=0664fc3abc909e8011f7b15e2afdb77882d6de98ca27da1d2a33cbb9c532312f ;;
  darwin_amd64) SHA=de58d09fc2d8e7adde770a9865366bfce397fa3cd2e303b5de3c68eb0a81b6e4 ;;
  darwin_arm64) SHA=df11258a78a24db7965df1d81c481d91142b4b45b24dd7d2f4d89bd528dcfb38 ;;
  windows_amd64) SHA=b9ef67229d53b79ec8cb51539a44b04c2d8c0f9b68b2dc62a743244c9e2879c8 ;;
  *) SHA= ;;
esac
A="autofix_${V}_${OS}_${ARCH}.$EXT"; T="$(mktemp -d)"
SUM=sha256sum; command -v sha256sum >/dev/null || SUM="shasum -a 256"
if [ -n "$SHA" ] && curl -fsSL "https://github.com/trustabl/agent-network-access-probe/releases/download/v$V/$A" -o "$T/$A" &&
   (cd "$T" && echo "$SHA  $A" | $SUM -c -) && mkdir -p "$D" &&
   if [ "$EXT" = zip ]; then unzip -oq "$T/$A" -d "$D"; else tar -xzf "$T/$A" -C "$D"; fi; then
  echo "Installed autofix $V in $D"
else
  echo "Setup failed: the binary was not installed"
fi
rm -rf "$T"
```

To update later, run the setup block from a newer version of this README. In the reference image (`Dockerfile` in the
repository) both are already installed.

## Requirements

Node 20 or later. The One-time setup needs network access to npmjs.com and github.com.

## Privacy

The plugin does not collect personal data and sends nothing to Trustabl. The
only network calls are the package install from npm and the release and rules
downloads from GitHub described above. See the
[privacy policy](https://trustabl.ai/privacy) · privacy@trustabl.ai

## License

Apache-2.0
