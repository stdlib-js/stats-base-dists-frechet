# CHANGELOG

> Package changelog.

<section class="release" id="unreleased">

## Unreleased (2026-12-18)

<section class="features">

### Features

-   [`ef6a8d0`](https://github.com/stdlib-js/stdlib/commit/ef6a8d06633359aa718f4aef91a1a257782748b2) - add C implementation for `stats/base/dists/frechet/pdf` [(#10843)](https://github.com/stdlib-js/stdlib/pull/10843)

</section>

<!-- /.features -->

<section class="issues">

### Closed Issues

This release closes the following issue:

[#3612](https://github.com/stdlib-js/stdlib/issues/3612)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`0759263`](https://github.com/stdlib-js/stdlib/commit/075926328a39e91e3d7d57e8dca11d8def84ca34) - **refactor:** use `constants/float64/nan` in `stats/base/dists/frechet/variance` [(#16885)](https://github.com/stdlib-js/stdlib/pull/16885) _(by Razeen Shaheed)_
-   [`84329df`](https://github.com/stdlib-js/stdlib/commit/84329dfe4dfc4d330d09272d3243a2a206c9e390) - **refactor:** use `constants/float64/nan` in `stats/base/dists/frechet/stdev` [(#16884)](https://github.com/stdlib-js/stdlib/pull/16884) _(by Razeen Shaheed)_
-   [`e5ae1b9`](https://github.com/stdlib-js/stdlib/commit/e5ae1b947630632e8e88aff4e1dcc8dce214b325) - **refactor:** use `constants/float64/nan` in `stats/base/dists/frechet/kurtosis` [(#16881)](https://github.com/stdlib-js/stdlib/pull/16881) _(by Razeen Shaheed)_
-   [`43c84ee`](https://github.com/stdlib-js/stdlib/commit/43c84ee76ddd85a7f290daac4ee37b9c20bf7a01) - **refactor:** use `constants/float64/nan` in `stats/base/dists/frechet/mode` [(#16882)](https://github.com/stdlib-js/stdlib/pull/16882) _(by Razeen Shaheed)_
-   [`115ae2d`](https://github.com/stdlib-js/stdlib/commit/115ae2d790e650c85f8b882cfa753e554064be48) - **refactor:** use `constants/float64/nan` in `stats/base/dists/frechet/entropy` [(#16880)](https://github.com/stdlib-js/stdlib/pull/16880) _(by Razeen Shaheed)_
-   [`4018f2d`](https://github.com/stdlib-js/stdlib/commit/4018f2dbc247c41e6ef52ea29de74b18f2a387a6) - **refactor:** use `constants/float64/nan` in `stats/base/dists/frechet/skewness` [(#16883)](https://github.com/stdlib-js/stdlib/pull/16883) _(by Razeen Shaheed)_
-   [`b0b3602`](https://github.com/stdlib-js/stdlib/commit/b0b3602f5aac504e2b11442371f968db3c723f52) - **refactor:** use `constants/float64/nan` in `stats/base/dists/frechet/quantile` [(#16827)](https://github.com/stdlib-js/stdlib/pull/16827) _(by Razeen Shaheed)_
-   [`68415c2`](https://github.com/stdlib-js/stdlib/commit/68415c2abdef58afef48878cd7279a00346855f0) - **refactor:** use `constants/float64/nan` in `stats/base/dists/frechet/mean` [(#16828)](https://github.com/stdlib-js/stdlib/pull/16828) _(by Razeen Shaheed)_
-   [`d8cb4b1`](https://github.com/stdlib-js/stdlib/commit/d8cb4b19ee3d31302acb0c26c52695928b5e37c7) - **refactor:** use `constants/float64/nan` in `stats/base/dists/frechet/logcdf` [(#16826)](https://github.com/stdlib-js/stdlib/pull/16826) _(by Razeen Shaheed)_
-   [`e496763`](https://github.com/stdlib-js/stdlib/commit/e4967630b9c7761cc7a8fc42b5769fd187c14604) - **refactor:** use `constants/float64/nan` in `stats/base/dists/frechet/median` [(#16829)](https://github.com/stdlib-js/stdlib/pull/16829) _(by Razeen Shaheed)_
-   [`c1c04fe`](https://github.com/stdlib-js/stdlib/commit/c1c04fedb76c60a42128c1a27d3ffd1fe7901d53) - **refactor:** use `constants/float64/nan` in `stats/base/dists/frechet/cdf` [(#16825)](https://github.com/stdlib-js/stdlib/pull/16825) _(by Razeen Shaheed)_
-   [`7349dff`](https://github.com/stdlib-js/stdlib/commit/7349dffeddd90289879f06e70acc1be8544af75b) - **style:** add missing whitespace [(#16507)](https://github.com/stdlib-js/stdlib/pull/16507) _(by Philipp Burckhardt)_
-   [`7d32827`](https://github.com/stdlib-js/stdlib/commit/7d32827ffec50aa3b689db5f5b3a52b9d383af2c) - **test:** migrate `stats/base/dists/frechet/cdf` to ULP-based assertions [(#16242)](https://github.com/stdlib-js/stdlib/pull/16242) _(by Athan Reines)_
-   [`864fee6`](https://github.com/stdlib-js/stdlib/commit/864fee653901caaf3cee6fc46e002fd0386306ae) - **test:** migrate `stats/base/dists/frechet/quantile` to ULP-based assertions [(#15574)](https://github.com/stdlib-js/stdlib/pull/15574) _(by Athan Reines)_
-   [`08ba15f`](https://github.com/stdlib-js/stdlib/commit/08ba15f500e43b5042409a3cc86e0d9ef188c275) - **test:** migrate `stats/base/dists/frechet/stdev` to ULP-based assertions [(#15163)](https://github.com/stdlib-js/stdlib/pull/15163) _(by Athan Reines)_
-   [`1905f07`](https://github.com/stdlib-js/stdlib/commit/1905f07e480b8a61b8ce4a991682edf006835a7a) - **test:** migrate `stats/base/dists/frechet/median` to ULP-based assertions [(#15123)](https://github.com/stdlib-js/stdlib/pull/15123) _(by Philipp Burckhardt)_
-   [`874b5bf`](https://github.com/stdlib-js/stdlib/commit/874b5bfaf1279581224ac8a215c8f19dcc27d399) - **test:** migrate `stats/base/dists/frechet/pdf` to ULP-based assertions [(#15077)](https://github.com/stdlib-js/stdlib/pull/15077) _(by Athan Reines)_
-   [`0aa4726`](https://github.com/stdlib-js/stdlib/commit/0aa472653c091755b5de284e0a3896ac4d36aae3) - **test:** migrate `stats/base/dists/frechet/logpdf` to ULP-based assertions [(#14851)](https://github.com/stdlib-js/stdlib/pull/14851) _(by Athan Reines)_
-   [`4227867`](https://github.com/stdlib-js/stdlib/commit/4227867abf3c72831166c6366810043ef9614f14) - **test:** migrate `stats/base/dists/frechet/logcdf` to ULP-based assertions [(#14720)](https://github.com/stdlib-js/stdlib/pull/14720) _(by Athan Reines)_
-   [`7415f92`](https://github.com/stdlib-js/stdlib/commit/7415f928c881bee955c14f8929616d90ded724b8) - **test:** migrate `stats/base/dists/frechet/mean` to ULP-based assertions [(#14651)](https://github.com/stdlib-js/stdlib/pull/14651) _(by Athan Reines)_
-   [`1340994`](https://github.com/stdlib-js/stdlib/commit/134099429ff8f56fc201542d1b6739f8dd8c183b) - **test:** migrate `stats/base/dists/frechet/skewness` to ULP-based assertions [(#14531)](https://github.com/stdlib-js/stdlib/pull/14531) _(by Athan Reines)_
-   [`2f7d58c`](https://github.com/stdlib-js/stdlib/commit/2f7d58cc76fc82334a120e4f9f671d0854ec4cbf) - **test:** migrate `stats/base/dists/frechet/variance` to ULP-based assertions [(#14434)](https://github.com/stdlib-js/stdlib/pull/14434) _(by Athan Reines)_
-   [`4d755b3`](https://github.com/stdlib-js/stdlib/commit/4d755b30c5f4f60e30f739d9344ee902070a73fa) - **test:** migrate `stats/base/dists/frechet/entropy` to ULP-based assertions [(#14406)](https://github.com/stdlib-js/stdlib/pull/14406) _(by Philipp Burckhardt)_
-   [`b01d109`](https://github.com/stdlib-js/stdlib/commit/b01d109d986deebe25d981283138ff6039a1273d) - **test:** migrate `stats/base/dists/frechet/kurtosis` to ULP-based assertions [(#14394)](https://github.com/stdlib-js/stdlib/pull/14394) _(by Athan Reines)_
-   [`7308864`](https://github.com/stdlib-js/stdlib/commit/7308864112017c94c43d8b10488eb6283e04a6b5) - **test:** migrate `stats/base/dists/frechet/mode` to ULP-based assertions [(#14361)](https://github.com/stdlib-js/stdlib/pull/14361) _(by Philipp Burckhardt)_
-   [`6e22696`](https://github.com/stdlib-js/stdlib/commit/6e22696e475dacbea43f660117c957b6af1f3a6f) - **chore:** clean-up [(#14338)](https://github.com/stdlib-js/stdlib/pull/14338) _(by Philipp Burckhardt)_
-   [`ef6a8d0`](https://github.com/stdlib-js/stdlib/commit/ef6a8d06633359aa718f4aef91a1a257782748b2) - **feat:** add C implementation for `stats/base/dists/frechet/pdf` [(#10843)](https://github.com/stdlib-js/stdlib/pull/10843) _(by Siddhartha Mondal, Philipp Burckhardt, stdlib-bot)_
-   [`77195c3`](https://github.com/stdlib-js/stdlib/commit/77195c343d9d48e264a58f8ec213d0df53ca7317) - **docs:** update namespace table of contents [(#12835)](https://github.com/stdlib-js/stdlib/pull/12835) _(by stdlib-bot)_
-   [`cae5335`](https://github.com/stdlib-js/stdlib/commit/cae53357950b4c389b0020878c268995cd79d222) - **docs:** propagate develop fixes to sibling packages [(#12736)](https://github.com/stdlib-js/stdlib/pull/12736) _(by Philipp Burckhardt)_
-   [`6831b5a`](https://github.com/stdlib-js/stdlib/commit/6831b5a309aad7a6e7f5460fb60a2244d2d6bcf4) - **docs:** update `stats/base/dists/frechet` TypeScript declarations [(#12601)](https://github.com/stdlib-js/stdlib/pull/12601) _(by stdlib-bot)_
-   [`f59b324`](https://github.com/stdlib-js/stdlib/commit/f59b324c3c652580e17c4c4baae8168faab8af8c) - **docs:** fix typos and copy-paste errors in `stats` TypeScript declarations [(#12482)](https://github.com/stdlib-js/stdlib/pull/12482) _(by Philipp Burckhardt, Athan Reines)_
-   [`ac45b11`](https://github.com/stdlib-js/stdlib/commit/ac45b111df7cfa06bf92673d621b6e0d91ec0703) - **refactor:** use `main` as require alias in `stats/base/dists/frechet` [(#12260)](https://github.com/stdlib-js/stdlib/pull/12260) _(by Philipp Burckhardt)_
-   [`187e141`](https://github.com/stdlib-js/stdlib/commit/187e141098635f0f2edf0f6f1289e06473ae7fcd) - **chore:** add missing `npm` engine constraint to `stats/base/dists/*/ctor` [(#11686)](https://github.com/stdlib-js/stdlib/pull/11686) _(by Philipp Burckhardt)_
-   [`2ab835f`](https://github.com/stdlib-js/stdlib/commit/2ab835f6d0b8721ef7e604d7fdced904bed91443) - **docs:** refactor to use `logEachMap` in examples [(#11485)](https://github.com/stdlib-js/stdlib/pull/11485) _(by Lokesh Ranjan)_
-   [`35566af`](https://github.com/stdlib-js/stdlib/commit/35566af0add64775e60422fd16e50e1bec3947e7) - **docs:** fix C examples in READMEs [(#11229)](https://github.com/stdlib-js/stdlib/pull/11229) _(by anee3, Athan Reines)_
-   [`800e5c6`](https://github.com/stdlib-js/stdlib/commit/800e5c63152409e524ba972c331f3656103adebd) - **bench:** minor clean-up _(by Philipp Burckhardt)_
-   [`ef7e6f0`](https://github.com/stdlib-js/stdlib/commit/ef7e6f021e5d0d32022caf3cfdeaad729c4ac7eb) - **bench:** update random value generation for `stats/base/dists/frechet/ctor` [(#10364)](https://github.com/stdlib-js/stdlib/pull/10364) _(by Lokesh Ranjan, Philipp Burckhardt)_
-   [`18db4f6`](https://github.com/stdlib-js/stdlib/commit/18db4f6ca8230913325b71f53a49ad0aac41b10b) - **bench:** update random value generation for `stats/base/dists/frechet` [(#10335)](https://github.com/stdlib-js/stdlib/pull/10335) _(by Lokesh Ranjan)_
-   [`f5199d6`](https://github.com/stdlib-js/stdlib/commit/f5199d619314724b7b0627f41aba3114b559cec8) - **bench:** update random value generation for `stats/base/dists/frechet` [(#10317)](https://github.com/stdlib-js/stdlib/pull/10317) _(by Lokesh Ranjan, Philipp Burckhardt)_
-   [`f884c94`](https://github.com/stdlib-js/stdlib/commit/f884c94958214a509cf48747280543d3b5ec396f) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`7b1ec1e`](https://github.com/stdlib-js/stdlib/commit/7b1ec1ee410f8c2a2e49d70bcf878e57ddb966d9) - **bench:** refactor to use string interpolation in `stats/base/dists/frechet` [(#10122)](https://github.com/stdlib-js/stdlib/pull/10122) _(by Shubham)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 7 people contributed to this release. Thank you to the following contributors:

-   Athan Reines
-   Lokesh Ranjan
-   Philipp Burckhardt
-   Razeen Shaheed
-   Shubham
-   Siddhartha Mondal
-   anee3

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.3.1">

## 0.3.1 (2026-02-08)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.3.0">

## 0.3.0 (2026-01-30)

<section class="features">

### Features

-   [`ffd5b49`](https://github.com/stdlib-js/stdlib/commit/ffd5b49c68bf5f8b5515e654d55d1411fca07ea8) - add C implementation for `stats/base/dists/frechet/quantile`
-   [`c11ef6e`](https://github.com/stdlib-js/stdlib/commit/c11ef6e1bb5a0088507a6e13a2b0a659fe6fc293) - add C implementation for `stats/base/dists/frechet/cdf` [(#4736)](https://github.com/stdlib-js/stdlib/pull/4736)
-   [`5e44099`](https://github.com/stdlib-js/stdlib/commit/5e44099fdb881915f888ee279bfc87f3b8bd1c49) - add C implementation for `stats/base/dists/frechet/entropy` [(#4597)](https://github.com/stdlib-js/stdlib/pull/4597)
-   [`906dd22`](https://github.com/stdlib-js/stdlib/commit/906dd228b00d5ed2ecde624a16f62b8e8aed7878) - add C implementation for `stats/base/dists/frechet/median` [(#4569)](https://github.com/stdlib-js/stdlib/pull/4569)
-   [`1920374`](https://github.com/stdlib-js/stdlib/commit/192037470033f100dfa9ac717733d32ad67f8ead) - add C implementation for `stats/base/dists/frechet/mode` [(#4571)](https://github.com/stdlib-js/stdlib/pull/4571)
-   [`e0195dc`](https://github.com/stdlib-js/stdlib/commit/e0195dc51ddd7d614ea70a49d1cd69045fbdc239) - add C implementation for `stats/base/dists/frechet/kurtosis` [(#4604)](https://github.com/stdlib-js/stdlib/pull/4604)
-   [`843d1d0`](https://github.com/stdlib-js/stdlib/commit/843d1d0685fa8c550bb9c209c8bd87ca0f7ddb2c) - add C implementation for `stats/base/dists/frechet/logpdf` [(#5249)](https://github.com/stdlib-js/stdlib/pull/5249)
-   [`f531035`](https://github.com/stdlib-js/stdlib/commit/f5310359b25d271f6185c8101986d1e881cedbf0) - add C implementation for `stats/base/dists/frechet/mean`   [(#4368)](https://github.com/stdlib-js/stdlib/pull/4368)
-   [`a74d773`](https://github.com/stdlib-js/stdlib/commit/a74d773fe8fc148cc4bc7619e868624c2e499bc7) - add C implementation for `@stdlib/stats-base/dists/frechet/logcdf` [(#5517)](https://github.com/stdlib-js/stdlib/pull/5517)
-   [`3087276`](https://github.com/stdlib-js/stdlib/commit/30872761a18267dd805bec065b83ea96fd2d8d32) - add C implementation for `stats/base/dists/frechet/variance` [(#4577)](https://github.com/stdlib-js/stdlib/pull/4577)
-   [`19d5c61`](https://github.com/stdlib-js/stdlib/commit/19d5c612fe1e9b65f13d61adab0d11d49ba7916a) - add C implementation for `stats/base/dists/frechet/stdev` [(#4576)](https://github.com/stdlib-js/stdlib/pull/4576)
-   [`3b44fd4`](https://github.com/stdlib-js/stdlib/commit/3b44fd415b1115445a74ff9a13111823b99a85a0) - add C implementation for `stats/base/dists/frechet/skewness` [(#4573)](https://github.com/stdlib-js/stdlib/pull/4573)

</section>

<!-- /.features -->

<section class="bug-fixes">

### Bug Fixes

-   [`00ca999`](https://github.com/stdlib-js/stdlib/commit/00ca999867e561c7075e93f6a19bd5c969cae0c0) - add missing dependencies to manifest
-   [`74596d4`](https://github.com/stdlib-js/stdlib/commit/74596d4df6801d9176bd5027eb237497e9b078c0) - remove unused `eps` dependency from Frechet distribution manifests

</section>

<!-- /.bug-fixes -->

<section class="issues">

### Closed Issues

A total of 13 issues were closed in this release:

[#3604](https://github.com/stdlib-js/stdlib/issues/3604), [#3605](https://github.com/stdlib-js/stdlib/issues/3605), [#3606](https://github.com/stdlib-js/stdlib/issues/3606), [#3607](https://github.com/stdlib-js/stdlib/issues/3607), [#3608](https://github.com/stdlib-js/stdlib/issues/3608), [#3609](https://github.com/stdlib-js/stdlib/issues/3609), [#3610](https://github.com/stdlib-js/stdlib/issues/3610), [#3611](https://github.com/stdlib-js/stdlib/issues/3611), [#3614](https://github.com/stdlib-js/stdlib/issues/3614), [#3615](https://github.com/stdlib-js/stdlib/issues/3615), [#3616](https://github.com/stdlib-js/stdlib/issues/3616), [#5863](https://github.com/stdlib-js/stdlib/issues/5863), [#7453](https://github.com/stdlib-js/stdlib/issues/7453)

</section>

<!-- /.issues -->

<section class="commits">

### Commits

<details>

-   [`3459117`](https://github.com/stdlib-js/stdlib/commit/345911757db54bdd60ac0e41615b421536a2f4a4) - **test:** remove duplicate test cases in `stats/base/dists/frechet` packages _(by Philipp Burckhardt)_
-   [`97218a1`](https://github.com/stdlib-js/stdlib/commit/97218a12e1d5ec1479a5b39ac4d32318c372e922) - **docs:** fix TSDoc example code return annotations _(by Philipp Burckhardt)_
-   [`e2efe32`](https://github.com/stdlib-js/stdlib/commit/e2efe32914d0d9dae5da34e6f7e7bf7655430710) - **chore:** rename exported variable in d.ts file to match name used in example code _(by Philipp Burckhardt)_
-   [`776887e`](https://github.com/stdlib-js/stdlib/commit/776887e9577ae2402fd69c97328cb864811bd120) - **docs:** update annotation values _(by Philipp Burckhardt)_
-   [`7add020`](https://github.com/stdlib-js/stdlib/commit/7add0201c13e56a0381926ccfd4073c84eaf2ed4) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`fc438e0`](https://github.com/stdlib-js/stdlib/commit/fc438e0edbad0689d6923d6f3edb959b96597662) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`11581aa`](https://github.com/stdlib-js/stdlib/commit/11581aaca8c3cb824cbb92c0c0f80e76890bdb20) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`07f7c05`](https://github.com/stdlib-js/stdlib/commit/07f7c0522c73e6ad9505e1d45035ae439344200d) - **test:** use standardized assertion messages and fix lint errors _(by Philipp Burckhardt)_
-   [`9c21fd2`](https://github.com/stdlib-js/stdlib/commit/9c21fd20ef8b8a6a88abb96d80ea6d8e4c5434eb) - **test:** use .strictEqual() instead of .equal() _(by Philipp Burckhardt)_
-   [`f0f8463`](https://github.com/stdlib-js/stdlib/commit/f0f8463cb72dcc3d7905d15c98d9598e7bb8315b) - **docs:** remove comment [(#7831)](https://github.com/stdlib-js/stdlib/pull/7831) _(by SAUJANYA MAGARDE)_
-   [`1f33916`](https://github.com/stdlib-js/stdlib/commit/1f33916dfe5b3d36c0d07c268be7be7ba2dee234) - **chore:** add missing eps dependency so C examples compile _(by Philipp Burckhardt)_
-   [`b039368`](https://github.com/stdlib-js/stdlib/commit/b039368dc397596a89242970f520ecc06259c3cd) - **bench:** add missing eps dependency so C benchmarks compile _(by Philipp Burckhardt)_
-   [`ffd5b49`](https://github.com/stdlib-js/stdlib/commit/ffd5b49c68bf5f8b5515e654d55d1411fca07ea8) - **feat:** add C implementation for `stats/base/dists/frechet/quantile` _(by Philipp Burckhardt)_
-   [`6dff3f6`](https://github.com/stdlib-js/stdlib/commit/6dff3f60707c731841791e37fc10907272e626ce) - **build:** fix missing dep _(by Athan Reines)_
-   [`00ca999`](https://github.com/stdlib-js/stdlib/commit/00ca999867e561c7075e93f6a19bd5c969cae0c0) - **fix:** add missing dependencies to manifest _(by Philipp Burckhardt)_
-   [`c44ce1a`](https://github.com/stdlib-js/stdlib/commit/c44ce1a45796f6ff3b578612ec4b8d3594d8411d) - **docs:** update `stats/base/dists/frechet` examples to use Greek symbols _(by Philipp Burckhardt)_
-   [`c11ef6e`](https://github.com/stdlib-js/stdlib/commit/c11ef6e1bb5a0088507a6e13a2b0a659fe6fc293) - **feat:** add C implementation for `stats/base/dists/frechet/cdf` [(#4736)](https://github.com/stdlib-js/stdlib/pull/4736) _(by Nishchay Rajput, Philipp Burckhardt)_
-   [`74596d4`](https://github.com/stdlib-js/stdlib/commit/74596d4df6801d9176bd5027eb237497e9b078c0) - **fix:** remove unused `eps` dependency from Frechet distribution manifests _(by Philipp Burckhardt)_
-   [`5e44099`](https://github.com/stdlib-js/stdlib/commit/5e44099fdb881915f888ee279bfc87f3b8bd1c49) - **feat:** add C implementation for `stats/base/dists/frechet/entropy` [(#4597)](https://github.com/stdlib-js/stdlib/pull/4597) _(by Manvith M, Philipp Burckhardt)_
-   [`d345bbe`](https://github.com/stdlib-js/stdlib/commit/d345bbe1bd7fed4c12c0b64bef1e70f94ebad746) - **chore:** minor clean-up and add missing license headers _(by Philipp Burckhardt)_
-   [`f9ec3b6`](https://github.com/stdlib-js/stdlib/commit/f9ec3b6e86ad6c9feeb95cb6ed1a356af7f452b9) - **docs:** fix function names _(by Philipp Burckhardt)_
-   [`906dd22`](https://github.com/stdlib-js/stdlib/commit/906dd228b00d5ed2ecde624a16f62b8e8aed7878) - **feat:** add C implementation for `stats/base/dists/frechet/median` [(#4569)](https://github.com/stdlib-js/stdlib/pull/4569) _(by Manvith M, Philipp Burckhardt)_
-   [`1920374`](https://github.com/stdlib-js/stdlib/commit/192037470033f100dfa9ac717733d32ad67f8ead) - **feat:** add C implementation for `stats/base/dists/frechet/mode` [(#4571)](https://github.com/stdlib-js/stdlib/pull/4571) _(by Manvith M, Philipp Burckhardt)_
-   [`e0195dc`](https://github.com/stdlib-js/stdlib/commit/e0195dc51ddd7d614ea70a49d1cd69045fbdc239) - **feat:** add C implementation for `stats/base/dists/frechet/kurtosis` [(#4604)](https://github.com/stdlib-js/stdlib/pull/4604) _(by Manvith M, Philipp Burckhardt)_
-   [`c79716f`](https://github.com/stdlib-js/stdlib/commit/c79716fbdd4f07fcf070e3000255717201d2b571) - **chore:** clean-up _(by Athan Reines)_
-   [`843d1d0`](https://github.com/stdlib-js/stdlib/commit/843d1d0685fa8c550bb9c209c8bd87ca0f7ddb2c) - **feat:** add C implementation for `stats/base/dists/frechet/logpdf` [(#5249)](https://github.com/stdlib-js/stdlib/pull/5249) _(by Iryna Andrushko, Philipp Burckhardt)_
-   [`75a9153`](https://github.com/stdlib-js/stdlib/commit/75a91539fb7b08511c4101dce8fcdecce3ac64ae) - **chore:** re-enable lint rule _(by Athan Reines)_
-   [`f531035`](https://github.com/stdlib-js/stdlib/commit/f5310359b25d271f6185c8101986d1e881cedbf0) - **feat:** add C implementation for `stats/base/dists/frechet/mean`   [(#4368)](https://github.com/stdlib-js/stdlib/pull/4368) _(by Vivek Maurya, Philipp Burckhardt, stdlib-bot)_
-   [`a1e230f`](https://github.com/stdlib-js/stdlib/commit/a1e230f29297caa89880e9c194c615a0400fb7bc) - **chore:** clean up cppcheck-suppress comments _(by Karan Anand)_
-   [`1b06282`](https://github.com/stdlib-js/stdlib/commit/1b062822bb11e83789fd3ff3c2ee3f0e8d663652) - **chore:** fix style and return values [(#5871)](https://github.com/stdlib-js/stdlib/pull/5871) _(by Anshu Kumar)_
-   [`a74d773`](https://github.com/stdlib-js/stdlib/commit/a74d773fe8fc148cc4bc7619e868624c2e499bc7) - **feat:** add C implementation for `@stdlib/stats-base/dists/frechet/logcdf` [(#5517)](https://github.com/stdlib-js/stdlib/pull/5517) _(by Nishchay Rajput, Philipp Burckhardt)_
-   [`f7988d3`](https://github.com/stdlib-js/stdlib/commit/f7988d3c02e0eff3bd9bd7523b5dc975bb98dc0e) - **bench:** fix `isnan` checks in `stats/base/dists` [(#5296)](https://github.com/stdlib-js/stdlib/pull/5296) _(by Karan Anand)_
-   [`e61b1de`](https://github.com/stdlib-js/stdlib/commit/e61b1dee3334bacf30d213de5b5f1c7868c0753b) - **docs:** clean-up of C docstrings _(by Philipp Burckhardt)_
-   [`fa15161`](https://github.com/stdlib-js/stdlib/commit/fa15161761664bbdd2123292d3f1d7cf2d0f0a6d) - **bench:** refactor random number generation in `stats/base/dists/frechet` [(#4922)](https://github.com/stdlib-js/stdlib/pull/4922) _(by Karan Anand, stdlib-bot)_
-   [`bd984ea`](https://github.com/stdlib-js/stdlib/commit/bd984eabd47aaa22688e282da0b6f4ed9429869f) - **chore:** minor clean-up _(by Philipp Burckhardt)_
-   [`d199580`](https://github.com/stdlib-js/stdlib/commit/d19958025c3494ec94440c4d4d66e580d145e71e) - **test:** correcly pass options for native tests _(by Philipp Burckhardt)_
-   [`27bcbf6`](https://github.com/stdlib-js/stdlib/commit/27bcbf6b931385008c1210cddb77be5c86b6d94c) - **chore:** directly draw from desired distribution and tweak ranges _(by Philipp Burckhardt)_
-   [`1d5aa47`](https://github.com/stdlib-js/stdlib/commit/1d5aa47204c258b674d3db4aec92fbd2475e5ea7) - **chore:** directly draw from the desired distribution instead of adding constants _(by Philipp Burckhardt)_
-   [`3087276`](https://github.com/stdlib-js/stdlib/commit/30872761a18267dd805bec065b83ea96fd2d8d32) - **feat:** add C implementation for `stats/base/dists/frechet/variance` [(#4577)](https://github.com/stdlib-js/stdlib/pull/4577) _(by Manvith M, Philipp Burckhardt)_
-   [`19d5c61`](https://github.com/stdlib-js/stdlib/commit/19d5c612fe1e9b65f13d61adab0d11d49ba7916a) - **feat:** add C implementation for `stats/base/dists/frechet/stdev` [(#4576)](https://github.com/stdlib-js/stdlib/pull/4576) _(by Manvith M, Philipp Burckhardt)_
-   [`3b44fd4`](https://github.com/stdlib-js/stdlib/commit/3b44fd415b1115445a74ff9a13111823b99a85a0) - **feat:** add C implementation for `stats/base/dists/frechet/skewness` [(#4573)](https://github.com/stdlib-js/stdlib/pull/4573) _(by Manvith M, Philipp Burckhardt)_
-   [`4a70790`](https://github.com/stdlib-js/stdlib/commit/4a707903dfef7c2b56216000165706497d19a251) - **style:** add missing spaces _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 9 people contributed to this release. Thank you to the following contributors:

-   Anshu Kumar
-   Athan Reines
-   Iryna Andrushko
-   Karan Anand
-   Manvith M
-   Nishchay Rajput
-   Philipp Burckhardt
-   SAUJANYA MAGARDE
-   Vivek Maurya

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.2.2">

## 0.2.2 (2024-07-28)

<section class="commits">

### Commits

<details>

-   [`41d41e9`](https://github.com/stdlib-js/stdlib/commit/41d41e959b4eaad3c631e6898e3144a4015a5458) - **test:** include trailing newlines in Julia-generated JSON fixtures _(by Philipp Burckhardt)_
-   [`9ed7d0e`](https://github.com/stdlib-js/stdlib/commit/9ed7d0e7d57edb5ad0dfb65c944bed87d475cbf3) - **chore:** add missing trailing newlines _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.2.1">

## 0.2.1 (2024-02-24)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.2.0">

## 0.2.0 (2024-02-14)

<section class="commits">

### Commits

<details>

-   [`9502ed2`](https://github.com/stdlib-js/stdlib/commit/9502ed27e2853e312c556a48bdd7775095e66709) - **build:** replace tslint directive with eslint equivalent _(by Philipp Burckhardt)_
-   [`d73bbf4`](https://github.com/stdlib-js/stdlib/commit/d73bbf43d222f935085f8ecf7526e5f57835f74e) - **build:** replace lint directives _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.1.0">

## 0.1.0 (2023-09-24)

<section class="features">

### Features

-   [`81ca3ab`](https://github.com/stdlib-js/stdlib/commit/81ca3ab33585150e98a402b3e6d57beb1ec36864) - update minimum TypeScript version

</section>

<!-- /.features -->

<section class="breaking-changes">

### BREAKING CHANGES

-   [`81ca3ab`](https://github.com/stdlib-js/stdlib/commit/81ca3ab33585150e98a402b3e6d57beb1ec36864): update minimum TypeScript version to 4.1

    -   To migrate, users should upgrade their TypeScript version to at least version 4.1.

</section>

<!-- /.breaking-changes -->

<section class="commits">

### Commits

<details>

-   [`81ca3ab`](https://github.com/stdlib-js/stdlib/commit/81ca3ab33585150e98a402b3e6d57beb1ec36864) - **feat:** update minimum TypeScript version _(by Philipp Burckhardt)_
-   [`d5fa8e8`](https://github.com/stdlib-js/stdlib/commit/d5fa8e8a6267a837a25a7027e9fe3e847bc2d1c5) - **test:** use strictEqual checks _(by Philipp Burckhardt)_
-   [`ce7e336`](https://github.com/stdlib-js/stdlib/commit/ce7e3367c0f9477773fe76dd0eca64dc6ad33c02) - **docs:** update equations _(by Philipp Burckhardt)_
-   [`37f032d`](https://github.com/stdlib-js/stdlib/commit/37f032d4a571f667ea99f6f52f60b5d736c627f3) - **docs:** render equations via math code blocks _(by Philipp Burckhardt)_

</details>

</section>

<!-- /.commits -->

<section class="contributors">

### Contributors

A total of 1 person contributed to this release. Thank you to this contributor:

-   Philipp Burckhardt

</section>

<!-- /.contributors -->

</section>

<!-- /.release -->

<section class="release" id="v0.0.7">

## 0.0.7 (2022-07-08)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.6">

## 0.0.6 (2022-02-16)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.5">

## 0.0.5 (2021-08-22)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.4">

## 0.0.4 (2021-07-07)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.3">

## 0.0.3 (2021-06-27)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.2">

## 0.0.2 (2021-06-16)

No changes reported for this release.

</section>

<!-- /.release -->

<section class="release" id="v0.0.1">

## 0.0.1 (2021-06-15)

No changes reported for this release.

</section>

<!-- /.release -->

