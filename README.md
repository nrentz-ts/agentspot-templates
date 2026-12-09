# AgentSpot templates library

Updates to the Library part of the AgentSpot website: 81 templates (61 agents, 10 workflows, 10 apps), each with a card in the library and a pop-up with the full details.

This repo is the working reference for how the library should look and behave. Open the live version, click around, then build it into the website.

> [!WARNING]
> **The top of the page is a placeholder. Do not ship it.** The site header (the "AgentSpot" text, the Solutions / Library / Pricing / Compare / Resources nav, "Try it now" and "Log in") and the hero ("A digital workforce for every team.") only exist so this page runs on its own. The nav items are not links and "Log in" goes nowhere. Replace both with the real thoughtspot.com header and hero. Everything from the team filters down is the real library.

- **Live version:** https://agentspot-templates.vercel.app/
- **Run it locally:** from the repo folder, run `npx serve .` and open the URL it prints. (Opening `index.html` straight from disk won't work: the page loads its data with `fetch`.)

## What's in the repo

| Path | What it is |
| --- | --- |
| `index.html` | The whole library page: filters, search, cards and pop-up. Plain HTML, CSS and JavaScript with no build step and no dependencies. The site header and hero are placeholders for the real site's. |
| `data/templates.json` | All templates and their copy. **This is the source of truth for content.** |
| `previews/<id>.html` | The "What you get" sample for each template, as an HTML fragment with inline styles. |
| `assets/avatars/` | Agent avatars (`.webp`), the same ones as on thoughtspot.com/agentspot/library today. |
| `assets/connectors/` | Logos of the 11 connectors the templates use: Google Workspace, Microsoft 365, Slack, Salesforce, Snowflake, Jira, Gong, GitHub, Zoom, Zendesk and HubSpot. |

The copy is final and approved: titles and descriptions are word for word from the approved template doc. Please don't edit the wording. Ask Nicolas Rentz if something needs to change.

## The data

`data/templates.json` has four keys:

- `functions`: the 10 team filters, in display order.
- `types`: `Agent`, `Workflow`, `App`.
- `connectors`: connector key → `{ name, icon }`.
- `templates`: one entry per template:

| Field | Shown where |
| --- | --- |
| `id` | Unique slug. Also the preview's file name. Use it for the template's URL. |
| `title` | Card title and pop-up heading. |
| `type` | Used by the type filter. It isn't shown as a label. |
| `functions` | Teams the template belongs to. The card shows one chip: the selected team filter if the template belongs to it, otherwise the first team. The pop-up shows a chip for every team. |
| `description` | Card (cut off at 3 lines with "…") and pop-up (in full). |
| `timeSaved.value` + `timeSaved.label` | Card footer, for example "**~1 hr** saved a week". |
| `timeSaved.value` + `timeSaved.detail` | Pop-up "Time saved" tile. |
| `cadence.value` + `cadence.detail` | Pop-up "Free each week" tile. |
| `connectors` | Connector keys. Icons are shown overlapping, on the card and in the third pop-up tile. Two templates use only built-in web search and have none: their card shows no icons, and the pop-up shows two tiles instead of three. |
| `avatar` | Avatar image path. |
| `preview` + `previewNote` | "What you get" section. The note is the small grey line under the preview. |
| `steps` | "How it works": a numbered list. |

## Behavior

- **Team filter** (top row of pills): one at a time. "All" shows everything. Each team pill shows how many templates it has, within the selected type (for example "Sales 16"); "All" has no number. The row always stays on one line. When the screen is too narrow for all 11 pills, it scrolls sideways (swipe, trackpad or mouse wheel), and a fade with an arrow button appears on whichever side has more pills, so it also works with a plain mouse.
- **Type filter** (second row): View all, Workflows, Agents, Apps, then search after a thin divider. It combines with the team filter.
- **Search** (right after the type pills, "Search all templates"): matches the title and description. Typing a search resets both filters to All, so it searches the whole library.
- **Count line**: "All templates" when nothing is filtered (no total on purpose). Once you filter: "10 templates". Once you search: "3 templates match "contract"". If nothing matches: "No templates match. Try another team or search word."
- **Template details**: clicking anywhere on a card opens its details. The page behind doesn't scroll while they're open.
  - **Desktop and tablet**: a pop-up that closes on a backdrop click or Esc.
  - **Phones (640px wide and under)**: a full-screen page with a sticky "‹ All templates" bar at the top to go back. The placeholder nav is hidden, and every preview has a phone layout: chat replies use the full width, stat tiles and KPIs stack, workflow steps run top to bottom, and wide apps rearrange (timelines become lists, side-by-side panels stack). Desktop and tablet are unchanged.
- **"Try it now"**: the black buttons (in the site header and at the top right of the template details) go to the sign-up page, https://www.thoughtspot.com/agentspot/try-now. They don't open the specific template.
- **A link per template (nice to have, your call):** each template has its own URL, the page address plus `#<id>`, for example `…/library#see-who-owes-you-a-reply-every-monday`. Opening that link opens the template directly, and the browser's back button closes it. It's built and working here, but **the web team decides whether to keep it**: it's not required for launch, and you may prefer real pages per template (`/library/<id>`), which search engines can index. The code is the `syncWithUrl` part of `index.html`; leave it out and everything else still works.

## Style spec

**Fonts:** Geist (400/500/600) for text, Geist Mono (400/500) for chips, filters, counts and section labels. Both are on Google Fonts.

**Colors**

| Use | Value |
| --- | --- |
| Page background | `#FEF3EA` |
| Hero gradient | `#FDE4D3` → `#FEF3EA` |
| Brand purple (headings, active filter, step numbers) | `#4842A6` |
| Lavender (card gradient top, pop-up tiles, active filter fill) | `#F3F2FF` |
| Card chip fill | `#EEEBFB` |
| Body text | `#09090B` |
| Secondary text | `#5B5B66` |
| Light text (card "saved" line) | `#9A9AA5` |
| Dark button | `#0B1026` |
| Peach outline (cards, filters, search, pop-up chips) | `#F7A98A` at 60% on cards, `#ECDFD3` on filters and search |
| Type dots | Agent `#8B7FE8`, Workflow `#F08A4B`, App `#3DBE8B` |

**Card:** grid of columns at least 260px wide with a 16px gap. 18px padding, 20px radius, minimum height 270px, background gradient lavender → white at 55%. Avatar 50px. Title 18px/24px medium. Description 14px/21px, 3 lines max. Connector icons are 20px in a 34px white circle with a soft shadow (`0 1px 4px rgba(11,16,38,.16)`), overlapping by 6px. On hover the card lifts 2px and gets a purple shadow.

**Pop-up:** 870px wide, 24px radius, padding 40px / 40px / 36px, dark backdrop `rgba(11,16,38,.65)`. Avatar 76px. Heading 24px/30px medium. The dark "Try it now" pill sits top right. Description 15px/25px. Three tiles at 12px radius with 16px × 18px padding. Section labels ("What you get", "How it works") are centered Geist Mono 12px uppercase with a thin line on each side, and 44px of space above them.

All the exact values are in the `<style>` block at the top of `index.html`, grouped by area.

## The previews

Each `previews/<id>.html` file is a self-contained fragment with inline styles, so it can be dropped into any page as is. It shows the one result the template produces:

- **Agents** show a chat exchange styled like the real AgentSpot chat.
- **Workflows** show the schedule, the steps, and the output of the last step (often an email).
- **Apps** show the app window.

All people, companies and figures in the previews are fictional sample content.

**Phone layout:** the previews have inline styles, so the phone rules in `index.html` reach into them through a few class names: `x-*` (the shared chat, stat tile, row and KPI blocks), `wf-*` (workflow steps), `mail-*` (email), and one prefix per wide app (`day-`, `rq-`, `bv-`, `rel-`, `vendor-`, `ct-`, `bvc-`, `cs-`, `fb-`, `qt-`). A few apps also carry a phone-only version of one part (a list instead of a timeline, for example), hidden on desktop. If you move the previews into your own page, bring the `@media (max-width: 640px)` block along.

## Connector logos: known exceptions

The website follows the product: a template shows the connectors it works with today. These are deliberate exceptions, where the website shows a connector the product template doesn't mention yet:

| Template | Logos beyond the product template |
| --- | --- |
| Calculate revenue accruals for close | Snowflake |
| Reconcile revenue for the RPO report | Snowflake, Salesforce |
| Check pricing against ASC 606 | Snowflake, Salesforce |
| Find dormant SKUs to retire | Snowflake |

They're already in `data/templates.json`. Please keep them as they are.
