# Business Landing Pages

## Ground the design before building

- Check what the user already likes before the first build. Read their saved design references, existing brand material and any design brief in memory or the workspace, and extract the palette, type, layout patterns and the patterns they reject.

- Ask for references when no taste evidence exists. Do not default to a generic agency look, such as a dark gradient hero, glowing buttons and identical cards, and then wait for the user to reject it.

- Carry one clear design system through the whole page. Reserve the loudest accent for the action you want the visitor to take, and keep motion purposeful rather than decorative.

- Use the Fibonacci HSB palette rule as a fast first draft when no palette is settled. Pick a hue, set Primary to Saturation 55 and Brightness 89, Text to the flipped 89 and 55, Background to Saturation 5 and Brightness 100, and Accent to the hue plus 144 degrees, wrapped past 360, at Primary's saturation and brightness. Check the result against the user's references and contrast needs before building with it, and do not copy a reference's example colors when the user rejects that look.

- Use the business's real content when building a demo page, such as its name, services, ratings, hours and photos from its public profiles. Label anything illustrative as illustrative, keep sample sites labelled as samples, and never dress a sample up as work for a real client in another market. Pitch it honestly as built in that style when that is the truth.

- Restore the version the user loved as the base when a rebuild is rejected. A loved demo, card or first build is the foundation to refine, not a prompt to reinvent the design and lose what earned the approval.

- Use the default stack, brand palette and type recorded in memory when they exist, and open `references/design-tool-stack.md` beside this skill for the concrete tools, what is parked and why. Keep the page light on a mid-range phone and a slow connection, avoid effects that fight reading or booking on mobile, and put the booking or contact demo within the first two viewports.

- Premium effects are the exception pre-revenue, one to three per site maximum, never the whole menu. Parallax layers, scroll-scrubbed video, link hover previews, staggered line reveals, hero zoom-through, circle reveals, film grain, curved text, a logo that becomes the menu and sticky section titles each earn their place only when they serve the offer. Respect reduced motion, compress and lazy load heavy media with a poster frame, and keep text readable over every effect.

- Keep parked design tools installed but out of the default path when memory records them as parked. The anti-slop audit still applies as judgement, not tooling, so start from a theme or design system, add components and detail elements, then audit before delivery. Ask before installing or running third-party design code, check each licence before client use, and report which tools are actually installed and connected rather than cloned or waiting on a sign-in.

- Use the context review and build lifecycle skills already installed in the workspace when they fit a client build, and feed the recorded brand system file to every design task instead of restating the palette from memory. Rebuild generated interface output in the default stack and brand, and never ship generated output raw.

- Skip heavy cloud, mobile and platform tooling that the lean stack does not need. Revisit a skipped tool only on a real client need plus the user's approval for any key or cost, and check whether a live connector already covers the job before adding a command line tool for it.

## Make the first screen sell

- State in the first screen, in one look, whose page this is, what the business sells, who it is for and what the visitor should do next. A page that sells only a free offer or a consultation fails this test when a stranger cannot name the services.

- Write the headline around the outcome the customer wants, in plain concrete words that a stranger would repeat back correctly.

- List the actual services where a visitor can scan them, each with a one-line outcome. Name each service once in its section instead of repeating the same list through the page, and keep the list honest and complete enough that the page answers what the business provides without a conversation. A visitor should be able to reach the booking or contact action in about thirty seconds.

- Keep one primary call to action and repeat it at natural decision points. Remove competing actions, filler claims and agency jargon that dilute it, and audit the rendered page for the same call to action appearing twice in one viewport, such as a floating bar over a section button, because repetition the user has to point out means the audit never ran.

- Fill every card with what the service actually is, who it helps and what happens next. A card with a title and empty space, or a screenshot the user asked to remove still sitting in the layout, fails the first look test however clean the grid looks.

## Verify and publish

- Read the finished page as a first-time visitor on a phone-sized screen before calling it ready. Check that the first screen passes the one-look test, nothing overflows or clips, and every control works.

- Verify text visibility from actual screenshots, never from computed contrast ratios or a builder report alone. View every page in both light and dark schemes, on desktop and mobile, including first load with the system set to dark and not only after toggling, and check mixed surfaces such as header, hero, cards and footer as they actually render together. Cover body text, muted text, disabled and pending states, selected states, progress indicators, borders and footer links, and check that floating tiles or bars do not cover other text on mobile.

- Pin the site to its light palette when dark mode cannot be screenshot-verified end to end. Set the light color scheme only, give every section an explicit background and remove the theme toggle, because a half dark site with invisible text is a failed site however good the light version looks.

- Inspect inherited and legacy styles during a redesign instead of trusting the new design tokens alone. Old card backgrounds, inline styles and hardcoded accent colors can override the new theme in one mode while the other mode looks correct.

- Check the copy once more for invented proof, unapproved pricing and claims the business cannot support. Remove them before showing the page for approval.

- Distinguish the preview the user sees from the public link visitors open. Say plainly when an edit is built but the public link still serves the previous version, and publish only when the user approves that version.

- Verify the public link serves the approved version after publishing.

- Add retargeting only when a campaign is funded, and say so plainly when it is parked. When funded, ship retargeting-ready, install the pixel with mapped view, lead, schedule and contact events, gate them behind consent, and set up the custom audiences at handover, following the retargeting setup skill in the workspace when it exists. The ad account and spend stay the client's, and low traffic means no promise of instant retargeting results.

- Cover the recorded search basics before launch, such as titles and meta, social preview, favicon, robots and sitemap, mobile speed, business profile, canonical, alt text, internal links and schema basics, and keep any longer checklist parked until the user unparks it. Treat launch as a checklist, not a moment, because site is live is not done. Beyond the basics, check a useful 404 page, mobile navigation and call to action, loading and form-error and thank-you states, privacy and terms and cookie settings, analytics, working contact details, and search console with reviews as text and AI-search presence. Test the full journey from landing to completing the action, not just the screenshot.

- Preview a structural rebuild before it replaces a locked or live version, and keep the loved version one step away until the user approves the swap on their own phone. A rebuild that feels janky on mobile goes back to the locked base with only the approved text swaps, instead of being defended or patched in place on the public link.

- Check scroll and motion smoothness on a phone-sized viewport, not only layout. Stutter, tiles that jump, and horizontal scroll effects that fight vertical reading fail even when every screenshot looks right, and the direction of any scroll effect matches what the user asked for rather than the builder default.

- Run a security and link pass before publishing. Search the shipped bundle and page source for exposed keys, tokens and secrets, confirm security headers on the public response, and click every link and button to catch dead links and typos in visible copy. Report what was checked and what was found, and never print a secret value in the report.

- Verify every profile surface that should carry the link after publishing, such as social bios, page buttons and messaging profiles. Name the surfaces only the user can save in their app, give the exact link to paste, and confirm each one resolves instead of assuming one update covered them all.

## Available connectors

- [Instagram](/opt/hatch/connectors/instagram/CONNECTOR.md) for the user's saved design references and for a business's public profile content when building a demo page.

- [Places Search](/opt/hatch/connectors/places/CONNECTOR.md) for a business's listing details, ratings, hours and photos.

- [Cloudflare](/opt/hatch/connectors/cloudflare/CONNECTOR.md) and [Vercel](/opt/hatch/connectors/vercel/CONNECTOR.md) for deploying the approved version and checking the public deployment, domains and logs.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Present two or three directions drawn from the user's references, with a recommendation and the risk of each, when the design choice is genuinely open. Build the recommended one when the user delegates the choice.

- Borrow one strong element from a rejected direction, such as a contrasting section or a sticky mobile action bar, when it serves the chosen system instead of diluting it.

- Test the headline and first screen on their own before polishing lower sections. Most visitors decide there, so that screen earns the most revision.

- Name a design direction precisely when prompting or briefing, using established style terms such as skeuomorphism, neumorphism, art nouveau, liquid chrome, De Stijl, Memphis, psychedelic, vaporwave, steampunk, grunge, paper cutout, glitch, anti-design, 3D inflated, isometric, ukiyo-e, brutalism, Bauhaus and mid-century modern. Check the chosen direction against the user's recorded taste before building, since some directions read as generic generated work to a given user.

## Detail files

- `references/design-tool-stack.md` holds the concrete default stack, adopted and parked tools, their repositories, licences and last checked install status. Open it with `muse.read` when choosing the stack or reconsidering a parked tool.
