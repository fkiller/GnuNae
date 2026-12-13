# GnuNae maintenance run

- 일시 / 하네스 / host / OS: 2026-12-13T14:00:31Z (2026-12-13 09:00 EST) / Antigravity (`gnunae-weekly-maintenance`) / macOS (`darwin-arm64`)
- 기준 origin/main SHA / 작업 HEAD SHA / branch: `36ed21833b33d0ab8b9b64feda1ca07167ad01cd` -> `bf29be2fea708397f71ed99e033726780e07c4e0` / `maintenance/auto-weekly` -> `main` (tag `v1.1.18`)
- Node/npm 버전 / preflight 결과: Node `v22.23.2`, npm `10.9.8` (via nvm; system default `v20.19.6`) / `preflight.py --repo . --github` passed (Node 22 selected via nvm for build/install)
- 확인한 issue / 기존 PR / workflow run:
  - Issue [#48](https://github.com/fkiller/GnuNae/issues/48) ("Store status watch")
  - Issue [#38](https://github.com/fkiller/GnuNae/issues/38) ("Periodic maintenance watch - 2026-12-08")
  - Open Dependabot PR [#63](https://github.com/fkiller/GnuNae/pull/63), [#64](https://github.com/fkiller/GnuNae/pull/64) (deferred; see Deferred section)
  - CI workflow run [49119000978](https://github.com/fkiller/GnuNae/actions/runs/49119000978) (`main` push: Windows / macOS / Linux)
  - Docker Build workflow runs [49119003558](https://github.com/fkiller/GnuNae/actions/runs/49119003558) (tag `v1.1.18`) & [49119000936](https://github.com/fkiller/GnuNae/actions/runs/49119000936) (`main`)
  - Pages deployment run [49118999354](https://github.com/fkiller/GnuNae/actions/runs/49118999354) (`main`)
  - Release workflow run [49119003579](https://github.com/fkiller/GnuNae/actions/runs/49119003579) (tag `v1.1.18`; `build-mas`, `build-msstore`, `build (linux)` success; `build (mac)` failed on Apple notarization HTTP 401, `release` skipped)
  - Store Status Watch workflow run [49122113254](https://github.com/fkiller/GnuNae/actions/runs/49122113254)
- 이번 범위 / no-op 여부: Upstream `@openai/codex` `0.177.4` CLI 동기화, 모델 카탈로그(`https://developers.openai.com/codex/models`) 대조(신규 모델 `gpt-6.3-astra` 추가 및 기본 모델 승격, 폐기/decommission 모델 없음), Docker sandbox 패리티 빌드, GnuNae `v1.1.18` 패치 릴리즈

| 구성요소 | 이전 버전 | 목표 버전 | upstream 근거 | Native/Docker 영향 |
|---|---|---|---|---|
| `@openai/codex` | 0.174.0 | 0.177.4 | `npm view @openai/codex version` -> `0.177.4` | Native 런타임 핀 동기화 및 Dockerfile 패리티 빌드 |
| Codex 모델 카탈로그 (`src/core/codex-models.json`) | `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6-astra`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-luna` (기본 `gpt-6.2-astra`) | `gpt-6.3-astra`, `gpt-6.2-sol`, `gpt-6.2-astra`, `gpt-6-astra`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-luna` (기본 `gpt-6.3-astra`, 폴백 `gpt-6-luna`) | `https://developers.openai.com/codex/models` | 추가 모델: `gpt-6.3-astra` / 폐기(decommission) 모델: 없음 (`none`) (신규 deprecated: 없음 (`none`)) |
| GnuNae App | 1.1.17 | 1.1.18 | 주간 정기 유지보수 및 릴리즈 주기 | 앱 버전 bump, website 메타데이터(`docs/index.html`) 및 문서 동기화 |
| GHCR Docker sandbox | `1.1.17` / `latest` | `1.1.18` / `latest` | Codex `0.177.4` 패리티 | `ghcr.io/fkiller/gnunae/sandbox:1.1.18` & `latest` (`sha256:91d49ebfc827a1737f6aa6fca8d36b40f6b36d5714513f65139da3668b514958`) |
| Microsoft Store | 1.1.17 (`Published`) | 1.1.18 (`in review`) | Windows APPX 패키징 및 Partner Center 자동 제출 | Submission ID `1152921505702695220` (제출 완료·심사 대기) |
| Mac App Store (MAS) | 1.1.17 (`READY_FOR_SALE`) | 1.1.18 (`WAITING_FOR_REVIEW` / `in review`) | altool 업로드 및 App Store Connect 리뷰 제출 | Version `1.1.18` (`239b967f-c981-4385-aac3-c355dc328dd6`), Build `c7a48fe6-2f07-49e0-8f01-29caad6aa8d7` (`1797170654`, `VALID`), Review Submission ID `75ab23e2-8ea0-40a3-a5ee-deda801190a2` |

## Model Catalog Changes (Added / Decommissioned)
- **추가된 모델 (Added Models)**: `gpt-6.3-astra` (`GPT-6.3-Astra` — 기본 모델(`defaultModel`)도 `gpt-6.2-astra`에서 `gpt-6.3-astra`로 변경됨)
- **활성 목록에서 폐기/제거된 모델 (Decommissioned / Removed Active Models)**: 없음 (None)
- **신규 Deprecated 등록 모델 (Newly Deprecated Models)**: 없음 (None)
- **현재 활성 추천 모델 목록 (Active Recommended Models)**: `gpt-6.3-astra` (기본 모델), `gpt-6.2-sol`, `gpt-6.2-astra`, `gpt-6-astra`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-luna` (폴백 모델)
- **누적 Deprecated/Decommissioned 모델 목록**: 없음 (None)

## Summary
- 상시 유지보수 승인 하에 `.worktrees/weekly-maintenance` (`maintenance/auto-weekly`) 격리 작업트리에서 주간 유지보수 전체 사이클을 수행했습니다.
- 업스트림 공식 모델 문서(`https://developers.openai.com/codex/models`)와 `src/core/codex-models.json`을 비교하여 **추가된 모델 `gpt-6.3-astra` (`GPT-6.3-Astra`)**를 반영하고 기본 모델(`defaultModel` 및 `src/core/settings.ts`, `scripts/msstore-certification.js`, `docs/certification-notes.html`)을 `gpt-6.3-astra`로 승격했으며, **폐기/decommission 모델 없음(`none`)** 및 **신규 deprecated 모델 없음(`none`)**을 확인했습니다.
- 업스트림 `@openai/codex` CLI 최신 버전 `0.177.4`(이전 `0.174.0`)을 감지하여 모델 파이프라인, 3개 lockfile(`package-lock.json`, `resources/package-lock.json`, `resources/codex/package-lock.json`), `src/core/runtime-manager.ts`, `scripts/install-codex.js`, `docker/Dockerfile`, 및 런타임/유지보수 문서를 동기화했습니다.
- `codex-cli 0.177.4` CLI 플래그(`codex exec --help`) 및 Docker 컨테이너 내 `codex --version`을 점검하여 기존 `exec --skip-git-repo-check --dangerously-bypass-approvals-and-sandbox -c ...` 호출 방식이 유지됨을 확인했습니다(`-c`는 deprecated 표시가 있으나 계속 지원됨).
- `v1.1.18` 패치 버전을 생성하고 `main` 브랜치 및 `v1.1.18` 태그를 `origin`에 푸시하여 `CI`, `Docker Build`, `pages-build-deployment`, `Release`, `Store Status Watch`를 실행했습니다.
- `CI`, `Docker Build` (GHCR `1.1.18` & `latest`), `pages-build-deployment`, `build-mas`, `build-msstore`, `build (ubuntu-latest, linux)`, `Store Status Watch`는 성공했으나, `build (macos-latest, mac)`가 `notarytool` 인증 단계에서 `HTTP status code: 401. Invalid credentials`로 실패하여 `release` job(GitHub Release `v1.1.18` 생성)이 건너뛰어졌습니다.

## What I inspected
- `.agents/skills/gnunae-weekly-maintenance/SKILL.md`, `AGENTS.md`, `docs/handoff/README.md`, `docs/handoff/CREDENTIALS.md`, `docs/handoff/START-HERE.md`, `docs/handoff/RUN-REPORT-TEMPLATE.md`, `scripts/run-weekly-maintenance.sh`, `scripts/weekly-maintenance-runner.js`, `scripts/update-openai-model-pipeline.js`, `scripts/update-codex-models.js`, `scripts/check-codex-models.js`
- `python3 docs/handoff/preflight.py --repo . --github`
- `gh pr list -R fkiller/GnuNae`, `gh issue view 38`, `gh issue view 48`
- `npm view @openai/codex version` (`0.177.4`), `npm view @playwright/mcp version` (`0.0.87`), `npm view playwright version` (`1.66.0`)
- `npm run update:codex-models`, `./node_modules/.bin/codex exec --help`, `src/core/settings.ts`, `src/ui/constants/codex.ts`, `docker/api-server.ts`, `docker/Dockerfile`
- GitHub Actions logs for `49119000978` (`CI`), `49119003558` & `49119000936` (`Docker Build`), `49118999354` (`pages-build-deployment`), `49119003579` (`Release`: `build-mas`, `build-msstore`, `build (mac)`, `build (linux)`), `49122113254` (`Store Status Watch`), and `docker buildx imagetools inspect ghcr.io/fkiller/gnunae/sandbox:1.1.18`

## Files changed
- `src/core/codex-models.json` (Added: `gpt-6.3-astra`, `defaultModel` `gpt-6.2-astra` -> `gpt-6.3-astra`, `updatedAt` `2026-12-13`, Decommissioned: `none`)
- `src/core/settings.ts`, `scripts/msstore-certification.js`, `docs/certification-notes.html` (default model `gpt-6.2-astra` -> `gpt-6.3-astra`)
- `package.json`, `package-lock.json` (`version` `1.1.17` -> `1.1.18`, `@openai/codex` `0.174.0` -> `0.177.4`)
- `resources/package.json`, `resources/package-lock.json` (`@openai/codex` `0.174.0` -> `0.177.4`)
- `resources/codex/package.json`, `resources/codex/package-lock.json` (`@openai/codex` `0.174.0` -> `0.177.4`)
- `src/core/runtime-manager.ts`, `scripts/install-codex.js`, `docker/Dockerfile` (`@openai/codex` `0.174.0` -> `0.177.4`)
- `README.md`, `docs/codex-model-runtime.md`, `docs/PERIODIC_MAINTENANCE.md`, `docs/handoff/README.md`, `docs/index.html`
- `docs/handoff/reports/2026-12-13-weekly-maintenance-v1.1.18.md`

## Verification

| 명령 또는 수동 검사 | PASS / FAIL / NOT RUN | HEAD SHA / run 링크 / 이유 |
|---|---|---|
| `npm ci` | PASS | `bf29be2` (Node `v22.23.2` 환경 패키지 정렬) |
| `npm run check:codex-models` | PASS | `bf29be2` (기본 모델 `gpt-6.3-astra`, 추가: `gpt-6.3-astra`, 폐기: 없음) |
| `npm run check:openai-model-pipeline -- --codex-version=0.177.4` | PASS | `bf29be2` (Native/Docker `@openai/codex@0.177.4` 핀 정합성 확인) |
| `npm run check:codex-models-source` | PASS | `bf29be2` (`https://developers.openai.com/codex/models` 대조 통과) |
| `npm run build` | PASS | `bf29be2` (`tsc` + `vite build` + `build-ui.js`) |
| Docker build (`npm run build:docker` + container `codex --version` / `node -v`) | PASS | `bf29be2` (`ghcr.io/fkiller/gnunae/sandbox:latest` 로컬 빌드 및 `codex-cli 0.177.4` / Node `v24.14.1` 실행 확인) |
| CI Windows / macOS / Linux (`ci.yml`) | PASS | [Run 49119000978](https://github.com/fkiller/GnuNae/actions/runs/49119000978) (`bf29be2`) |
| Docker Build GHCR (`docker.yml`) | PASS | [Run 49119003558](https://github.com/fkiller/GnuNae/actions/runs/49119003558) (`v1.1.18` -> `1.1.18`, `latest`) & [Run 49119000936](https://github.com/fkiller/GnuNae/actions/runs/49119000936) (`main`) |
| Pages deployment (`pages-build-deployment`) | PASS | [Run 49118999354](https://github.com/fkiller/GnuNae/actions/runs/49118999354) (`bf29be2`) |
| Release pipeline (`release.yml`) | PARTIAL FAIL | [Run 49119003579](https://github.com/fkiller/GnuNae/actions/runs/49119003579) (`build-mas`, `build-msstore`, `build (linux)` PASS; `build (mac)` FAIL at `Package macOS ARM64 (DMG + ZIP)` due to `notarytool` HTTP 401; `release` skipped) |
| Store Status Watch (`store-status-watch.yml`) | PASS | [Run 49122113254](https://github.com/fkiller/GnuNae/actions/runs/49122113254) -> Issue [#48](https://github.com/fkiller/GnuNae/issues/48) `1.1.18` 갱신 |
| Native / Virtual 실제 prompt·browser automation | NOT RUN | 비대화형 유지보수 세션 — GUI 로그인 및 E2E 프롬프트 실행 미수행 |

별도 `npm test`/lint 스크립트는 현재 저장소에 구성되어 있지 않습니다.

## Release and store results

| 배포 채널 | 버전 / 빌드 / ID | 상태 | run URL / 세부 정보 |
|---|---|---|---|
| GitHub Release | 태그: `v1.1.18` | 미생성 (`release` job skipped) | [Run 49119003579](https://github.com/fkiller/GnuNae/actions/runs/49119003579) — `build (ubuntu-latest, linux)` (`release-linux` artifact) 성공했으나 `build (macos-latest, mac)`가 Apple `notarytool` HTTP 401로 실패하여 `release` job 건너뜀 |
| GHCR Docker Image | `sandbox:1.1.18`, `latest` | Published | [Run 49119003558](https://github.com/fkiller/GnuNae/actions/runs/49119003558) / `sha256:91d49ebfc827a1737f6aa6fca8d36b40f6b36d5714513f65139da3668b514958` (`linux/amd64` manifest `sha256:ba7e129ac5283053836f030e6d083b4cd011bac80e65c5f8eb8fd448d53e36cb`) |
| Mac App Store (MAS) | App Store version: `1.1.18` (`239b967f-c981-4385-aac3-c355dc328dd6`), Build: `c7a48fe6-2f07-49e0-8f01-29caad6aa8d7` (`1797170654`, `VALID`) | 제출 완료·심사 대기 (`WAITING_FOR_REVIEW` / `in review`) | [Job 151095746944](https://github.com/fkiller/GnuNae/actions/runs/49119003579/job/151095746944), `releaseType=AFTER_APPROVAL`, Review Submission ID `75ab23e2-8ea0-40a3-a5ee-deda801190a2` |
| Microsoft Store | APPX version: `1.1.18.0` (`GnuNae-win-x64.appx`, 448.1 MB), Submission ID: `1152921505702695220` | 제출 완료·심사 대기 (`in review`) | [Job 151095747111](https://github.com/fkiller/GnuNae/actions/runs/49119003579/job/151095747111), Partner Center 인증 노트 갱신 및 `PendingUpload` 검증 완료 |

## Native and Docker impact
- Native 모드: `package.json`, `resources/package.json`, `resources/codex/package.json`, `src/core/runtime-manager.ts`, `scripts/install-codex.js`가 `@openai/codex@0.177.4`로 동기화되었으며, `src/core/codex-models.json` 및 `src/core/settings.ts` 기본 모델이 `gpt-6.3-astra`로 업데이트되었습니다(폴백 `gpt-6-luna`).
- Docker Virtual 모드: `docker/Dockerfile`이 `@openai/codex@0.177.4`로 갱신되었고, 로컬 Docker 빌드(`codex-cli 0.177.4` 검증) 및 GHCR(`1.1.18`, `latest`) 발행까지 완료되었습니다.

## Stale docs or conflicts found
- `README.md`, `docs/codex-model-runtime.md`, `docs/PERIODIC_MAINTENANCE.md`, `docs/handoff/README.md`, `docs/index.html`, `docs/certification-notes.html`을 `v1.1.18` / `@openai/codex@0.177.4` / 기본 모델 `gpt-6.3-astra` 기준으로 동기화했습니다.

## Manual confirmation needed
- **GitHub Actions Secret `APPLE_APP_SPECIFIC_PASSWORD` (및 `APPLE_ID` 확인) 갱신 필요**: `release.yml`의 `build (macos-latest, mac)` job([151095747178](https://github.com/fkiller/GnuNae/actions/runs/49119003579/job/151095747178))이 `Package macOS ARM64 (DMG + ZIP)` 중 `notarytool`에서 `HTTP status code: 401. Invalid credentials`로 실패했습니다. 소유자가 `appleid.apple.com`에서 앱 암호(App-Specific Password)를 재발급하여 GitHub repository secret `APPLE_APP_SPECIFIC_PASSWORD` (및 로컬 `.env.local` 필요 시)에 반영한 뒤, `v1.1.18` 태그 기준으로 실패한 `release.yml` job을 재실행(`gh run rerun 49119003579 --failed`)하거나 `release_mode=full`로 수동 실행해야 macOS DMG/ZIP 및 GitHub Release `v1.1.18`이 발행됩니다.
- 실제 Electron 앱에서 OpenAI 로그인 후 Native 모드 및 Docker Virtual 모드의 `@openai/codex@0.177.4` + `gpt-6.3-astra` 프롬프트/Playwright MCP 브라우저 자동화 동작 확인.
- Windows Store 및 Mac App Store `1.1.18` 심사 통과 여부(Issue [#48](https://github.com/fkiller/GnuNae/issues/48) 및 Partner Center / App Store Connect 확인).

## Deferred / Unfinished updates
- 보류/미반영 항목 및 구체적 사유:
  - **GitHub Release `v1.1.18` (macOS DMG/ZIP & Linux AppImage/DEB)**: `APPLE_APP_SPECIFIC_PASSWORD` 401 credential 오류로 인해 `build (mac)` 실패 및 `release` job 건너뜀(소유자 secret 갱신 후 `gh run rerun 49119003579 --failed` 필요).
  - Dependabot PR [#63](https://github.com/fkiller/GnuNae/pull/63) (`@playwright/mcp` `0.0.70` -> `0.0.86`, upstream `0.0.87`; `playwright` `1.59.1` -> `1.65.2`, upstream `1.66.0`; `uuid` `13.0.0` -> `14.0.3` 등): Playwright/MCP 업데이트는 `docker/Dockerfile` 베이스 이미지, `resources/codex/package.json`, `runtime-manager.ts`, `install-codex.js`의 Native/Docker 패리티 수정 및 `uuid` v14 호환 검증이 함께 필요하므로 이번 정기 Codex 릴리즈와 분리하여 보류했습니다.
  - Dependabot PR [#64](https://github.com/fkiller/GnuNae/pull/64) (`electron` `39.5.1` -> `45.6.1`, `typescript` `5.9.3` -> `7.0.2`, `vite` `7.3.1` -> `8.4.1` 등 major 업그레이드): 주요 프레임워크/빌드 도구 메이저 버전 변경이므로 별도 PR에서 회귀 검증 후 진행하도록 보류했습니다.
  - Issue [#38](https://github.com/fkiller/GnuNae/issues/38)의 GitHub Actions (`actions/checkout` v7 등) 및 Node 22.23.5 / 26 LTS 검토 역시 별도 범위로 보류했습니다.

## Summary & Next steps
- commit SHA / tag: `bf29be2fea708397f71ed99e033726780e07c4e0` / `v1.1.18`
- credential 상태: `ASC_*`, `MSSTORE_*`, `APPLE_DEVELOPER_ID_APPLICATION_P12`, `APPLE_CERTIFICATE_*`, `APPLE_PROVISIONING_PROFILE`, `GPG_PRIVATE_KEY`, `GITHUB_TOKEN` 정상 동작. `APPLE_APP_SPECIFIC_PASSWORD` (`APPLE_ID`와 조합)는 Apple `notarytool` HTTP 401 반환으로 소유자 갱신 필요. 비밀값 비노출 준수.
- store-status-watch 추적 계획: 6시간 주기로 `store-status-watch.yml`이 실행되어 Issue [#48](https://github.com/fkiller/GnuNae/issues/48)에서 `1.1.18` 심사 완료 여부를 자동 추적합니다.
