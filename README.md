# aura.pampaiter.com — old domain of the Aura site

The Aura site moved to **https://auratrainingapp.com** (repo `pedrosr7/aura-web`).
This repo keeps the old domain alive. Never take it down:

- The installed apps only trust `aura.pampaiter.com` to open their links (`/share/*`, `/team/*`,
  `/plan`). `.well-known/` holds the files that prove it, copied from `aura-web`.
  When they change there, copy them here too.
- Every other path sends the browser to the same path, query and fragment on the new domain.
  The pages get a real `200` page each (stores check the privacy and support URLs);
  anything else goes through `404.html`.

`.nojekyll` is required: without it GitHub Pages hides `.well-known/`.
