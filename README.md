# sidestore-login-fix-build

SideStore full login validation fix build for Apple GSA changes.

- Pinned upstream source: `a6cb0e7b5cbe8ab5feef2a357dc9a6bdd6ad5aa0`
- SideSign submodule: `752d1ef602aa792a432ffa1e71646dc1ecf7363c`
- Target marketing version: `0.7.0-20261227.2+6c257acf`

Includes Xcode client identity headers, `C02000000000` serial fallback, vendored AnisetteKit, `-45061` stale `adi.pb` invalidation/reprovisioning, and the Mac OS X 27.2.1 / Xcode 27.0 client profile.
