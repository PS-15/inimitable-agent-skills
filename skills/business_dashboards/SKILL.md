# Business Dashboards

## Ground the design before building

- Check the user's saved design references, existing brand material and any design brief in memory or the workspace before the first build. Extract layout patterns, palette, type and the patterns they reject instead of defaulting to a generic analytics look.

- Report honestly how many references actually cover dashboards when the user asks you to mine their saves. Borrow structure from the strongest one and reject any skin that conflicts with their stated taste.

- Carry one clear design system through the dashboard. Reserve the loudest accent for the number or action that matters most.

- Present a few color and type options as previews of the same frame when the user rejects the current look or asks for options, using a clear proportion rule such as sixty thirty ten, then lock their pick across every linked surface. Repeating the same palette in a new layout is not an option set, and a palette the user names for reuse is applied as named instead of reopened as options.

- Preview a structural rebuild before building it when the user asks to see it first or the information architecture changes, such as splitting a clustered dashboard into departments. Give the preview with an honest recommendation, then build the version they approve.

- When two surfaces are linked or presented as one product, share the design system, navigation pattern and light and dark theme behavior across both. Apply a design correction to every linked surface, tab and matching control in the same pass, so the user never has to repeat it per screen.

- Treat hover as a designed state, not a default wash. Remove light background highlights behind text and cards unless the user asked for them, and scope any requested hover effect, such as a gradient on dropdown options, to those controls only. Audit hover and focus rules across inherited styles before presenting.

## Make it glanceable

- Lead with numbers, not prose, where figures are the point. Put a small set of key figures first, each with a short label and one delta or status line, and cut explanatory text that repeats what a number already says.

- Show the real surface instead of describing it when the dashboard or board is meant to explain a product. Use actual interface cards and images people grasp in one look rather than text-only cards, and use each photo the user supplies exactly once, with licensed extras filling gaps, never a repeated image standing in for variety.

- Fit the overview on one screen where the format allows it. Move supporting detail behind a tap or expand control instead of lengthening the page into a report. For a personal planner, reuse the palette the user names, keep goals, habits and the week on that one screen, and roll the day over at the hour their recorded schedule starts, not at midnight.

- Separate what needs the user from what runs itself. Make pending decisions and tasks tickable when the user will act on them from the dashboard.

- Surface what needs attention as its own queue when the dashboard tracks systems, accounts, credits or usage. Expiry, inactivity pauses, half-finished setups and blocked items get a visible prompt with the next action, and every field and result is clickable through to its source or detail instead of dead text the user has to ask about. Usage figures say when they were last checked, and an unchecked account never shows as healthy by default.

- Show pipelines and progress as one clear visual each, such as a funnel or progress bar, rather than several charts competing for the same glance.

- Leave out instructional or footer wording the user did not ask for. A dashboard they check daily should end with their data, not with directions.

## Add motion that shows state

- Use motion to confirm state and guide the eye, such as staggered tile entrances, animated progress and a checkmark draw when an item is ticked.

- Keep motion fast and purposeful, and respect reduced-motion settings. A static dashboard that reads like a document and a dashboard full of decorative animation both miss the point. Animate numbers on refresh so they count to the new value instead of jumping, and verify scrolling itself is smooth on the device the user opens it on, because a janky scroll reads as broken however good the tiles look.

- Filter reference motion effects by surface before applying them. Effects that work in a reel, such as glitch or shake, usually fight a dashboard, so carry over only the subtle set that confirms state and leave the rest in the reel library.

## Keep the data honest and current

- Show real figures only, including honest zeroes. Label anything illustrative as illustrative and never fill a gap with an invented number.

- State when the data was last refreshed and how it updates. Give the user a manual refresh when a scheduled refresh also runs.

- When a dashboard tracks outreach, approvals or send queues, enforce a never-send-duplicates guard in the data model and UI: one approved message per recipient with a claimed, sending, sent or uncertain status, a pre-send thread-verified flag, and a hard stop state on duplicate risk. The dashboard must never queue, resurface or mark sendable a second copy of a message already sent, queued, in-flight, manually sent or of uncertain outcome, and duplicate copies found in a thread are flagged with count and thread, never silently merged away.

- Ground every item on a personal or vision board in memory, goals or the user's own words. Label anything unverified as an aspiration awaiting their confirmation, and never invent a goal, marker, place, deadline or count to fill a board, because a wrong item presented as theirs costs more trust than a gap.

- Review the finished board or dashboard against its source facts before presenting it, checking places, deadlines, counts, separations between offers and standing rules. Fix what the review finds in the same pass and surface only the item that genuinely needs the user's confirmation.

## Verify and hand over

- Verify the finished dashboard by using it. Tick an item, expand the detail, check the key figures against their sources and confirm counts change as expected.

- Audit text contrast in light and dark mode, including muted labels, ticked and disabled states and progress indicators. Check any widget-sized view at its real sizes when one exists.

- Give text over imagery, glass or gradients an overlay or scrim strong enough to read at real size before presenting. Visibility the user has to ask for means the contrast check never covered that spot.

- Check the smallest text at its real rendered size for legibility and completeness, not just contrast. Tiny labels that clip, truncate or render with a broken-looking font fail even when the layout passes.

- Verify the exact element and state the user flagged, in the rendered result, in light and dark mode. Hover the card, open the dropdown and switch the tab yourself. Source inspection alone does not prove a hover or motion fix, and a build report that leaves that state unconfirmed means it is unconfirmed, so say so instead of calling it live or fixed.

- Re-run the hover and highlight audit after adding any new card, section or tab, on every linked surface. New content inherits styles that can bring back a wash the user already had removed, so a fix verified before the addition does not cover what was added after it.

- Verify new content from the view the user opens first, beside the related content they expect it with. A correct section on another tab reads as missing, so check findability, not just existence.

- Hand over a dashboard or prototype Space as its card in the chat. A bare internal path is not a link the user can necessarily open, so never present that as the way in.

- Check the current product documentation for the user's platform before promising home-screen or widget steps. When the user reports the option is missing on their device, stop repeating the same steps, say plainly that it is not available to them yet and offer the nearest workaround.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for the user's saved design references when grounding the layout.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build the recommended layout when the user delegates the choice, instead of presenting options they then have to sort through.
