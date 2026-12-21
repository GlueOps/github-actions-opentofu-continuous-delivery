# Changelog

## [8.0.0](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/compare/v7.0.0...v8.0.0) (2026-12-21)


### ⚠ BREAKING CHANGES

* use the GlueOps/manual-approval prebuilt image with a 15-minute approval timeout ([#186](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/186))

### Features

* **deps:** update actions/checkout action to v7 ([#170](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/170)) ([a84dcf0](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/a84dcf0db357f3a534ac966ee88f485465ff3979))
* **deps:** update actions/create-github-app-token action to v3.4.0 ([#185](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/185)) ([de0a56e](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/de0a56e345bf1f4a3ed2d5664535eec6a32815be))
* **deps:** update dflook/tofu-apply action to v3 ([#180](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/180)) ([71cf3fd](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/71cf3fdfda62adbcbb999b5f98267f2819380780))
* **deps:** update dflook/tofu-fmt-check action to v3 ([#159](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/159)) ([2f7b06e](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/2f7b06ea3e49cdacfea6d17aff46f9c71751dcc6))
* **deps:** update dflook/tofu-plan action to v3 ([#179](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/179)) ([9884bce](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/9884bce27a9957eba4a1439fef01029537c50791))
* **deps:** update dflook/tofu-validate action to v3 ([#184](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/184)) ([448d679](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/448d679291b74134d031ee2ab054302325dcfb5e))
* **deps:** update dflook/tofu-version action to v3 ([#181](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/181)) ([8fc763a](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/8fc763a931c367da249b759dd145fa6a76f8bbc4))
* use the GlueOps/manual-approval prebuilt image with a 15-minute approval timeout ([#186](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/186)) ([081d1fc](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/081d1fccf2025ef0610a9db7ddcea95be2a28db8))

## [7.0.0](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/compare/v6.1.1...v7.0.0) (2026-12-10)


### ⚠ BREAKING CHANGES

* callers must commit a `.terraform.lock.hcl` that covers every provider their configuration and its modules require.

### Features

* **deps:** update actions/create-github-app-token action to v3.3.0 ([#176](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/176)) ([dd62b84](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/dd62b84d6ce268f23d6c54f5cfa85785a2e6c0bd))
* require a committed .terraform.lock.hcl ([#178](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/178)) ([4baf44f](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/4baf44fb20a81760d5f782a9242a68d219a030a1))


### Miscellaneous Chores

* add Apache-2.0 LICENSE ([#156](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/156)) ([c39ce24](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/c39ce246d848b22fdacb6d0e076954b53a2b3cfa))


### Dependencies

* update actions/checkout digest to d23441a ([#168](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/168)) ([e98d4cc](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/e98d4cc10e648fa965980486121e337da131404a))
* update actions/download-artifact action to v8.0.2 ([#171](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/171)) ([de2b1b6](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/de2b1b673ec01f1b9e33df2587027348faef6f67))
* update actions/upload-artifact action to v7.0.2 ([#172](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/172)) ([ac165a1](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/ac165a1bad0d57e37991b3f9aae29e96be2ff767))

## [6.1.1](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/compare/v6.1.0...v6.1.1) (2026-06-30)


### Bug Fixes

* authenticate release-please via GitHub App token ([#149](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/149)) ([d8baf59](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/d8baf59804375f43b073fbbfe40c469009444cdf))


### Continuous Integration

* bring release-please config up to GlueOps convention ([#151](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/151)) ([9a04546](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/9a045467d6134b801f50bee491056225049c0228))

## [6.1.0](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/compare/v6.0.0...v6.1.0) (2026-06-26)


### Features

* trigger 6.1.0 release ([#146](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/146)) ([9a32c2b](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/9a32c2babe1fbdfaa0aac674b59c3b612205f8c7))

## [6.0.0](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/compare/v5.1.0...v6.0.0) (2026-06-26)


### ⚠ BREAKING CHANGES

* the enable_slack_notification_for_approval input has been removed from the action's interface. In practice it was already ignored, and GitHub silently ignores undeclared 'with:' inputs, so existing workflows that still set it will continue to run. It is flagged as breaking because a documented input has been removed from the public API.

### Features

* remove Slack notification surface entirely ([#142](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/142)) ([68b344a](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/68b344a362fb1180e1ab7a0441eba8b753246064))

## [5.1.0](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/compare/v5.0.0...v5.1.0) (2026-06-26)


### Features

* refresh stale versions in README usage examples ([#140](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/issues/140)) ([9641b88](https://github.com/GlueOps/github-actions-opentofu-continuous-delivery/commit/9641b88643f5fba71b40d0f925d23ab2d3e2380f))
