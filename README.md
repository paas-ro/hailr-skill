# Hailr Skill

Use [Hailr](https://hailr.ai) from Claude, Claude Code, ChatGPT or another AI assistant: plan outreach campaigns, check how they are doing and read your leads, in the chat.

## What Hailr is

Hailr finds companies that fit your goal and contacts them for you. You describe what you sell and to whom, and a campaign runs three steps at the same time:

1. **Discover:** Google searches built from your campaign strategy find the websites of companies in your target market.
2. **Scout:** each website is read, the companies that fit your goal are kept with their contact form or email address, and the others are skipped.
3. **Contact:** each fitting company gets your message through its contact form or by email. Real replies arrive in your inbox, and on Growth and BYOK the lead inbox sorts them for you.

You pay only for messages that are delivered. A message that does not go through costs nothing.

## What this Skill does

The Hailr connector (below) gives your assistant the tools. This Skill teaches it how to use them well:

- how to connect Hailr, step by step, for each assistant;
- how a campaign runs and how delivered messages are counted;
- how to plan a campaign with you: the audience, the goal, the strategy, the sender and the message;
- when to ask for your approval, and what to tell you when Hailr refuses something;
- how to read the results and the leads.

| File | What it holds |
|---|---|
| `hailr/SKILL.md` | How to connect, how Hailr works, how to make a campaign, the approvals, the leads |
| `hailr/reference.md` | Every tool, what it needs, the refusals and what each plan includes |
| `hailr/playbook.md` | The principles for planning a campaign and reading its results |

## Install

**Claude Code and other agents that take skills**

```
npx skills add paas-ro/hailr-skill
```

Or copy the `hailr` folder by hand into `~/.claude/skills/`, so that `~/.claude/skills/hailr/SKILL.md` exists. You can also unzip [hailr-skill.zip](https://hailr.ai/hailr-skill/hailr-skill.zip) there.

**claude.ai and Claude Desktop**

Download [hailr-skill.zip](https://hailr.ai/hailr-skill/hailr-skill.zip) and upload it as a skill in Claude's settings.

**Other assistants**

Assistants without skills still work with Hailr. The connector gives them the same rules about approvals and leads. Only the planning principles of `playbook.md` come with the Skill alone.

## Connect Hailr

The Skill needs the Hailr connector, a remote MCP server:

```
https://hailr.ai/api/mcp
```

There is no key or token to copy: your assistant opens a Hailr page where you sign in and click Approve.

| Assistant | How |
|---|---|
| Claude (claude.ai, Claude Desktop) | Settings > Connectors > Add custom connector, then paste the URL. |
| ChatGPT | Turn on developer mode in the settings for apps and connectors, then create a connector with the URL. |
| Claude Code | `claude mcp add --scope user --transport http hailr https://hailr.ai/api/mcp`, then start `claude` again, type `/mcp`, choose hailr and Authenticate. Sign in from a normal terminal window, not from a window another agent runs. |
| Other assistants | Add a remote MCP server with the URL. |

A Hailr page then opens and shows the account you are signed in with. Check that it is the right account, check the name of the app and click Approve. The connection acts on that one account.

You need a Hailr account with a verified email address. Pay as you go starts with free messages when you verify your email. See [the plans](https://hailr.ai/pricing).

## You approve what leaves your account

Your assistant can read your campaigns, their websites and your leads. It can make draft campaigns with their strategy and message, edit, pause, finish or duplicate a campaign, and write draft replies.

It never runs these from the chat:

- launching a campaign;
- resuming one;
- sending a reply to a lead;
- deleting a campaign;
- changing a running campaign's message or sender.

For each of these, the assistant gives you a link to hailr.ai. The page shows exactly what will happen, with the whole message or reply. Nothing happens until you click Approve there. The link works once, for 15 minutes.

An assistant that can use your browser while you are signed in to Hailr could open an approval link itself. Read every approval page yourself before you click Approve.

Your assistant runs the same checks as the app: what your plan does not include, it cannot do either. It cannot change your Settings, see your keys or passwords, or make payments. In Settings on hailr.ai, the AI assistants card lists every connected app, and Disconnect ends an app's access at once.

## More

- How it works and the connect steps: [hailr.ai/ai-assistants](https://hailr.ai/ai-assistants)
- Questions: [hailr.ai/contact](https://hailr.ai/contact)

This repo is a copy of the Skill published on hailr.ai. The text there is the source and is updated with each release.
