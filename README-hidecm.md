# RustDesk hide-cm patched build

Builds RustDesk 1.5.5 (Windows x64, portable zip + self-extracting exe) from
upstream source `rustdesk/rustdesk` tag `1.5.5` (AGPL-3.0) with one change:
honor `allow-hide-cm` on the free build.

Patch (applied in CI, see `.github/workflows/build-hidecm.yml`):
- `src/ipc.rs`: remove the Pro/custom-client gate on `hide_cm` config.
  `hide_cm()` itself still requires `approve-mode=password`,
  `verification-method=use-permanent-password` and `allow-hide-cm=Y`.
- Restore the commented-out "Hide connection management window" settings
  toggle and its server-model wiring.

Unsigned build. Verify SHA256 from the release before use.
