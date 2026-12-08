# Instagram Clone

<p align="center">
  <a href="https://rishav-raj9.github.io/instagram-clone/"><strong>Open the live demo ↗</strong></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/rishav-raj9/instagram-clone/actions/workflows/pages.yml">Deployment status</a>
</p>

<p align="center">
  <a href="https://github.com/rishav-raj9/instagram-clone/actions/workflows/pages.yml"><img alt="GitHub Pages deployment" src="https://github.com/rishav-raj9/instagram-clone/actions/workflows/pages.yml/badge.svg"></a>
  <img alt="Built with Vite" src="https://img.shields.io/badge/built%20with-Vite-646CFF?logo=vite&logoColor=white">
  <img alt="Runs in the browser" src="https://img.shields.io/badge/runs-in%20your%20browser-2ea44f">
</p>

An Instagram-inspired, responsive social app built with vanilla JavaScript,
HTML, CSS, and Vite. Explore a sample feed, interact with posts, browse
profiles, and try the other screens directly in your browser.

> **This is a frontend demo, not Instagram.** It has no real accounts, login,
> password handling, server, or cross-device sync. Instagram and Meta are not
> affiliated with this project.

## Jump in

| Want to… | Go straight there |
| --- | --- |
| Browse the home feed | [Open Home](https://rishav-raj9.github.io/instagram-clone/#home) |
| Find accounts | [Open Search](https://rishav-raj9.github.io/instagram-clone/#search) |
| Discover posts | [Open Explore](https://rishav-raj9.github.io/instagram-clone/#explore) |
| Watch the Reels demo | [Open Reels](https://rishav-raj9.github.io/instagram-clone/#reels) |
| View the sample profile | [Open Profile](https://rishav-raj9.github.io/instagram-clone/#profile) |
| Try the post composer | [Create a post](https://rishav-raj9.github.io/instagram-clone/#create) |
| Open the demo inbox | [Open Messages](https://rishav-raj9.github.io/instagram-clone/#messages) |

## Take a quick tour

1. **Explore the feed.** Switch between **For you** and **Following**, then
   open a story or browse posts.
2. **Interact with a post.** Like it, double-click or double-tap its image,
   save it, share its link, or add a comment. The emoji button inserts an emoji
   into the comment field.
3. **Find an account.** Use Search or select a username to view its profile.
   Follow accounts and check your own **Saved** tab.
4. **Make it yours.** Open your profile and choose **Edit profile** to update
   your display name, bio, website, or profile photo.
5. **Try creating a post.** Select an image, add an optional caption, and
   share it to your local demo feed.
6. **Navigate naturally.** Use the app's navigation, browser Back, or the
   direct links above to move between screens.

## What's inside

| Area | What you can do |
| --- | --- |
| Feed | Browse sample posts and switch between personalized and following feeds |
| Stories and Reels | Open story previews and browse a Reels-style feed |
| Explore and Search | Discover sample posts and filter suggested accounts |
| Post actions | Like, save, share, and comment on posts |
| Profiles | Browse sample accounts, follow them, edit your local profile, and view saved posts |
| Messages and notifications | Explore sample conversations and activity screens |
| Responsive layout | Use the navigation and feed on desktop or mobile-sized screens |

<details>
<summary><strong>What gets saved in my browser?</strong></summary>

Likes, saves, follows, comments, conversations, profile edits, and posts you
create are stored in this browser using local storage. Uploaded post images
and profile photos are resized before being saved. Nothing is uploaded to an
application server; clearing this browser's site data resets the local demo.

Seed photos are loaded from Unsplash, so those images require an internet
connection.

</details>

<details>
<summary><strong>What isn't implemented?</strong></summary>

There is no sign-up, login, password storage, real user identity, live
messaging, server-side feed, or syncing between devices. The accounts,
notifications, incoming messages, and social activity are sample content.

</details>

## Run it locally

You'll need **Node.js 22.12 or newer**.

```bash
git clone https://github.com/rishav-raj9/instagram-clone.git
cd instagram-clone
npm ci
npm run dev
```

Open the local URL printed by Vite. To create and preview a production build:

```bash
npm run build
npm run preview
```

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the local development server |
| `npm run build` | Build the app into `dist/` |
| `npm run preview` | Preview the production build locally |

## Project map

| File | Role |
| --- | --- |
| `index.html` | App shell, navigation, and dialogs |
| `app.js` | Feed, profile, navigation, and interaction behavior |
| `styles.css` | Responsive layout, theme, and component styles |
| `vite.config.js` | Local and GitHub Pages base paths |
| `.github/workflows/pages.yml` | Build and deploy the site to GitHub Pages |

## Deployments

Every push to `main` runs the GitHub Pages workflow. The Vite build reads the
repository name from GitHub Actions so project pages use the correct asset
paths; local development continues to use `/`.

- **Live app:** [rishav-raj9.github.io/instagram-clone](https://rishav-raj9.github.io/instagram-clone/)
- **Build and deployment runs:** [GitHub Actions](https://github.com/rishav-raj9/instagram-clone/actions/workflows/pages.yml)

## Have an idea?

Found a bug or have an idea for the demo? [Open an issue](https://github.com/rishav-raj9/instagram-clone/issues) with what you expected and what happened.
