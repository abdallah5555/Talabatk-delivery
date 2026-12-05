---
# Talabatk Delivery — Project State
Source of truth for continuing work. Read first in any new session, then verify the current main SHA.
Last updated: 2026-12-05.

## Status labels
- [VERIFIED] Confirmed directly from repository files, GitHub Actions metadata/logs, or commit comparisons.
- [REPORTED] Supplied by the owner or not independently re-checked on the live external service/device. Keep this label until direct evidence is available.

## Repository and application identity
- [VERIFIED] Repository: abdallah5555/Talabatk-delivery. Do not work in Talbak-delivery.
- [VERIFIED] Default branch: main.
- [VERIFIED] main SHA at the start of this session: 843d5fa46e607dba1f8c7d7dbccce0dcc137cf1f.
- Stack: Expo SDK 57, React Native 0.86.3, TypeScript, Expo Router, Supabase, TanStack Query, MapLibre/OSM. Arabic/RTL.
- Slug: talabatk-delicery. Package: com.talabatk.delivery. Expo project id: 1a617642-b1c4-4a68-8fa5-98c0ad3c7911.
- App version 0.1.9, versionCode 15, runtimePolicy appVersion.
- Supabase ref: vriwhtuxagnbfxybjviz (eu-north-1). Never put service role keys in client code.
- Platforms: Android APK via EAS, and PWA on Vercel, from one codebase.
- Owner constraints: no paid services, no paid maps, no SMS OTP, no payment gateway for now. Keep existing features intact.

## Current source state
- [VERIFIED] Expo SDK 57 compatibility fix was merged through PR #3 (squash): d4ae9916c6695bec3c954ea074f861181e87991a.
- [VERIFIED] main head remains 843d5fa46e607dba1f8c7d7dbccce0dcc137cf1f; the SHA matches the baseline checked on 2026-12-05.
- [REPORTED] Earlier CI #496 on d4ae991 was reported successful; this session did not re-verify that historical run.
- [VERIFIED] The Android APK workflow run #379 completed successfully on 2026-11-25 for main SHA 843d5fa46e607dba1f8c7d7dbccce0dcc137cf1f.
  - Workflow run: https://github.com/abdallah5555/Talabatk-delivery/actions/runs/45535510002
  - Artifact: talabatk-android-release-apk (artifact ID 14986209802).
  - Artifact link: https://github.com/abdallah5555/Talabatk-delivery/actions/runs/45535510002/artifacts/14986209802
  - Artifact archive URL: https://api.github.com/repos/abdallah5555/Talabatk-delivery/actions/artifacts/14986209802/zip
  - Artifact was unexpired at the 2026-12-05 check; configured expiry: 2027-02-23.
- [REPORTED] The APK has not yet been installed or tested on a real Android device. No real-device smoke-test evidence was found in GitHub during this session.

## Production OTA rollback — 2026-11-28
- [VERIFIED] A guarded production rollback workflow ran on 2026-11-28 and completed successfully:
  - Workflow run #16 / run ID 46175299041: https://github.com/abdallah5555/Talabatk-delivery/actions/runs/46175299041
  - Commit: 7c67a57fe294f26b17018f2ed9b069363abb4d8f.
  - Job: audit-and-rollback. The group-verification, rollback, and post-rollback verification steps all completed with conclusion success.
- [VERIFIED] The production Android update that was rolled back:
  - Update group: 3a8b3427-eb2e-477f-ab4e-192eae10359b
  - Android update ID: 01a2109b-a70c-791d-acd2-42575182c92a
  - Branch: production; runtimeVersion: 0.1.9.
- [VERIFIED] The immediately previous production Android group selected by the guarded workflow:
  - Update group: 75e23f09-5b96-4b00-989b-235a43049e44
  - Android update ID: 01a0ac1c-bed7-7f97-a738-785263d1e102
  - Branch: production; runtimeVersion: 0.1.9.
- [VERIFIED] The rollback operation created Android update ID 01a22363-9d60-7f29-92c7-f8d10cee576e at 2026-11-28T18:21:00Z.
- [VERIFIED] The post-rollback EAS listing confirmed that production's newest group was e26a9cef-de47-4cd4-881f-ee649d639c8b, branch production, runtimeVersion 0.1.9, with the rollback message. This is the current reference recorded after rollback.
- [VERIFIED] The rollback workflow was temporary and was subsequently removed from the operations branch; its successful Actions run/log remains the evidence above.
- [VERIFIED] No OTA publish was initiated during the 2026-12-05 session.

## EAS production environment audit
- [VERIFIED] The 2026-11-28 audit step printed names/status only and recorded all four required variables as MISSING:
  - EXPO_PUBLIC_SUPABASE_URL
  - EXPO_PUBLIC_SUPABASE_ANON_KEY
  - EXPO_PUBLIC_APP_ENV
  - EXPO_PUBLIC_ADS_TEST_MODE
- [VERIFIED] No EAS environment variable values were printed in the audit excerpt used for this record.
- [REPORTED] No later EAS production environment audit was independently confirmed in this session.
- Do not change ADS_TEST_MODE, APP_ENV, or any EAS production values without an explicit owner decision.

## Workflows and production safety
- [VERIFIED] On main, .github/workflows/ota-production.yml currently has both workflow_dispatch and workflow_run triggers. workflow_run listens for completion of ci on main, so successful CI can automatically start a production OTA.
- [VERIFIED] ota-production.yml still needs to be restricted to workflow_dispatch only. A separate PR will propose that change; it must not be merged without owner approval.
- [VERIFIED] The documentation PR and the OTA workflow PR must remain separate.
- The intended manual OTA flow keeps the existing checks (doctor, lint, typecheck, tests, web export) before publishing.
- Never run or initiate a production OTA as part of routine CI or this documentation task.

## Other branches — separate from this task
- [VERIFIED] fix/auth-routing-recovery is diverged from main: 2 commits ahead and 267 behind; current comparison lists only app/index.tsx and src/lib/landing.ts.
- [VERIFIED] hardening/final-test-pass is diverged from main: 4 commits ahead and 242 behind; current comparison lists public/manifest.json, public/sw.js, src/lib/security.ts, and src/lib/storage.ts.
- These branches are unrelated to the STATE.md update and manual-only OTA workflow change. Do not merge or rebase them as part of this task.

## Known issues and deferred work
- npm audit: 23 vulnerabilities (3 critical, 8 high, 12 moderate). Separate task; not addressed here.
- Lint warning in app/order/[id].tsx (non-blocking), from the previous project-state note; not re-checked in this session.
- PROJECT_HANDOFF_AR.md is outdated (previous note says it mentions 0.1.8 / build 14); not re-checked in this session.
- Planned additions remain paused until production configuration and real-device APK verification are reviewed:
  A. Sentry (native: APK). B. PostHog with opt-in consent (AdMob present). C. Expo push with push_tokens + send-push Edge Function (native: APK; iOS PWA not covered). D. Upstash rate limiting, fail open. E. Scheduled encrypted Supabase backups via GitHub Actions. F. WhatsApp support button (JS only). G. Cloudflare docs only.

## Rules
1. All code/config changes go on a separate branch and PR. Never merge to main without explicit owner approval.
2. Additive only. No renaming slugs, packages, or routes. No reducing tests.
3. Native changes need a new APK and a real-device smoke test.
4. JS-only changes may ship via OTA only after main CI is green and the owner has approved the production release.
5. DB changes via migrations in supabase/migrations with RLS.
6. Never print secrets, tokens, or EAS variable values.
7. Do not modify app.json, appVersion, versionCode, or runtimeVersion without explicit owner approval.
8. Do not change ADS_TEST_MODE or APP_ENV for production without explicit owner approval.

## Next actions requiring owner review
1. Review PR #4 (docs: update project state); do not merge until approved.
2. Review the separate manual-only OTA workflow PR; do not merge until approved.
3. Decide whether/when to populate the missing EAS production variables. No values were changed by this session.
4. Install the existing APK on a real Android device and complete a smoke test (install/open/login/register/navigation/orders/maps/notifications).
5. Only after the above, review whether to resume planned additions A–G one at a time.

## Session log
- 2026-12-05: Verified main SHA; verified 2026-11-28 production rollback from Actions logs; verified APK run #379/artifact; recorded real-device test as still pending; documented missing EAS variable names/status; prepared separate PRs for state documentation and manual-only OTA workflow. No merge, OTA publish, EAS variable change, or app-version change was performed.
