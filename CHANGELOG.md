# CHANGELOG

<!-- version list -->

## v1.18.2 (2026-12-22)

### Bug Fixes

- **deps**: Anyio and certifi to their CVE-fixed releases
  ([`4f5a6e9`](https://github.com/celine-eu/celine-webapp/commit/4f5a6e94f6d4f5de47a16e9d7dc09cdb4f9ca54f))


## v1.18.1 (2026-12-21)

### Bug Fixes

- **deps**: Drop unused python-jose
  ([`881f6e5`](https://github.com/celine-eu/celine-webapp/commit/881f6e54e1054e78a208961e7ffa96e10ed60b8e))


## v1.18.0 (2026-11-06)

### Features

- Add fair gamification endpoint behind GAMIFICATION_VARIANT
  ([`8343dfe`](https://github.com/celine-eu/celine-webapp/commit/8343dfe3dc596396c3845e7efc712a202d8b1447))


## v1.17.1 (2026-10-26)

### Bug Fixes

- **suggestions**: Forward 409/503 refusals from flexibility-api
  ([`6264da5`](https://github.com/celine-eu/celine-webapp/commit/6264da52be4691409eafcef2253c96219b2b32a3))


## v1.17.0 (2026-10-17)

### Features

- The terms gate asks the clauses apart and reads the acceptances given at application
  ([`af2fdfe`](https://github.com/celine-eu/celine-webapp/commit/af2fdfe4d76065c02e058e18dbe10d8ee69a40c1))


## v1.16.0 (2026-10-08)

### Bug Fixes

- Correct data sharing path
  ([`89a8248`](https://github.com/celine-eu/celine-webapp/commit/89a8248beed4bb06678d178769a5dfd12a4f1f14))

- Raise the celine-sdk floor to the version that has organization_groups
  ([`d9f7236`](https://github.com/celine-eu/celine-webapp/commit/d9f723660a9a766146cb780aeb8839ea12c8429d))

- Remove logs leaking meter ids, closes #27
  ([`362e0fc`](https://github.com/celine-eu/celine-webapp/commit/362e0fcd66415841028fd751cc288c7728a0aeb1))

- Review policy acceptance
  ([`1dce436`](https://github.com/celine-eu/celine-webapp/commit/1dce436f9c815fc9fd3c13c9aa7f8c07d7d4d4fa))

- Serve api docs only in dev unless CELINE_PUBLIC_DOCS is set
  ([`dc950b2`](https://github.com/celine-eu/celine-webapp/commit/dc950b203871ff41ca8c93fea7f5c253d2edcfb3))

### Chores

- Drop the celine-sdk release TODOs now that 2.0.0 ships them
  ([`5113e6f`](https://github.com/celine-eu/celine-webapp/commit/5113e6f0714ecd47df2f5a1db26ba8848f0906b4))

- Upgrade celine-sdk to 2.0.0
  ([`78c005e`](https://github.com/celine-eu/celine-webapp/commit/78c005edefd7952ad3fa4f67688992c599da7102))

### Documentation

- Add features
  ([`8227b4f`](https://github.com/celine-eu/celine-webapp/commit/8227b4f9637bedf3dfaf16a868dcb3073275014f))

### Features

- Add legal references
  ([`b77b8fe`](https://github.com/celine-eu/celine-webapp/commit/b77b8fe5edbb13a203da74fcba893e02b4c91365))

- Track viewed sharing offer
  ([`8f68c6c`](https://github.com/celine-eu/celine-webapp/commit/8f68c6c6d434178c26c1bbd9118de066d3469d00))

- Update data model to store legal evidences
  ([`8e48b37`](https://github.com/celine-eu/celine-webapp/commit/8e48b3749e6302fa7b03e950b6c04242dcf506c4))


## v1.15.1 (2026-09-09)

### Bug Fixes

- Build-and-inspect v3.0.1; lock celine-sdk 1.17.1 from PyPI
  ([`80cc4c6`](https://github.com/celine-eu/celine-webapp/commit/80cc4c61e38273693e039fab466038e174173318))


## v1.15.0 (2026-09-09)

### Bug Fixes

- Add identity field
  ([`07ba047`](https://github.com/celine-eu/celine-webapp/commit/07ba04740edb3ac42496280663e23a5fa7911c1e))

- Notifications degrade to empty on nudging 401
  ([`df043ff`](https://github.com/celine-eu/celine-webapp/commit/df043ff15dad90df7602cb0ef37fa03d9d2f7c5e))

### Chores

- Update harness
  ([`b0af424`](https://github.com/celine-eu/celine-webapp/commit/b0af4244c16b293b21d88c0b71fb41bd670f2fa5))

### Features

- Add data sharing withdrawal
  ([`71c9115`](https://github.com/celine-eu/celine-webapp/commit/71c911573778431fe6cc0cb926d4ce49ec600593))

- Add onboarding link via sdk
  ([`2d5cc22`](https://github.com/celine-eu/celine-webapp/commit/2d5cc229e96546ce16a6f00800b81511f6794077))

- Migrate ds integration to onboarding API
  ([`831c3c2`](https://github.com/celine-eu/celine-webapp/commit/831c3c2ec7ae74c005d806cbb11518f82f5c94a2))

- Use data-sahring endpoint from onboarding
  ([`7e3a5dd`](https://github.com/celine-eu/celine-webapp/commit/7e3a5dda52b481870ba61d0b439a3660d675a4bb))


## v1.14.0 (2026-07-22)

### Features

- Added the option to select a time period
  ([`af4c4b7`](https://github.com/celine-eu/celine-webapp/commit/af4c4b75ec4075e8c66477d3adc4c69ce0727b36))

- Season-scoped gamification + nullable suggestion confidence
  ([`e7cd4cd`](https://github.com/celine-eu/celine-webapp/commit/e7cd4cd75ecf0621086757cd6dec07cb4f6cd94b))


## v1.13.2 (2026-07-08)

### Bug Fixes

- Correct column names
  ([`d3e6d96`](https://github.com/celine-eu/celine-webapp/commit/d3e6d96aae2930ea42b725802d42290bba2999db))


## v1.13.1 (2026-07-05)

### Bug Fixes

- Improve forecast view
  ([`1c6672d`](https://github.com/celine-eu/celine-webapp/commit/1c6672d9ea6cc1ba22c7d9e28d13553993ca5b05))


## v1.13.0 (2026-07-05)

### Bug Fixes

- Review trends data in overview api
  ([`3fd1fd4`](https://github.com/celine-eu/celine-webapp/commit/3fd1fd4e703f19a90f7e783caf95d403b156223d))

### Features

- Update weather schema
  ([`6ade9c5`](https://github.com/celine-eu/celine-webapp/commit/6ade9c5dcca4c8fe4b66da72fb2e11d54b316065))


## v1.12.0 (2026-07-03)

### Features

- **webapp**: Grid-exchange semantics for contribution panel, robust forecast series
  ([`391cdab`](https://github.com/celine-eu/celine-webapp/commit/391cdab2ced4aa47226c0b84ce60003a6c5e1342))


## v1.11.1 (2026-07-03)

### Bug Fixes

- **deps**: Bump celine-sdk to 1.14.0
  ([`3e365c7`](https://github.com/celine-eu/celine-webapp/commit/3e365c7b4479c0af5509fbf897a16a88903fbcdb))


## v1.11.0 (2026-07-03)

### Features

- **suggestions**: Community-first schema with optional personal impact and reward
  ([`8a4b31b`](https://github.com/celine-eu/celine-webapp/commit/8a4b31b87d5b40f5bf211c7680366e5e6976154f))


## v1.10.1 (2026-07-03)

### Bug Fixes

- **overview and suggestion**: Sum interval kWh directly and honor the 7/30-day toggle, add
  community schema
  ([`e017672`](https://github.com/celine-eu/celine-webapp/commit/e017672f0ccd1c933fa0719b37f8bed5b8814b8e))


## v1.10.0 (2026-07-02)

### Features

- Add ping endpoint
  ([`efeefe7`](https://github.com/celine-eu/celine-webapp/commit/efeefe7746ecd08c1f82a9d63af5b216c8dc3703))


## v1.9.1 (2026-07-02)

### Bug Fixes

- Correct alembic upgrad
  ([`cff5bbf`](https://github.com/celine-eu/celine-webapp/commit/cff5bbf1e3a8a62dbb5319169de032af784de79a))

### Chores

- Upgrade celine-sdk to 1.13.0
  ([`ba28d19`](https://github.com/celine-eu/celine-webapp/commit/ba28d19140eec0f31554b6857e70ebf89a3a16fc))


## v1.9.0 (2026-05-19)

### Features

- In-app onboarding
  ([`13b1125`](https://github.com/celine-eu/celine-webapp/commit/13b1125e617f4ef8e4e8cde9ce918e8b1f1a3f37))


## v1.8.0 (2026-05-15)

### Features

- Update point status
  ([`5a69259`](https://github.com/celine-eu/celine-webapp/commit/5a69259da672c7748917e749ccf695cd62841690))


## v1.7.0 (2026-05-07)

### Features

- Update to 30minutes delta
  ([`9a6b116`](https://github.com/celine-eu/celine-webapp/commit/9a6b11691efff1296978a1e0b47aecccdaffe47d))


## v1.6.0 (2026-05-04)

### Chores

- Update docs
  ([`21c55cb`](https://github.com/celine-eu/celine-webapp/commit/21c55cb6fd206c9e1aa027bfca688a254f491e92))

- Update docs
  ([`3dba9f9`](https://github.com/celine-eu/celine-webapp/commit/3dba9f900153c3bde4927a18a1903a131aa7f46f))

### Features

- Added tracking on notification interaction
  ([`dc29291`](https://github.com/celine-eu/celine-webapp/commit/dc29291caf0ec3ae13daa6613573314c133d658a))


## v1.5.1 (2026-04-29)

### Bug Fixes

- Improve the screenshot and the CLI
  ([`d9ddf42`](https://github.com/celine-eu/celine-webapp/commit/d9ddf429609152fa70566484e3815394e1f52f2b))


## v1.5.0 (2026-04-28)

### Chores

- Upgrade celine-sdk to 1.10.0
  ([`b035ad8`](https://github.com/celine-eu/celine-webapp/commit/b035ad8bddf084a5ffeefe94ce01629b76fc71d9))

- Upgrade celine-sdk to 1.11.0
  ([`b1db977`](https://github.com/celine-eu/celine-webapp/commit/b1db9777ac1faf9eeacd999e8b818f9dd739a02d))

- Upgrade celine-sdk to 1.12.0
  ([`68a49e0`](https://github.com/celine-eu/celine-webapp/commit/68a49e02d6ee7af1d05cd64ed5ab6ee4a0239dd4))

- Upgrade celine-sdk to 1.12.1
  ([`6966fb5`](https://github.com/celine-eu/celine-webapp/commit/6966fb5e7ccb38ed02e0732b1c7ec2fc3b76c457))

- **deps**: Bump the runtime-dependencies group across 1 directory with 2 updates
  ([`24f9fa5`](https://github.com/celine-eu/celine-webapp/commit/24f9fa5eb7588edd528357c546ba9d53fdc600f3))

### Continuous Integration

- Bump the actions group across 1 directory with 3 updates
  ([`f1daefc`](https://github.com/celine-eu/celine-webapp/commit/f1daefc74d7d285a9ddebd05ae38169bcc64610b))

### Features

- Add the feedback
  ([`f8b3d2f`](https://github.com/celine-eu/celine-webapp/commit/f8b3d2fe8afd81ef0f969c9a7d5243fda2cd736b))


## v1.4.0 (2026-04-15)

### Bug Fixes

- Add accept/reject on flexiblity opportunity
  ([`0df7e0c`](https://github.com/celine-eu/celine-webapp/commit/0df7e0cddf923884e7159ecbb8bf7fdc5a51f0a7))

### Chores

- Upgrade celine-sdk to 1.7.0
  ([`206a1a2`](https://github.com/celine-eu/celine-webapp/commit/206a1a2154e655a61917102b28b7300949443015))

- Upgrade celine-sdk to 1.8.0
  ([`bdaee07`](https://github.com/celine-eu/celine-webapp/commit/bdaee074bbd8e30b31057019fad557840eedb3ad))

### Features

- Give the user the possibility to enable and disable notification
  ([`92719e6`](https://github.com/celine-eu/celine-webapp/commit/92719e6e85fc4edcccfff12c810cd2e42cad7998))


## v1.3.0 (2026-04-07)

### Chores

- Upgrade celine-sdk to 1.6.0
  ([`e8ee889`](https://github.com/celine-eu/celine-webapp/commit/e8ee88935da463257320362d743e8bcc1a708634))

### Features

- Add flex api
  ([`ba3e614`](https://github.com/celine-eu/celine-webapp/commit/ba3e614bd9febeb456e3de5f125e83a76b1b2bdd))

- Delegate to dt the nudging on window opening
  ([`ad50f76`](https://github.com/celine-eu/celine-webapp/commit/ad50f762a963554882473828be5db0438afce71d))

- Use flexibility api for gamification points
  ([`0129711`](https://github.com/celine-eu/celine-webapp/commit/01297115a6affe95e246e90a31ebc8df3a785960))


## v1.2.0 (2026-04-03)

### Chores

- Optional .env
  ([`ba42c54`](https://github.com/celine-eu/celine-webapp/commit/ba42c5453471ade912cb78c0f98547e0f75c5983))

- Upgrade celine-sdk to 1.5.0
  ([`079952e`](https://github.com/celine-eu/celine-webapp/commit/079952ef2c9c2f744c779478feb2f5cc16ba5427))

### Features

- Add CO2 reporting, add commitments history, fix labels translations
  ([`4113367`](https://github.com/celine-eu/celine-webapp/commit/411336796116b9bf0c0339d9938513bca63f8f25))

- Review api calls
  ([`c796dfd`](https://github.com/celine-eu/celine-webapp/commit/c796dfda861c9aadd51e91f293f1fc76c35242a2))


## v1.1.1 (2026-03-23)

### Bug Fixes

- Deduplicate ids
  ([`119e476`](https://github.com/celine-eu/celine-webapp/commit/119e476a851420787fcf27435ac3bbfc442deed5))

### Chores

- **deps**: Bump fastapi from 0.128.2 to 0.129.0
  ([`a6aeed7`](https://github.com/celine-eu/celine-webapp/commit/a6aeed7060804e52b91d875ea837d9311875ad92))

- **deps**: Bump pydantic-settings from 2.12.0 to 2.13.0
  ([`807e810`](https://github.com/celine-eu/celine-webapp/commit/807e810d6bbc67e17622883467afcd1b0713a51e))

- **deps**: Bump the runtime-dependencies group across 1 directory with 2 updates
  ([`06b57e0`](https://github.com/celine-eu/celine-webapp/commit/06b57e029a75ae943808fbee06394e42321228d3))


## v1.1.0 (2026-03-23)

### Chores

- Upgrade celine-sdk to 1.4.3
  ([`342285d`](https://github.com/celine-eu/celine-webapp/commit/342285dff69c361e76127cb4e2eb808834c218a0))

### Features

- Add flexibilty and points API
  ([`9034f15`](https://github.com/celine-eu/celine-webapp/commit/9034f157f092c4f6fe4d42a4bd8230ca6206271a))

- Add suggestions, load REC details
  ([`2733cfd`](https://github.com/celine-eu/celine-webapp/commit/2733cfdc472c70bf70aa27dd0fda8f44dc58da48))

- Add translations
  ([`fcbf5ab`](https://github.com/celine-eu/celine-webapp/commit/fcbf5ab909fda17f762b3e811531fac5e2a90822))


## v1.0.5 (2026-03-06)

### Bug Fixes

- Correct numbers
  ([`96be54f`](https://github.com/celine-eu/celine-webapp/commit/96be54f2b4399809ea4809b65cd0b9ed4b59552d))


## v1.0.4 (2026-03-06)

### Bug Fixes

- Release
  ([`4d494d3`](https://github.com/celine-eu/celine-webapp/commit/4d494d380abf04a2c52affc6a696fd6ae4feead6))


## v1.0.3 (2026-03-03)

### Bug Fixes

- Handle 401 and participant not found
  ([`8f5c4b5`](https://github.com/celine-eu/celine-webapp/commit/8f5c4b5e5a0870d3702a4229ca7920c8580c5ebf))


## v1.0.2 (2026-03-02)

### Bug Fixes

- Add readme ref
  ([`73e45d6`](https://github.com/celine-eu/celine-webapp/commit/73e45d6ec28c9061a9a75358707181d48c1409c4))


## v1.0.1 (2026-02-28)

### Bug Fixes

- Missing alembic in container
  ([`0aa2893`](https://github.com/celine-eu/celine-webapp/commit/0aa2893192287b5cd1aab47c80a3f870c4691e7f))


## v1.0.0 (2026-02-28)

- Initial Release
