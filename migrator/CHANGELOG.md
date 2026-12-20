# Changelog

`pubky-social-migrator` is released with `pubky-social-specs`, at the same version, and depends on
exactly that version of it. Its promises about the stored bytes are the data model's, in the
`pubky-social-specs` changelog.

## Unreleased

The next release is 1.1.0-alpha.1, with `pubky-social-specs` 1.1.0-alpha.1. The transforms are
unchanged: the 0.x data model has none of the 1.1 kinds, and `transform_rev` stays 4. The wasm is
the 1.1 crate, so a migrated post is read back through the 1.1 reader.

## 1.0.0

### API

- None since 1.0.0-rc.2.

### Stored bytes

- None since 1.0.0-rc.2.

## 1.0.0-rc.2

### Stored bytes

- `transformRev` is 4: the article transform promotes the first attachment to the cover only when
  the body does not reference `attachment:0`, and renumbers the body's inline references when it
  does promote (the `pubky-social-specs` changelog has the rule). The scan is textual: an
  `attachment:{n}` literal inside a code span or fence blocks the promotion when it names slot 0
  and is renumbered otherwise. A tree whose flag records revision 3 is walked again, which picks
  up what revision 3 skipped; nothing already written is rewritten, so an article rc.1 wrote
  keeps its bytes. That is the never-rewrite policy, not a repair.

## 1.0.0-rc.1

### API

- The migration leaves `pubky-social-specs` for this package: `pubky-social-specs/migration` is
  `pubky-social-migrator`, `pubky-social-specs/migration/pubky-sdk` is
  `pubky-social-migrator/pubky-sdk`, and the `pubky-social-migrate` CLI is here.
- `ENGINE_CAPS` and `MIGRATION_CAPS` are no longer exported here: import them from
  `pubky-social-specs`.
- `SdkSession` is the `SocialSession` of `pubky-social-specs/client`, the one session type both
  packages take.
- The lock a run takes is named `pubky-social-migrator:<owner>`.

### Stored bytes

- None. The engine keys a 0.x path through the wasm's `stableKey` and `legacyMediaKey`, the crate's
  own, where it used a TypeScript copy held equal to them.
