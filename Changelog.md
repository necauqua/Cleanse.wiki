All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog], and this project uses the [Forge versioning scheme].

Dates in this file are in [Holocene Calendar] because it is amazing, logical, and I want more people to know about it.

## [[[v1.19-8.0.0.0](https://github.com/necauqua/Cleanse/tree/v1.19-8.0.0.0)]] 12023-01-22
### Changed
  - Updated the mod to minecraft 1.19.3
  - Rewrote all of it to Mixins, got rid of all the hacks, the code is super-straightforward now (avoiding possible subtle bugs)

## [[[v1.18-7.0.0.0](https://github.com/necauqua/Cleanse/tree/v1.18-7.0.0.0)]] 12021-12-23
### Changed
  - Updated the mod to work on 1.18 versions

## [[[v1.17-6.0.0.0](https://github.com/necauqua/Cleanse/tree/v1.17-6.0.0.0)]] 12021-12-23
### Changed
  - Updated the mod to work on 1.17 versions

## [[[v1.16-5.0.0.0](https://github.com/necauqua/Cleanse/tree/v1.16-5.0.0.0)]] 12021-02-05
### Changed
  - Updated the mod to work on 1.16 versions

## [[[v1.15-4.0.0.0](https://github.com/necauqua/Cleanse/tree/v1.15-4.0.0.0)]] 12021-02-05
### Changed
  - Updated the mod to work on 1.15 versions

## [[[v1.14-3.0.0.0](https://github.com/necauqua/Cleanse/tree/v1.14-3.0.0.0)]] 12021-02-05
### Changed
  - Updated the mod to work on 1.14 versions

## [[[v1.13-2.0.0.0](https://github.com/necauqua/Cleanse/tree/v1.13-2.0.0.0)]] 12021-02-05
### Changed
  - Updated the mod to work on 1.13 versions
  - The above includes adapting to Forge changes, such as the new TOML configs

## [[[v1.12-1.0.1.0](https://github.com/necauqua/Cleanse/tree/v1.12-1.0.1.0)]] 12021-02-04
### Changed
  - rewrote half of the mod (it's very small anyway) to eliminate a lot of issues and make it a bit cleaner
  - now time is counted in ticks and not milliseconds, config entry changed from `delay` to `timeout` so that old configs that defaulted to 1000 ms would not now mean 1000 ticks (which is 50 seconds)
### Fixed
  - the mod was not doing its job when opening a world after previously closing a world or similar
  - a lot of other possible inconsistencies like the above



[Forge versioning scheme]: https://mcforge.readthedocs.io/en/latest/conventions/versioning/ "Forge versioning scheme"
[Keep a Changelog]: https://keepachangelog.com/en/1.0.0/ "Keep a Changelog"
[Holocene Calendar]: https://en.wikipedia.org/wiki/Holocene_calendar "Holocene Calendar"
