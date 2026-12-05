---
# Talabatk Delivery — Project State
Last updated: 2026-12-05.
Read this file first in a new session, then verify the live main SHA before doing work.

## Status labels
- [VERIFIED] Confirmed from GitHub repository data, workflow files, commits, Actions checks/logs, or artifact metadata.
- [REPORTED] Supplied by the owner or not independently verified on the live device/service. Keep this label until direct evidence is available.

## Repository and app
- [VERIFIED] Repository: abdallah5555/Talabatk-delivery. Do not use Talbak-delivery.
- [VERIFIED] Default branch: main.
- [VERIFIED] main SHA before this follow-up documentation-only commit: eaa3f4840e9db6402806e6b5235219101c397bc8.
- Stack: Expo SDK 57, React Native 0.86.3, TypeScript, Expo Router, Supabase, TanStack Query, MapLibre/OSM, Arabic/RTL.
- Slug: talabatk-delicery. Android package: com.talabatk.delivery. Expo project id: 1a617642-b1c4-4a68-8fa5-98c0ad3c7911.
- App version 0.1.9, versionCode 15, runtimePolicy appVersion. Do not change app.json, appVersion, versionCode, or runtimeVersion without explicit owner approval.
- Supabase project ref: vriwhtuxagnbfxybjviz (eu-north-1). Never expose service-role keys in client code.
- Owner constraints: no paid services, no paid maps, no SMS OTP, no payment gateway for now. Preserve existing features.

## Merged safety and documentation PRs
- [VERIFIED] PR #6 "ci: make production OTA manual-only" was merged on 2026-12-05.
  - PR: https://github.com/abdallah5555/Talabatk-delivery/pull/6
  - Merge commit: 22c37dacf07bffec798c02d898ba33ec3d78d941.
  - .github/workflows/ota-production.yml on main now has workflow_dispatch as its only trigger. workflow_run was removed.
  - Manual publish retains doctor, lint, typecheck, tests, web export, and EXPO_TOKEN presence check.
  - PR #6 CI, including Playwright E2E, completed successfully.
- [VERIFIED] PR #4 "docs: update project state" was merged on 2026-12-05.
  - PR: https://github.com/abdallah5555/Talabatk-delivery/pull/4
  - Merge commit: eaa3f4840e9db6402806e6b5235219101c397bc8.
- [VERIFIED] No production OTA was started by either merge. GitHub Actions runs after the merges showed no ota-production run; the dependent Android APK/web workflows were skipped for those commits.
- [VERIFIED] Last recorded main SHA before this follow-up documentation-only commit was eaa3f4840e9db6402806e6b5235219101c397bc8. Re-check live main on the next session.

## Production OTA rollback — 2026-11-28
- [VERIFIED] Guarded rollback workflow run #16 / run ID 46175299041 completed successfully:
  https://github.com/abdallah5555/Talabatk-delivery/actions/runs/46175299041
- [VERIFIED] Rolled-back production Android update:
  - Group: 3a8b3427-eb2e-477f-ab4e-192eae10359b
  - Android update ID: 01a2109b-a70c-791d-acd2-42575182c92a
  - Branch: production; runtimeVersion 0.1.9.
- [VERIFIED] Immediately previous production Android update:
  - Group: 75e23f09-5b96-4b00-989b-235a43049e44
  - Android update ID: 01a0ac1c-bed7-7f97-a738-785263d1e102
  - Branch: production; runtimeVersion 0.1.9.
- [VERIFIED] Rollback operation created Android update ID 01a22363-9d60-7f29-92c7-f8d10cee576e at 2026-11-28T18:21:00Z.
- [VERIFIED] Post-rollback EAS listing recorded production group e26a9cef-de47-4cd4-881f-ee649d639c8b, runtimeVersion 0.1.9, with the rollback message.
- [REPORTED] The production channel was not re-read directly from EAS after the PRs were merged. No OTA publish was initiated by this session.

## Android APK and real-device test
- [VERIFIED] android-apk run #379 succeeded for main SHA 843d5fa46e607dba1f8c7d7dbccce0dcc137cf1f:
  https://github.com/abdallah5555/Talabatk-delivery/actions/runs/45535510002
- [VERIFIED] Artifact: talabatk-android-release-apk, artifact ID 14986209802.
  - Artifact page: https://github.com/abdallah5555/Talabatk-delivery/actions/runs/45535510002/artifacts/14986209802
  - ZIP endpoint: https://api.github.com/repos/abdallah5555/Talabatk-delivery/actions/artifacts/14986209802/zip
  - Artifact SHA-256: ebb540ed39a235a6fb7cfaa5533be25091db4a2f69f5654950ddadce2037e950
  - Expiration: 2027-02-23 (artifact was unexpired at the 2026-12-05 check).
- [REPORTED] APK has not yet been installed/tested on a physical Android phone. Real-device smoke test remains pending.
- [VERIFIED] PR #6 / PR #4 were documentation/workflow-only; no new APK was built by those merges. Use artifact #14986209802 for the initial device test; do not assume it was tested.

## EAS production environment audit
- [VERIFIED] The last documented audit (2026-11-28) printed names/status only and recorded these four variables as MISSING:
  - EXPO_PUBLIC_SUPABASE_URL
  - EXPO_PUBLIC_SUPABASE_ANON_KEY
  - EXPO_PUBLIC_APP_ENV
  - EXPO_PUBLIC_ADS_TEST_MODE
- [REPORTED] No later production EAS environment audit is confirmed here.
- Do not change ADS_TEST_MODE, APP_ENV, or any EAS production values without explicit owner approval. Never print variable values, tokens, or secrets.

## Other branches — separate work
- [VERIFIED] fix/auth-routing-recovery is diverged from current main: 2 commits ahead, 269 behind. Compared files: app/index.tsx and src/lib/landing.ts.
- [VERIFIED] hardening/final-test-pass is diverged from current main: 4 commits ahead, 244 behind. Compared files: public/manifest.json, public/sw.js, src/lib/security.ts, src/lib/storage.ts.
- These branches are unrelated to the documentation and OTA safety PRs. Do not merge, rebase, or edit them as part of this task.

## Known issues and deferred work
- npm audit: 23 vulnerabilities (3 critical, 8 high, 12 moderate), from the previous project-state record; not re-checked in this session.
- Non-blocking lint warning in app/order/[id].tsx and outdated PROJECT_HANDOFF_AR.md were noted previously; not re-checked in this session.
- Planned additions remain paused until EAS production configuration is reviewed and the APK has passed a physical-device smoke test:
  A. Sentry. B. PostHog with opt-in consent. C. Expo push. D. Upstash rate limiting. E. Encrypted Supabase backups. F. WhatsApp support button. G. Cloudflare documentation.

## Rules
1. Make changes on a separate branch and PR. Never merge without explicit owner approval.
2. Additive changes only. Do not rename slugs, package IDs, or routes; do not reduce tests.
3. Native changes require a new APK and a physical-device smoke test.
4. Production OTA is manual-only. Never dispatch it without explicit owner approval.
5. Database changes must use migrations under supabase/migrations with RLS.
6. Never expose secrets, tokens, or EAS variable values.
7. Do not change app.json, appVersion, versionCode, runtimeVersion, ADS_TEST_MODE, or APP_ENV for production without explicit owner approval.

## Next steps
1. Install artifact #14986209802 on a real Android phone and report install/open/login/register/navigation/order/maps results.
2. Decide what to do about missing EAS production variables; do not change them until explicit approval.
3. Only after the above, consider resuming deferred additions one at a time.

## Session log
- 2026-12-05: Verified main SHA; merged PR #6 (manual-only OTA) and PR #4 (project-state docs); verified OTA workflow on main is manual-dispatch-only; no OTA publish was run; Android APK artifact #14986209802 linked for physical-device testing.
---
