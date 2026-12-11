# Grade Papers: copy redesign (prototype)

Redesign of the Grade Papers admin screen (`/session/admin/grade-papers`) with updated copy:

- **Navigation tooltip:** "Grade any paper assignment, even one created outside Wayground"
- **Landing page subtext:** "Bring any paper-based assignments to Wayground and let AI help with grading."
- **Upload section title:** "Add your students' papers"

Built with Wayground design system (quizizz-ui, Admin theme) tokens.

## Files

- `public/index.html`: standalone version of the screen. Opens in any browser; this is what Vercel serves.
- `public/wayground-logo.png`: logo used by the page.
- `project/Main.dc.html` and `project/canvas.json`: the original Claude Design canvas source. These render fully only inside the canvas.
