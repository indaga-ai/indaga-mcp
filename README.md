# Indaga AI: MCP server for your DNA record

Connect Claude, ChatGPT or another assistant to your Indaga DNA record and ask about your report.

Indaga reads your whole genome into a cited, honest wellness report: order our saliva kit, or upload the whole-genome file you already have (VCF or gVCF). It also takes raw sequencing files (FASTQ, BAM or CRAM), and reads a DNA test’s raw data file from 23andMe, AncestryDNA, MyHeritage or FamilyTreeDNA. Hosted in the Netherlands (EU).

| | |
|---|---|
| MCP address | `https://app.indaga.ai/v1/mcp` (Streamable HTTP) |
| Official MCP Registry | `ai.indaga/indaga` |
| Start here | https://app.indaga.ai/connect |
| ChatGPT plugin package | `plugin.json`, `mcp.json` and `skills/` in this repository. It uses the read-only address `https://app.indaga.ai/v1/mcp/genome` |
| About Connect | https://indaga.ai/connect |

## Connect your assistant

Press Add to ChatGPT or Add Indaga to Claude on https://indaga.ai/connect: each opens its own screen on app.indaga.ai/connect. Then sign in to Indaga and approve it. Claude Code signs in the same way, with two lines you copy there.

Claude, ChatGPT and Claude Code each sign in to Indaga with OAuth; a tool that cannot sign in uses a credential. All of them start at app.indaga.ai/connect.

## What you can ask

- “What does my report say about lactose, and what could I change in my food?”
- “Do I have an MTHFR variant, and what does it mean for folate in my diet?”
- “Which of my results rest on strong evidence, and which are only emerging?”
- “Why does my report say “not read” for some genes?”

When you connect, the assistant is first told what your record holds and which of these it can answer today, and it is told to say what it cannot see instead of guessing. Indaga supplies the evidence and its limits; the answer is the assistant’s.

## What your assistant sees

Your raw DNA file is never sent to your assistant. Only the evidence it asks for is. But the assistant sees what it reads — for example, your MTHFR result — under its provider’s terms, and most providers process data outside the EU. Each assistant gets its own credential, which you can revoke on app.indaga.ai/connect.

Want no AI provider to see anything? Don’t connect one: your report works without it.

## Price

Included with the full report for as long as you have it, or €7 a month without it.

---

Indaga AI provides longevity and wellness information, not medical advice or a diagnosis. Its insights are designed to be reviewed with a qualified clinician.

This repository holds this description, the extension manifest and the ChatGPT plugin package; the server is hosted by Indaga AI. These files are under the [MIT licence](LICENSE), which covers the files in this repository — not the hosted service, not your data, and not the Indaga name. Claude and Codex plugins: [indaga-ai/indaga-plugins](https://github.com/indaga-ai/indaga-plugins). More: [MCP connectors for your DNA data](https://indaga.ai/learn/mcp-connector-dna-data) · [Privacy](https://indaga.ai/privacy) · support@indaga.ai
