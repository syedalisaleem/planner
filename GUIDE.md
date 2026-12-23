# Flat Obby Forever — Full Dev Guide

```
FLAT OBBY FOREVER — FULL DEV GUIDE
Team: ocelot (direction/story), Baumeister (managing), Ali (second scripter, ~90% of build), V/Manu (UI, weekly contact or no pay)
Planner: https://syedalisaleem.github.io/planner/  Repo: https://github.com/syedalisaleem/planner

WHAT THE GAME IS
1-player flat obby game. Spawn in GUI, choose pre-made / editor / community levels, get teleported. NOT Obby Creator map-wise: no plots as the game, no money system, only limit is imagination + part limit. Campaign/story mode extends Flat Obby II story, cosign wooden-sign companion guides tutorial and dies in story, good/bad endings, small choices matter. ocelot directs story, roadmap doc cooking. Deadline 2027-07-10, goal Jan-Feb. Polish after Christmas, core first.

CORE STATUS (proven Dec 23)
- Editor ~50% per ocelot. Pay: half ~1k Robux or USD equivalent once ocelot can recreate 1 level, other half when first stage of creation complete. 1k Robux = $3.80 DevEx / ~$10-12.50 purchase price, confirm which equivalent.
- Moving parts optimized: 224 movers, 1 Heartbeat, carry drift 0.0000, cap refusal exact.
- Money UI removed, grep zero. Level stacking fixed. GUI flow menu/premade/community/editor proven. Save 11 blocks protected.
- Next fixes: freeze player in GUI + blank background, editor simplify click-select Q/E Moving/Resizing/Rotating + properties + select button, moving parts glitch player on top, snap with resizing.

EDITOR RULES
Corridor 15 deep, 18.75 tall, length max 1000. R6 only. Blocks Platform/Lava/Damage/Checkpoint/Ending. Caps moving 224, collide 100, non-collide 400. Lava max 5 past edge, platform height max 3. Publish needs Checkpoint + Ending.
Flat obby guidelines: only moving platforms as platforms, non-instakill platforms max 3 tall / 3 off ground, no trusses, no required glitches, red lava instakill, green damage min 33, decoration visual only, video-proof verification.

CONTROLS (current, simplifying)
1 Place, 2 Select, 3 Move, 4 Scale, 5 Rotate. Q/E palette cycle, becoming Q/E mode cycle on selected part. J/L/K/M/N/U resize, X delete, R rotate 15, G carry. Snap 1/0.5/0.25. Shapes Block/Wedge/CornerWedge/Cylinder/Ball. Move dir/dist/speed/delay steppers, defaults +X/6/4/0.5.

SYSTEMS
Publish -> browse -> play -> exit live. PlayStage separate, exit clears. Checkpoint/damage respawn, ending auto-exit. Save format v4, old saves load, invalid Move/Shape loads safe. borrowedPlot guard: never /save a test level, never end test on downloaded plot, /load restores own save.
GUI real StarterGui instances only, no code-built UI. MenuGui/EditorGui/PlayGui, V's ScreenGui preserved. Clean white/black/grey, one green accent.

WORKFLOW
OpenCode builds all at once, evidence numbers required, no bare PASS. Muse audits report before Ctrl+S, then Download a Copy backup. One browser task at a time in Ali's Chrome. Team tasks go in planner site + GitHub issues. Change 1 feature at a time, Baumeister reviews, 1-2 more ideas.
Ali finals mid-January, slower but active.

OPEN
Background props removal separate. smoke-core test entry cleanup. Two-player busy, BindToClose, pointer-drag resize unproven. Gamepasses not p2w: skins/box color, cheap VIP special levels, special parts quest/campaign locked, collectible undecided. Main menu idea ocelot to share. Tutorial video is reference for editor feel.

```
