# airtable-interface-feedback

<p align="center"><img src="docs/demo.webp" alt="Comment mode on an Airtable custom interface: hover an element, click it, type a note, and a numbered pin appears" width="900"></p>

**Figma-style pinned comments for Airtable custom interfaces.** Testers click anything, leave a note, and reply in threads. Every note is saved as a record in your base, with the technical detail a developer or agent needs to fix it. Think BugHerd or Marker.io, but the feedback lives in Airtable.

- **One file:** `src/feedback.tsx`. It uses only React and `@airtable/blocks/interface`, has no other dependencies, and injects its own CSS.
- **@-mentions:** type `@` to tag anyone with access to the base. They get an `@N` badge until they open the note, and their pins are yellow.
- **Themeable:** design a theme in the [playground](https://jpaulgale.github.io/airtable-interface-feedback/playground/) and paste it in.

## Quick start

1. **Create the table** in your base. You need a personal access token with the `schema.bases:write` scope:
   ```bash
   AIRTABLE_PAT=pat... uv run scripts/create_table.py appXXXXXXXXXXXXXX
   ```
   You can re-run it safely: it only adds fields that are missing. You can also create the table by hand from the field list below.
2. **Copy `src/feedback.tsx`** into your extension, next to `index.tsx`.
3. **Render it once** in your App:
   ```tsx
   import {FeedbackLayer} from './feedback';

   function App() {
       const base = useBase();
       return <>
           <FeedbackLayer base={base} page="Dashboard" />
           <Dashboard />
       </>;
   }
   ```
4. **Theme it** (optional): open the [playground](https://jpaulgale.github.io/airtable-interface-feedback/playground/) (or `playground/index.html` locally), choose colours, radius, font, pin shape, button corner and any of the text. Then copy the **Theme (TS)** output over `FEEDBACK_THEME` in `feedback.tsx`, or pass it as the `theme` prop.

**Fonts:** by default the layer uses the interface's own font. If you pick a different font, your interface has to load it. The layer never fetches fonts, and many Airtable orgs block font CDNs (if so, bundle the font or serve it from an Airtable attachment). The playground loads Google Fonts only for the preview.

Releasing to Airtable works the same as for any other change (`block release`, or your usual AI-element flow).

### Handing it to an agent

Open the playground, set the theme, switch to **Agent prompt** and copy it. The prompt holds the theme and the four steps above, so an agent like Claude Code can wire the component in by itself. Also point the agent at [`AGENTS.md`](AGENTS.md).

## Props

| Prop | Default | |
|---|---|---|
| `base` | required | From `useBase()` |
| `page` | required | Page name stored on each note. Pins only show on their own page. |
| `theme` | `FEEDBACK_THEME` | `Partial<FeedbackTheme>`, merged over the default |
| `labels` | `FB_LABELS` | `Partial<FeedbackLabels>`: every string the layer shows (button, banner, menu, composer, reply, buttons). The playground writes this for you. |
| `tableName` | `"Interface Feedback"` | |
| `build` | `"dev"` | Stamped on every note, for example a git SHA or release date, so you know which build was reviewed |
| `roster` | none | `{table, field}`: who can be @-tagged when the element gets no collaborator list (see below) |

## The table

| Field | Type | Written by the layer |
|---|---|---|
| **Comment** (primary) | Long text | The note |
| Status | Single select: Open, In Progress, Resolved, Won't Fix | `Open`; **Mark resolved** sets `Resolved`. Resolved notes disappear from the page. |
| Page | Single line | `page` prop |
| Context | Long text | `Dashboard › section "Summary" › table › row "X" › column "Deadline" › "Jan 30"` |
| Element | Single line | Tag, role and label of the element |
| Element Text | Long text | The element's text, or the text the user selected |
| Left By / Left By Email | Single line / Email | Current Airtable user |
| Replies | Long text | Thread. Each reply starts with a `— Name · date` line. |
| Resolution | Long text | For the developer: what changed |
| Build | Single line | `build` prop |
| Anchor / Position | Single line | CSS path and the point within the element, used to re-pin the note |
| Technical Detail | Long text | HTML snippet, React components, ancestors, computed styles, viewport/dialogs/tabs/filter state, URL, browser |
| Mentioned | Single line | User ids tagged with `@` in the note or its replies, comma-separated |
| Seen By | Single line | Tagged user ids who have opened the note since they were last tagged |
| Created | Created time | |

Only **Comment, Page, Anchor, Position and Status** are required. Any other field that's missing is skipped. Field names are in `FB_F` at the top of the file if you need to rename them.

## @-mentions

<p align="center"><img src="docs/mentions-demo.webp" alt="Sam types @jo in a comment, picks Jordan Lee from the suggestions and saves. In Jordan's view the Feedback button shows a yellow @1 badge; clicking it opens the comment, whose pin is yellow while other comments' pins stay blue" width="800"></p>

Add the **Mentioned** field (and **Seen By**) to turn tagging on. Typing `@` in a comment or reply suggests people; arrow keys or the mouse pick one, and Enter or Tab inserts `@Full Name`. When the note is saved, everyone named is added to Mentioned.

A tagged person sees an `@N` badge on the Feedback button, and pins for comments that tag them are yellow (everyone else's keep the theme colour). Clicking the button opens their first unread mention, and opening it adds them to Seen By, which clears the badge. Tagging someone again in a reply removes them from Seen By so the badge comes back.

- **Who can be tagged:** everyone in `base.activeCollaborators`. Some element types get an empty list. In that case pass `roster={{table: 'Team', field: 'User'}}`: a table with one record per person and a User (collaborator) field.
- **No email:** Mentioned is plain text, so Airtable sends no notification. To email people, add an automation on Mentioned changing.
- **Badge colour:** the highlight is yellow by default. Set the CSS variable `--fb-mention` on a parent element to change it.

**Permissions:** anyone who can see the table sees all open notes. Anyone who can create records can leave notes. Anyone who can update records can reply and resolve.

## Triage workflow

Filter the table to `Status = Open` and group it by Page. To fix notes with an agent, export the records, or give it read access through the Airtable MCP. Tell it to work through each note using its `Context` and `Technical Detail`, fill in `Resolution`, and set `Status = Resolved`.

## Developing

- `uv run scripts/sync_playground.py` copies the CSS from `src/feedback.tsx` into the playground. Run it after you change any styles.
- `example/App.tsx` shows a minimal extension entry.

**Acknowledgements:** recording React component names and computed styles in the technical detail was borrowed from [Agentation](https://agentation.dev).
