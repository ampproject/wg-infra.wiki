### Developer Tooling
* Code ownership [bot](https://github.com/ampproject/amp-github-apps/blob/master/owners/README.md) with automatic reviewer assignment.
* Public-facing owners tree & status [pages](https://ampproject-owners-bot.appspot.com/).
* Public-facing project metrics dashboard for [yearly](http://amp-project-metrics.appspot.com/history/365) progress.
* `gulp` startup time down from ~3 min to ~10 sec (JS files are [lazily built](https://github.com/ampproject/amphtml/issues/24141) by default).
* Rewrote `gulp serve` as an [in-process](https://github.com/ampproject/amphtml/pull/24325) server (used during dev, debugging, and testing).
* Auto-formatting of [non-JS](https://github.com/ampproject/amphtml/issues/25148) files with Prettier.
* WIP: Automated publication of GitHub releases and [tagging](https://github.com/ampproject/amp-github-apps/issues/348) of PRs.

### Testing Improvements
* E2E testing on [Safari](https://github.com/ampproject/amphtml/issues/24009).
* API based owners syntax [check](https://github.com/ampproject/amphtml/pull/25318).
* Bundle size [check](https://github.com/ampproject/amp-github-apps/issues/271) for all JS files.
* Test [isolation](https://github.com/ampproject/amphtml/pull/25587) by using a separate sandbox for each test.

### Releases
* Separate releases for large experiments.
* Optimized release workflow to reduce total binary size across all flavors.
* WIP: Nightly releases.
* WIP: LTS releases.
* WIP: Versioning subscriber for releases.`
* WIP: Opt-in cookie for arbitrary RTVs.

### WG Membership
We do not have any official WG members yet. If you are interested in membership please contact @rsimha.