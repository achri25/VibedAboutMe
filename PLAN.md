# Implementation Plan: Add Projects Section to About Me Website

**Target file:** `docs/index.html`
**Scope:** Add a Projects section below the Skills section with two project cards. No other files changed.

## Step 1 — Locate the insertion point
- Open `docs/index.html`.
- Find the Skills `<section>` (the one containing `<h2>Skills</h2>` and the `.skills` div) and the `<footer>` that follows it.
- **Expected result:** The insertion point is the blank line between the Skills section's closing `</section>` and `<footer>`.

**Note (Step 1 complete):** Confirmed in `docs/index.html` — Skills section closes at `</section>` immediately followed by a blank line, then `<footer>` (© 2026 Anders Hübschmann Christiansen). The Projects section should be inserted in that blank line, between the Skills `</section>` and `<footer>`. No other changes made yet.

## Step 2 — Add the Projects section (HTML)
- Insert a new `<section>` at the insertion point:

```html
<section>
    <h2>Projects</h2>
    <div class="projects">
        <div class="project">
            <h3>About Me Website</h3>
            <p>A personal website created using HTML, CSS and Microsoft Copilot.</p>
        </div>
        <div class="project">
            <h3>AI-Assisted Coding Experiments</h3>
            <p>Experiments using prompting techniques, GitHub and context engineering.</p>
        </div>
    </div>
</section>
```

- **Expected result:** A Projects section appears below Skills, containing two cards with the specified titles and descriptions. Existing sections remain unchanged.

**Note (Step 2 complete):** Inserted the Projects `<section>` with the two project cards directly below the Skills section and above `<footer>` in `docs/index.html`. HTML uses existing 8/12-space indentation; no CSS added yet. Existing sections and content unchanged.

## Step 3 — Add project card styles (CSS)
Use CSS variables for the project card colours instead of hard-coded colour values.
- In the existing `<style>` block, after the `.skill` rules, add:

```css
:root {
  --project-bg: #f9fafb;
  --project-border: #e5e7eb;
  --project-title: #1f2937;
  --project-text: #6b7280;
}

.projects {
    display: flex;
    flex-wrap: wrap;
    gap: 16px;
}

.project {
    flex: 1 1 260px;
    background-color: #f9fafb;
    border: 1px solid #e5e7eb;
    border-radius: 10px;
    padding: 18px;
}

.project h3 {
    font-size: 1.1rem;
    color: #1f2937;
    margin-bottom: 8px;
}

.project p {
    color: #6b7280;
    font-size: 0.95rem;
}
```

- **Expected result:** Cards are styled consistently with the existing design, reusing existing colours (`#1f2937`, `#6b7280`, `#e5e7eb`) plus a neutral `#f9fafb` background. No new external resources added.

**Note (Step 3 complete):** Added project card CSS after the `.skill` rules in `docs/index.html`, defining `--project-bg`, `--project-border`, `--project-title` and `--project-text` in a `:root` block and referencing them via `var()` in `.projects`, `.project`, `.project h3` and `.project p`. Existing sections and content unchanged; no JS or external libraries added.

## Step 4 — Test layout on desktop
- Open `docs/index.html` in a browser at a desktop width (≥ 900px).
- **Testing checks:**
  - Two project cards display side by side.
  - Section matches the white card design of other sections.
  - No horizontal scroll or overflow.

**Note (Step 4 complete):** User manually tested in Chrome at desktop width. Projects section appears below Skills, both cards display correctly, and existing sections are preserved. No website changes made for this step.

## Step 5 — Test layout on mobile
Test the website at 375px screen width using Chrome DevTools.
- Resize the browser to ≤ 600px (or use device emulation).
- **Testing checks:**
  - Cards stack vertically (one per row).
  - Section padding reduces per the existing media query.
  - Text remains readable and no overflow.

**Note (Step 5 complete):** User tested in Chrome DevTools at 375px width. The two project cards stack vertically, text is readable, and there is no horizontal scrolling. No website changes made for this step.

## Step 6 — Review final code changes
- Run `git diff` to confirm only `docs/index.html` was modified.
- **Testing checks:**
  - HTML tags are balanced and CSS braces/semicolons are correct.
  - Visible text uses UK English spelling.
  - No JavaScript, frameworks, or external libraries added.
  - About Me, Interests, and Skills sections and their content are unchanged.
  - Responsive behaviour works on both desktop and mobile.

**Note (Step 6 complete):** Final review performed. Projects section appears directly below Skills with both correct cards; About Me, Interests and Skills sections/content preserved. HTML tags balanced and CSS braces/semicolons valid; no JavaScript, frameworks or external libraries added. Project colours use CSS variables in `:root`. User-confirmed desktop and mobile layouts pass. Only `docs/index.html` and `PLAN.md` were modified; unrelated untracked file `AGENTS_Emoji_Backup.txt` left untouched. No problems found.

## Constraints
- HTML and CSS only.
- Do not remove or alter existing content without approval.
- Do not commit or push without approval.
