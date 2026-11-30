# Trap Tails M4 progress

Cloud Cannery uses a rooftop route with a moving lift and an elevated finish. Rain Barrel Yard uses a low route beside a vertical gap and a fixed fan. Rain Barrel Yard uses the PRD’s 28 × 19 world bounds. The camera includes horizontal margins within the shared 16:9 viewport and uses the same projection for build cursors and placements.

Both courses are available in practice and local Party. The online host chooses the arena and the reliable state message carries the choice to guests. Each client's build overlay and placement check use the selected arena's start, finish, and immutable geometry.

Nori and Koko complete the fixed four-seat roster with Miso and Pip. All four use one movement controller and hitbox. Sound uses Dexter's synthesizer with a Trap Tails mute preference shared between practice and Party. The game plays cues for jumps, coins, results, crate reveal, countdown, and victory. Practice and Party read standard-profile browser gamepads for movement and jumps. Party also maps draft selection, rotation, placement, and pass. The layout comes from the [W3C Gamepad specification](https://www.w3.org/TR/gamepad/#remapping).

The branch includes current Dexter `main`. Trap Tails still uses Upstash for private room data and signaling through the existing Redis helper and namespace. Set `UPSTASH_REDIS_REST_URL` and `UPSTASH_REDIS_REST_TOKEN` on Vercel for online Party. The deployed route requires Redis, and the development process can run with memory storage.

## Mechanisms, workshop, and scoring

- Party has 24 draft items. Lab Mekanisme isolates portal pairs and collapsing boards, wheels and bumpers, and paper gliders and gravity wells. Additional items use existing deterministic simulation and WebRTC channels. Portal pairs place and demolish as one object. The destination is 3.5 world units from the entrance, rotated by the build cursor.
- The workshop offers world stations for Party, inventory, and arena selection. Online players can explore the shared workshop and vote for a course. Low-frequency lobby poses and votes use the established peer channels. The host can apply the leading vote and choose when to start.
- Local and online hosts can adjust item weights, point values, and category outcome gates. An authoritative corpse proxy uses inherited momentum and terrain for up to 180 ticks. Default scoring preserves the all-finish and no-live-finisher gates and excludes carried coins after death. Optional settings permit corpse bounce and coin redemption.

## Local verification

- Jest exercises complete routes through both new maps at 60 Hz, wire reconstruction for both arena IDs, the yard fan's immutable footprint, and all four rigs' atlas slices. A complete ten-round simulation verifies state reconstruction, matching board hashes, ledgers, and a bounded tiebreak. Separate tests cover postmortem scoring, portal cooldown, board collapse, glider blocking, and a rider on a rotating wheel.
- Four local seats played a draft, placed parts, raced on Rain Barrel Yard, scored a no-finish round, and opened the next draft.
- Four Chrome contexts joined Cloud Cannery, shared the same built board, and recovered a guest seat after a reload in about 4.1 seconds. The localhost WebRTC run included injected delay, jitter, and loss. Stable race windows made zero room storage calls.
- Two Chrome contexts verified the physical workshop entrance, 24 illustrated inventory entries, shared lobby avatars, authenticated arena voting, and both contexts starting on the adopted arena. A virtual two-controller run verified independent input, draft, rotation, skip, and racing.
- Browser audio verification observed an oscillator at jump. Muting stopped audio and persisted across modes and reload without modifying Sekata's setting.

Screenshots show [Cloud Cannery](qa/m4/cannery.webp), [Rain Barrel Yard](qa/m4/barrel.webp), the [four-runner roster](qa/m4/roster.webp), [Lab Mekanisme](qa/m4/contraptions.webp), and the [shared workshop](qa/m4/workshop.webp).

## Production status

Party shipped with PR #23. On 2026-11-30, the production game page returned HTTP `200`. The room API returned `404` for a read-only lookup of an absent room, consistent with a working Upstash read. Cross-device play, NAT/TURN, repeated full matches, storage budgets, and physical gamepads still need production verification. [Merged PR](https://github.com/pramudyanuar/dexter/pull/23) · [Vercel deployment](https://vercel.com/yanuars-projects/dexter/3MMDLo8SnRJ1W4wm8JSvAi1yS5v1)

## Production feedback

Dexter's `/api/game-bugs/export` returned `200` and listed 12 open Trap Tails reports on 2026-11-30. A test with an invalid report returned `400`, and the admin endpoint returned `401` without an admin session. The status of the reports was left open.

- **Navigation and readability.** Six reports cover duplicate controls, workshop and trap-room navigation, readability, the name and room-code layout, scrolling and contrast in the room form, and English UI copy.
- **Invitations.** The link fills in the room code. A new guest still submits the join form. Verify the requested invite flow for both returning guests and guests who still need to enter a name.
- **Build controls.** Check rotation and flip in the preview and in placed objects. The first keyboard layout currently uses `F` to place, so the requested `R` and `F` bindings need coordination with multiplayer controls. The portal currently uses a fixed 3.5-unit offset. The report asks for an adjustable endpoint within a maximum distance.
- **Party rules.** The reports also request six players, immediate removal on disconnect, and bombs that can remove base platforms. These decisions affect roster and scoring, reconnect behavior, and arena reachability. They need owner approval before implementation.

## Active roadmap

- **M6.** Prioritize production feedback on invites, build controls, and readability. Continue local multiplayer refinements, the illustrated item inventory, character selection, and original cosmetics.
- **M7.** Free Play Editor with local map saves, Challenge Time Trials, presets and modifiers, the remaining object variants, and more original arenas. Creative Mode and private map sharing have been removed from the roadmap.

The comparison with Ultimate Chicken Horse's object list surfaced two optional mechanics for later review: a proximity-triggered falling hazard and a platform that responds to player input. Trap Tails already has a board that collapses after landing and an automatically rotating platform. These references describe gameplay behavior. Any Trap Tails versions would use original assets. [Object catalogue](https://ultimate-chicken-horse.fandom.com/wiki/Category:Objects) · [Developer update notes](https://www.cleverendeavourgames.com/annifursary-update)
