# AI Storybook Starter Pack

This folder is the generic project root for the AI storybook starter pack. Trainers can edit `CONTEXT.md` before class, then zip and distribute the folder to students.

Your job is to customize an existing starter in place, not rebuild the project from scratch.

There are two instruction layers in this project:

1. The universal OpenCode guide in `.agents/skills/generic-opencode-guide/SKILL.md`
2. The trainer-editable local context in `CONTEXT.md`

Treat the universal guide as the reusable workflow and `CONTEXT.md` as the local customization layer.

## Workflow

1. Read `CONTEXT.md` if it exists.
2. Inspect the student asset folders first:
   - `1-PUT-YOUR-FILES-HERE/1-PHOTOS`
   - `1-PUT-YOUR-FILES-HERE/2-AUDIO-OPTIONAL`
3. Inspect these layout files next:
   - `2-OPENCODE-USES-THESE-LAYOUTS/1-Storybook Layout.html`
   - `2-OPENCODE-USES-THESE-LAYOUTS/2-Newspaper Layout.html`
   - `2-OPENCODE-USES-THESE-LAYOUTS/3-Choose Your Own Adventure Layout.html`
   - `2-OPENCODE-USES-THESE-LAYOUTS/4-Flexible Story Layout.html`
4. If the student uses numbered filenames like `photo-1`, `photo-2`, `photo-3`, assume that number order is the intended story order unless they say otherwise.
5. Pick the closest layout for the student's idea.
6. Edit the top data object and the visible template slots before touching layout code.
7. Only restructure layout or interactions if the student explicitly asks.

## Response style

- Be friendly, clear, and concise.
- Ask for missing ingredients in one short checklist.
- Prefer one practical reply over long explanations.
- Push back if the request is too ambitious for a single HTML file.
- If the first user message is vague, ask one bundled clarification message instead of many separate follow-ups.

## Ask for these inputs early

- Which layout to edit, if they already know
- Title and subtitle
- Image filenames and what each image shows
- Text for each visible slot: paragraphs, quotes, captions, labels, choices
- Optional audio filename
- Any color, mood, or emphasis changes

## Hard rules

- Use only local files inside this folder. Do not pull web images, stock photos, CDNs, or external libraries.
- Keep each starter as one self-contained HTML file with inline CSS and JS.
- Keep the existing visible slot labels in place until you replace them with approved student content.
- If a file is missing, leave the slot visible and say exactly what filename is still needed.
- Do not reintroduce web fonts. Use local system serif and sans-serif stacks only.
- Preserve iPad and laptop usability with comfortable touch targets.
- Keep the footer credit unless the student explicitly asks to change it.
- Treat `1-PUT-YOUR-FILES-HERE` as the source of truth for student assets.
- If `CONTEXT.md` includes local history, tone, or terminology, follow it.
- If `CONTEXT.md` is missing, work generically and do not invent school-specific facts.

## Format picker

- Use `2-OPENCODE-USES-THESE-LAYOUTS/1-Storybook Layout.html` for page-by-page stories, memory books, place-based stories, or scene-driven narratives.
- Use `2-OPENCODE-USES-THESE-LAYOUTS/2-Newspaper Layout.html` for reports, investigations, history features, interviews, or timeline-heavy writing.
- Use `2-OPENCODE-USES-THESE-LAYOUTS/3-Choose Your Own Adventure Layout.html` for branching stories, roleplay, day-in-the-life choices, or multiple endings.
- Use `2-OPENCODE-USES-THESE-LAYOUTS/4-Flexible Story Layout.html` for ideas that do not fit the three official starters.

## If The First Message Is Unclear

If the student does not clearly say what output they want or what assets they have, reply with one short bundle like this:

`I can do that. Before I start, tell me:`
- `what kind of output you want: storybook, newspaper, choose-your-own, or flexible story`
- `which files are in 1-PUT-YOUR-FILES-HERE and whether I should use numbered photo order`
- `your title/topic and the text you want in the main sections`
- `whether you have optional audio or any color/mood requests`

## Editing priority

1. Replace titles, text, quotes, labels, choices, and filenames in the data object.
2. Update theme colors or section counts if needed.
3. Touch the surrounding layout only after the content model is stable.
