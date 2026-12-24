# NIGHTFALL: THE UNKNOWN — Game Design

## Player-approved direction

- Languages: Azerbaijani, Turkish, English. The player can change language in Settings.
- Play styles: single-player and online co-op.
- Co-op party size: up to 4 players.
- Enemies: several distinct monsters:
  - A humanoid hunter that listens for footsteps and searches hiding places.
  - A large, aggressive brute that pressures players in open areas.
  - An unseen stalker that reveals itself through environmental clues before attacking.
- Game modes:
  1. Escape the abandoned underground laboratory.
  2. Fight hostile creatures and survive.
  3. Complete objectives with friends and escape.
- Setting: a remote forest research facility and its underground sectors.
- Platform priority: Android touch controls first; desktop browser controls remain available.
- Visual direction: atmospheric, modern 3D survival horror. Avoid retro, blocky, or comedic presentation.

## Mode outline

### 1. Facility Escape
Explore, find access items, solve environmental puzzles, manage flashlight power, and reach the exit while avoiding the hunter.

### 2. Containment
Survive escalating monster encounters, use scarce supplies, and activate containment systems. Combat should be deliberate and resource-limited rather than an unlimited shooter.

### 3. Co-op Extraction
Up to four players enter together, split objectives, revive or assist teammates, collect required items, and escape. A real online session service is required; this is not implemented in the current browser prototype.

## Technical milestones

1. Improve the existing browser prototype: language selector, settings, mode selection, save/checkpoint flow, mobile usability, and enemy behavior.
2. Build out level geometry, sound, lighting, environmental storytelling, and distinct enemy AI.
3. Add multiplayer networking and session/lobby flow.
4. Create an Android build pipeline and test on real devices.
5. Add optimized original assets and audio; APK size should come from real game content, not artificial padding.

## Honest build status

The current `index.html` is an early single-player browser prototype. It is not yet a complete game, online multiplayer build, or Android APK. The current prototype uses procedural geometry and loads Three.js from a CDN.


## Camera perspective

- First-person only (FPS): the player experiences the game through the character's eyes. Do not add a third-person camera toggle.


## Combat and stealth

- Include both weapons and stealth: players can fight, hide, run, and avoid making noise.
- The first prototype's weapon direction is a basic flashlight-sidearm test; full weapon inventory and balanced combat are later milestones.
