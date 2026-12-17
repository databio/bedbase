# Use BEDbase with AI agents

AI agents such as Claude Code, Claude, ChatGPT, and Cursor can search BEDbase and read BED files for you. You ask for what you want in plain language, like "CTCF ChIP-seq in K562", and the agent finds the matching files.

## Step 1: Connect your agent to BEDbase

How you connect depends on what you use. A coding agent, such as Claude Code or Cursor, can read the BEDbase SKILL.md. A chatbot, such as Claude or ChatGPT, connects to the BEDbase MCP server.

=== "Coding agent"

    The instructions are in <https://bedbase.org/SKILL.md>, which explains how to search, read, and download BED files with the BEDbase API. There's nothing to install. Just paste this into your agent:

    ```text wrap
    Read https://bedbase.org/SKILL.md, then use BEDbase to find and download genomic region data (BED files) for me.
    ```

    You can also connect a coding agent to the MCP server. In Claude Code, you can add it like this:

    ```bash
    claude mcp add --transport http bedbase https://api.bedbase.org/mcp
    ```

    For Cursor and other agents that use a JSON config, add this:

    ```json
    {
      "mcpServers": {
        "bedbase": { "url": "https://api.bedbase.org/mcp" }
      }
    }
    ```

=== "Chatbot"

    The MCP server gives your chatbot tools to search BEDbase and read BED files. Use this address:

    ```text
    https://api.bedbase.org/mcp
    ```

    In the Claude app, open Settings, then Connectors, choose "Add custom connector", and paste the address. Other chatbots that support MCP servers use the same address.

The [MCP server page](/bedhost/mcp/) lists all the tools, and explains how to run the server yourself.

## Step 2: Ask for what you want

Here are some things you could ask:

- "Find ATAC-seq BED files from human liver on hg38."
- "What is in BED file 025632a0aad9b01543f6415c471995bd, and which files are most similar to it?"
- "Show me the regions of that file in chr1:1,000,000-1,100,000."
- "Which BEDsets come from ENCODE, and how many files are in each?"

With the SKILL.md, a coding agent can also download files and work with your own data:

- "Download the CTCF ChIP-seq files in K562 on hg38, and count the regions in each one."
- "Which files in BEDbase are most similar to my_peaks.bed?"

## Step 3 (optional): Save the skill for next time

If you connected the MCP server, it stays connected. If you used the SKILL.md, your coding agent will forget about it when you start a new conversation. You can save it so you don't have to paste the prompt every time. For Claude Code, you can save it like this:

```bash
mkdir -p ~/.claude/skills/bedbase-api
curl -sL https://bedbase.org/SKILL.md -o ~/.claude/skills/bedbase-api/SKILL.md
```

Claude Code will then load the skill by itself when a task needs it.

Many other agents read an instructions file in your project, such as `AGENTS.md`. For those, save `SKILL.md` in your project, and then add a line to the instructions file that tells the agent to read it.

## Permission considerations

BEDbase is public, so you don't need an account or a key, and your agent can't change anything in it.

If you ask for files similar to your own BED file, the agent uploads your file to BEDbase to compare it. BEDbase deletes the file as soon as the search is done.
