# MoonTV for Apple TV (tvOS)

Native SwiftUI + AVKit Apple TV client for self-hosted [MoonTV / LunaTV](https://github.com/MoonTechLab/LunaTV) and [MoonTVPlus](https://github.com/mtvpls/MoonTVPlus) instances running on a Raspberry Pi or home server.

## Changelog (v1.2.1)

- Fixed Search by calling MoonTV's primary aggregated `/api/search?q=...` endpoint first (with `/api/search/one` fallback passing both `source` and `resource`).
- Fixed `HTTP 500` on previously played titles by supporting `+`, `:`, and `_` storage key delimiters and automatically falling back to `/api/search` (just like MoonTV's web player) when `/api/detail` returns 404.
- Passed prefetched search episodes and poster art straight into `DetailView` for instant loading.
