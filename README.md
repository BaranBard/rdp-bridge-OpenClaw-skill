# rdp-bridge (OpenClaw skill)

View and control a **Windows desktop over RDP** from OpenClaw **without Docker**.

> Platform: this skill runs on **Linux** (including **WSL2**). It does not run on Windows directly.

This skill launches **FreeRDP (`xfreerdp`)** inside a virtual X desktop (Xvfb). For input + screenshots it prefers to **reuse the `computer-use` skill’s display** (`DISPLAY=:99`) and delegates click/type/key/screenshot to `computer-use` scripts.

## 🌉 Architecture (How it Works)

This skill connects your Linux-based OpenClaw agent to a remote Windows machine.

1.  **Linux Host (OpenClaw Agent)**: Runs an Xvfb (virtual display).
2.  **RDP Client**: `xfreerdp` launches inside Xvfb and connects to Windows.
3.  **Vision**: OpenClaw takes screenshots of the Xvfb display to "see" the Windows desktop.
4.  **Control**: OpenClaw sends mouse/keyboard events to Xvfb, which RDP forwards to Windows.

This allows the agent to interact with Windows GUI apps visually, just like a human user.

## 🚀 Setup Target (Windows Node)

To control the target Windows machine, you need:
1.  **RDP Enabled**: Settings -> System -> Remote Desktop -> On.
2.  **User Account**: A user with a password (blank passwords are blocked by RDP security policy).
3.  **OpenClaw Node (Optional but Recommended)**: Run a lightweight node service on Windows for file transfer/CMD execution alongside RDP.

### Running the OpenClaw Node on Windows

If Node.js is installed:
```powershell
npx openclaw node
```

Or install via PowerShell (Admin):
```powershell
Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Unrestricted
iwr https://get.openclaw.ai/win | iex
```

Once running, the node will print a pairing code or auto-connect if configured.

## 🛠️ Usage (Linux Host)

### Install prerequisites (Ubuntu/Debian / WSL)

```bash
sudo apt update
sudo apt install -y freerdp2-x11 xvfb x11-utils openbox xdotool imagemagick
```

Also install/setup the `computer-use` skill if you want full control (recommended).

### Connect via CLI

```bash
cd skills/rdp-bridge

# Provide password via env (recommended). Do NOT commit secrets.
export OPENCLAW_RDP_PASS='***'

# Connect (default port 3389)
./scripts/rdp.connect.sh 192.168.88.60 baranbard

# Interact
./scripts/rdp.screenshot.sh > shot.b64
./scripts/rdp.click.sh 512 384 left
./scripts/rdp.type.sh "hello"
./scripts/rdp.key.sh "Return"

# Disconnect
./scripts/rdp.disconnect.sh
```

See `SKILL.md` for full docs and OpenClaw config env-var example.

### Configuration

Optional env knobs:
- `RDP_GDI=sw|hw` (default `sw`, better for Xvfb/headless)
- `RDP_EXTRA_ARGS="/gfx /dynamic-resolution"` to pass through to xfreerdp

## Notes

- The password is **not stored** by the repo; it is read from `OPENCLAW_RDP_PASS` or requested interactively.
- FreeRDP receives the password via `/p:` flag; on multi-user Linux hosts other users could potentially see process args. Prefer a single-user environment.
