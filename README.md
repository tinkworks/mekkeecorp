# mekkeecorp

mekkeecorp.com, served by Cloudflare Pages from this repository. Every path redirects to the same
path on [mekkee.com](https://mekkee.com), [mek](https://github.com/tinkworks/mek)'s home.

- `_redirects` does the redirect, with a 301.
- `index.html` is a fallback for anything that serves the files without reading `_redirects`.

There is no build step: Cloudflare Pages publishes the repository's root as it is, on each push to `main`.
