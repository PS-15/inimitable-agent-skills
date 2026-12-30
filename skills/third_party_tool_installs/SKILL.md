# Third-Party Tools and Free Resources

## Read the source before deciding anything

- Read the pasted setup document, repository list or reference reel in full before replying. A long setup document is a task to work through, never a reason for a generic refusal, and the reply names the first real decision it contains, such as a free self-hosted route against a paid provider, before any secret or account step.

- Extract the exact list being asked for and check memory and the workspace for what is already installed. Report what already works instead of reinstalling it.

- Answer an is-it-true reference with a split verdict, such as core true and packaging exaggerated, naming the quota, eligibility and reliability limits the reference leaves out. When the user then asks for a true alternative, find the option that actually delivers the useful part and verify its current terms before building anything around it.

- Triage every item before installing anything. Sort the list into light local installs, heavy model or GPU work, items that need an account, payment, hosting, a database or another service, and items that duplicate something already working, and say which group each item landed in.

- Check the licence and the running cost for each item that could touch client or commercial work. Flag non-commercial licences, company licence thresholds, paid tiers and per-use costs before installing, so a free download does not become an unusable tool later. A copyleft licence that is fine for internal use is flagged before the tool is embedded in a client-facing product.

## Get one clear approval, then install

- Ask once for approval to run or install third-party code, naming the exact repositories or packages in scope. Reading a repository and inspecting its manifest and install scripts comes before running them, and approval for one list does not cover a later list.

- Keep paid signups, deployment, connecting an account and creating provider apps as separate decisions. Installing locally and verifying the build does not authorise any of them, and each one is named plainly when it becomes the next step.

- Keep secrets out of chat, memory and ordinary files. The user enters provider secrets in the deployment settings or secure entry flow themselves, local secret files stay out of version control, and no token value is ever asked for, pasted or recorded.

- Install into a durable workspace location with its own environment, such as a virtual environment or a local package folder, rather than scattering tools across the system. Turn off telemetry where the tool allows it and record versions, paths, licence and cache caveats and which workflow stage each tool owns in a stack note beside the install.

## Verify each tool, and say what is only cloned

- Smoke test every install with the smallest real check, such as a version call, an import, a generated sample file or a passing build and test run. A cloned repository with no test is reported as cloned only, never as installed and ready.

- Report the honest state per item when presenting the result. Separate verified working, installed with a known caveat, cloned but blocked on infrastructure such as a container runtime or database, and routed to free or burst GPU because local hardware cannot run it well.

- Route heavy model work free first, then to a burst option the user already pays for, and keep daily single jobs local. Verify the free quota, its reset and its eligibility gates, such as phone or identity verification and account age, and confirm a session actually starts before building a workflow around it, because an account can show the full quota while the session still refuses to start.

- Budget a free quota like money when the user wants most of it used. Plan batch-only sessions that fill the quota without wasting it on idle time, keep a small reserve, name the overflow route, and start no session without the user's approval for that batch. The user authenticates themselves, verification codes go through the protected code flow, and any step that needs their hands is guided one exact step at a time.

- Separate the layers of a repository install before reporting it done. A skill pack, a local full-stack app and a hosted or cloud connection are three different installs with different approvals, so install only the layer the user approved and report the others as not installed or not connected, with what each would unlock. When the user asks for only the useful subset of a pack, report how many were installed and why the rest were skipped, such as paid services, missing accounts or duplication, instead of implying the whole pack landed.

- Name the tools actually used in later work, so an installed tool that never gets used is visible instead of assumed. When the user says install all of a list or folder, still triage it, report installed and skipped with reasons, and confirm each installed skill or tool is discoverable by search before calling it part of the system.

- Verify a notification or alert setup end to end on the device that must react, not from settings screens. Test with the phone locked and the relevant focus or sleep mode on, change one hop at a time, and take the user's observed buzz or vibration as the only proof. When the companion app verifiably has no app notification setting, stop repeating the same test, say plainly which alerts the device can and cannot carry, and pivot to a route it does carry, such as a call alert, verifying that route the same way and naming its cost when answered and unanswered.

- Verify a messaging or automation pilot on the live channel before calling it working. A reply inside a built-in test chat does not prove live auto-reply, and gates such as template approval, a payment method for messages outside the reply window, or a paid plan at client level stay named as skipped until tested. Explain where chats live, whose number and account carry them, and the exact point where cost starts, before any client rollout.

- Run an outreach or messaging tool pilot in export-only mode until sending is separately approved, and verify it live only after that approval. Verify the safe state in the tool's own configuration, such as sending paused, a daily send cap of zero, approval required and no mailbox connected, and report those settings as the proof. Cold sending never starts from the user's primary domain or mailbox.

## Claim free resources without burning the user

- Triage free credits, tools and gifts by use in the work now, not by headline value. Claim the useful-now set first, park the rest with the reason and the trigger that unparks it, such as a domain email or a first client, and say plainly when a broken login is not worth more of the user's time because the tool is not important.

- Verify free means free before starting a signup. Check the current terms for a card requirement, paid trial conversion, eligibility, country and shipping cost, and stop at a card wall instead of asking the user to push through it. A cheap offer is not a free one when the user asked for free only, and a gift with paid shipping gets named as such before any order step.

- Use the exact account identity memory records for claims, and confirm it once per batch instead of per signup. Keep a claimed, parked and blocked record with what each account unlocks, where its usage is tracked and when it expires or pauses for inactivity, so the next batch starts from the record and not from re-asking.

- Batch signups at a size the user can stand, and stop the batch at once when they say pause or that they are fed up. A paused batch resumes only when the user says so, with the remaining list shown first, and approval for one batch never covers the next.

- Give the user one exact step at a time when a signup needs their hands, naming where to tap and what to enter, and warn before any reload that would lose the signup. Use the protected code flow for verification codes, name the expiry when a code is short-lived, and never ask the user to paste a password or token in chat.

- Verify a claimed account actually works before counting it, with the smallest real check the service allows, such as a signed-in dashboard, a test call or a generated sample. An account that exists but will not sign in or start a session is blocked, not claimed, and goes on the record that way.

- Integrate what was claimed or installed into the workflow it was for. A dashboard of systems, credits and usage stays honest about what was last checked and what needs attention, such as an inactivity pause, an expiry or a half-finished setup, instead of showing every account as healthy.

## Available connectors

- [GitHub](/opt/hatch/connectors/github/CONNECTOR.md) for inspecting repositories, files and releases before anything is cloned or run.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Install a shortlist first when the list is long, starting with the tools the next real task will use, and hold the rest as a named queue instead of installing everything at once.

- Build a small sample with a newly installed tool on the user's own material before promising it in client work, so quality, speed and licence limits show up on a test instead of a deadline.
