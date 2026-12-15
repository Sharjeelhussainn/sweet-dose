# sweet-dose
The app reads these two files when it is opened online.

- `content.json`: the words. Leave something blank (`""` or `[]`) to keep what is built into the app. Use `\n\n` for a new paragraph.
- `index.html`: the look. Keep the second line (`sweetdose-screen-2`) and the final `</html>`, or the app ignores the file.

Changing the health reminders replaces the whole list. Times are 24-hour:

    "health": [
      {"id": "water", "label": "Drink water", "title": "Water time", "text": "Have a glass of water.", "times": ["11:00", "16:00"]}
    ]

Keep the ids `water`, `meals`, `rest`, `meds` and `sleep` so switches stay as they were set.
This repository is public: anyone can read what is written here.
