### Debugging Apps Script in the browser
Google's obfuscation of the client-side JavaScript is great for security, but hard for debugging.

**Reminder: Remove all `console` and `debugger` statements before publishing the web app.**

`debugger` is almost always more useful than littering the console with `console.log`, except in Apps Script you can't follow along with your source directly.

However, as soon as you hit the first `debugger` statement, all your global variables will leak to the console, which can be super handy.

For this particular project, that means you can access things like `app.cache` and dump that to the console whenever you feel like, without having to use `console.log`.

Place `debugger` right at the top of `js/Init.html`.