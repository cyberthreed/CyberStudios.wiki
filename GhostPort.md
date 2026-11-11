# 👻 meet ghostport

**`a little ghost in your localhost.`**

Somewhere inside your computer, a service is listening. **GhostPort v0.1.1** is a local-first command-line utility that inspects TCP ports on your own machine, identifies the listening process when the operating system allows it, and checks how local HTTP services respond. ♡

![GhostPort banner: a pixel-art ghost with an Ethernet cable tail beside retro desktop windows](https://raw.githubusercontent.com/CyberStudiosTM/GhostPort/main/assets/branding/ghostport-banner.png)

No dashboards, no cloud account, no background daemon. GhostPort is an independent CyberStudios™ project and does not require CyberCore or any other CyberStudios software.

## 📦 install

[ghostport-cli on PyPI](https://pypi.org/project/ghostport-cli/) · [Source on GitHub](https://github.com/CyberStudiosTM/GhostPort) · [v0.1.1 release](https://github.com/CyberStudiosTM/GhostPort/releases/tag/v0.1.1) · [README](https://github.com/CyberStudiosTM/GhostPort#readme)

```bash
python -m pip install ghostport-cli
ghostport inspect 8080 --http
```

The PyPI package is named `ghostport-cli`; the command and import name are `ghostport`. Requires Python 3.11 or newer on Windows, Linux, or macOS.

## 🔎 inspect a port

```text
ghostport inspect PORT [--http] [--expect-json] [--json] [--verbose]
                       [--timeout SECONDS] [--path /PATH]
```

| Option | What it does |
| --- | --- |
| `--http` | Send one bounded HTTP GET request and inspect the response headers. |
| `--expect-json` | Check that the content type is a supported JSON media type. Requires `--http`. |
| `--json` | Stable, versioned machine-readable output for scripts. |
| `--verbose`, `-v` | Extra diagnostics with sensitive values redacted. |
| `--timeout`, `-t` | Per-operation timeout from 0.05 to 30 seconds. Default: 3 seconds. |
| `--path` | HTTP request path. Default: `/`. |

Three independent checks keep the report honest: **TCP** (loopback connection), **process** (PID and name when permissions allow, never affecting the TCP result), and **HTTP** (status code, content type, server header, and response time, without reading the response body).

![Terminal screenshot of GhostPort inspecting localhost port 8765](https://raw.githubusercontent.com/CyberStudiosTM/GhostPort/main/assets/screenshots/ghostport-terminal.png)

*Real output from `ghostport inspect 8765 --http --expect-json` against a temporary local Python JSON test server.* A JSON content type doesn't conclusively identify a service, and GhostPort doesn't claim it does.

## 🚦 exit codes

| Code | Meaning |
| --- | --- |
| `0` | TCP connection succeeded and requested HTTP checks passed. |
| `1` | TCP connection failed, timed out, or encountered an error. |
| `2` | Invalid arguments or unsupported option combinations. |
| `3` | TCP succeeded, but the requested HTTP or JSON check failed. |

The `--json` report uses `schema_version: 1` with independent `tcp`, `process`, and `http` sections.

## 🔐 safety & limits

- Connects only to `127.0.0.1` and `::1`. No arbitrary host scanning.
- Never kills, signals, or modifies processes, and needs no administrator privileges.
- No telemetry and no external requests. Redirects aren't followed.
- Process identification depends on OS permissions, and closed loopback ports can take about two seconds to report on Windows.
- TLS-only services aren't supported by the plain HTTP probe.

## 👻 meet portgeist

Portgeist is GhostPort's pixel-art mascot: a friendly little network caretaker with mint cursor eyes and an Ethernet cable tail. The poses are decorative and don't represent diagnostic results.

![Portgeist floating gently and blinking its cursor eyes](https://raw.githubusercontent.com/CyberStudiosTM/GhostPort/main/assets/animation/portgeist-idle.gif)

| Connected | Sleeping | Confused |
| :---: | :---: | :---: |
| ![Portgeist connected](https://raw.githubusercontent.com/CyberStudiosTM/GhostPort/main/assets/branding/portgeist-connected.png) | ![Portgeist sleeping](https://raw.githubusercontent.com/CyberStudiosTM/GhostPort/main/assets/branding/portgeist-sleeping.png) | ![Portgeist confused](https://raw.githubusercontent.com/CyberStudiosTM/GhostPort/main/assets/branding/portgeist-confused.png) |

[Illustrated GhostPort page](https://cyberthreed.github.io/CyberStudios/projects/ghostport.html) · [All projects](Projects)
