# Part 6: Split It, an app built from a one-paragraph spec

[split-it](split-it) is the bill splitter from the spec builder in Part 6, finished and ready to install on a phone. It's a small, personal, finished app: exactly the kind the course recommends for a first build.

## The spec it came from

```text
Split It is a one-page web app that helps me and my friends split a restaurant bill fairly. With it, I can type the bill total; pick a tip of 10, 15 or 20 percent, or type my own; choose how many people are paying; and see what each person pays, rounded up to the cent. Version 1 does not include different amounts per person, other currencies or accounts. It should look clean and friendly, with a white background, one blue accent color and big buttons, and work well on a phone screen. It remembers my last tip choice on this device, using the browser's local storage, so nothing is sent anywhere. Build it with plain HTML, CSS and JavaScript in a single index.html file, with no frameworks, no accounts and nothing to install.
```

After the first version, it took a few rounds of the Part 6 loop (describe, try, fix, repeat), using prompts like this one:

```text
One change, please: when the number of people is 1, hide the "each person pays" line.
Right now: it shows the same amount twice.
Keep everything else the same, and give me the complete updated index.html.
```

Then the publishing prompt from the last lesson added the icon, the manifest and the service worker, so it installs and opens offline:

```text
Turn this app into one I can install on my phone (a PWA).
- Use the picture I've pasted as the app icon, saved as icon-192.png and icon-512.png.
- Add a manifest.json and a service worker called sw.js, so it installs and also opens offline. When I'm online, it should always show the newest version.
- Update index.html to use them.
- It will be online at https://[your username].github.io/[repo name]/
Give me each file separately to download, all for the same folder.
```

## The files

| File | What it does |
| --- | --- |
| index.html | The app itself |
| manifest.json | Tells the phone the app's name, colors and icon |
| sw.js | The service worker: saves the app on the phone so it opens offline |
| icon-192.png, icon-512.png | The app icons |

[Try it live](https://jextrainc.github.io/zero-to-vibecoder-examples/part-6-vibecode/split-it/). To install it, open that page on your phone and add it to your home screen, as you did in Part 3.
