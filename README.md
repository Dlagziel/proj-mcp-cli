# MCP Chat

MCP Chat is a command-line app for chatting with Claude about a set of documents. You can ask questions about a document, have Claude edit or remove it, and run ready-made commands such as "reformat this as Markdown".

It is also a small, readable example of the **Model Context Protocol (MCP)**, an open standard for connecting AI models to tools and data. The project contains both sides of the protocol: a server that exposes the documents, and a client that connects Claude to it.

```
> What does @report.pdf say?
> Change "20m" to "25m" in report.pdf
> /format plan.md
```

## How it works

```
You ──> CLI chat (main.py) ──> Claude API
              │
              └── MCP client ──> MCP server (mcp_server.py) ──> documents
```

1. `main.py` starts the document server as a subprocess and connects to it over stdin/stdout.
2. Your message is sent to Claude together with the list of tools the server offers.
3. If Claude asks to use a tool, the app runs it on the server and sends back the result. This repeats until Claude has a final answer.

The server offers all three kinds of MCP features:

| Type | Name | What it does |
| --- | --- | --- |
| Tool | `read_doc_contents` | Reads a document |
| Tool | `edit_document` | Replaces text in a document |
| Tool | `remove_doc` | Removes a document |
| Resource | `docs://documents` | Lists the document IDs |
| Resource | `docs://documents/{doc_id}` | Returns one document |
| Resource | `docs://combined` | Returns all documents as one text |
| Prompt | `format` | Rewrites a document as Markdown and saves the change |
| Prompt | `format_html` | Shows a document as HTML without changing it |

Claude decides when to use **tools**, the app loads **resources**, and you trigger **prompts** with a `/` command.

The documents are short samples stored in memory in `mcp_server.py`. **Edits and removals are lost when you exit the app.**

## Setup

You need:

- Python 3.10 or later
- An [Anthropic API key](https://console.anthropic.com/)
- [uv](https://github.com/astral-sh/uv) (recommended)
- Node.js, only for the MCP Inspector and the Figma demo

### 1. Create a `.env` file

In the project root:

```
ANTHROPIC_API_KEY=your_api_key
CLAUDE_MODEL=claude-sonnet-5-6
USE_UV=1
```

`CLAUDE_MODEL` can be any Claude model ID your key has access to. Set `USE_UV=0` if you are not using uv. Git ignores `.env`, so your key stays out of the repository.

### 2. Install and run

With uv, which installs the dependencies on the first run:

```bash
uv run main.py
```

Without uv:

```bash
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -e .
python main.py
```

## Usage

Type a message and press Enter. Press `Ctrl+C` to exit.

**Mention a document** with `@` to include its contents in your question:

```
> Summarize @deposition.md
```

**Run a command** with `/`, followed by a document ID:

```
> /format plan.md
> /format_html report.pdf
```

Suggestions appear as you type `@` or `/`.

The sample documents are `deposition.md`, `report.pdf`, `financials.docx`, `outlook.pdf`, `plan.md` and `spec.txt`.

### Connect more MCP servers

Pass other server scripts as arguments to give Claude their tools as well (this requires uv):

```bash
uv run main.py my_other_server.py
```

### Test the server in the MCP Inspector

The Inspector lets you try the server's tools, resources and prompts in a browser, without Claude:

```bash
uv run mcp dev mcp_server.py
```

If uv causes problems on Windows, set these in the Inspector instead:

- **Command:** the full path to `.venv\Scripts\python.exe`
- **Arguments:** `mcp_server.py`

## Project structure

| Path | Purpose |
| --- | --- |
| `main.py` | Starts the app and connects to the servers |
| `mcp_server.py` | Document server: tools, resources and prompts |
| `mcp_client.py` | Reusable MCP client |
| `core/claude.py` | Wrapper around the Claude API |
| `core/chat.py` | Conversation loop, including tool calls |
| `core/cli_chat.py` | Handles `@` mentions and `/` commands |
| `core/cli.py` | Terminal input and autocompletion |
| `core/tools.py` | Collects tools from the servers and runs them |
| `figma_demo.py` | Separate Figma demo |

## Extra: Figma demo

`figma_demo.py` uses the same MCP client to fetch designs through the [Framelink Figma MCP server](https://github.com/GLips/Figma-Context-MCP). It runs separately from the chat app.

1. In Figma, go to **Settings → Security → Personal access tokens** and create a token that can read file content.
2. Add it to `.env` as `FIGMA_API_KEY=your_token`.
3. Run the demo:

```bash
# Check the connection and list the available tools
uv run figma_demo.py

# Fetch a design
uv run figma_demo.py "https://www.figma.com/design/<fileKey>/Title?node-id=1-2"

# Also download its images
uv run figma_demo.py "https://www.figma.com/design/<fileKey>/Title?node-id=1-2" --images
```

## Extra: GitHub in Claude Code

[.mcp.json](.mcp.json) configures the official GitHub MCP server, so Claude Code can work with issues and pull requests while you develop this project. The chat app doesn't use it.

1. In GitHub, go to **Settings → Developer settings → Personal access tokens** and create a fine-grained token for this repository. Allow **Issues: Read and write**, plus **Pull requests: Read and write** if you need it.
2. Save the token as an environment variable named `GITHUB_PAT`. Claude Code does not read it from `.env`.

   ```powershell
   # Windows
   setx GITHUB_PAT "your_token"
   ```

   ```bash
   # macOS / Linux (add to your shell profile to keep it)
   export GITHUB_PAT="your_token"
   ```

3. Close and reopen your editor completely, then approve the `github` server when asked.
4. Run `/mcp` in Claude Code to check that `github` is connected.

If the connection fails, the token has probably expired, or your editor was not fully restarted.
