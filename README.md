# mekkeecorp

mekkeecorp.com, served by Cloudflare Pages from this repository. Every path redirects to the same
path on [mekkee.com](https://mekkee.com), [mek](https://github.com/tinkworks/mek)'s home.

- `_redirects` does the redirect, with a 301.
- `index.html` is a fallback for anything that serves the files without reading `_redirects`.

There is no build step: Cloudflare Pages publishes the repository's root as it is, on each push to `main`.

## License

Licensed under the [Functional Source License, Version 1.1, ALv2 Future License](LICENSE-FSL.md)
(FSL-1.1-ALv2): the source is available, you may use it for anything except a competing service, and
each version becomes Apache-2.0 two years after its release. Unless you explicitly state otherwise, any
contribution intentionally submitted for inclusion in this project by you is licensed the same way.
