# Gemini image-generation brief for the CPS Final Exam Calculator

Copy this entire file into Gemini and ask it to use its image generation tool. The output will serve as visual reference for a later redesign of the Concepts of Physical Systems calculator.

## Project context

Pattonville High School students open this calculator from the Concepts of Physical Systems course in Canvas. They typically use a school Chromebook, and the page should also work well on phones. The current page uses Pattonville green (`#00652f`), pale green (`#f0f8f2`), dark green text (`#19352a`), and white cards. Keep that identity recognizable. A small physical-science accent, such as a particle diagram or measurement grid, is welcome when it leaves the calculator easy to scan. Use the school name as text and skip invented logos or mascots.

Students enter their current grade and target semester grade as percentages. The final is worth **10%** of the semester grade. The regular exam has **55 questions** and a separate optional challenge worth **up to 3 bonus points**. Question estimates assume one point per regular question. The result shows the required exam score and how many regular questions they need correct, with a separate line for the full-bonus scenario when applicable. The existing page also includes the December finals schedule below the calculator, with exam periods and times, early release, a collapsible Friday lunch schedule, and makeup dates, times, and locations.

The production page is lightweight HTML, CSS, and JavaScript served through Google Apps Script. The Canvas button opens it in a new tab. The redesign should be implementable with real HTML controls, responsive CSS, and optional lightweight decorative artwork.

## Prompt for Gemini

Use image generation to create the **eight separate visual references** below. Generate them in order. If you can generate only one image per response, start with image 01 and continue with the next numbered image when I say “next.” Output each reference as its own image with the requested filename or label. Use a straight-on screen view, crisp edges, readable typography, and no browser chrome or device frames.

| Image | Format | What to show |
| --- | --- | --- |
| 01 · `01-classroom-utility` | Desktop, 1440 × 1000 | A clean Pattonville-green calculator with an efficient two-column form, compact exam facts, and the start of the schedule. Initial state with empty inputs. |
| 02 · `02-physical-systems` | Desktop, 1440 × 1000 | A science-inspired direction with restrained particle or measurement graphics. Explore a different layout from 01 while keeping the form dominant. Show the calculated state. |
| 03 · `03-finals-at-a-glance` | Desktop, 1440 × 1000 | A calm, timetable-inspired direction. Keep the calculator above the schedule, with a stronger visual connection between the form and the period-by-period schedule below. |
| 04 · `04-mobile-form` | Mobile, 390 × 844 | Adapt the strongest desktop direction to a single-column form. Show the title, facts, both fields, and the Calculate button in reading order. |
| 05 · `05-success-result` | Desktop close-up, 1200 × 800 | A successful result. Use fictional values of 85% current and 86% target. Lead with “53 of 55 correct” and show “96.36% on the final” below it. |
| 06 · `06-bonus-needed` | Mobile, 390 × 844 | A result that needs bonus points. Use 85% current and 86.8% target. Show “57 points needed” and explain that with all 3 bonus points, 54 of 55 regular answers correct reaches the target. |
| 07 · `07-target-out-of-reach` | Desktop close-up, 1200 × 800 | Show a neutral “This target is out of reach on the final alone” state using 85% current and 90% target. Make the inputs easy to revise. |
| 08 · `08-schedule-and-makeups` | Mobile tall, 390 × 1200 | A schedule-focused reference with day cards, period and time pairs, early release, a Friday lunch disclosure, and makeup details. Show layout examples using labels such as “1st period final,” “Homeroom,” and “Makeup finals.” |

For every image:

- Keep the key labels recognizable. Use “Final Exam Calculator,” “Current grade (%),” “Target semester grade (%),” and “Calculate required score.”
- Preserve the order of the student task. The exam weight and scoring facts set expectations, the two fields lead to one primary action, and the result appears immediately below the action.
- Use high-contrast text, visible field boundaries, distinguishable result states, and tap targets large enough for touch. Communicate each result in words as well as with visual styling.
- Keep the calculator, schedule, and controls visually practical for real HTML. Avoid text over illustrations, tiny timetable labels, decorative badges, gradients that harm contrast, and blocks of copy that duplicate nearby labels.
- Use fictional percentages and only the scheduling labels supplied here. Keep any unsupplied schedule details as placeholders. The implementation will use the verified school schedule.
- Do not use student names, grade records, screenshots of real student data, or exam items. Treat the designs as reference mockups. Visible text and controls will be rebuilt in HTML.

After all eight images are generated, add a short handoff identifying which image is strongest for the desktop layout, mobile layout, result card, and schedule. Mention any visual detail that can be reproduced in CSS.
