# A World of Blocks Lessons

**A World of Blocks Lessons** is a browser-based, game-style course for learning how to build and launch a Roblox game. It includes seven short lessons, interactive quizzes and challenges, XP, badges, streaks, sound feedback, and optional confetti.

The project is a self-contained static application: the complete interface and lesson engine live in `index.html`. It has no build step, package dependencies, or backend.

## Lessons

1. **The hook** - Turn a familiar genre into a pitch with one clear twist.
2. **Build small** - Create the smallest playable version of the game.
3. **First three minutes** - Improve onboarding and reduce early player bounce.
4. **Come back** - Plan for repeat play across the first 28 days.
5. **Friends** - Design moments that encourage co-play and invitations.
6. **Thumbnail** - Build an honest, clear thumbnail that earns the click.
7. **Launch** - Publish, measure, and improve with Creator Analytics.

Progress, XP, streak information, sound preferences, and completed lessons are saved in the visitor's browser with `localStorage`. No account or server-side database is required.

## Run locally

Because the app is a standalone HTML file, you can open `index.html` directly in a browser. For the most reliable behavior - especially clipboard access - serve it over HTTP.

### Node.js

If Node.js is installed:

```bash
npx serve .
```

Open the URL printed by `serve`. For example, this may be `http://localhost:3000`.

## Features

- Responsive layout for desktop and mobile
- Seven-lesson progress path
- Quizzes and hands-on challenges
- XP, accuracy, combos, and badges
- Local daily streak tracking
- Generated block mascot and confetti effects
- Web Audio sound effects with a mute control
- Clipboard support for the included Roblox Luau streak script
- Reduced-motion support

The page loads Nunito from Google Fonts. The course remains usable if that font request is unavailable; it falls back to the system font stack.

## Browser storage

The app stores its state under the `rbxguide` key in `localStorage`. Progress can be reset from browser developer tools by removing that key or clearing site data.

No lesson answers or progress are sent to a server.

## Editing lessons

All course content is defined in the `L` array in `index.html`. Its entries contain lesson icons, titles, teaching screens, quizzes, and activity types. Most visual styling is also in the same file.

After editing, refresh the browser to load the changes. No build step is needed.

## License

Copyright © A World of Blocks & Zymono. All Rights Reserved.
