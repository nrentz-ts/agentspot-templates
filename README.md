# AgentSpot templates library

Updates to the Library part of the AgentSpot website: 81 templates (61 agents, 10 workflows, 10 apps), each with a card in the library and a pop-up with the full details.

This repo is the working reference for how the library should look and behave. Open the live version, click around, then build it into the website.

- **Live version:** _add the Vercel link here_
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

- **Team filter** (top row of pills): one at a time. "All" shows everything. The row always stays on one line: on screens too narrow for all 11 pills it scrolls sideways.
- **Type filter** (second row, with search on the right): View all, Workflows, Agents, Apps. It combines with the team filter.
- **Search**: matches the title and description. Typing a search resets both filters to All, so it searches the whole library.
- **Count**: "81 items", updated with the filters. If nothing matches: "No templates match. Try another team or search word."
- **Pop-up**: opens on card click and closes on a backdrop click or Esc. The page behind doesn't scroll while it's open. The black "Try it now" buttons (in the site header and at the top right of the pop-up) go to https://www.thoughtspot.com/agentspot/try-now. Clicking anywhere on a card opens its pop-up.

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
