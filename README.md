# sweet-dose
The app reads these two files when it is opened online.

- `content.json`: the words. Leave something blank (`""` or `[]`) to keep what is built into the app. Use `\n\n` for a new paragraph.
- `index.html`: the look. Keep the second line (`sweetdose-screen-2`) and the final `</html>`, or the app ignores the file.

Health reminders: the first five entries are the usual ones. The long list after them (ids like `waterxab`) holds one entry per quarter-hour, so times can be picked in the app. Keep those ids and times as they are. To change wording, edit `gen_content.py` in the app source and run it again.

This repository is public: anyone can read what is written here.

Reminder sound: put an Ogg sound named `tone.ogg` here (under 1 MB) and Sweet Dose uses it from v6 on. For Lilac Sip (v1.1 on), put it in the `water/` folder instead. Delete it to keep the current one; the app then keeps whatever it last downloaded.
