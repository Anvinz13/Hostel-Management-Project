# NAPKIN - mistakes not to repeat
Format: date | what went wrong | why | rule for next time

2026-11-30 | Used inline Bootstrap gradient style on hero instead of semantic CSS class | Skipped creating a reusable class | Always add a named CSS class for themed components; never hardcode gradient colors inline.
2026-11-30 | Tried to match file content with decoded characters (&amp; shown as &) in edit_file Target | Did not read the raw file bytes first | Always read the exact lines to edit before attempting an edit_file call.
2026-11-30 | Switched a light-themed app to dark mode without asking | Applied Linear dark-first rule blindly | Preserve the app's existing light/dark polarity unless the user explicitly asks to invert it.
