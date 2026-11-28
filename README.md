# Aman Jayswal: Field Notebook website

The site is a hand-made field notebook with six coloured tabs: Hello, Journey, Projects, About me, Guestbook and Contact.

## What's in this folder

| File | What it is |
|---|---|
| `index.html` | The whole site |
| `images/` | Role photos and logos |
| `og.jpg` | The picture shown when someone shares the link |
| `api/likes.js` | Stores the like count |
| `api/guestbook.js` | Stores guestbook notes |

## Deploy on Vercel

Import this repository into Vercel with the project root set to `/`. The included
`vercel.json` selects the **Other** preset: Vercel serves `index.html` and the
files in `images/` directly, and deploys each JavaScript file in `api/` as a
serverless function. There is no build command or dependency installation
required.

The site itself works without any environment variables. To enable shared likes
and guestbook notes, provision an Upstash Redis database and add its REST URL and
token to the Vercel project as `KV_REST_API_URL` and `KV_REST_API_TOKEN`
(the `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` names are also
supported). Redeploy after adding them. Without Redis, the APIs respond with
`503` and the page continues to work with browser-local notes.

## If your address isn't amanjayswal.vercel.app

In `index.html`, find the `og:image` line near the top and replace `amanjayswal.vercel.app` with your address.

## Removing a guestbook note

In Vercel open **Storage → your database → Open in Upstash → Data Browser**, open the key `kad:notes` and delete the note.

## Deep links

Each page has its own address, for example `/#journey`, `/#projects` or `/#contact`.
