# Instructions for AI tools

These rules apply to any AI tool working in this repo (Claude, Cursor, Codex, Copilot or others).

## Who and what

I'm Tim Miller. This repo describes my three websites (visualedge.biz, roanokestudio.com, timmiller.net), all built in Lovable, plus the planned move of structuralintegritypod.com. Start with [README.md](README.md).

Be direct and concise. Push back with reasons.

## Repo rules

- **This repo is the single source of truth.** Pull the latest before editing. Commit and push when a task is finished.
- **[open-items.md](open-items.md) is the only to-do list.** Tick items off there, and move finished work to its "Done" section.
- When a fact changes (a DNS record, an ID, an indexing status), update the file that owns it and its "Last verified" date. Don't duplicate facts across files; link instead.
- Finished paste-ready prompts that are worth keeping go in [archive/](archive/).

## Brand rules

Follow the brand rules in [README.md](README.md):
- Keep Visual Edge and Roanoke Studio separate, except for the three approved links.
- Never copy text between the two sites.
- Never mention the stem cell venture on any of these properties.
- Pricing must match on both sites. Change both on the same day.

## Working on the sites

- Write Lovable prompts as small, paste-ready blocks that start with "Change nothing else." One topic per prompt.
- Lovable editor changes aren't live until Tim clicks Publish.
- After every publish, check the live site. For schema: exactly one JSON-LD script per page, no `[[` placeholders, and every `@id` referenced on a page is defined on that page. Rules: [schema-entities.md](schema-entities.md).
- Schema and `noindex` tags inside Vimeo or GHL iframes aren't part of the page. Don't treat them as bugs.
- DNS: before changing any record, compare against [dns-email-domains.md](dns-email-domains.md). Never touch records marked "GHL, never touch."
