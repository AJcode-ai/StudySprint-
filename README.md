# StudySprint: Smart Study Planner

A browser-based study tracker that turns daily study logs into clear feedback and reminders. No login or server. Data stays in your browser (localStorage).

## Features
1. **Add an entry:** date, subject, optional topic, minutes and confidence (1-5), with inline validation that rejects blank, negative and future values.
2. **Saved history:** newest first, kept after refresh.
3. **Edit and delete:** totals, chart, progress and alerts update immediately.
4. **Search and filter:** text search, subject, date range, reset.
5. **Goal and dashboard:** weekly goal (default 10 h), 7-day total, per-subject chart, weakest subject, progress bar.
6. **Smart alerts:** subjects not studied for 3 or more days, and hours left to reach the weekly target.

## Bonus features
- **Exam countdown:** days left until your exam.
- **Focus timer:** 25-minute timer that fills the minutes into the log form.
- **Study streak and next step:** consecutive study days, plus the subject to revise next (rule-based, from your latest confidence ratings).

"This week" means today and the 6 days before it. The weakest subject uses all saved sessions.
Sample data is fictional and can be removed with "Clear Sample Data".

## Run it
Open `index.html` in a browser. Keep `style.css` and `script.js` in the same folder.

- `index.html`: page structure
- `style.css`: layout and light/dark themes
- `script.js`: data, validation, dashboard, alerts and bonus features

## Tools and libraries
- Claude (Anthropic): generated the app code and this README
- HTML, CSS and JavaScript (no framework)
- Bricolage Grotesque font from Google Fonts
- GitHub and GitHub Pages: code and hosting
- Playwright (Python): automated browser testing and screenshots, run by Claude

## Screenshots
Taken with sample data.

![Desktop](screenshots/desktop.png)
![Mobile](screenshots/mobile.png)
