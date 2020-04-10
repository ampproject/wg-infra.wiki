### Developer Tooling
* Automated publication of GitHub releases and [tagging](https://github.com/ampproject/amp-github-apps/issues/348) of PRs.
* Bot to automatically invite contributors to the org
* Lazy builds for minified code
* Ability to build just the core runtime (`gulp [build|dist] --core_runtime_only`)
* Module / no-module support for compilation toolchain
* New dev server with testable TS-based transforms (`gulp serve --new_server`)


### Testing Improvements
* Network logging for E2E tests
* JSDoc based access control checks for source code
* Heartbeats for Sauce Labs runs
* WIP: Performance tests as part of CI


### Releases
* New release [channels](https://blog.amp.dev/2020/02/05/behind-the-scenes-deploying-the-amp-runtime/): Stable, Beta, Experimental, LTS, Nightly
* LTS [channel](https://github.com/ampproject/amphtml/issues/25205)
* Versioning subscriber for releases
* Opt-in cookie for [arbitrary RTVs](https://github.com/ampproject/amphtml/issues/25205)
* Interactive release [calendar](https://amp.dev/documentation/guides-and-tutorials/contribute/vendor-contributions/release-schedule/)
* WIP: Deprecation of [old RTVs](https://github.com/ampproject/amphtml/issues/25468)
* WIP: Nightly [channel](https://github.com/ampproject/amphtml/issues/25616)
* WIP: Automatically updated calendar for release tracking

