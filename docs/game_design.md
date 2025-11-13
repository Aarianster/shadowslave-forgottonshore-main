# Forgotten Shore 2D Game Plan

## Core Intent
- Recreate the high-stakes survival tone of the Forgotten Shore arc where Sunny, Nephis, and Cassie are stranded on a storm-lashed coastline patrolled by carapace abominations.
- Deliver a 2D narrative action-adventure that blends tight combat, traversal puzzles, and party survival management.
- Scope the first milestone to a vertical slice that covers: climbing storm cliffs, navigating the coral labyrinth, and defeating the Carapace Centurion boss.

## Narrative Pillars
1. **Relentless Environment** – Lightning storms, flooding tides, and collapsing terrain should pressure every decision.
2. **Uneasy Alliance** – Dialogue and support actions highlight the fragile trust between Sunny, Nephis, and Cassie.
3. **Shadow Resourcefulness** – Sunny's shadow powers, Echo companion, and scavenged Memories fuel improvisational play.

## Playable Structure
| Chapter Beat | Gameplay Focus | Notes |
| --- | --- | --- |
| Storm Breaker Cliffs | Tutorial + hazard platforming | Survive tidal surges, anchor with the shadow to avoid being blown off |
| Coral Labyrinth | Exploration + stealth | Maze-like layout, patrolling scavengers, optional resource caches |
| Broken Causeway | Mid-boss encounter | Introduce aerial predator swooping in when corpses pile up |
| Centurion Plateau | Boss fight arena | Mix of melee cadence, lightning rods, and Echo micromanagement |

## Systems Overview
- **Movement/Combat**: 8-directional movement, light/heavy attacks with combo states, dodge iframe window, contextual parry for Mirrored Strike.
- **Shadow Anchor Ability**: tap to pin Sunny to ground (prevents knockback) or aim to tether interactables (swing across gaps, pull debris).
- **Echo Companion**: Issue quick commands (`Distract`, `Maul`, `Hold`) with stamina cooldown; if Echo "dies" it must recover while Sunny is vulnerable.
- **Weather & Stress**: Global controller triggers lightning, wind gusts, and flooding; exposure raises Stress which reduces precision until player shelters or drinks from supply caches.
- **Party Support**: Nephis and Cassie serve as AI assists. Unlock Team Actions (e.g., Nephis heals at significant personal risk) after filling a trust meter through dialogue choices and sharing loot.
- **Resource Loop**: Shards (upgrade currency), Carapace Plates (craft armor mods), Meat/Lantern Fuel (rest checkpoints).

## Art & Audio Targets
- **Visual**: Stylized 2D with painterly backgrounds, desaturated palette lit by cyan lightning and white Immortal Flame accents. Characters built as skeletal sprites (Spine/Godot). Heavy VFX emphasis on rain sheets and glowing engravings.
- **Audio**: Layered storm ambience, distant creature shrieks, low drones for the labyrinth, sharp percussive hits for bone scythes, airy motif for Cassie's foresight moments.

## Technical Direction
- Engine: **Godot 4.2** (C# optional later, start with GDScript). Reasons: native 2D pipeline, cross-platform export, fast iteration.
- Repo Layout Proposal:
  - `godot/` – main project.
  - `assets/` – concept art, palettes, SFX references.
  - `docs/` – design + production notes (this file, lore, task boards).
  - `systems/` – automation, daily agent workflows.

## Milestones (6-week outline)
1. **M0 – Foundations (Week 1)**
   - Finalize core loop, whiteboard level flow, gather reference boards.
   - Stand up Godot project with placeholder tileset + Sunny prototype sprite.
2. **M1 – Core Movement (Week 2)**
   - Implement locomotion, dodge, basic attack chain, and shadow anchor stub.
   - Build first cliff scene with gust + lightning triggers.
3. **M2 – Echo & AI (Week 3)**
   - Command wheel prototype, simple state machine for Echo + scavenger enemy.
   - Party dialogue UI stub for ally banter/boosts.
4. **M3 – Hazard Sandbox (Week 4)**
   - Coral labyrinth greybox, stress meter, storm scheduler.
5. **M4 – Boss Vertical Slice (Week 5)**
   - Centurion arena, multi-phase boss with armor break + lightning rod gimmick.
   - Cinematic cameras + minimal VO text.
6. **M5 – Polish + Demo (Week 6)**
   - Sound pass, UI skin, tutorialization, performance check, Steam/GitHub page prep.

## Immediate Task Backlog
1. Capture more lore notes from PDF with emphasis on enemies, geography, and Memories.
2. Decide on art tooling (Aseprite, Krita) and import pipeline for Godot.
3. Draft Godot scene graph conventions (Player, Echo, Hazard controllers).
4. Sketch coral labyrinth layout with navigation layers for AI pathing.
5. Define Carapace Centurion boss phases + telegraph timings in detail.
