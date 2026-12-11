# Grade Papers prototype

Redesign of the Grade Papers admin screen (`/session/admin/grade-papers`) with updated copy:

- **Navigation tooltip:** "Grade any paper assignment, even one created outside Wayground"
- **Landing page subtext:** "Bring any paper-based assignments to Wayground and let AI help with grading."
- **Upload section title:** "Add your students' papers"

Built with Wayground design system (quizizz-ui, Admin theme) tokens.

## Clickable flow

`public/index.html` is a clickable prototype of the Grade Papers flow, built from the "Review friction explorations" canvas:

1. **Upload and set up**: Start grading →
2. **Grading in progress**: the progress bar fills, then review opens by itself →
3. **Review by question (Q3, all students)**: Approve all →
4. **View report**

Most controls work: add/remove papers (menu, or drag files onto the card), class and grade/subject dropdowns, rubric/question set/answer key uploads, strictness, the partial-credit switch, question tiles, student list, approve/undo per student, editable rubric points that update scores, "What we read" editing, View paper, report tabs, sort, Share, Email parents and End session. Each screen also has its own URL: `#setup`, `#grading`, `#review`, `#report`.

## Files

- `public/index.html`: the clickable flow (what Vercel serves at `/`).
- `public/copy-redesign.html`: the earlier static copy redesign.
- `public/*.png`: logo and paper images.
- `project/`: the original Claude Design canvas source for the copy redesign.
