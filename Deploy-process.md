This page is aimed at members of lichess team who want to release an app version.

Release process is in 3 steps:

1. Create a release commit which increase the version and build number. Like this one: https://github.com/lichess-org/mobile/commit/95e3374140a93c7da36fea31b488563f0d71235d
2. Push a tag of the current version:
```sh
git tag -a v0.3.1
```
3. Use the GitHub action "Deploy to play store"