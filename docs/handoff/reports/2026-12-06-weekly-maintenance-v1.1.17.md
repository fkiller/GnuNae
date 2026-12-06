# GnuNae maintenance run

- 일시 / 하네스 / host / OS: 2026-12-06T14:00:31Z (2026-12-06 09:00 EST) / Antigravity (`gnunae-weekly-maintenance`) / macOS (`darwin-arm64`)
- 기준 origin/main SHA / 작업 HEAD SHA / branch: `814a41c218d1b4e8d49c3aecc270e4b89ef60000` -> `c52fda8bae791245b63a2859a0090d2a855b761a` / `maintenance/auto-weekly` -> `main` (tag `v1.1.17`)
- Node/npm 버전 / preflight 결과: Node `v22.23.2`, npm `10.9.8` (via nvm; system default `v20.19.6`) / `preflight.py --repo . --github` passed (Node 22 selected via nvm for build/install)
- 확인한 issue / 기존 PR / workflow run:
  - Issue [#48](https://github.com/fkiller/GnuNae/issues/48) ("Store status watch")
  - Issue [#38](https://github.com/fkiller/GnuNae/issues/38) ("Periodic maintenance watch - 2026-12-01")
  - Open Dependabot PR [#63](https://github.com/fkiller/GnuNae/pull/63), [#64](https://github.com/fkiller/GnuNae/pull/64) (deferred; see Deferred section)
  - CI workflow run [47658593634](https://github.com/fkiller/GnuNae/actions/runs/47658593634) (`main` push: Windows / macOS / Linux)
  - Docker Build workflow runs [47658594970](https://github.com/fkiller/GnuNae/actions/runs/47658594970) (tag `v1.1.17`) & [47658593809](https://github.com/fkiller/GnuNae/actions/runs/47658593809) (`main`)
  - Pages deployment run [47658592863](https://github.com/fkiller/GnuNae/actions/runs/47658592863) (`main`)
  - Release workflow run [47658594950](https://github.com/fkiller/GnuNae/actions/runs/47658594950) (tag `v1.1.17`)
  - Store Status Watch workflow run [47662136619](https://github.com/fkiller/GnuNae/actions/runs/47662136619)
- 이번 범위 / no-op 여부: Upstream `@openai/codex` `0.174.0` CLI 동기화, 모델 카탈로그(`https://developers.openai.com/codex/models`) 대조(추가/폐기 없음), Docker sandbox 패리티 빌드, GnuNae `v1.1.17` 패치 릴리즈

| 구성요소 | 이전 버전 | 목표 버전 | upstream 근거 | Native/Docker 영향 |
|---|---|---|---|---|
| `@openai/codex` | 0.172.0 | 0.174.0 | `npm view @openai/codex version` -> `0.174.0` | Native 런타임 핀 동기화 및 Dockerfile 패리티 빌드 |
| Codex 모델 카탈로그 (`src/core/codex-models.json`) | `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6-astra`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-luna` (기본 `gpt-6.2-astra`) | `gpt-6.2-astra`, `gpt-6.2-sol`, `gpt-6-astra`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-luna` (기본 `gpt-6.2-astra`, 폴백 `gpt-6-luna`) | `https://developers.openai.com/codex/models` | 추가 모델: 없음 (`none`) / 폐기(decommission) 모델: 없음 (`none`) (신규 deprecated: 없음 (`none`)) |
| GnuNae App | 1.1.16 | 1.1.17 | 주간 정기 유지보수 및 릴리즈 주기 | 앱 버전 bump, website 메타데이터(`docs/index.html`) 및 문서 동기화 |
| GHCR Docker sandbox | `1.1.16` / `latest` | `1.1.17` / `latest` | Codex `0.174.0` 패리티 | `ghcr.io/fkiller/gnunae/sandbox:1.1.17` & `latest` (`sha256:9dfde99caaec704c1539158c356a54bc53e8e87261faa3ff333fb7f7ff52e5df`) |
| Microsoft Store | 1.1.16 (`Published`) | 1.1.17 (`Certification` / `in review`) | Windows APPX 패키징 및 Partner Center 자동 제출 | Submission ID `1152921505702614648` (제출 완료·심사 대기) |
| Mac App Store (MAS) | 1.1.16 (`READY_FOR_SALE`) | 1.1.17 (`WAITING_FOR_REVIEW` / `in review`) | altool 업로드 및 App Store Connect 리뷰 제출 | Version `1.1.17` (`7c55a51f-6241-4822-960e-e40bea0f67c2`), Build `0472e3e6-b7e8-452a-8091-480e0a083fd5` (`1796565913`, `VALID`), Review Submission ID `5a75f3db-a7d7-4c8f-81b3-8dda42891674` |

## Model Catalog Changes (Added / Decommissioned)
- **추가된 모델 (Added Models)**: 없음 (None)
- **활성 목록에서 폐기/제거된 모델 (Decommissioned / Removed Active Models)**: 없음 (None)
- **신규 Deprecated 등록 모델 (Newly Deprecated Models)**: 없음 (None)
- **현재 활성 추천 모델 목록 (Active Recommended Models)**: `gpt-6.2-astra` (기본 모델), `gpt-6.2-sol`, `gpt-6-astra`, `gpt-6.1-sol`, `gpt-6.1-terra`, `gpt-6-luna` (폴백 모델)
- **누적 Deprecated/Decommissioned 모델 목록**: 없음 (None)

## Summary
- 상시 유지보수 승인 하에 `.worktrees/weekly-maintenance` (`maintenance/auto-weekly`) 격리 작업트리에서 주간 유지보수 전체 사이클을 수행했습니다.
- 업스트림 공식 모델 문서(`https://developers.openai.com/codex/models`)와 `src/core/codex-models.json`을 비교하여 **추가된 모델 없음(`none`)** 및 **폐기/deprecated 모델 없음(`none`)**을 확인했습니다.
- 업스트림 `@openai/codex` CLI 최신 버전 `0.174.0`(이전 `0.172.0`)을 감지하여 모델 파이프라인, 3개 lockfile(`package-lock.json`, `resources/package-lock.json`, `resources/codex/package-lock.json`), `src/core/runtime-manager.ts`, `scripts/install-codex.js`, `docker/Dockerfile`, 및 런타임/유지보수 문서를 동기화했습니다.
- `codex-cli 0.174.0` CLI 플래그(`codex exec --help`) 및 Docker 컨테이너 내 `codex --version`을 점검하여 기존 `exec --skip-git-repo-check --dangerously-bypass-approvals-and-sandbox -c ...` 호출 방식과 호환성 문제 없음을 확인했습니다.
- `v1.1.17` 패치 버전을 생성하고 `main` 브랜치 및 `v1.1.17` 태그를 `origin`에 푸시하여 `CI`, `Docker Build`, `pages-build-deployment`, `Release`, `Store Status Watch` 파이프라인 전체를 실행 및 완료 검증했습니다.

## What I inspected
- `.agents/skills/gnunae-weekly-maintenance/SKILL.md`, `AGENTS.md`, `docs/handoff/README.md`, `docs/handoff/CREDENTIALS.md`, `docs/handoff/START-HERE.md`, `docs/handoff/RUN-REPORT-TEMPLATE.md`, `scripts/run-weekly-maintenance.sh`, `scripts/weekly-maintenance-runner.js`, `scripts/update-openai-model-pipeline.js`
- `python3 docs/handoff/preflight.py --repo . --github`
- `gh pr list -R fkiller/GnuNae`, `gh issue view 38`, `gh issue view 48`
- `npm view @openai/codex version` (`0.174.0`), `npm run update:codex-models`, `npm outdated --json`, `./node_modules/.bin/codex exec --help`, `src/electron/main.ts`
- GitHub Actions logs for `47658593634`, `47658594970`, `47658593809`, `47658592863`, `47658594950` (`build-mas`, `build-msstore`, `release`), `47662136619`, and `docker buildx imagetools inspect`

## Files changed
- `package.json`, `package-lock.json` (`version` `1.1.16` -> `1.1.17`, `@openai/codex` `0.172.0` -> `0.174.0`)
- `resources/package.json`, `resources/package-lock.json` (`@openai/codex` `0.172.0` -> `0.174.0`)
- `resources/codex/package.json`, `resources/codex/package-lock.json` (`@openai/codex` `0.172.0` -> `0.174.0`)
- `src/core/runtime-manager.ts`, `scripts/install-codex.js`, `docker/Dockerfile` (`@openai/codex` `0.172.0` -> `0.174.0`)
- `README.md`, `docs/codex-model-runtime.md`, `docs/PERIODIC_MAINTENANCE.md`, `docs/handoff/README.md`, `docs/index.html`
- `docs/handoff/reports/2026-12-06-weekly-maintenance-v1.1.17.md`

## Verification

| 명령 또는 수동 검사 | PASS / FAIL / NOT RUN | HEAD SHA / run 링크 / 이유 |
|---|---|---|
| `npm ci` | PASS | `c52fda8` (Node `v22.23.2` 환경 패키지 정렬) |
| `npm run check:codex-models` | PASS | `c52fda8` (기본 모델 `gpt-6.2-astra`, 추가: 없음, 폐기: 없음) |
| `npm run check:openai-model-pipeline -- --codex-version=0.174.0` | PASS | `c52fda8` (Native/Docker `@openai/codex@0.174.0` 핀 정합성 확인) |
| `npm run check:codex-models-source` | PASS | `c52fda8` (`https://developers.openai.com/codex/models` 대조: `added=none, decommissioned=none`) |
| `npm run build` | PASS | `c52fda8` (`tsc` + `vite build` + `build-ui.js`) |
| Docker build (`npm run build:docker` + container `codex --version`) | PASS | `c52fda8` (`ghcr.io/fkiller/gnunae/sandbox:latest` 로컬 빌드 및 `codex-cli 0.174.0` / Node `v24.14.1` 실행 확인) |
| CI Windows / macOS / Linux (`ci.yml`) | PASS | [Run 47658593634](https://github.com/fkiller/GnuNae/actions/runs/47658593634) (`c52fda8`) |
| Docker Build GHCR (`docker.yml`) | PASS | [Run 47658594970](https://github.com/fkiller/GnuNae/actions/runs/47658594970) (`v1.1.17` -> `1.1.17`, `latest`) & [Run 47658593809](https://github.com/fkiller/GnuNae/actions/runs/47658593809) (`main`) |
| Release pipeline (`release.yml`) | PASS | [Run 47658594950](https://github.com/fkiller/GnuNae/actions/runs/47658594950) (모든 5개 job 통과) |
| Store Status Watch (`store-status-watch.yml`) | PASS | [Run 47662136619](https://github.com/fkiller/GnuNae/actions/runs/47662136619) -> Issue [#48](https://github.com/fkiller/GnuNae/issues/48) `1.1.17` 갱신 |
| Native / Virtual 실제 prompt·browser automation | NOT RUN | 비대화형 유지보수 세션 — GUI 로그인 및 E2E 프롬프트 실행 미수행 |

별도 `npm test`/lint 스크립트는 현재 저장소에 구성되어 있지 않습니다.

## Release and store results

| 배포 채널 | 버전 / 빌드 / ID | 상태 | run URL / 세부 정보 |
|---|---|---|---|
| GitHub Release | 태그: `v1.1.17` | Published | [Release v1.1.17](https://github.com/fkiller/GnuNae/releases/tag/v1.1.17) (6개 에셋: `GnuNae-linux-amd64.deb`, `GnuNae-linux-x86_64.AppImage`, `GnuNae-mac-arm64.dmg`, `GnuNae-mac-arm64.zip`, `GnuNae-mac-x64.dmg`, `GnuNae-mac-x64.zip`) |
| GHCR Docker Image | `sandbox:1.1.17`, `latest` | Published | [Run 47658594970](https://github.com/fkiller/GnuNae/actions/runs/47658594970) / `sha256:9dfde99caaec704c1539158c356a54bc53e8e87261faa3ff333fb7f7ff52e5df` (`linux/amd64` manifest `sha256:40ed7e8c873be2c164ebab91e7a3e1c2037aaa859aac691b15a3bc3bcbb778d7`) |
| Mac App Store (MAS) | App Store version: `1.1.17` (`7c55a51f-6241-4822-960e-e40bea0f67c2`), Build: `0472e3e6-b7e8-452a-8091-480e0a083fd5` (`1796565913`, `VALID`) | 제출 완료·심사 대기 (`WAITING_FOR_REVIEW` / `in review`) | [Job 146110692262](https://github.com/fkiller/GnuNae/actions/runs/47658594950/job/146110692262), `releaseType=AFTER_APPROVAL`, Review Submission ID `5a75f3db-a7d7-4c8f-81b3-8dda42891674` |
| Microsoft Store | APPX version: `1.1.17.0` (`GnuNae-win-x64.appx`, 444.4 MB), Submission ID: `1152921505702614648` | 제출 완료·심사 대기 (`Certification` / `in review`) | [Job 146110691939](https://github.com/fkiller/GnuNae/actions/runs/47658594950/job/146110691939), Partner Center 인증 노트 갱신 및 `PendingUpload` 검증 완료 |

## Native and Docker impact
- Native 모드: `package.json`, `resources/package.json`, `resources/codex/package.json`, `src/core/runtime-manager.ts`, `scripts/install-codex.js`가 `@openai/codex@0.174.0`으로 동기화되었으며, 활성 모델 카탈로그(`gpt-6.2-astra` 기본, `gpt-6-luna` 폴백)는 변경 없이 유지되었습니다.
- Docker Virtual 모드: `docker/Dockerfile`이 `@openai/codex@0.174.0`으로 갱신되었고, 로컬 Docker 빌드(`codex-cli 0.174.0` 검증) 및 GHCR(`1.1.17`, `latest`) 발행까지 완료되었습니다.

## Stale docs or conflicts found
- `README.md`, `docs/codex-model-runtime.md`, `docs/PERIODIC_MAINTENANCE.md`, `docs/handoff/README.md`, `docs/index.html`을 `v1.1.17` / `@openai/codex@0.174.0` 기준으로 동기화했습니다.
- `build-msstore`에서 Partner Center가 `"GNUNae - AI Browser"` 타이틀을 예약된 이름(`GnuNae`) 불일치로 HTTP 400 거부하여 `scripts/msstore-certification.js`가 기존 예약 타이틀로 자동 폴백 후 정상 제출되었습니다.

## Manual confirmation needed
- 실제 Electron 앱에서 OpenAI 로그인 후 Native 모드 및 Docker Virtual 모드의 `@openai/codex@0.174.0` 프롬프트/Playwright MCP 브라우저 자동화 동작 확인.
- Windows Store 및 Mac App Store `1.1.17` 심사 통과 여부(Issue [#48](https://github.com/fkiller/GnuNae/issues/48) 및 Partner Center / App Store Connect 확인).

## Deferred / Unfinished updates
- 보류/미반영 항목 및 구체적 사유:
  - Dependabot PR [#63](https://github.com/fkiller/GnuNae/pull/63) (`@playwright/mcp` `0.0.70` -> `0.0.86`, `playwright` `1.59.1` -> `1.65.2`, `uuid` `13.0.0` -> `14.0.3` 등): Playwright/MCP 업데이트는 `docker/Dockerfile` 베이스 이미지, `resources/codex/package.json`, `runtime-manager.ts`, `install-codex.js`의 Native/Docker 패리티 수정 및 `uuid` v14 ESM 호환 검증이 함께 필요하므로 이번 정기 Codex 릴리즈와 분리하여 보류했습니다.
  - Dependabot PR [#64](https://github.com/fkiller/GnuNae/pull/64) (`electron` `39.5.1` -> `45.6.1`, `typescript` `5.9.3` -> `7.0.2`, `vite` `7.3.1` -> `8.4.1` 등 major 업그레이드): 주요 프레임워크/빌드 도구 메이저 버전 변경이므로 별도 PR에서 회귀 검증 후 진행하도록 보류했습니다.
  - Issue [#38](https://github.com/fkiller/GnuNae/issues/38)의 GitHub Actions (`actions/checkout` v7 등) 및 Node 22.23.5 / 26 LTS 검토 역시 별도 범위로 보류했습니다.

## Summary & Next steps
- commit SHA / tag: `c52fda8bae791245b63a2859a0090d2a855b761a` / `v1.1.17`
- credential 상태: GitHub Actions Secrets (`APPLE_*`, `ASC_*`, `MSSTORE_*`, `GITHUB_TOKEN`) 정상 동작 확인. 비밀값 비노출 준수.
- store-status-watch 추적 계획: 6시간 주기로 `store-status-watch.yml`이 실행되어 Issue [#48](https://github.com/fkiller/GnuNae/issues/48)에서 `1.1.17` 심사 완료 여부를 자동 추적합니다.
