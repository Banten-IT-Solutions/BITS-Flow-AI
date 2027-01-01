# Changelog

All notable changes to BITS Flow AI are documented here. The format follows Keep a Changelog
and the project uses semantic versioning.

## [1.6.9](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.6.8...1.6.9) (2027-01-01)


### Bug Fixes

* **release:** sync Cargo.lock before tauri build version check ([#12](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/issues/12)) ([17517c7](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/17517c7a89bb4a2d620c4cb882cd1d1feee5e792))

## [1.6.8](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.6.7...1.6.8) (2027-01-01)


### Bug Fixes

* **deps:** align tauri and tauri-plugin-dialog minors with npm packages ([#11](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/issues/11)) ([e18bc21](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/e18bc21511df3744da31e19a8e15236188333bb9))

## [1.6.7](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.6.6...1.6.7) (2027-01-01)


### Bug Fixes

* **updater:** use ureq v3 into_body().into_reader() ([#10](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/issues/10)) ([1e791d5](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/1e791d5301432e778f5ac261b2ab571838d1a349))

## [1.6.6](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.6.5...1.6.6) (2026-11-12)


### Bug Fixes

* satisfy clippy in the paste fallback and probe ([8add354](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/8add354b14fc4a08a12e8f4fabe762b67a0a19cd))

## [1.6.5](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.6.4...1.6.5) (2026-11-12)


### Bug Fixes

* paste clipboard images through a GTK key hook, not IPC ([7d5063c](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/7d5063ce0add6658a040225eaf8efe786d785ce6))

## [1.6.5](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.6.4...1.6.5) (2026-11-12)


### Bug Fixes

* paste clipboard images through a GTK key hook, not IPC ([7d5063c](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/7d5063ce0add6658a040225eaf8efe786d785ce6))

## [1.6.4](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.6.3...1.6.4) (2026-11-12)


### Bug Fixes

* allow OAuth popups in persona page webviews ([18f46ea](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/18f46ea0659eb90b5bc0ba89ef94706d5e36bf44))

## [1.6.3](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.6.2...1.6.3) (2026-11-12)


### Bug Fixes

* build paste events WebKit-safe and fall back to the page file input ([4d9f0aa](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/4d9f0aa9df8b71ecf94ad6bb0543a5576b5c3a39))

## [1.6.2](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.6.1...1.6.2) (2026-11-10)


### Bug Fixes

* intercept rich-editor pastes fully and emulate Chrome clipboard shape ([bd14f75](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/bd14f757ace36321005c8a6bc79c135931796ef7))

## [1.6.1](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.6.0...1.6.1) (2026-11-10)


### Bug Fixes

* paste clipboard images into persona page webviews ([65dec9a](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/65dec9a95081115b8357fb85fe17d405cf0ad7bc))

# [1.6.0](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.5.4...1.6.0) (2026-11-09)


### Bug Fixes

* give persona toolbar a real fixed height on Linux ([4dd7f93](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/4dd7f93de374abc6036b4dbffe1069a06c9db29d))
* render Generate view and offer only two languages ([0463deb](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/0463deb7466c25690e52d604f6e1e2065080ba50))


### Features

* compact persona toolbar strip ([ae68ac4](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/ae68ac4db7a11ede94c06fa9be82227411fd1e5b))
* one-row Generate cards with account select and launch button ([378f6e8](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/378f6e8c6965963f9edaecb8094139dccb484823))
* shrink persona toolbar to a 10px micro strip ([87f3a42](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/87f3a42b31cd0bbf8795291b6583497a2edfb7fb))

## [1.5.4](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.5.3...1.5.4) (2026-11-09)


### Bug Fixes

* distinguish polkit rejection from dpkg failure in updates ([0f8978b](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/0f8978bc42be665814c4013099fe817406143045))

## [1.5.3](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.5.2...1.5.3) (2026-11-09)


### Bug Fixes

* use the correct GitHub releases API path ([df6e710](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/df6e710556da31dac46a0dbdc193ce450f3509c4))

## [1.5.2](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.5.1...1.5.2) (2026-11-09)


### Bug Fixes

* recover from stale updater temp files ([8f7d384](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/8f7d3842954d1775541bac443802c902e016f024))

## [1.5.1](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.5.0...1.5.1) (2026-11-09)


### Bug Fixes

* allow GitHub API in CSP so update checks actually run ([6cd13f2](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/6cd13f27e91b2d044a260e1b71c4690b5d6b03e9))

# [1.5.0](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.4.0...1.5.0) (2026-11-09)


### Features

* re-check for updates every 12 hours ([2f2312f](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/2f2312f2b9f49b54effcacd2f05445cd259337b9))

# [1.4.0](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.3.0...1.4.0) (2026-11-09)


### Features

* install updates in-app from GitHub Releases ([95464fd](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/95464fd6bf610eab7920e9d43fd4d6d0b95cc932))
* redesign Generate with provider cards and grouped action panel ([32fcfcd](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/32fcfcd0d3af35ed32c314368def0cb692ad3563))

# [1.3.0](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.2.3...1.3.0) (2026-11-09)


### Features

* redesign Generate with provider cards and grouped action panel ([87685fc](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/87685fcb3587c3b166d7cc8dd5767cead35fe0f5))

## [1.2.3](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.2.2...1.2.3) (2026-11-09)


### Bug Fixes

* align provider URL column and match both-category in image/video tabs ([f13cbc0](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/f13cbc0febb5a7bb8e2441059af4b35af8682b88))

## [1.2.2](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.2.1...1.2.2) (2026-11-09)


### Bug Fixes

* drop the Image + Video category from prompts ([ccff355](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/ccff3553daa2785fc5df11869ef5ee75d7ac3c07))

## [1.2.1](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.2.0...1.2.1) (2026-11-09)


### Bug Fixes

* embed 128px PNG as default window icon ([1e06372](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/1e06372524e856836e063fd5a82074f0d39333ef))

# [1.2.0](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.1.9...1.2.0) (2026-11-09)


### Bug Fixes

* lay general settings fields in a single three-column row ([a9b1c2e](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/a9b1c2e3b60ca4f3848bf0c97ecd34239f21f45c))
* point Flow at flow.google.com and keep built-in provider URLs fresh ([19a6e86](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/19a6e86355172628562cb1310c3df7e040026e14))
* restore visible pinned label with right-aligned switch ([7ec24fd](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/7ec24fd75e1aab130e0e73deda59516e65e00878))


### Features

* add Adobe Firefly and ChatGPT as builtins ([48e84ba](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/48e84bac1590a1cf7cc5b3034957723bee76f00b))
* add Dola and Dreamina as builtins ([2ae2a4f](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/2ae2a4f9a4a4001f7022687475c3df0e5149c3e8))
* add missing descriptions to Generate and Settings headers ([fee569e](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/fee569eeced28044b620350a0ff457575cd700de))
* auto-grow prompt body textarea capped at 256px ([87e8579](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/87e8579cc73b2c7d11c62d6f5b95ea9fc441e49f))
* category filter pills in Prompts, matching Providers and Generate ([8810e7a](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/8810e7a35058a794b532c124443994f9a631b499))
* colored export and import buttons with success palette ([08e350e](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/08e350ee13cbde49375e00023c4cd3a003cd3450))
* drop Suno; add Dreamina and Bing Image Creator as builtins ([0f3e5d1](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/0f3e5d148ec9119e17cf2f6bd58441f7a83f8a3b))
* export and import for accounts and prompts ([1f2d3cf](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/1f2d3cf308af0f91f901f994dc0ee83899b1bdb4))
* Home focuses on personas; recent rows relaunch their combo ([cec3014](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/cec3014af119e938f1869529ad2f8b21be59b8d6))
* keep only builtins whose free tier resets daily without a watermark ([cdf06b8](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/cdf06b86ce98d049982676bdda5e001861a60def))
* modernize prompt view and dialog ([3a10983](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/3a10983cdf1d293c90483fa9192f4f528ff565c6))
* polish Home layout ([f8d5455](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/f8d54550717679a2192f12a47eed6cd0c74cc5a1))
* polished two-line app identity in sidebar footer ([623918f](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/623918febb99b6bef7d55a4e7167e35225e9a2da))
* show app version instead of locale chip in sidebar footer ([027f60a](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/027f60acf78bfefa1eb2d00198ee7f67b9aefcb5))
* show BITS Flow AI brand logo in sidebar header ([380a143](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/380a143339b09e7e82a1454b105b073b3057c1b4))
* sidebar version label and GitHub update button ([5caef89](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/5caef89c42414eb41afd06568a6a43169d5b1c5f))
* unified custom Select dropdown and merged Settings general card ([80157ef](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/80157efa6f33663d064f8e306b91d1ebe53bb32f))
* unified EmptyState component across all views ([7b39fd0](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/7b39fd073aaf6cee77fc39d8ee51636f1286367f))

## [1.1.9](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.1.8...1.1.9) (2026-11-09)


### Bug Fixes

* stop Paraglide setLocale from reloading the page ([b951714](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/b951714d202ec3664f6069474d6b9d337e4a625b)), closes [#key](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/issues/key)

## [1.1.8](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.1.7...1.1.8) (2026-11-09)


### Bug Fixes

* pin main window to dark GTK theme ([938d9bc](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/938d9bc2540c820fb3768dc851c8b2235dc22b51))

## [1.1.7](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.1.6...1.1.7) (2026-11-09)


### Bug Fixes

* remove system and light themes; use dark-only UI ([4da7871](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/4da78718c4f99cf8a0bc9d23e2a3cf0c153ff198))

## [1.1.6](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.1.5...1.1.6) (2026-11-09)


### Bug Fixes

* stop applying runtime theme events that repaint WebKit view ([ac940fb](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/ac940fb921573236dedfb1c6994ad8b4b1fdd6c2))

## [1.1.5](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.1.4...1.1.5) (2026-11-09)


### Bug Fixes

* resolve system theme from portal-backed window theme, not matchMedia ([90874a6](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/90874a6e53f94bfd23e7ec74481b17c64265c8d2)), closes [fafafa/#ffffff](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/issues/ffffff) [0e0e10/#17171a](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/issues/17171a)

## [1.1.4](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.1.3...1.1.4) (2026-11-09)


### Bug Fixes

* stop forcing WebKit compositing disable; hand over to session user when launched as root ([de6c00d](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/de6c00dc5218aa8438f0c6d497c86c0747d77bc0))

## [1.1.3](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.1.2...1.1.3) (2026-11-09)


### Bug Fixes

* production-readiness audit remediation ([3d20cba](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/3d20cbafd5d4964f5246cf47c889b2862fae522e))

## [1.1.2](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.1.1...1.1.2) (2026-11-09)


### Bug Fixes

* wrap env::set_var in unsafe (required in edition 2024) ([a6e9784](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/a6e97840ece3730ac46ac2d61256c7197b0a3b21))
* wrap env::set_var in unsafe (required in edition 2024); sync Cargo.lock ([a940e29](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/a940e29653018fb177c171b6788909081e98aec3))

## [1.1.1](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.1.0...1.1.1) (2026-11-09)


### Bug Fixes

* force software WebKit rendering to stop window blink-crash on Linux GPU stacks ([a812d0a](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/a812d0a835e6f0102291dc0ac188e2b740b4e53d))

# [1.1.0](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.0.3...1.1.0) (2026-11-09)


### Features

* full UI/UX implementation ([d48e6ce](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/d48e6ced8de5df52b332fe6a992f60500ecd694f))

## [1.0.3](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.0.2...1.0.3) (2026-11-09)


### Bug Fixes

* **ci:** exclude generated changelog and lockfile from biome ([bccf113](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/bccf1131438367dcb4c0aae8ff41341a3b48d02a))

## [1.0.2](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.0.1...1.0.2) (2026-11-09)


### Bug Fixes

* **ci:** run cargo steps from src-tauri working directory ([5f86c93](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/5f86c9321c3b89fd05fb6ad9579f11350800878f))

## [1.0.1](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/compare/1.0.0...1.0.1) (2026-11-09)


### Bug Fixes

* compile errors in window event handler, pin typescript ecosystem deps, commit Cargo.lock ([7b27f29](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/7b27f297c69e869182f63bcd6580d9e07c2d1897))

# 1.0.0 (2026-11-09)


### Features

* initial release ([6f889e1](https://github.com/Banten-IT-Solutions/BITS-Flow-AI/commit/6f889e1ce1911efdd8cad7d23a38b7efafaa09f4))

# Changelog
