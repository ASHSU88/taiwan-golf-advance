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

## V0.9 — Pre-rendered animation and IWRAM
V0.8 mGBA PASS (run 50220632981): drive 14.04, putt 16.49 updates/s. V0.9 builds 792 original sprite frames, verifies them pixel-for-pixel on the host, relocates rendering hot paths to IWRAM, refines perspective and character details. V0.9 mGBA validation pending. No new modes.

## V1.0 Beta — presentation polish
V0.9 mGBA PASS (run 50221324438), 44.59 drive and 50.65 putt updates/s. Beta refines fairway texture, canopy shading, camera-relative flag, decelerating putt/roll, club-specific impact sound and meter contrast. Host tests pass; Beta emulator result pending. Not a commercial release.

## V1.1 — character and rolling terrain milestone
V1.0 Beta mGBA PASS (run 50223091190). V1.1 revises golfer proportions and palette, introduces rolling depth projection and cropped sprite scanlines. Native build and host regression pass (792 sprites and 108 terrain profiles); emulator validation pending. Stylized elevation, not surveyed. No new game modes.

## V1.2 — world-space scenery
V1.1 mGBA PASS (run 50223919461). V1.2 introduces three parallax skyline layers, world-anchored tree placement, smoother camera sampling and curved fairway edges. Host regression passes; emulator verification pending. Terrain remains stylized.

## V1.3 — authoritative ball trajectory
V1.2 mGBA PASS (run 50224885069). V1.3 adds 97 Q8 trajectory samples, surface-dependent roll, water contact and camera-relative projection. 540 trajectory cases and existing host regressions pass. Emulator verification separate.

## V1.4 — green physics
V1.3 mGBA PASS (run 50225382330). V1.4 adds course-dependent green speed, lateral slope, speed-gated cup capture, lip-out, overspeed, and a shared low camera projection. Host regression passes. Emulator verification separate; cup tolerance intentionally arcade-sized.

## V1.5 — UI and original PSG music
V1.4 mGBA PASS (run 50226139775). V1.5 includes emerald/gold UI, animated title, course statistics, player cards, two original melodies and bass accompaniment. Host regressions pass. Emulator audio nonzero assertion added; verification pending.

## V1.6 — individual course profiles
V1.5 mGBA PASS (run 50226704817). V1.6 adds 108 individual width, relief and grade profiles, course-specific bunker sizing, Hualien hole 4 central tree collision and map marker. Native build and host regressions pass. Stylized, not surveyed; emulator verification pending.

## V1.7 — playability and controls
V1.6 mGBA PASS (run 50227872945). V1.7 adds shared green geometry, automatic club selection with eight clubs, locked putter, revised putting stance and low view, timer-based meter rates (60/42 percent per second), explicit startup initialized-data copy. Native build, host and sanitizers pass. CI adds native meter timing and putter-lock checks; hardware test pending.

## V1.9 — independent putting scene (includes V1.8 local changes)
V1.7 mGBA PASS (run 50229770067). V1.9 adds separate green renderer, cup-facing projection, distance zoom, dedicated meter/HUD, depth-oriented putter stroke and actual trajectory close-up. Host regression and ASan/UBSan pass, 1296 projection tests and 6278 attainable ideal-contact putts. Native CI retains meter and save checks and adds V1.8 auto aim recenter. Not real hardware verified or surveyed geometry.

## V2.0 Beta 1
V1.9 mGBA PASS (run 50233548772). Embedded generated cover, shared original stylized portrait/sprite descriptors, selectable meter speeds, animated green slope dots and nice-shot effect. Existing regression suite and ASan/UBSan pass. Not all 20 proposed items complete; verified likenesses, hardware performance and commercial rights remain open.

## V3.0 Alpha — Deluxe hardware renderer
V2.0 Beta 1 mGBA PASS (run 50236463387), drive 26.60 and putt 33.86 updates/s. V3.0 implements dual Mode 0 tiled title layers, hardware 8bpp OBJ golfer in Mode 4 aiming/swing, compressed 792 tile packets, DMA3 upload on VBlank, precomputed three-layer skyline profiles, 32 MiB build limit. Existing host regressions and ASan/UBSan pass. Native CI adds mode/OAM and actual visible sprite pixel checks. Full tiled gameplay, new art and physical hardware verification remain open.

## V3.1 Alpha
V3.0 native CI PASS (50238351160). Distinct art-directed stature, stance, costume trims and facial details; regenerated 792 pose assets. Host and sanitizer regressions pass. Not verified photographic likenesses or actual golf stances.

## V3.2 Alpha
V3.1 native CI PASS (50239243809). Eight club-specific pose banks, 3168 lossless sprite frames and 336 distinct club-pose comparisons. ROM 17,201,492 bytes under 32 MiB. Host and sanitizer regressions pass; original driver and putter timing, saves, 108 holes and physics retained. Procedural artwork, not independently hand-drawn or motion captured.

## V3.3 Alpha
V3.2 native CI PASS (50240323129). Original deterministic vegetation atlas, 264 size/style variants, transparent horizontal runs (201948 bytes), mountain ridge highlights and rough texture. Generated header rebuilt by Makefile. ROM 17404112 bytes. Existing host and ASan/UBSan tests pass. Landscapes are stylized, not surveyed; full tile-based terrain and higher fidelity art remain open.

## V3.4 Alpha
V3.3 native CI PASS (50242302125). Flight camera 12 cached positions, denser trail, launch burst, landing particles and flight-phase HUD. Physics unchanged. ROM 17404020 bytes. Host and ASan/UBSan regressions pass, including 97 additional camera samples. Continuous background motion and separate cinematic camera angles remain open.

## V3.5 Alpha
V3.4 native CI PASS (50242935258). Three range-dependent green cameras and cup sizes, short-putt power 25%/s and reduced impact meter speed, finer turf and slope markers. Physics and save format unchanged. ROM 17404444 bytes; host and sanitizer regressions pass. Native timing for short putts and higher fidelity cup physics remain open.

## V4.0 RC1 integrated candidate
V3.5 native CI PASS (50243496737). Direct Sound A PCM effects (seven deterministic original cues, 16384 Hz), six course PSG phrases with timer-based tempo, three tiled title/roster pages, scorecard with par/stroke colors, persisted meter setting, early-VBlank presentation. Host and sanitizer regressions pass. Native smoke adds isolated PCM audio, title variants and reset persistence checks. ROM 17721548 bytes. Native CI results pending; not a final release. Full cover redraw, richer music, measured 60 FPS and physical hardware verification remain open.

## V4.0 RC2 performance candidate
RC1 mGBA functional PASS (50244833350), drive 21.10 and putt 28.52 updates/s. RC2 applies TGA_v40_RC2.patch to verified RC1 source archive before building. DMA fixed-source span fills, ROM prefetch, IWRAM hot paths, exact power cache, compiler division improvements. Host and sanitizer regressions pass: 1200 clipped span comparisons, 75 byte-identical reference screenshots. Native performance gate 30 updates/s for both drive and putt; results pending.

## V4.0 RC5 fairway projection fix
RC2 mGBA PASS (50248059816), drive 44.27 and putt 38.14 updates/s. RC5 patch applies directly after RC2; includes RC3/RC4 local result-screen refinements and shared fairway world projection, consistent ball/pin/green/obstacle coordinate offsets, distant green pin row preservation and unclamped off-screen flag. 413253 projection checks, original host regressions and sanitizers pass. Existing overshoot reflection rule remains unchanged. Native CI pending.

## V4.0 RC6 signed world position fix
RC5 native CI and 30 updates/s gate PASS (50264764412). Preserve signed distance to pin and actual lateral position beyond the green; reverse local camera and shot axes for return shots, collisions, wind drift, putting and signed save/restore. 324 reverse ideal putts and 7884 reverse projection rows pass alongside existing regressions and ASan/UBSan. ROM 17728048 bytes; native CI pending. Geometry still uses arcade yard precision and half-turn camera, not arbitrary-angle free camera.

## V4.0 RC7 aim and overview consistency
RC6 native CI and 30 updates/s gate PASS (50266222468). RC7 projects the ideal nominal shot guide in shared world coordinates (not a complete hazard/roll prediction), shows radial pin distance in fairway HUD, and unifies overview map coordinates for terrain, obstacles, pin and signed ball location, including off-map overshoot indication. 9190 map and radial-distance cases and existing host regressions pass; ASan/UBSan run shows no reported errors. ROM 17728208 bytes. Native CI pending.

## V4.0 RC8 — PCM music and ball dynamics
RC7 native CI and performance gate PASS (50284601048). Seven original 16-bar lounge/jazz PCM arrangements at 16384 Hz, independent Direct Sound A effects/B music, guarded circular score data. 285.6 seconds of music, 4,908,588 bytes including guards. Per-hole/per-stroke signed head/tail and crosswind, terrain grade sampled from the existing world height field, four user-controlled spins, stronger imperfect putt capture conditions, reverse green slope, and surface-dependent roll. Hold B+Up/Down/Left/Right for backspin/topspin/draw/fade; B alone resets. Host suite plus 540 weather/spin trajectories and ASan/UBSan pass. ROM 22,640,548 bytes; actual native PCM loop, spin input and performance tests added, results pending. Not a calibrated golf simulation; ideal assisted putts retained, shot guide approximate, music synthesized offline not recorded instruments.
