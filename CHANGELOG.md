# packagecloud

This is the Changelog for the packagecloud cookbook

## [3.0.2](https://github.com/sous-chefs/packagecloud/compare/v3.0.1...v3.0.2) (2026-12-08)


### Bug Fixes

* **ci:** run the protected-file target check ([f2e1bc2](https://github.com/sous-chefs/packagecloud/commit/f2e1bc250dbb7ebb9c22db0d1a1e055bc06750aa))
* harden gem source commands ([#94](https://github.com/sous-chefs/packagecloud/issues/94)) ([e71e6a6](https://github.com/sous-chefs/packagecloud/commit/e71e6a61dd428a9548a7d28a71a76199a0d56a47))

## [3.0.1](https://github.com/sous-chefs/packagecloud/compare/v3.0.0...v3.0.1) (2026-07-09)


### Bug Fixes

* migrate to Policyfile ([#100](https://github.com/sous-chefs/packagecloud/issues/100)) ([87c5214](https://github.com/sous-chefs/packagecloud/commit/87c5214782cd57fcc158d567bc2615ad6df31900))

## [3.0.0](https://github.com/sous-chefs/packagecloud/compare/v2.0.10...v3.0.0) (2026-05-12)


### ⚠ BREAKING CHANGES

* migrate packagecloud to custom resources ([#91](https://github.com/sous-chefs/packagecloud/issues/91))

### Features

* migrate packagecloud to custom resources ([#91](https://github.com/sous-chefs/packagecloud/issues/91)) ([9aff449](https://github.com/sous-chefs/packagecloud/commit/9aff4492ec913278f2c934df0b5ff445b18c92b1))


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#86](https://github.com/sous-chefs/packagecloud/issues/86)) ([26779c5](https://github.com/sous-chefs/packagecloud/commit/26779c5cfa48e20335e275273b040d112c4adafe))

## [2.0.10](https://github.com/sous-chefs/packagecloud/compare/2.0.9...v2.0.10) (2025-10-16)


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#86](https://github.com/sous-chefs/packagecloud/issues/86)) ([26779c5](https://github.com/sous-chefs/packagecloud/commit/26779c5cfa48e20335e275273b040d112c4adafe))

## 2.0.2 - *2023-04-26*

* Add metadata check from the shard workflow

## 2.0.1 - *2023-04-03*

* Update README

## 2.0.0 - *2023-04-03*

* Sous Chefs Adoption
* Require Chef 15.3+
* Add standard files

## v1.0.1 (2018-10-25)

Fix issues with newer versions of Chef (11+) by conditionally defining `source_url` and `issues_url` in metadata.rb

## v1.0.0 (2018-03-12)

Lots of internal refactoring and fixes. Bumping the major number just incase,
but the changes should not break anyone using this cookbook.

## v0.3.0 (2017-03-08)

Fix force_os and force_dist for Ubuntu/Debian. Drop support for Ubuntu Lucid. Add support for Ubuntu Xenial. Ensure lsb_release is installed on Ubuntu/Debian.

## v0.2.5 (2016-08-11)

Check for empty node hostname. Display error when a node's fully qualified hostname is not set; as returned by `hostname -f`

## v0.2.4 (2016-07-05)

Add `proxy_host` and `proxy_port` attributes so that the cookbook can contact the packagecloud server.

## v0.2.3 (2016-06-01)

Try to fix `metadata_expire` type (set as String)

## v0.2.2 (2016-06-01)

Try to fix `metadata_expire` type (set as Integer)

## v0.2.1 (2016-05-31)

Set `metadata_expire` option to default of 300 (5 minutes) to match the generated configs produced by the bash and manual install instructions.

## v0.2.0 (2016-02-17)

Rework GPG paths to support new GPG endpoints for repos with repo-specific GPG keys. Old endpoints/URLs still work, too.

## v0.1.0 (2015-09-08)

packagecloud cookbook versions 0.0.19 used an attribute called `default['packagecloud']['hostname']` for caching the local machine's hostname to avoid regenerating read tokens.

This attribute has been removed as it is confusing and in some edge cases, buggy.

Beginning in 0.1.0, you can use `default['packagecloud']['hostname_override']` to specify a hostname if ohai is unable to determine the hostname of the node on its own.

## v0.0.1 (2014-06-05)

Initial release.
