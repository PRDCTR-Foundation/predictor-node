# Changelog

## [1.4.2](https://github.com/PRDCTR-Foundation/predictor-node/compare/v1.4.1...v1.4.2) (2026-11-30)


### Bug Fixes

* Authors generation script ([#129](https://github.com/PRDCTR-Foundation/predictor-node/issues/129)) ([1a4a552](https://github.com/PRDCTR-Foundation/predictor-node/commit/1a4a5520b8256014d30a0be61399616a9ffc79ec))

## [1.4.1](https://github.com/PRDCTR-Foundation/predictor-node/compare/v1.4.0...v1.4.1) (2026-10-27)


### Bug Fixes

* **node-manager:** make set_reward_amount fee-free ([#125](https://github.com/PRDCTR-Foundation/predictor-node/issues/125)) ([19a8dee](https://github.com/PRDCTR-Foundation/predictor-node/commit/19a8deedc52d7d6c5c558514bbf8152d165ab6eb))

## [1.4.0](https://github.com/PRDCTR-Foundation/predictor-node/compare/v1.3.2...v1.4.0) (2026-10-20)


### Features

* **node-manager:** register nodes and enable rewards from genesis ([4527c82](https://github.com/PRDCTR-Foundation/predictor-node/commit/4527c82af00185d118d5f3580e03d5786c27cd48))


### Bug Fixes

* **node-manager:** round reward shares down exactly, not via a rounded ratio ([90a752b](https://github.com/PRDCTR-Foundation/predictor-node/commit/90a752bbbe3866ba12157ec17dafdac6701baed7))

## [1.3.2](https://github.com/PRDCTR-Foundation/predictor-node/compare/v1.3.1...v1.3.2) (2026-10-09)


### Bug Fixes

* **node-manager:** add top_up_reward_pot and heartbeat_for_owned_nodes benchmarks ([84eb6b7](https://github.com/PRDCTR-Foundation/predictor-node/commit/84eb6b7c5bc2c3569760ada3da17b24ae2eb7368))

## [1.3.1](https://github.com/PRDCTR-Foundation/predictor-node/compare/v1.3.0...v1.3.1) (2026-09-30)


### Bug Fixes

* **node-manager:** block deregistration while earlier payouts are pending ([#108](https://github.com/PRDCTR-Foundation/predictor-node/issues/108)) ([c898b6d](https://github.com/PRDCTR-Foundation/predictor-node/commit/c898b6d239839bc70cf77d38ad93a99d1199fba5))
* **node-manager:** clamp uptime_threshold to a minimum of 1 ([#111](https://github.com/PRDCTR-Foundation/predictor-node/issues/111)) ([6b71496](https://github.com/PRDCTR-Foundation/predictor-node/commit/6b71496bcf275852bf9fc2fb00de9d4ae90bb9a5))
* **node-manager:** drain NodeUptime for zero-funded reward periods ([#107](https://github.com/PRDCTR-Foundation/predictor-node/issues/107)) ([0f77158](https://github.com/PRDCTR-Foundation/predictor-node/commit/0f77158947ce3ed18502ded4617277d36dd19ba8))
* **node-manager:** fix ReserveNodes capacity check and dead reservations ([#109](https://github.com/PRDCTR-Foundation/predictor-node/issues/109)) ([4cc1f43](https://github.com/PRDCTR-Foundation/predictor-node/commit/4cc1f437ae5a14527621930dd5ea991b11594e21))
* **node-manager:** fix unsigned heartbeat transaction priority ([#104](https://github.com/PRDCTR-Foundation/predictor-node/issues/104)) ([98d0961](https://github.com/PRDCTR-Foundation/predictor-node/commit/98d0961302e59f8128bde50f3d4dca16be85bf3c))
* **node-manager:** raise default reward payout batch size ([#105](https://github.com/PRDCTR-Foundation/predictor-node/issues/105)) ([e53b594](https://github.com/PRDCTR-Foundation/predictor-node/commit/e53b5940b7704c40c3349595afeaecd256a22092))

## [1.3.0](https://github.com/PRDCTR-Foundation/predictor-node/compare/v1.2.1...v1.3.0) (2026-09-22)


### Features

* add pallet-node-manager (baseline import) ([#44](https://github.com/PRDCTR-Foundation/predictor-node/issues/44)) ([50a2700](https://github.com/PRDCTR-Foundation/predictor-node/commit/50a270045221ccf119adb659a405a5f28aeef84b))
* **node-manager:** Award reward periods after expiration ([#100](https://github.com/PRDCTR-Foundation/predictor-node/issues/100)) ([9d5e2b4](https://github.com/PRDCTR-Foundation/predictor-node/commit/9d5e2b426b8bf7e8e3f1b777d0de95d40536c1e2))
* **node-manager:** reserve nodes for migration ([#98](https://github.com/PRDCTR-Foundation/predictor-node/issues/98)) ([ecf9a0d](https://github.com/PRDCTR-Foundation/predictor-node/commit/ecf9a0dcdad060c5d484f4d1cfc510d3840d2ffd))
* **runtime:** route native transaction fees to treasury instead of burning them ([#93](https://github.com/PRDCTR-Foundation/predictor-node/issues/93)) ([971c91b](https://github.com/PRDCTR-Foundation/predictor-node/commit/971c91ba149baefc33a1fc513f33d3e2e386d568))

## [1.2.1](https://github.com/PRDCTR-Foundation/predictor-node/compare/v1.2.0...v1.2.1) (2026-08-18)


### Bug Fixes

* use latest version of AvN libraries ([#89](https://github.com/PRDCTR-Foundation/predictor-node/issues/89)) ([7f55fa7](https://github.com/PRDCTR-Foundation/predictor-node/commit/7f55fa724b89a71d4a1076dc77f9c470a04ad6fc))

## [1.2.0](https://github.com/Predictor-Foundation/predictor-node/compare/v1.1.1...v1.2.0) (2026-07-26)


### Features

* Add mainnet chainspec configuration ([#86](https://github.com/Predictor-Foundation/predictor-node/issues/86)) ([f437749](https://github.com/Predictor-Foundation/predictor-node/commit/f4377495620246c84dd7ad96691cd87434327e69))


### Bug Fixes

* **runtime:** publish accepted summary roots to the eth bridge ([#84](https://github.com/Predictor-Foundation/predictor-node/issues/84)) ([6024247](https://github.com/Predictor-Foundation/predictor-node/commit/60242479b1337d7b04405b8a5328693d6892ba04))

## [1.1.1](https://github.com/Predictor-Foundation/predictor-node/compare/v1.1.0...v1.1.1) (2026-07-01)


### Bug Fixes

* **ci:** derive spec_version at compile time and fix release-please sync ([#80](https://github.com/Predictor-Foundation/predictor-node/issues/80)) ([99f1a0c](https://github.com/Predictor-Foundation/predictor-node/commit/99f1a0c5d9c9dca35d463792fb9c24b99b5aa8fa))
* release PR checkout ([#82](https://github.com/Predictor-Foundation/predictor-node/issues/82)) ([ad10e9b](https://github.com/Predictor-Foundation/predictor-node/commit/ad10e9b6fbbd428ef201751727cd31bf75f01ccf))

## [1.1.0](https://github.com/Predictor-Foundation/predictor-node/compare/v1.0.2...v1.1.0) (2026-06-30)


### Features

* make testnet a static config by default ([b4efe7c](https://github.com/Predictor-Foundation/predictor-node/commit/b4efe7ccae3677bf5ed0a565643cb80db6bdbf69))


### Bug Fixes

* Align token decimals to PRD ([f5aba62](https://github.com/Predictor-Foundation/predictor-node/commit/f5aba62496218f7955cf86c7e5c84a5648c2c4fb))
* Reset release 1.1.0 ([#78](https://github.com/Predictor-Foundation/predictor-node/issues/78)) ([01334c3](https://github.com/Predictor-Foundation/predictor-node/commit/01334c3e144cc9f1485a42d3d8c19ed13cd45c5c))
* set existential deposit to 0 ([82e6592](https://github.com/Predictor-Foundation/predictor-node/commit/82e6592978440dee9bb3491257850c90bacfcb2e))

## [1.1.0](https://github.com/Predictor-Foundation/predictor-node/compare/v1.0.2...v1.1.0) (2026-06-29)


### Features

* make testnet a static config by default ([b4efe7c](https://github.com/Predictor-Foundation/predictor-node/commit/b4efe7ccae3677bf5ed0a565643cb80db6bdbf69))


### Bug Fixes

* Align token decimals to PRD ([f5aba62](https://github.com/Predictor-Foundation/predictor-node/commit/f5aba62496218f7955cf86c7e5c84a5648c2c4fb))
* set existential deposit to 0 ([82e6592](https://github.com/Predictor-Foundation/predictor-node/commit/82e6592978440dee9bb3491257850c90bacfcb2e))

## [1.0.2](https://github.com/Predictor-Foundation/predictor-node/compare/v1.0.1...v1.0.2) (2026-06-18)


### Bug Fixes

* **ci:** Public testnet alignment ([#68](https://github.com/Predictor-Foundation/predictor-node/issues/68)) ([55adcfe](https://github.com/Predictor-Foundation/predictor-node/commit/55adcfee88bd85010c047786f9b966a38fc99704))

## [1.0.1](https://github.com/Predictor-Foundation/predictor-node/compare/v1.0.0...v1.0.1) (2026-06-15)


### Bug Fixes

* **ci:** Publish release issues ([#65](https://github.com/Predictor-Foundation/predictor-node/issues/65)) ([d25cb99](https://github.com/Predictor-Foundation/predictor-node/commit/d25cb99beb450be67a0bd5d4c95af0d1f5d48e01))

## [1.0.0](https://github.com/Predictor-Foundation/predictor-node/compare/v0.3.0...v1.0.0) (2026-06-15)


### ⚠ BREAKING CHANGES

* refactor pm pallets ([#58](https://github.com/Predictor-Foundation/predictor-node/issues/58))

### Features

* Add avn-key cli subcommand ([#38](https://github.com/Predictor-Foundation/predictor-node/issues/38)) ([b43a8cb](https://github.com/Predictor-Foundation/predictor-node/commit/b43a8cb34468fb91c6707a6123294aa1f33fcbef))
* **authorised:** apply Truth customisations to 0.6.1 ([#13](https://github.com/Predictor-Foundation/predictor-node/issues/13)) ([c71d525](https://github.com/Predictor-Foundation/predictor-node/commit/c71d5257a4a536dc41a58aafca5a0ff960e36fc7))
* avn external service integration ([#8](https://github.com/Predictor-Foundation/predictor-node/issues/8)) ([c56ded6](https://github.com/Predictor-Foundation/predictor-node/commit/c56ded608ab32f85ff29c3e3163ba3fc1df01cdd))
* avn-pallets ([#6](https://github.com/Predictor-Foundation/predictor-node/issues/6)) ([074deb9](https://github.com/Predictor-Foundation/predictor-node/commit/074deb92840ab0ea82e840cd14973269134288c3))
* **combinatorial-tokens:** apply Truth customisations to 0.6.1 ([#20](https://github.com/Predictor-Foundation/predictor-node/issues/20)) ([45312e1](https://github.com/Predictor-Foundation/predictor-node/commit/45312e11f87c3f89636855df3f98560ea9ea7b81))
* **court:** apply Truth customisations to 0.6.1 ([#14](https://github.com/Predictor-Foundation/predictor-node/issues/14)) ([19cf056](https://github.com/Predictor-Foundation/predictor-node/commit/19cf056b41cd847e738169d7b8e006efff0988cc))
* **eth-asset-registry:** ports eth-asset-registry to the project ([#16](https://github.com/Predictor-Foundation/predictor-node/issues/16)) ([9e9bd26](https://github.com/Predictor-Foundation/predictor-node/commit/9e9bd268eaa0cae9cb53ac6cf1344004d486e156))
* **global-disputes:** apply Truth customisations to 0.6.1 ([#15](https://github.com/Predictor-Foundation/predictor-node/issues/15)) ([80fd3e0](https://github.com/Predictor-Foundation/predictor-node/commit/80fd3e0ffdf9c991d60cda40ca10717cd60ac7dd))
* **hybrid-router:** apply Truth customisations to 0.6.1 ([#21](https://github.com/Predictor-Foundation/predictor-node/issues/21)) ([b97451a](https://github.com/Predictor-Foundation/predictor-node/commit/b97451aad10fae5bfd889de032de2f7f3692bb9d))
* Imports polkadot-sdk-solochain-template ([4735ef1](https://github.com/Predictor-Foundation/predictor-node/commit/4735ef10e867f6f6780a71b5cf1dfa0ea0a7d5f1))
* Introduce public testnet chainspec ([#61](https://github.com/Predictor-Foundation/predictor-node/issues/61)) ([e274606](https://github.com/Predictor-Foundation/predictor-node/commit/e27460682c497209bd06213abd3ff8ef7e613e9d))
* **macros:** update macros to version 0.6.1 ([#11](https://github.com/Predictor-Foundation/predictor-node/issues/11)) ([b71afc6](https://github.com/Predictor-Foundation/predictor-node/commit/b71afc65f021dac7621c5add4d9bee029466a9ee))
* **market-commons:** Apply truth customisation to 0.6.1 ([#12](https://github.com/Predictor-Foundation/predictor-node/issues/12)) ([8765507](https://github.com/Predictor-Foundation/predictor-node/commit/876550780655ccff697ee81a6601ccf66804c82e))
* **neo-swaps:** apply Truth customisations to 0.6.1 ([#19](https://github.com/Predictor-Foundation/predictor-node/issues/19)) ([0b3d1bd](https://github.com/Predictor-Foundation/predictor-node/commit/0b3d1bda661476b8944e347320a69970d64332ff))
* **node:** rebrand to predictor-node ([b6acdd9](https://github.com/Predictor-Foundation/predictor-node/commit/b6acdd9694a4c9206d284e9a088f04a297840f30))
* **orderbook:** apply Truth customisations to 0.6.1 ([#18](https://github.com/Predictor-Foundation/predictor-node/issues/18)) ([af3012e](https://github.com/Predictor-Foundation/predictor-node/commit/af3012e442f16a367305b8771901616f3850c31c))
* orml pallets ([#1](https://github.com/Predictor-Foundation/predictor-node/issues/1)) ([0a3b48a](https://github.com/Predictor-Foundation/predictor-node/commit/0a3b48ac9b98c1e61e3278d8c0e7a9e9d2c2d780))
* **pallets:** import pallets from Zeitgeist ([808a94f](https://github.com/Predictor-Foundation/predictor-node/commit/808a94ff5f8cd843dd7c6050dccc4b6cd606431f))
* percentage fees, pallet-config mock port, and runtime-benchmarks build infra ([#36](https://github.com/Predictor-Foundation/predictor-node/issues/36)) ([c44e63c](https://github.com/Predictor-Foundation/predictor-node/commit/c44e63c16efe590593803b0370c9c45174bd6975))
* port asset-registry configuration from Truth Network ([#29](https://github.com/Predictor-Foundation/predictor-node/issues/29)) ([e44c761](https://github.com/Predictor-Foundation/predictor-node/commit/e44c76189ae776b05834aadd6389e9774cb7291c))
* port fees configuration from Truth Network ([#28](https://github.com/Predictor-Foundation/predictor-node/issues/28)) ([b50d388](https://github.com/Predictor-Foundation/predictor-node/commit/b50d388879147403fb958b0485d3b63ff4b0253b))
* port primitive customization from Truth Network ([4c300c8](https://github.com/Predictor-Foundation/predictor-node/commit/4c300c86007967aedf1bc1a26263dde80d1cc28a))
* port runtime config elements from Truth Network ([#27](https://github.com/Predictor-Foundation/predictor-node/issues/27)) ([c462f06](https://github.com/Predictor-Foundation/predictor-node/commit/c462f060a9a1307c270639e9d74bdfa1612f6135))
* ports & cleanups dependencies for primitives, fixes wasm issues ([#30](https://github.com/Predictor-Foundation/predictor-node/issues/30)) ([aa09159](https://github.com/Predictor-Foundation/predictor-node/commit/aa091591c7ae03a50960643f272a2181f97b1b06))
* ports config pallet from Truth ([#31](https://github.com/Predictor-Foundation/predictor-node/issues/31)) ([b9be65a](https://github.com/Predictor-Foundation/predictor-node/commit/b9be65a2387a6a99d6c72c70d4e1af1bbe242f7b))
* ports runtime config and wire up from Truth Network ([#32](https://github.com/Predictor-Foundation/predictor-node/issues/32)) ([33415ac](https://github.com/Predictor-Foundation/predictor-node/commit/33415ac25f449745a7dd0e169855179611885b32))
* **prediction-markets:** apply Truth customisations to 0.6.1 ([#17](https://github.com/Predictor-Foundation/predictor-node/issues/17)) ([995d60b](https://github.com/Predictor-Foundation/predictor-node/commit/995d60b0d97d02656f5bc863e662d3d2a210ce8d))
* **primitive:** port primitive customisation from Truth Network ([#10](https://github.com/Predictor-Foundation/predictor-node/issues/10)) ([168141e](https://github.com/Predictor-Foundation/predictor-node/commit/168141ea69ac9b054a8846dd857d5a43bf84238c))
* **primitives:** import primitives from Zeitgeist ([7df4f61](https://github.com/Predictor-Foundation/predictor-node/commit/7df4f61dbec16d8114c8506c51db9a584f9d151e))
* refactor pm pallets ([#58](https://github.com/Predictor-Foundation/predictor-node/issues/58)) ([f12ce2f](https://github.com/Predictor-Foundation/predictor-node/commit/f12ce2fb0726335c6d720da17b123aaf29ea695a))
* **runtime:** move chain spec genesis to runtime presets ([#39](https://github.com/Predictor-Foundation/predictor-node/issues/39)) ([85beae0](https://github.com/Predictor-Foundation/predictor-node/commit/85beae04b0de75bd8922bef0217f91d1b3ed0e50))
* **runtime:** port first batch of Truth Network pallet customizations ([#24](https://github.com/Predictor-Foundation/predictor-node/issues/24)) ([a5e0b25](https://github.com/Predictor-Foundation/predictor-node/commit/a5e0b25b08ca732ad40e87a159071d7d499b980d))
* **weights:** wire weight slots and add third-party + hand-written weights ([#35](https://github.com/Predictor-Foundation/predictor-node/issues/35)) ([3bf6306](https://github.com/Predictor-Foundation/predictor-node/commit/3bf630649fa7182d9b21a081cd6eafbc7a85d840))
* zombienet cli guide ([#2](https://github.com/Predictor-Foundation/predictor-node/issues/2)) ([2b8953c](https://github.com/Predictor-Foundation/predictor-node/commit/2b8953c80c707d372af7bc0b239d4d1e09296401))


### Bug Fixes

* Alignment of release please  ([#49](https://github.com/Predictor-Foundation/predictor-node/issues/49)) ([bb59d06](https://github.com/Predictor-Foundation/predictor-node/commit/bb59d060caac713b18015d46d854694f737c2380))
* Alignment of release workflows - pt3 ([#50](https://github.com/Predictor-Foundation/predictor-node/issues/50)) ([9319d49](https://github.com/Predictor-Foundation/predictor-node/commit/9319d490cc519460911cf38afcbb65e65165df34))
* Aligns quorum configuration with Bridge ([#40](https://github.com/Predictor-Foundation/predictor-node/issues/40)) ([c052131](https://github.com/Predictor-Foundation/predictor-node/commit/c0521315d54c1876fb5a3aba5236fb223faf20f7))
* Cargo.lock versions and depdencies ([02f90f6](https://github.com/Predictor-Foundation/predictor-node/commit/02f90f6d695881fbebc15faeb8649c9b581fb9b9))
* **ci:** use workspace version for release-please ([#63](https://github.com/Predictor-Foundation/predictor-node/issues/63)) ([748be37](https://github.com/Predictor-Foundation/predictor-node/commit/748be37dd7c871b48deb538588acf5f8015162ed))
* Docker containers files ([#43](https://github.com/Predictor-Foundation/predictor-node/issues/43)) ([7bfe6a0](https://github.com/Predictor-Foundation/predictor-node/commit/7bfe6a0b6ac9b5811e94c9ecce888a80db949390))
* initial pipelines issues - pt4 ([#53](https://github.com/Predictor-Foundation/predictor-node/issues/53)) ([96dcf63](https://github.com/Predictor-Foundation/predictor-node/commit/96dcf63151a20e97dd6ad0505dc48ade5b447b48))
* **node:** align chain spec and command with runtime renames ([#33](https://github.com/Predictor-Foundation/predictor-node/issues/33)) ([35c48ae](https://github.com/Predictor-Foundation/predictor-node/commit/35c48ae3d60679032f8dd29b2ac9fad9bdae6154))
* pipeline issues ([#48](https://github.com/Predictor-Foundation/predictor-node/issues/48)) ([d4669a4](https://github.com/Predictor-Foundation/predictor-node/commit/d4669a4192f636757d9aa134109e7034cc187509))
* **prediction-market:** wire arbitrary feature to its optional dep ([#9](https://github.com/Predictor-Foundation/predictor-node/issues/9)) ([ab472be](https://github.com/Predictor-Foundation/predictor-node/commit/ab472be12dcc2268a6dfcf5bafa3471787187796))
* release-please version ([06102f3](https://github.com/Predictor-Foundation/predictor-node/commit/06102f3e8fececebf597a9cb74a9e39d849cb586))
* renamed the newly introduced pallets in cargo toml to what is actually expected ([#22](https://github.com/Predictor-Foundation/predictor-node/issues/22)) ([3d3e960](https://github.com/Predictor-Foundation/predictor-node/commit/3d3e960a68418a49163378b03a774fffaaff2798))
