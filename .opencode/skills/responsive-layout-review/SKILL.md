---
name: responsive-layout-review
description: Use when asked to review a website's responsive HTML and CSS layout, mobile card stacking, text readability, or horizontal overflow.
---

# Responsive Layout Review

Review the existing website without changing its files.

## Review steps

1. Read the actual HTML and CSS in docs/index.html.
2. Identify the layout rules and media queries.
3. Check how cards and text should behave on smaller screens.
4. Look for possible horizontal overflow or narrow content.
5. Explain what still needs to be tested in a browser.
6. Include a specific review for a 375px mobile screen. Check card stacking, text readability and horizontal overflow.

## Response format

Use these headings:

### What works
Explain the responsive features already present.

### Possible problems
Describe issues supported by the actual code.

### Browser checks
Suggest simple manual checks.

Keep the response short and suitable for a beginner.

Do not edit files, install packages, commit changes, or push to GitHub.

Do not claim that browser tests were completed unless they were actually performed.