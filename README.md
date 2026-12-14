# Amazon bid and placement review

Review bids, top-of-search and product page multipliers, budgets and bidding strategy for one campaign or keyword group. Five signals before any move.

A free agent skill from [PixelStaff](https://pixelstaff.ai/skills/amazon-bid-placement-review/?utm_source=github&utm_medium=repo&utm_campaign=amazon-bid-placement-review). Works in Claude Code, Claude, Cursor, Codex and OpenBot.

## Install

Claude Code:

```sh
git clone https://github.com/PixelStaff/pixelstaff-amazon-bid-placement-review ~/.claude/skills/amazon-bid-placement-review
```

Then ask your agent for the job, for example: "Amazon bid and placement review".

This skill can also use a hosted PixelStaff `retail-media` connector (MCP) for live data. Connectors are **coming soon or in testing**, and Amazon Ads cannot be connected yet. Check a connector's status on [pixelstaff.ai](https://pixelstaff.ai) before you rely on it. A connector that is in testing is added like this:

```sh
claude mcp add --transport http pixelstaff-retail-media https://mcp.pixelstaff.ai/retail-media/mcp
```

A hosted connector previews a change before it makes it. Ask your agent to check with you before it confirms.

## Or paste this into your agent

```text
Install the PixelStaff "amazon-bid-placement-review" skill: clone https://github.com/PixelStaff/pixelstaff-amazon-bid-placement-review into ~/.claude/skills/amazon-bid-placement-review
(skip if it is already there).
Then read its SKILL.md and run it for me. Ask me before any change that writes, sends or spends.
```

## What your agent reads

[`SKILL.md`](SKILL.md) is the whole skill in plain text. Edit it to fit how you work.

More free skills: [pixelstaff-skills](https://github.com/PixelStaff/pixelstaff-skills). Agent teams for every channel: [pixelstaff.ai](https://pixelstaff.ai/skills/amazon-bid-placement-review/?utm_source=github&utm_medium=repo&utm_campaign=amazon-bid-placement-review).

MIT license.
