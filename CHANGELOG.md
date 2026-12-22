# Changelog

## [2.0.0](https://github.com/BeyondTrust/workload-credentials-action/compare/v1.0.4...v2.0.0) (2026-12-22)


### ⚠ BREAKING CHANGES

* require an output-name prefix when exporting all fields to the environment ([#95](https://github.com/BeyondTrust/workload-credentials-action/issues/95))

### Features

* require an output-name prefix when exporting all fields to the environment ([#95](https://github.com/BeyondTrust/workload-credentials-action/issues/95)) ([5b8d704](https://github.com/BeyondTrust/workload-credentials-action/commit/5b8d704e741e1d6856434e058f184d46040833ed))

## [1.0.4](https://github.com/BeyondTrust/workload-credentials-action/compare/v1.0.3...v1.0.4) (2026-12-22)


### Bug Fixes

* **deps:** bump undici to 6.29.1 ([#129](https://github.com/BeyondTrust/workload-credentials-action/issues/129)) ([2acafbb](https://github.com/BeyondTrust/workload-credentials-action/commit/2acafbb6da925c93c61ad86c15d851fbb7eb7a75))

## [1.0.3](https://github.com/BeyondTrust/workload-credentials-action/compare/v1.0.2...v1.0.3) (2026-10-22)


### Bug Fixes

* **deps:** bump brace-expansion override to 5.0.12 ([#113](https://github.com/BeyondTrust/workload-credentials-action/issues/113)) ([163fce8](https://github.com/BeyondTrust/workload-credentials-action/commit/163fce87067625b5c9c16b2c302100669bf95664))
* **deps:** drop sprintf-js by overriding js-yaml 3's argparse to 2.x ([#115](https://github.com/BeyondTrust/workload-credentials-action/issues/115)) ([451f19d](https://github.com/BeyondTrust/workload-credentials-action/commit/451f19d47a9eed4e70d81a7e1cf8bc57d85ff84d))
* require prefix when export-to-env is true ([#118](https://github.com/BeyondTrust/workload-credentials-action/issues/118)) ([a4b2c1f](https://github.com/BeyondTrust/workload-credentials-action/commit/a4b2c1ff48976bd66ec6a76b94e88346887111dd))

## [1.0.2](https://github.com/BeyondTrust/workload-credentials-action/compare/v1.0.1...v1.0.2) (2026-09-29)


### Bug Fixes

* **deps:** bump js-yaml past GHSA-2883-xcg3-v3hh ([#101](https://github.com/BeyondTrust/workload-credentials-action/issues/101)) ([8fb386e](https://github.com/BeyondTrust/workload-credentials-action/commit/8fb386ecb6677f5e7745c8601d87012d7c136d85))
* **deps:** bump js-yaml past GHSA-5p4m-2wfm-xmqj ([#85](https://github.com/BeyondTrust/workload-credentials-action/issues/85)) ([2dea286](https://github.com/BeyondTrust/workload-credentials-action/commit/2dea2860fa1df7b4165298c04f547475a431db2f))
* Switch to `/wlc` API path ([#103](https://github.com/BeyondTrust/workload-credentials-action/issues/103)) ([d4f10c4](https://github.com/BeyondTrust/workload-credentials-action/commit/d4f10c4d230a8e7a0e7f739c441983659e210f3e))

## 1.0.1 (2026-06-12)

🎉 Initial public release, created manually outside release-please — see the [v1.0.1 release notes](https://github.com/BeyondTrust/workload-credentials-action/releases/tag/v1.0.1).

## 1.0.0 (2026-06-12)

### ⚠ BREAKING CHANGES

- address security alerts ([#60](https://github.com/BeyondTrust/workload-credentials-action/issues/60))

### Features

- address security alerts ([#60](https://github.com/BeyondTrust/workload-credentials-action/issues/60)) ([bd58cbd](https://github.com/BeyondTrust/workload-credentials-action/commit/bd58cbd15f2d902e2884ddc197dd55f5e4a9d77f))
- implement action ([d385b33](https://github.com/BeyondTrust/workload-credentials-action/commit/d385b335da02b2c0fd6cd8babf71c763ba10c7c1))

### Bug Fixes

- add service-name input and tighten the output-name validation ([#22](https://github.com/BeyondTrust/workload-credentials-action/issues/22)) ([c847f80](https://github.com/BeyondTrust/workload-credentials-action/commit/c847f80312820ef90909b9be2904f96ffd4907ba))
- **deps:** bump brace-expansion to 5.0.6 ([#39](https://github.com/BeyondTrust/workload-credentials-action/issues/39)) ([dc8ba17](https://github.com/BeyondTrust/workload-credentials-action/commit/dc8ba1774b911d5e38b2ff2bcb8c41c85b41960e))
- prevent OIDC token leak on redirect and GITHUB_OUTPUT injection ([#25](https://github.com/BeyondTrust/workload-credentials-action/issues/25)) ([b583d58](https://github.com/BeyondTrust/workload-credentials-action/commit/b583d580ee04d2dd92b730ce81580d7526cff811))
- update action name ([#33](https://github.com/BeyondTrust/workload-credentials-action/issues/33)) ([0ad8ca8](https://github.com/BeyondTrust/workload-credentials-action/commit/0ad8ca8fcefdedb9399c6436b9b4d05310250a11))
- validate api-version input and fix error messages ([#41](https://github.com/BeyondTrust/workload-credentials-action/issues/41)) ([948f60d](https://github.com/BeyondTrust/workload-credentials-action/commit/948f60d44f79af2ef99417ac408259bbe2eedeb4))
