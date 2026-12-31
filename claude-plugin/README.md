# paperplane

Send a real paper letter from Claude. This plugin connects Claude to paperplane, which prints your letter and mails it through USPS anywhere in the United States, and adds a skill that walks Claude through doing it carefully.

## What you can ask

- "Mail my landlord a letter asking for my deposit back, by certified mail."
- "What would it cost to send this two-page letter?"
- "Rehearse sending this letter without mailing anything."
- "Has the letter I sent last week been delivered?"

## Install in Claude Code

    /plugin install paperplane --marketplace sendpaperplane/paperplane-mcp

## How it works

1. Claude drafts the letter with you and asks for both addresses.
2. paperplane checks the addresses and gives one all-in price.
3. You review the letter and the price. If you agree, Claude gives you a secure payment page.
4. Nothing prints until you pay there. Claude can then look up the order's status.

You don't need an account or an API key. A free sandbox mode runs the whole flow with nothing mailed and nothing charged.

## What the plugin contains

- **A connector** to `https://sendpaperplane.com/api/claude/mcp`, with tools to quote a letter, send it, and check its status.
- **A skill**, `send-real-mail`, that covers choosing a mail class, checking the draft, and getting your approval before any order.

The plugin runs no code on your computer. The letter's text and the two addresses go to paperplane so that it can print and mail the letter. See the [privacy policy](https://sendpaperplane.com/policy).

## Links

[Website](https://sendpaperplane.com) · [Docs](https://sendpaperplane.com/docs) · [Pricing](https://sendpaperplane.com/pricing) · Support: help@sendpaperplane.com
