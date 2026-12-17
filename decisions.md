# Decisions

Log of what was asked, decided and built, newest last. See AGENTS.md → "Keep `decisions.md`".

## 2026-12-17 — Videos stop with HTTP 403

- **Request:** playback fails with `ERROR_CODE_IO_BAD_HTTP_STATUS: Response code: 403`; check over adb.
- **Found:** reproduced on the TV (1.4.1). Saved client VISIONOS gave DASH URLs without a PO token
  (`pot=`); YouTube cut them off ~16 s in. MediaServiceCore pin was from 2026-10-28.
- **Decisions:** 1. a (update both submodules to upstream latest) 2. a (clear the saved client once
  on update) 3. a (log failing host and client on playback errors).
- **Built:** branch `fix/stream-403-potoken`, PR #21. MediaServiceCore `4799797946`, SharedModules
  `3ba376dd50`, `warmUpCacheIfNeeded()` rename, pref key `client_v2`, `MyTube` error log, 1.4.2 (18).
  Debug build on the TV played 60 s with no 403 (TVHTML5).
- **Open:** merge #21; check more videos, long ones and live after the CI build.

## 2026-12-17 — Session log rule

- **Request:** record every turn in `decisions.md`; pull and push each session so work can resume anywhere.
- **Decisions:** 1. a (repo root) 2. b (decisions and answers plus what was built) 3. c (push
  `decisions.md` straight to `main`) 4. b (pull, fetch all, check open PRs, read the log) 5. a (own PR).
- **Built:** branch `docs/decisions-log` with the rule in AGENTS.md and this file.
- **Open:** every direct push to `main` triggers a CI release build (`build.yml` has no path filter).

## 2026-12-17 — #21 and #22 merged

- **Done:** both merged; CI released `build-47` with the 403 fix (1.4.2). The #22 merge started
  another build; that's the first release triggered by this log.
- **Open:** install build-47 on the TV and test several videos (long ones and live too) for 403s.
