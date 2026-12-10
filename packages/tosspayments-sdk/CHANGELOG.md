# Change Log

## 2.11.0

### Minor Changes

- 8231691: standard-public-interfaces 타입을 2.22.2 에서 2.24.5 로 갱신합니다.

## 2.10.0

### Minor Changes

- 503589e: standard-public-interfaces 타입을 2.19.0 에서 2.22.2 로 갱신합니다.

## 2.9.0

### Minor Changes

- 5a6eec7: standard-public-interfaces 타입을 2.17.7 에서 2.19.0 로 갱신합니다.

### Patch Changes

- bf64385: standard-public-interfaces 타입을 2.17.4 에서 2.17.7 로 갱신합니다.

## 2.8.1

### Patch Changes

- b5347a8: standard-public-interfaces 타입을 2.17.1 에서 2.17.4 로 갱신합니다.

## 2.8.0

### Minor Changes

- 0781adc: standard-public-interfaces 타입을 2.9.0 에서 2.17.1 로 갱신합니다.

## 2.7.1

### Patch Changes

- 13f9ad0: `clearTossPayments` 가 default URL 뿐 아니라 `loadTossPayments` 가 시도한 모든 src 의 스크립트를 정확히 제거하도록 수정합니다. 패키지 모듈 내부에 (src, namespace) 추적 state 를 두어, custom `src` 로 load 한 케이스에서도 자연스럽게 해당 스크립트와 sdk-loader 의 cache entry 가 함께 정리됩니다.

  SSR 환경에서 throw 하지 않도록 document/window 가드를 추가했으며, `window.TossPayments` 를 `delete` 로 정리하여 `in` 검사가 false 가 되도록 합니다.

  `package.json` 에 `exports` 필드를 추가하여 Node ESM / Vite / Next.js 등 modern bundler 의 conditional resolution(`types`/`import`/`require`) 을 지원합니다. `main`/`module`/`types` 필드는 구버전 호환을 위해 유지됩니다.

## 2.7.0

### Minor Changes

- 0b72221: standard-public-interfaces 2.9.0 버전업

## 2.6.0

### Minor Changes

- 60460b9: standard-public-interfaces 버전업

## 2.5.0

### Minor Changes

- e732f98: standard-public-interfaces 버전업

## 2.4.1

### Patch Changes

- f2d96b2: apply oidc

All notable changes to this project will be documented in this file.
See [Conventional Commits](https://conventionalcommits.org) for commit guidelines.

# [2.4.0](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.3.7...@tosspayments/tosspayments-sdk@2.4.0) (2025-09-10)

### Features

- standard-public-interfaces 버전업 ([#134](https://github.com/tosspayments/browser-sdk/issues/134)) ([3dbead5](https://github.com/tosspayments/browser-sdk/commit/3dbead5e1aabc8bf7e4a26cbc558c5a81cdc1f41))

## [2.3.7](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.3.6...@tosspayments/tosspayments-sdk@2.3.7) (2025-08-22)

### Bug Fixes

- **tosspayments-sdk:** @tosspayments/standard-public-interfaces 버전업 ([#133](https://github.com/tosspayments/browser-sdk/issues/133)) ([1d2a4a6](https://github.com/tosspayments/browser-sdk/commit/1d2a4a6d55192f323f74b1672628b1bf44d1b810))

## [2.3.6](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.3.5...@tosspayments/tosspayments-sdk@2.3.6) (2025-08-13)

### Bug Fixes

- **tosspayments-sdk:** @tosspayments/standard-public-interfaces 버전업 ([#132](https://github.com/tosspayments/browser-sdk/issues/132)) ([282947a](https://github.com/tosspayments/browser-sdk/commit/282947a03ecdd1e969e2c7a42e432285c2126c5e))

## [2.3.5](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.3.4...@tosspayments/tosspayments-sdk@2.3.5) (2025-05-16)

### Bug Fixes

- **tosspayments-sdk:** @tosspayments/standard-public-interfaces 버전업 ([#131](https://github.com/tosspayments/browser-sdk/issues/131)) ([006451e](https://github.com/tosspayments/browser-sdk/commit/006451e3cb508b851433e11019aa0bc5d2179f16))

## [2.3.4](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.3.3...@tosspayments/tosspayments-sdk@2.3.4) (2024-12-12)

### Bug Fixes

- **tosspayments-sdk:** @tosspayments/standard-public-interfaces 버전업 ([#130](https://github.com/tosspayments/browser-sdk/issues/130)) ([62069d3](https://github.com/tosspayments/browser-sdk/commit/62069d34a798ef8324fe032f59c59933d5dba0d1))

## [2.3.3](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.3.2...@tosspayments/tosspayments-sdk@2.3.3) (2024-12-09)

### Bug Fixes

- **tosspayments-sdk:** @tosspayments/standard-public-interfaces 버전업 ([#129](https://github.com/tosspayments/browser-sdk/issues/129)) ([4f7ec3b](https://github.com/tosspayments/browser-sdk/commit/4f7ec3becddc35187a8584c6454d4fe64828f888))

## [2.3.2](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.3.1...@tosspayments/tosspayments-sdk@2.3.2) (2024-09-23)

### Bug Fixes

- **tosspayments-sdk:** @tosspayments/standard-public-interfaces 버전업 ([#126](https://github.com/tosspayments/browser-sdk/issues/126)) ([e33cec4](https://github.com/tosspayments/browser-sdk/commit/e33cec49d14dbaffb92396eb4873a016ca314999))

## [2.3.1](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.3.0...@tosspayments/tosspayments-sdk@2.3.1) (2024-09-10)

### Bug Fixes

- **tosspayments-sdk:** @tosspayments/standard-public-interfaces 버전업 ([#125](https://github.com/tosspayments/browser-sdk/issues/125)) ([923d41f](https://github.com/tosspayments/browser-sdk/commit/923d41fd79bc41304ef08f553d98c09b76db6650))

# [2.3.0](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.2.4...@tosspayments/tosspayments-sdk@2.3.0) (2024-09-03)

### Features

- @tosspayments/standard-public-interfaces 버전업 ([#121](https://github.com/tosspayments/browser-sdk/issues/121)) ([985e51c](https://github.com/tosspayments/browser-sdk/commit/985e51c172248a68803cc28538aa3a609bda85ee))

## [2.2.4](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.2.3...@tosspayments/tosspayments-sdk@2.2.4) (2024-07-23)

### Bug Fixes

- **tosspayments-sdk:** requestPayment 의 타입이 정상적으로 추론되지 않는 버그 수정 ([#119](https://github.com/tosspayments/browser-sdk/issues/119)) ([6d42b8c](https://github.com/tosspayments/browser-sdk/commit/6d42b8cc26f10a73bb001a64c7483faed4cf7948))

## [2.2.3](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.2.2...@tosspayments/tosspayments-sdk@2.2.3) (2024-07-17)

### Bug Fixes

- **tosspayments-sdk:** loadTossPayments 반환 타입 변경 ([#118](https://github.com/tosspayments/browser-sdk/issues/118)) ([4b16012](https://github.com/tosspayments/browser-sdk/commit/4b1601206ba77856a1fe0c811f01a4a8700a9f53))

## [2.2.2](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.2.1...@tosspayments/tosspayments-sdk@2.2.2) (2024-07-17)

### Bug Fixes

- **tosspayments-sdk:** PI 버전 업 ([#117](https://github.com/tosspayments/browser-sdk/issues/117)) ([bd416a0](https://github.com/tosspayments/browser-sdk/commit/bd416a0b0407e4a3bdc4bec6379ba99f5120c13a))

## [2.2.1](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.2.0...@tosspayments/tosspayments-sdk@2.2.1) (2024-07-08)

### Bug Fixes

- **tosspayments-sdk:** 위젯 연동시 필요한 type export ([#116](https://github.com/tosspayments/browser-sdk/issues/116)) ([724501c](https://github.com/tosspayments/browser-sdk/commit/724501c8ad79e395d29b0b11191d6e296d0f8134))

# [2.2.0](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.1.0...@tosspayments/tosspayments-sdk@2.2.0) (2024-07-03)

### Features

- ANONYMOUS 상수 함께 내보내기 ([#115](https://github.com/tosspayments/browser-sdk/issues/115)) ([3a6c7b3](https://github.com/tosspayments/browser-sdk/commit/3a6c7b37decc5b7c912430342206eb2c098c868c))

# [2.1.0](https://github.com/tosspayments/browser-sdk/compare/@tosspayments/tosspayments-sdk@2.0.0...@tosspayments/tosspayments-sdk@2.1.0) (2024-07-02)

### Bug Fixes

- **@tosspayments-sdk:** 사용하는 측에서 타입 추론이 안 되는 이슈를 수정합니다 ([#105](https://github.com/tosspayments/browser-sdk/issues/105)) ([7625469](https://github.com/tosspayments/browser-sdk/commit/762546989c7f39b83d5344349f60dbb8be2339e5))

### Features

- **tosspayment-sdk:** SDK 타입들을 번들링해 내보냅니다 ([#106](https://github.com/tosspayments/browser-sdk/issues/106)) ([f975cb8](https://github.com/tosspayments/browser-sdk/commit/f975cb889dcc2f9cdda31c78ac5eff2fa48b5279))

### Reverts

- Revert "chore(release): publish [skip ci]" (#110) ([8d16f50](https://github.com/tosspayments/browser-sdk/commit/8d16f50254ed7d4b23bd8af73d33b487b7607983)), closes [#110](https://github.com/tosspayments/browser-sdk/issues/110)
- Revert "chore(release): publish [skip ci]" (#108) ([e513618](https://github.com/tosspayments/browser-sdk/commit/e513618478149495a586518318565201461fc74e)), closes [#108](https://github.com/tosspayments/browser-sdk/issues/108)
