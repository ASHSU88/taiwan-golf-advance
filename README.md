# Taiwan Golf Advance / 台灣高爾夫

Native GBA golf game development repository.

## Deployment status
V0.6 source archive is not yet uploaded. The host-side build and logic tests have been verified locally, but mGBA execution is not yet verified.

## Import
Upload `Taiwan_Golf_Advance_v0.6_source.zip` at the repository root, or extract its project contents into the repository root. The CI workflow can build either layout. Do not upload third-party assets without the appropriate rights. Review visibility before publishing.

## Verification
GitHub Actions should compile the native ROM from source and execute the libretro mGBA smoke test. A green host build is not an emulator or physical hardware certification.

## V0.7
Native swing presentation redesign: side-on golfer, club-to-ball alignment, aim reticle, full-width power meter, follow camera, EWRAM scenery caching. V0.6 passed mGBA smoke test (run 50209543472); V0.7 verification is separate.

## V0.8 — Art and shot feel
Original layered scenery, articulated swing and short putting stroke, consistent power-return meter and sweet zone, club-dependent flight, cup close-up and native frame trace for input-driven emulator testing. V0.8 emulator result pending. The source archive is immutable; V0.6 and V0.7 are retained.
