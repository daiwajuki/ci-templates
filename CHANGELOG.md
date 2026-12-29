# Changelog

## [0.32.0](https://github.com/daiwajuki/ci-templates/compare/v0.31.0...v0.32.0) (2026-12-29)


### Added

* **deploy-laravel:** Cloud Run のリソース設定を渡す入力を追加する ([#119](https://github.com/daiwajuki/ci-templates/issues/119)) ([7c589ea](https://github.com/daiwajuki/ci-templates/commit/7c589eac6ce1b2850eac0066b13c22991e02b10c))

## [0.31.0](https://github.com/daiwajuki/ci-templates/compare/v0.30.0...v0.31.0) (2026-12-01)


### Added

* ci-next に colocate の 4 枠目を足す ([#117](https://github.com/daiwajuki/ci-templates/issues/117)) ([d0512b8](https://github.com/daiwajuki/ci-templates/commit/d0512b803a32adf409de7cb04cb8a2e5afd1c984))

## [0.30.0](https://github.com/daiwajuki/ci-templates/compare/v0.29.0...v0.30.0) (2026-10-31)


### Added

* ci-next に 3 本目の colocate 枠、ci-laravel に colocate 枠を足す ([#114](https://github.com/daiwajuki/ci-templates/issues/114)) ([411b1f6](https://github.com/daiwajuki/ci-templates/commit/411b1f6bf9d74cef7db9e383bac0a25572a6ad16))

## [0.29.0](https://github.com/daiwajuki/ci-templates/compare/v0.28.0...v0.29.0) (2026-10-31)


### Added

* **deploy-next:** デプロイ前に @daiwajuki/auth の migration を当てる run-auth-migrations を追加 ([#111](https://github.com/daiwajuki/ci-templates/issues/111)) ([#112](https://github.com/daiwajuki/ci-templates/issues/112)) ([bc5abff](https://github.com/daiwajuki/ci-templates/commit/bc5abff6979b7361087c796d7134c1a3312d8455))

## [0.28.0](https://github.com/daiwajuki/ci-templates/compare/v0.27.0...v0.28.0) (2026-10-26)


### Added

* **ci-next:** Node の既定値を 24 にする ([#109](https://github.com/daiwajuki/ci-templates/issues/109)) ([3cc12cf](https://github.com/daiwajuki/ci-templates/commit/3cc12cf9a939e25cb21717070588f25a25fd4168))

## [0.27.0](https://github.com/daiwajuki/ci-templates/compare/v0.26.0...v0.27.0) (2026-10-25)


### Added

* **setup-node:** .node-version を優先して読み、Dockerfile テンプレを Node 24 にする ([#107](https://github.com/daiwajuki/ci-templates/issues/107)) ([2a4289d](https://github.com/daiwajuki/ci-templates/commit/2a4289d654b18644b4220f3810003805e228791d))

## [0.26.0](https://github.com/daiwajuki/ci-templates/compare/v0.25.0...v0.26.0) (2026-10-04)


### Added

* **ci-next:** parallel-jobs 入力で lint/typecheck/audit・test・build を並列ジョブにできるようにする ([#105](https://github.com/daiwajuki/ci-templates/issues/105)) ([8219057](https://github.com/daiwajuki/ci-templates/commit/8219057d40443dcdee53497edfea1edbec254e0d))

## [0.25.0](https://github.com/daiwajuki/ci-templates/compare/v0.24.0...v0.25.0) (2026-09-11)


### Added

* **ci-fastapi:** run-ruff-format 入力を追加しフォーマット崩れを検出できるようにする ([#103](https://github.com/daiwajuki/ci-templates/issues/103)) ([01ecf13](https://github.com/daiwajuki/ci-templates/commit/01ecf131af690fae3d7cac5ff0c6336691a0be6c))

## [0.24.0](https://github.com/daiwajuki/ci-templates/compare/v0.23.0...v0.24.0) (2026-09-04)


### Added

* **ci-laravel:** postgres-tests ジョブを追加し UsesDevPostgres 系 Feature テストをゲート化できるようにする ([#100](https://github.com/daiwajuki/ci-templates/issues/100)) ([9bb8213](https://github.com/daiwajuki/ci-templates/commit/9bb82132141dd3e42ffe743d2a8912f30c176ce0))


### Fixed

* adopters.json のドリフトを解消（Daiwajuki-DailyLogs / Orders） ([#98](https://github.com/daiwajuki/ci-templates/issues/98)) ([de6dcb1](https://github.com/daiwajuki/ci-templates/commit/de6dcb17cb524993ad256d0569e397f953d10164))
* **ci-next:** npm audit をレジストリの audit エンドポイント障害でリトライし、脆弱性検出と区別する ([#102](https://github.com/daiwajuki/ci-templates/issues/102)) ([c8b69a3](https://github.com/daiwajuki/ci-templates/commit/c8b69a3fa3e3be025d0eb97f82be948b1b1acff0))

## [0.23.0](https://github.com/daiwajuki/ci-templates/compare/v0.22.0...v0.23.0) (2026-08-19)


### Added

* **deploy-fastapi:** cloudsql-instances 入力を追加し laravel/next とパリティを取る ([#96](https://github.com/daiwajuki/ci-templates/issues/96)) ([6b8c22f](https://github.com/daiwajuki/ci-templates/commit/6b8c22f1b768d169bf6e0768f0ac0a2871b7fe8f))

## [0.22.0](https://github.com/daiwajuki/ci-templates/compare/v0.21.0...v0.22.0) (2026-08-19)


### Added

* **deploy-laravel:** cloudsql-instances 入力を追加し next 版とパリティを取る ([#91](https://github.com/daiwajuki/ci-templates/issues/91)) ([297f171](https://github.com/daiwajuki/ci-templates/commit/297f171a90259b9a83b19768e5e10314036ef561)), closes [#90](https://github.com/daiwajuki/ci-templates/issues/90)
* **dockerfiles:** .dockerignore テンプレートを追加し Dockerfile とセットで配布する ([#93](https://github.com/daiwajuki/ci-templates/issues/93)) ([f2e6bb7](https://github.com/daiwajuki/ci-templates/commit/f2e6bb7ac1918865b48b3c729ce5bda360de31c8)), closes [#89](https://github.com/daiwajuki/ci-templates/issues/89)


### Fixed

* **deploy:** トラフィック固定先を Job Summary に出力し out-of-band 更新の落とし穴を明示 ([#92](https://github.com/daiwajuki/ci-templates/issues/92)) ([5d7d9cb](https://github.com/daiwajuki/ci-templates/commit/5d7d9cba745f945314adea8bbc4b717708c15bc2)), closes [#88](https://github.com/daiwajuki/ci-templates/issues/88)

## [0.21.0](https://github.com/daiwajuki/ci-templates/compare/v0.20.2...v0.21.0) (2026-07-25)


### Added

* **ci-next:** npm audit を本番依存のみに絞る audit-omit-dev を追加する ([#86](https://github.com/daiwajuki/ci-templates/issues/86)) ([1ccce86](https://github.com/daiwajuki/ci-templates/commit/1ccce86a60ad9ccc0a1bf4933820017237aff1fc))


### Fixed

* **secrets:** docs/secrets.md を非公開リポジトリへ移設し参照を修正 ([#84](https://github.com/daiwajuki/ci-templates/issues/84)) ([71c0d99](https://github.com/daiwajuki/ci-templates/commit/71c0d99da7166ecd902e23a528132e9e99395920))

## [0.20.2](https://github.com/daiwajuki/ci-templates/compare/v0.20.1...v0.20.2) (2026-07-18)


### Fixed

* **adopters:** drift検出分を解消しaudit-ci-driftの誤検知を修正 ([#80](https://github.com/daiwajuki/ci-templates/issues/80)) ([c8c44ee](https://github.com/daiwajuki/ci-templates/commit/c8c44ee1573c71f67d9bc2a132d8db88e94c55e6))

## [0.20.1](https://github.com/daiwajuki/ci-templates/compare/v0.20.0...v0.20.1) (2026-07-17)


### Fixed

* **ci-next:** colocate-repo依存インストールステップの欠落を復元する ([#78](https://github.com/daiwajuki/ci-templates/issues/78)) ([5bd71bb](https://github.com/daiwajuki/ci-templates/commit/5bd71bb3108e1360596c1a31fcc0825700f938be))

## [0.20.0](https://github.com/daiwajuki/ci-templates/compare/v0.19.0...v0.20.0) (2026-07-17)


### Added

* **ci-next:** npm test / npm audit をオプトインで追加する ([#76](https://github.com/daiwajuki/ci-templates/issues/76)) ([5274a77](https://github.com/daiwajuki/ci-templates/commit/5274a779d52c7af87beebc004fbe30fc855356a0))

## [0.19.0](https://github.com/daiwajuki/ci-templates/compare/v0.18.0...v0.19.0) (2026-07-15)


### Added

* **laravel:** デプロイしたイメージへCloud Runジョブを追従させる sync-job-names を追加 ([#74](https://github.com/daiwajuki/ci-templates/issues/74)) ([aa0f962](https://github.com/daiwajuki/ci-templates/commit/aa0f96258b2474131f8a399be7d08a5aec848202))

## [0.18.0](https://github.com/daiwajuki/ci-templates/compare/v0.17.0...v0.18.0) (2026-07-03)


### Added

* **deploy-next:** Cloud Run リクエストタイムアウトを request-timeout input で設定可能に ([#72](https://github.com/daiwajuki/ci-templates/issues/72)) ([9a6c41f](https://github.com/daiwajuki/ci-templates/commit/9a6c41feb4df0c38f8af43235252e25001e97895))

## [0.17.0](https://github.com/daiwajuki/ci-templates/compare/v0.16.1...v0.17.0) (2026-06-20)


### Added

* **deploy-cloudrun-fastapi:** add optional Cloud Run resource inputs ([#70](https://github.com/daiwajuki/ci-templates/issues/70)) ([38f29ab](https://github.com/daiwajuki/ci-templates/commit/38f29ab23586355e079644c9e30be47a3441f849))

## [0.16.1](https://github.com/daiwajuki/ci-templates/compare/v0.16.0...v0.16.1) (2026-06-06)


### Fixed

* **adopters:** add ICPSitePhotos and daiwa-ops-app to resolve drift ([#67](https://github.com/daiwajuki/ci-templates/issues/67)) ([04a9748](https://github.com/daiwajuki/ci-templates/commit/04a9748e04aba35caffc088edd0dc5104e521945))

## [0.16.0](https://github.com/daiwajuki/ci-templates/compare/v0.15.0...v0.16.0) (2026-06-06)


### Added

* **secret-scan:** add license-free gitleaks reusable workflow ([#65](https://github.com/daiwajuki/ci-templates/issues/65)) ([ea90523](https://github.com/daiwajuki/ci-templates/commit/ea90523c1794450ef01f9e05c7f8b33f416ceaf8))

## [0.15.0](https://github.com/daiwajuki/ci-templates/compare/v0.14.1...v0.15.0) (2026-05-30)


### Added

* **deploy-next:** add cloudsql-instances input for Cloud SQL unix socket ([#62](https://github.com/daiwajuki/ci-templates/issues/62)) ([b220c0f](https://github.com/daiwajuki/ci-templates/commit/b220c0f644c71b00bf3d8b241b9de91b5cc26f4a))

## [0.14.1](https://github.com/daiwajuki/ci-templates/compare/v0.14.0...v0.14.1) (2026-05-30)


### Fixed

* **audit-ci-drift:** resolve repo name from git origin instead of directory name ([#60](https://github.com/daiwajuki/ci-templates/issues/60)) ([2479d47](https://github.com/daiwajuki/ci-templates/commit/2479d470f1ad8fd880d1142a2ae409d4a9abc6cf))

## [0.14.0](https://github.com/daiwajuki/ci-templates/compare/v0.13.0...v0.14.0) (2026-05-30)


### Added

* **adopters:** daiwajuki/daiwajuki-auth を notify 対象に追加 ([#58](https://github.com/daiwajuki/ci-templates/issues/58)) ([55fe5b6](https://github.com/daiwajuki/ci-templates/commit/55fe5b6c1da7a9a9f13fc76c97b75d27d297dbe6))

## [0.13.0](https://github.com/daiwajuki/ci-templates/compare/v0.12.0...v0.13.0) (2026-05-28)


### Added

* **actions:** add mint-app-token composite action (Phase 2 step 1/2) ([#55](https://github.com/daiwajuki/ci-templates/issues/55)) ([f7867f0](https://github.com/daiwajuki/ci-templates/commit/f7867f0e74e1c50149611c39b433274c83446431))

## [0.12.0](https://github.com/daiwajuki/ci-templates/compare/v0.11.0...v0.12.0) (2026-05-28)


### Added

* **workflows:** ADOPTER_NOTIFY_TOKEN を GitHub App credentials へ移行 (F-4) ([#52](https://github.com/daiwajuki/ci-templates/issues/52)) ([2421b56](https://github.com/daiwajuki/ci-templates/commit/2421b56c0c2a010b3c90d1c4fd2e0f5923267b41))

## [0.11.0](https://github.com/daiwajuki/ci-templates/compare/v0.10.1...v0.11.0) (2026-05-28)


### Added

* **next:** support App credentials for colocate-repo checkout ([#47](https://github.com/daiwajuki/ci-templates/issues/47)) ([c1cf360](https://github.com/daiwajuki/ci-templates/commit/c1cf360bcdcbdc443ab5a880f34e81b1031f62c9))

## [0.10.1](https://github.com/daiwajuki/ci-templates/compare/v0.10.0...v0.10.1) (2026-05-27)


### Fixed

* **secrets:** バグチェックで検出した 4 件を修正 ([#45](https://github.com/daiwajuki/ci-templates/issues/45)) ([d473f34](https://github.com/daiwajuki/ci-templates/commit/d473f3494a196070357fb5fce81b354914c479d9))

## [0.10.0](https://github.com/daiwajuki/ci-templates/compare/v0.9.3...v0.10.0) (2026-05-25)


### Added

* **scripts:** add audit-ci-drift.mjs for adopters.json drift detection ([f296f62](https://github.com/daiwajuki/ci-templates/commit/f296f623ea69396516f8bd2c9ea9267d6b49ea0c))
* **workflows:** add audit-drift.yml for weekly drift detection (F-6) ([24d9e6e](https://github.com/daiwajuki/ci-templates/commit/24d9e6e62b0c9bd25359e2d8ea0aeccdac076f81))


### Fixed

* **audit-ci-drift:** replace gh search code with repo contents enumeration ([843b0c9](https://github.com/daiwajuki/ci-templates/commit/843b0c98d94e37f23ffc5fca6d17ab08e6d8ba55))
* **audit-drift:** skip audit when ADOPTER_NOTIFY_TOKEN missing in CI ([6e9f666](https://github.com/daiwajuki/ci-templates/commit/6e9f666eb00b3deaba41dd44704490a7805abdd9))
* **deploy-next:** actually rename colocate-token to COLOCATE_TOKEN ([19743d1](https://github.com/daiwajuki/ci-templates/commit/19743d1243c77f864a12d85e78bc00fa506f418f))
* **release:** dispatch notify-adopters from release-please (was never firing) ([b96ad7f](https://github.com/daiwajuki/ci-templates/commit/b96ad7ff30a088ba5b7f99a1910140fda9f2eec1))
* **scripts:** resolve projects-meta.json from _tools/data after migration ([31745a5](https://github.com/daiwajuki/ci-templates/commit/31745a58e81ca1e11e15ca56c9373cee40137921))
* **workflows:** opt into Node.js 24 runtime ahead of 2026-06-02 deadline ([4e2d548](https://github.com/daiwajuki/ci-templates/commit/4e2d548bc638c9f59fd25f59d9c6ee9f94747611))

## [0.9.3](https://github.com/daiwajuki/ci-templates/compare/v0.9.2...v0.9.3) (2026-05-25)


### Fixed

* **deploy-next:** drop packages:read from reusable permissions ([#39](https://github.com/daiwajuki/ci-templates/issues/39)) ([912f9b3](https://github.com/daiwajuki/ci-templates/commit/912f9b302f2f28f058e974bf7b9aa2bb3f09b7b7))

## [0.9.2](https://github.com/daiwajuki/ci-templates/compare/v0.9.1...v0.9.2) (2026-05-24)


### Fixed

* **deploy:** Cloud Run smoke/route/rollback hardening + diagnostics ([#36](https://github.com/daiwajuki/ci-templates/issues/36)) ([994e2d5](https://github.com/daiwajuki/ci-templates/commit/994e2d5a3a407c8c1aa0bcd7987f1d26449cd0a8))

## [0.9.1](https://github.com/daiwajuki/ci-templates/compare/v0.9.0...v0.9.1) (2026-05-24)


### Fixed

* **deploy:** extend smoke retries, validate WIF vars, filter rollback by Ready ([#34](https://github.com/daiwajuki/ci-templates/issues/34)) ([866e866](https://github.com/daiwajuki/ci-templates/commit/866e866cbd0c6bfcdad69ae18e574f92d65bc465))

## [0.9.0](https://github.com/daiwajuki/ci-templates/compare/v0.8.0...v0.9.0) (2026-05-24)


### Added

* **workflows:** notify adopters on release (audit-ci-drift F-1) ([#29](https://github.com/daiwajuki/ci-templates/issues/29)) ([0e2d907](https://github.com/daiwajuki/ci-templates/commit/0e2d907e95faf64535cb1fecb528ebb049481577))


### Fixed

* **deploy:** only route traffic to Ready revisions ([#33](https://github.com/daiwajuki/ci-templates/issues/33)) ([ee93a94](https://github.com/daiwajuki/ci-templates/commit/ee93a94e6b4d227eb2fc7e73383faf91e343fecc))

## [0.8.0](https://github.com/daiwajuki/ci-templates/compare/v0.7.0...v0.8.0) (2026-05-23)


### Added

* **deploy-fastapi,deploy-next:** additional-build-context-repos support ([#26](https://github.com/daiwajuki/ci-templates/issues/26)) ([1f3db76](https://github.com/daiwajuki/ci-templates/commit/1f3db7674743447d4f7e20f90868aa0c680ef9c9))
* **deploy-laravel:** GitHub App credentials for cross-repo checkout ([#25](https://github.com/daiwajuki/ci-templates/issues/25)) ([4f6eac0](https://github.com/daiwajuki/ci-templates/commit/4f6eac0c6ceb2e2b571b28b7d024f5593f684d99))
* **scripts:** add deploy-secrets.mjs for 14-project secret fanout ([#27](https://github.com/daiwajuki/ci-templates/issues/27)) ([2730cd8](https://github.com/daiwajuki/ci-templates/commit/2730cd8864f88ef3146e14648cb42dfa679f1c60))
* **scripts:** add show-legacy-peer-deps-status.mjs for Wave E exit decision ([#28](https://github.com/daiwajuki/ci-templates/issues/28)) ([77b42d6](https://github.com/daiwajuki/ci-templates/commit/77b42d60bc83e212a8a0af77a02cea16fdbd6a1a))

## [0.7.0](https://github.com/daiwajuki/ci-templates/compare/v0.6.0...v0.7.0) (2026-05-23)


### Added

* **deploy-laravel:** add additional-build-context-repos for BuildKit cross-repo contexts ([#22](https://github.com/daiwajuki/ci-templates/issues/22)) ([1d992a4](https://github.com/daiwajuki/ci-templates/commit/1d992a40b9b2df1fafd3452669bb95ea01c01bf2))
* **deploy-laravel:** GitHub App credentials for cross-repo checkout token ([#24](https://github.com/daiwajuki/ci-templates/issues/24)) ([eafc028](https://github.com/daiwajuki/ci-templates/commit/eafc028d60c96fe5e486f73edc4078091f0a7802))

## [0.6.0](https://github.com/daiwajuki/ci-templates/compare/v0.5.1...v0.6.0) (2026-05-21)


### ⚠ BREAKING CHANGES

* deploy-cloudrun-next.yml の採用側 secrets ブロックで colocate-token を COLOCATE_TOKEN にリネームが必要。

### Added

* governance v3 Wave A/D/E (BREAKING: colocate-token rename) ([#20](https://github.com/daiwajuki/ci-templates/issues/20)) ([0debb27](https://github.com/daiwajuki/ci-templates/commit/0debb27c8f3032c22e37db012832d6fe60ca2aef))

## [0.5.1](https://github.com/daiwajuki/ci-templates/compare/v0.5.0...v0.5.1) (2026-05-09)


### Fixed

* **workflows:** defensive-quote $GITHUB_OUTPUT and $GITHUB_STEP_SUMMARY in run scripts ([#13](https://github.com/daiwajuki/ci-templates/issues/13)) ([409e4e5](https://github.com/daiwajuki/ci-templates/commit/409e4e5cdd8fad7fdd9a3237ff8fc381530a85d0))

## [0.5.0] - 2026-05-09

### Added

- `deploy-cloudrun-next.yml`: `GH_PACKAGES_TOKEN` secret を受け付け（#9）。image モードで `npm ci` が GitHub Packages の private パッケージ（`@daiwajuki/auth` 等）を解決する用途
- `deploy-cloudrun-next.yml`: `GH_PACKAGES_TOKEN` 未指定時に `secrets.GITHUB_TOKEN` から自動注入（#7）。呼び出し側で明示しなくても same-repo / 同一 owner の private パッケージにアクセス可能

### Fixed

- `deploy-cloudrun-next.yml`: `build-args` input description 内の `${{ }}`-like syntax を完全に剥がして reusable workflow パース失敗を回避（#8）

### Notes

- 既存呼び出し側に変更不要（追加 secret はオプショナル、`GITHUB_TOKEN` フォールバックあり）
- private パッケージ参照側（`colocate-repo` で `_design-system` を取り込み、その中で GitHub Packages の `@daiwajuki/auth` を `npm ci` するケース等）は `GH_PACKAGES_TOKEN: ${{ secrets.GH_PACKAGES_TOKEN }}` を呼び出し側に明示すると、cross-owner の private パッケージにもアクセス可能
- `@v0` floating tag は本リリースを指す

## [0.4.3] - 2026-05-09

### Fixed

- `deploy-cloudrun-next.yml`: `build-args` input description 内の `${{ }}` リテラルが reusable workflow としてパースされる問題を回避するため description をエスケープ（#6）

## [0.4.2] - 2026-05-09

### Added

- `deploy-cloudrun-next.yml`: `build-args` input を追加（#5）。Dockerfile ビルド時の `--build-arg` を改行区切りで複数渡せる（image モードのみ）

## [0.4.1] - 2026-05-09

### Fixed

- `ci-next.yml`: `colocate-token` secret を `COLOCATE_TOKEN` にリネーム。GitHub Actions の secret 名はハイフン不可（英数字とアンダースコアのみ）の仕様で、旧名は空文字に評価されて `github.token` フォールバックが効き、クロスリポジトリ private アクセスで 403 になっていた

### Breaking change（v0.2.0〜v0.4.0 の `colocate-token` 利用者向け）

呼び出し側の `secrets:` ブロックを以下のように更新する必要あり:

```yaml
# Before (v0.2.0〜v0.4.0)
secrets:
  colocate-token: ${{ secrets.DS_REPO_TOKEN }}

# After (v0.4.1+)
secrets:
  COLOCATE_TOKEN: ${{ secrets.DS_REPO_TOKEN }}
```

`@v0` floating tag は本リリースを指す。旧名のまま `colocate-repo` を private で使っていた呼び出し側は build 失敗するため、本フィックスに合わせて更新が必要。

## [0.4.0] - 2026-05-09

### Added

- `deploy-cloudrun-next.yml`: Next.js 用 Cloud Run デプロイ Reusable Workflow
  - `build-mode: source|image` 切替（Buildpacks / Dockerfile）
  - `colocate-repo` サポート（image モードで `_design-system` 等を Docker context に含める用）
  - `smoke-path` / `smoke-expected-statuses` で柔軟なスモーク（auth redirect の 302/307 許容デフォルト）
  - 失敗時 rollback、route-to-latest
- `docs/usage-deploy-next.md`: 利用ガイド

### Notes

- これで Next.js / Laravel / FastAPI の 3 スタック × CI / Deploy で **6 種の reusable workflow** が揃った
- 既存呼び出し側に変更不要

## [0.3.0] - 2026-05-09

### Added

- `ci-laravel.yml`: Laravel 用 reusable workflow（PHP setup → composer → optional pint → artisan test）
  - inputs: `php-version` / `working-directory` / `php-extensions` / `composer-args` / `run-pint` / `run-tests` / `test-args` / `env-from-example` / `cache-composer`
- `ci-fastapi.yml`: FastAPI / Python 用 reusable workflow（uv / poetry / pip 切替）
  - inputs: `python-version` / `working-directory` / `package-manager` / `install-command` / `extra-test-deps` / `test-command` / `run-tests` / `run-ruff` / `run-mypy`
- `deploy-cloudrun-laravel.yml`: Cloud Run デプロイ（`build-mode: source|image` 切替対応）
  - source モード: Buildpacks（Dockerfile 不要）/ image モード: Dockerfile + buildx
  - OIDC ID Token によるスモークテスト、追加検証パス対応、失敗時 rollback
- `deploy-cloudrun-fastapi.yml`: Cloud Run デプロイ（image 固定）
  - buildx + Artifact Registry push、多パススモーク（順次試行）、失敗時 rollback
- `docs/usage-ci-laravel.md` / `docs/usage-ci-fastapi.md` / `docs/usage-deploy-laravel.md` / `docs/usage-deploy-fastapi.md`: 各 workflow の利用ガイド

### Notes

- 既存 `ci-next.yml` 呼び出し側に変更不要
- MINOR バージョン更新のため `@v0` floating tag は本リリースを指す
- Laravel デプロイは多数派の Buildpacks 方式をデフォルト、Dockerfile 派は `build-mode: image` で同一 workflow 内分岐
- FastAPI デプロイは現状全プロジェクトが Dockerfile 必須要件（Playwright 等）のため image 固定

## [0.2.0] - 2026-05-09

### Added

- `ci-next.yml`: `build-env` 入力を追加。`.env.local` に KEY=VALUE 複数行を追記する（`build-env-file` と併用可、後追記）
- `ci-next.yml`: `colocate-repo` / `colocate-ref` / `colocate-path` 入力 + `colocate-token` secret を追加。lint / typecheck / build 前に外部リポジトリを `GITHUB_WORKSPACE` 配下の相対パスへ配置する（兄弟ディレクトリ参照を要する `_design-system` 等向け）

### Notes

- 既存呼び出し側に変更不要（追加 input・secret は全てオプショナル）
- MINOR バージョン更新のため `@v0` floating tag は本リリースを指す

## [0.1.0] - 2026-05-09

### Added

- `ci-next.yml`: Next.js 用 reusable workflow（lint / typecheck / build）
  - inputs で各ステップの on/off、working-directory、build-env-file を制御可能
  - `package.json` の `scripts` を自動検出し、存在しないスクリプトはスキップ
- `.github/actions/setup-node-volta`: Volta フィールドを尊重した Node セットアップ composite action
- `self-test.yml`: `fixtures/minimal-next` を使った ci-next.yml のスモークテスト
- `docs/usage-ci-next.md`: ci-next.yml 利用ガイド
- `docs/versioning.md`: semver 運用・git タグ戦略
