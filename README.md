# Instagram-style social app

A responsive, front-end Instagram clone built with HTML, CSS, JavaScript, and
Vite. It includes a home feed with For you/Following tabs, stories, Explore,
Reels, browsable account profiles, account search, notifications, and a local
demo inbox. Your profile's display name, bio, website, and profile photo can be
edited and are saved in this browser. Browser Back returns through visited
views and dismisses open panels/dialogs.

Likes, saves, follows, comments, conversations, and locally created posts are
kept in this browser. Uploaded post images and profile photos are resized
before saving. Seed post photography is loaded from Unsplash.

This is a local demo, not an Instagram service: it has no Meta account login,
server, cross-device sync, or real messaging. Messages stay in this browser;
notifications, incoming messages, and account details are sample content.

## Run locally

1. Install Node.js 22.12 or newer.
2. Run `npm install`.
3. Run `npm run dev` and open the local address printed in the terminal.

Run `npm run build` to create a production build in `dist/`.

## GitHub Pages

The app is deployed at <https://rishav-raj9.github.io/instagram-clone/>. The
Vite configuration derives the GitHub Pages project path from the repository
name in GitHub Actions and uses `/` for local development.
