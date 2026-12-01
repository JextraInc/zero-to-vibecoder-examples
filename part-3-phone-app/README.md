# Part 3: the sample app icon

Part 3 turns your website into an app on your phone, and every app needs an icon. Use this one, or any square picture you like, such as a logo.

- [icon-512.png](icon-512.png): 512 by 512 pixels
- [icon-192.png](icon-192.png): 192 by 192 pixels

Download either one and paste or drag it into your chat with Claude, then send the prompt from the lesson:

```text
Turn my website into an app I can install on my phone (a PWA).
- Use the picture I've pasted as the app icon, saved as icon-192.png and icon-512.png.
- Add a manifest.json and a service worker called sw.js, so the app installs and also opens offline. When I'm online, it should always show the newest version.
- Update index.html to use them.
- It will be online at https://[your username].github.io
Give me each file separately to download, all for the same folder.
```

Claude makes the other sizes it needs, so one picture is enough.
