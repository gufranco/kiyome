# Changelog

## [2.2.2](https://github.com/gufranco/kiyome/compare/v2.2.1...v2.2.2) (2026-12-17)

### Bug Fixes

* **deps:** bump cross-spawn and semver ([046f106](https://github.com/gufranco/kiyome/commit/046f1065fc392f876c1b92ee37b97f16eb6b5d1f))

## [2.2.1](https://github.com/gufranco/kiyome/compare/v2.2.0...v2.2.1) (2026-11-11)


### Bug Fixes

* list stat in doctor ([629c490](https://github.com/gufranco/kiyome/commit/629c490c931946365ca3fd8656f0f8b4d55e4d2f))
* read file sizes past 4 GiB under BusyBox ([8e7c05e](https://github.com/gufranco/kiyome/commit/8e7c05e3a383b6dff5d2bbb5aaebd42b03656c64))
* size a file whose name starts with a dash ([7566bbe](https://github.com/gufranco/kiyome/commit/7566bbe169d44dacbb61a1cdca8c701d28c803d6))

# [2.2.0](https://github.com/gufranco/kiyome/compare/v2.1.1...v2.2.0) (2026-11-05)


### Features

* draw the terminal interface with gum ([670e133](https://github.com/gufranco/kiyome/commit/670e133ffddf5c6b050d45a97736a1e9970e1377))

## [2.1.1](https://github.com/gufranco/kiyome/compare/v2.1.0...v2.1.1) (2026-11-02)


### Bug Fixes

* read BusyBox from any line of its answer ([1a619ed](https://github.com/gufranco/kiyome/commit/1a619ede0ef00edb92061ec0c73a4db01c180803))

# [2.1.0](https://github.com/gufranco/kiyome/compare/v2.0.0...v2.1.0) (2026-10-30)


### Bug Fixes

* count dd bytes from its record counts ([c0c9ef1](https://github.com/gufranco/kiyome/commit/c0c9ef1193406f44e7e380be3b34ad740f3abc04))
* read a BusyBox timeout 143 as a deadline ([d5f9bc9](https://github.com/gufranco/kiyome/commit/d5f9bc9cf00e29a2bb1048a57f401f8cb2140394))


### Features

* report a wipe as JSON with --json ([c16fab7](https://github.com/gufranco/kiyome/commit/c16fab74569d49c2ac20df424b62e809dad02126))

# [2.0.0](https://github.com/gufranco/kiyome/compare/v1.1.0...v2.0.0) (2026-10-29)


* feat!: prefix every setting with KIYOME_ ([b4b5cb8](https://github.com/gufranco/kiyome/commit/b4b5cb88a7e9285e5497cefb8ab00a3a348bcd42))


### Bug Fixes

* poll a bounded command within milliseconds ([249df52](https://github.com/gufranco/kiyome/commit/249df524d5decd344d5f161e3447c0958662a64c))


### BREAKING CHANGES

* PASSES, CREATE, ALLOW_INTERNAL and the tuning variables
are no longer read. Use KIYOME_PASSES, KIYOME_CREATE,
KIYOME_ALLOW_INTERNAL and the KIYOME_ forms of the tuning variables.

# [1.1.0](https://github.com/gufranco/kiyome/compare/v1.0.0...v1.1.0) (2026-10-28)


### Bug Fixes

* **create:** retry a failed format and say why ([560ab33](https://github.com/gufranco/kiyome/commit/560ab330dc4a39b537c42010ee1a22c787124cff))


### Features

* **cli:** follow the family command-line contract ([58fc9ad](https://github.com/gufranco/kiyome/commit/58fc9adab804593675fdcb52bbebd1f4bb5c3e22))
* **doctor:** name the flavor of each core tool ([9962c0a](https://github.com/gufranco/kiyome/commit/9962c0a9e3b03c25adc89e0a742a3bef55df0766))

# 1.0.0 (2026-10-26)


### Bug Fixes

* **disk:** build byte patterns in the C locale ([29d5875](https://github.com/gufranco/kiyome/commit/29d58758d4fc3b3b595a49531f1e286dd20f571d))
* **disk:** probe direct I/O with a 1 MiB trip ([83f3931](https://github.com/gufranco/kiyome/commit/83f3931c69ea5b573e06921944e58f0f3dc7ebc3))
* refuse the system disk and internal disks ([61cb749](https://github.com/gufranco/kiyome/commit/61cb749e1991df3f0a8913255f5e6cb1b90a11fa))
* report a stop mid-transfer as an interrupt ([6b6c738](https://github.com/gufranco/kiyome/commit/6b6c738b025fb1fcd6ad5ba03b7d1b5839d9b0fb))
* **write:** report a stop mid-transfer as one ([2a92d2c](https://github.com/gufranco/kiyome/commit/2a92d2ca0ffce204dd0405e2c674787fbd0d735e))


### Features

* **cli:** plain output, help, doctor and prompts ([cbbdb96](https://github.com/gufranco/kiyome/commit/cbbdb969274326195a73f41d85fa643029ee0974))
* **disk:** add kakikomi image writer ([1400153](https://github.com/gufranco/kiyome/commit/1400153588074cbc122d7d8aa59a80a092215eb8))
