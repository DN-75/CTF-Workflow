# Setting up CTF MCP tooling on Kali Linux

This guide sets up two tools from a CTF competitor's toolbox, on a Kali Linux box, for use with the `ctf-workflow` skill:

- **[`foxibu/CTF-Solver`](https://github.com/foxibu/CTF-Solver)**: a real MCP (Model Context Protocol) server. It exposes over 50 Kali security tools (nmap, sqlmap, radare2, Volatility3, RsaCtfTool, hashcat, and more) to whichever AI client connects to it. It needs no API key of its own; your Claude Code or Antigravity session is already signed in, and that's the only credential it uses.
- **[`verialabs/ctf-agent`](https://github.com/verialabs/ctf-agent)**: a standalone, autonomous multi-model CTF solver. It is **not** an MCP server, has no way to plug into Claude Code or Antigravity as a tool, and needs its own real Anthropic, OpenAI, or Google API key to run at all. It only targets CTFd-based competitions. It's covered here as a separate appendix, not as an MCP integration.

## Recommended workflow

Reach for these two differently:

| Situation | Use | Why |
|---|---|---|
| Working a challenge yourself, want Claude's help driving Kali tools, no extra cost | **CTF-Solver**, inside Claude Code or Antigravity, paired with the `ctf-workflow` skill | No API key, uses your existing subscription session, you stay in the loop on every step |
| A live CTFd competition where you want several models racing challenges unattended, and you're fine paying for API usage | **ctf-agent**, run on its own against the CTFd URL | It's built for exactly this; it is not something you drive from inside Claude Code |

For almost everyone, start with CTF-Solver. Only reach for ctf-agent if you specifically want unattended, parallel, multi-model solving against a CTFd event and are willing to pay for the API calls it makes.

---

## Part 1: CTF-Solver (the MCP server, no API key)

### 1.1 Install the Kali-side tools

On a fresh Kali Linux installation:

```powershell
sudo apt update && sudo apt upgrade -y
sudo apt install -y build-essential git curl wget python3 python3-pip python3-venv
```

Clone the repo:

```powershell
git clone https://github.com/foxibu/CTF-Solver.git
cd CTF-Solver
```

You have two install paths. Native is simpler to reason about for the localhost-only setup this guide recommends; Docker is also fine if you keep the same port binding rule below.

**Native path:**

```powershell
pip install -e .
sudo apt install -y nmap gobuster dirb nikto sqlmap wpscan hydra john checksec binwalk steghide volatility3 radare2
```

For the fuller tool set (RsaCtfTool, pwndbg, SageMath, YARA, and more), follow `KALI_TOOLS_INSTALLATION.md` in the repo. Expect it to take a while (SageMath alone is roughly 2 GB); skip categories you don't need yet and add them later.

**Docker path (alternative):**

```powershell
docker-compose up -d
```

### 1.2 Bind the Kali server to localhost only

This is the important safety step. `kali_server.py`'s command-execution endpoint has no authentication, and the project's default is to listen on every network interface (`0.0.0.0`). Anyone who can reach that port can run shell commands as whatever user started it. Don't expose it.

Start it bound to localhost only:

```powershell
export API_PORT=5000
python3 kali_server.py --host 127.0.0.1
```

(If your copy of `kali_server.py` doesn't take a `--host` flag, bind it with a firewall rule instead, or only ever run it on a box with no inbound network access, and treat the flag above as the preferred path once available.)

Confirm it's listening only on loopback:

```powershell
ss -tlnp | grep 5000
```

You should see `127.0.0.1:5000`, not `0.0.0.0:5000` or `*:5000`.

**If you ever need to reach it from another machine** (Claude Code or Antigravity running somewhere other than the Kali box), do not open the port. Use an SSH tunnel instead, from the machine running your AI client:

```powershell
ssh -L 5000:localhost:5000 user@kali-box.example.com
```

That forwards your local port 5000 to the Kali box's loopback 5000, over an encrypted, authenticated channel, with nothing new exposed on the network. Since you're running everything on the same machine, you won't need this, but keep it in mind if you ever split the setup.

### 1.3 Register it in Claude Code

Claude Code can add a local MCP server straight from its own command:

```powershell
claude mcp add --transport stdio kali_mcp -- python3 /absolute/path/to/CTF-Solver/src/my_server/mcp_server.py --server http://127.0.0.1:5000/
```

Or edit the config directly. For a project-local registration, add this to `.mcp.json` in your project (or to the `mcpServers` key in `~/.claude.json` for a user-wide one):

```json
{
  "mcpServers": {
    "kali_mcp": {
      "command": "python3",
      "args": [
        "/absolute/path/to/CTF-Solver/src/my_server/mcp_server.py",
        "--server",
        "http://127.0.0.1:5000/"
      ]
    }
  }
}
```

No `env` block, no API key. Claude Code's own session (your subscription login) is what talks to the model; this entry only tells it how to start the local tool server.

If you've set `ANTHROPIC_API_KEY` in your shell for something unrelated, Claude Code will prefer it over your subscription login. Unset it first if you want to stay on your Pro/Max/Team session:

```powershell
unset ANTHROPIC_API_KEY
```

Verify the server is connected:

```powershell
claude mcp list
```

### 1.4 Register it in Antigravity

Antigravity reads a shared MCP config, either globally at `~/.gemini/config/mcp_config.json` or per-workspace at `.agents/mcp_config.json`. Add the same local server entry:

```json
{
  "mcpServers": {
    "kali_mcp": {
      "command": "python3",
      "args": [
        "/absolute/path/to/CTF-Solver/src/my_server/mcp_server.py",
        "--server",
        "http://127.0.0.1:5000/"
      ]
    }
  }
}
```

In the Antigravity IDE, you can also reach this through **Manage MCP Servers → View raw config**, edit the same file, then refresh the server list from **Settings → Customizations → Installed MCP Servers**.

By default, Antigravity asks for your approval before running any MCP tool call it hasn't seen before (Ask mode). Leave that on while you're getting used to what CTF-Solver's tools do; only relax it with a scoped policy rule (e.g. `mcp(kali_mcp/*)`) once you trust the setup.

### 1.5 Quick check

From either client, ask it to run a harmless tool call, e.g. "use the kali_mcp server to run checksec on this binary" or "list the available Kali tools through kali_mcp". You should see the client ask to approve the call, then get real tool output back from your Kali box, no API key prompt anywhere.

---

## Part 2: ctf-agent (appendix — standalone, needs its own API key)

`ctf-agent` does not connect to Claude Code or Antigravity, and there is no supported way to make it use your Claude Code subscription instead of a real API key (relaying a subscription token into a separate process like this is the kind of credential workaround that's off the table here, independent of how authorized the underlying CTF use is). Run it only if you're solving a CTFd-based competition and are fine paying for API usage directly.

### 2.1 Install

```powershell
git clone https://github.com/verialabs/ctf-agent.git
cd ctf-agent
uv sync
docker build -f sandbox/Dockerfile.sandbox -t ctf-sandbox .
cp .env.example .env
```

### 2.2 Configure

Edit `.env`:

```
CTFD_URL=https://ctf.example.com
CTFD_TOKEN=ctfd_your_token
ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
GEMINI_API_KEY=...
```

You need a CTFd URL and token (generate the token from the CTFd web UI, under Settings → Access Tokens) and at least one real, billed model API key.

### 2.3 Run

```powershell
uv run ctf-solve --ctfd-url https://ctf.example.com --ctfd-token ctfd_your_token --challenges-dir challenges --max-challenges 10 -v
```

It polls the CTFd instance, spins up Docker-sandboxed solvers per challenge, and races models against each one. It's a separate, self-driving process: you point it at a competition and let it run, rather than typing requests into it the way you would with Claude Code.

---

## Security recap

- CTF-Solver's Kali server has no login of its own: keep it on `127.0.0.1`, reach it remotely only through an SSH tunnel, and never expose its port to the open network.
- Everything CTF-Solver's tools run, it runs as whatever user started `kali_server.py`. Don't run it as root unless you've deliberately chosen to.
- ctf-agent's Docker sandbox isolates each solver's own process, but the coordinator and your API keys live outside that sandbox, in your `.env` file; keep that file out of version control.
- Both tools assume you're pointed only at a target you're authorized to test: your own CTF challenge, your practice lab, or a competition's own infrastructure under its rules. See the `ctf-workflow` skill's authorized-context framing for how that applies once you're inside a challenge.
