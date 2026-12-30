# External AI Collaboration

## Brief with real context

- Send each external service a brief grounded in the user's actual situation, such as current offer, pricing, tools, content plan and the exact question to answer. Advice asked in the abstract comes back generic, so name the constraints that matter, such as budget, free only, team size and what has already been decided.

- Share only what the question needs. Client details, credentials, private records and unrelated personal context stay out of the brief, and introducing a new contact address or channel for the exchange happens only when the user approves that address being shared.

- Ask one service the questions it is good for and say what a useful answer looks like, such as a verdict with evidence, a ranked list or exact copy. When the user wants the service challenged, include the current approach and ask what it would change and why.

- Claim free accounts for external services the same way as any free resource. Verify no card is needed, use the account identity memory records, and confirm the account actually answers before building a workflow around it.

## Track replies and keep them real

- Keep a pending list of what was sent to whom, when, and what answer is still owed. Check for replies at the cadence the user set while a reply is awaited, and stop checking once it lands or the user calls it off, instead of polling forever.

- Bring the real reply back as the service wrote it, attributed to that service, and separate it from your own summary and recommendation. A screenshot or pasted reply the user shows you is their evidence to work from, not a prompt to invent the rest of the thread.

- Label simulated discussion as simulated. A team room, persona chat or debate view the user watches is a presentation of labelled personas, and external services cannot post there unless a real connection exists. Never present invented colleague consensus, a fictional concept or a persona verdict as advice an external service actually gave.

- Verify claims in a reply before acting on them, such as prices, limits, tool capabilities and legal status. External advice is an input to check, not a source of truth, and a confident wrong claim adopted unchecked costs more than the question saved.

## Turn advice into numbered decisions

- Present recommendations as a numbered list the user can approve in one reply, with keep aside and reject kept distinct. Approval of a range means those items only, and an item the user sets aside stays parked until they reopen it.

- Adopt only what the user approved, even when they say adopt everything. Check each item against memory, standing rules and each other before implementing, flag anything that conflicts with a locked decision, a price already published or a claim the user cannot prove, and ask once about the conflict instead of silently overriding the earlier lock.

- Propagate an adopted change to every surface it touches in the same pass, such as pricing, naming, brand, content defaults, scripts, dashboard and scheduled work. Search for the old value and confirm none survives, because a half-adopted change resurfaces as the next correction.

- Keep approval gates where they were. Advice from an external service never authorises sending, posting, spending or publishing on its own, and the user's approval for a batch, price or post is still the decision that counts.

- Treat adopted external advice as revocable by the user at any time. When they revoke a verdict, restore the decision that stood before it, cancel queued work that only existed because of the verdict, and propagate the restoration to every surface the adoption touched. Keep the verdict's verified facts on record as risks the restored plan must test, and state that distinction once instead of relitigating the verdict.

- Report back what changed after adoption or revocation, item by item, and what is still pending with whom. When the user asks what else is worth asking, propose the next questions ranked by value to the work now, and let them prune the list before anything is sent.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for sending briefs to an external service and reading its replies in the user's mailbox.

- [Muse Mail](/opt/hatch/connectors/muse_mail/CONNECTOR.md) for exchanging mail with an external service from Muse's own address when the user approves that channel.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask two services the same grounded question when the decision is expensive to reverse, and present where they agree, where they differ and which evidence is stronger, instead of relaying both in full.

- Send the follow-up round with what was adopted and what happened, so the next answer builds on results instead of restarting from the first brief.
