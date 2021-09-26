In the event of a bug or loading issue, user settings and bookmarks saved when using hexagonTab can be recovered from the browser [local storage](https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage).

1. Open hexagonTab
2. Open the developer tools
3. Go to the console ([Finding your browser's developer console](https://balsamiq.com/support/faqs/browserconsole/))
4. Use the command `copy(localStorage.getItem("hexagonTab-backup"))` or `copy(localStorage.getItem("hexagonTab"))` to copy your data to the clipboard
5. Paste this data into an empty text file and save as a [JSON](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON#no_really_what_is_json) file, e.g. `my-hexagonTab-settings.json`.
