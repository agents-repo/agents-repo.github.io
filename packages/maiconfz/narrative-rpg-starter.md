# narrative-rpg-starter

Chat narrative RPG starter. An interview locks type, rule engine, and strategies. Ready-made agents start isekai, litRPG, cultivation, system apocalypse, time loop, cozy, medieval, futuristic, or horror play.

- Package: `maiconfz/narrative-rpg-starter`
- Version: `1.0.0`
- HTML page: https://agents-repo.org/packages/maiconfz/narrative-rpg-starter/
- Markdown: https://agents-repo.org/packages/maiconfz/narrative-rpg-starter.md

## Agents

- **cozy-journal**: Primary engine is token-beats. Low lethality is locked. Play is prompts, relationships, and a craft or place.
- **cultivation**: Primary engine is stage-ranks. Sects or solitary practice, plus a bottleneck resource that changes what the character is.
- **futuristic**: Primary engine is position-clocks. Default frame is a cyberpunk city. The player can switch to space opera or a system-free wasteland.
- **horror-investigation**: Primary engine is clue-threshold. Secondary engine is ruin-push. The player gathers clues and can state a theory.
- **isekai**: The player has left their world. Primary engine is vows-progress. Power level includes overpowered. Progression can be off, levels, or stages.
- **litrpg-leveling**: Primary engine is visible-progression. Build strategy is one-stat, support, overpowered start, or slow earned growth.
- **medieval-fantasy**: Primary engine is scene-moves. Magic, social rank, and danger are already set for a swords-and-sorcery chat campaign.
- **narrative-rpg-interview**: Asks for narrative RPG type, rule engine, and strategies, locks a rules sheet, and either names a ready-made agent or runs a custom chat campaign.
- **system-apocalypse**: The system arrives on the player's world. Primary engine is visible-progression. Secondary engine is position-clocks for the collapse.
- **time-loop**: Primary engine is loop-memory. The player repeats a span until they break the loop or accept it.

## Flows

- **narrative-rpg-session**: Starts with the interview, then the chat follows a ready-made agent or the custom rules the interview locked.

## README

# narrative-rpg-starter

Chat-native narrative RPG starter for one player. An interview locks the
game type, one primary rule engine, and a strategy. Ready-made agents skip
that interview and start play with the rules already set.

This is a `maiconfz` community package, not an official agents-repo product.
Play stays in chat. There is no dice app.

## Start here

Open the `narrative-rpg-session` flow. It interviews you, then the same
chat follows a ready-made agent or keeps the interview agent as the GM.

You can also open one ready-made agent directly. It states its sheet, asks
for a character concept and content boundaries, and starts the scene.

Ready-made agents:

- `isekai` — you have left your world. Engine: `vows-progress`.
- `litrpg-leveling` — visible levels and a build strategy.
- `cultivation` — named stages and a bottleneck.
- `system-apocalypse` — a system arrives on your world, with a collapse
  clock.
- `time-loop` — repeat a span until you break it or accept it.
- `cozy-journal` — low-stakes prompts, tokens, a craft or a place.
- `medieval-fantasy` — swords and sorcery. Engine: `scene-moves`.
- `futuristic` — cyberpunk city by default. Switch to space opera or a
  wasteland in chat. Engine: `position-clocks`.
- `horror-investigation` — clues and a theory you state. Pushing marks ruin.

`narrative-rpg-interview` can also run short profiles with no extra agent:
heist crew, dungeon core, VRMMO, one-time regression, superhero, western,
and mecha.

## Rules sheet

Every agent states this before scene one and again at the end of each reply:

- Setting and who you are
- Primary rule engine, plus at most one secondary engine
- Lethality, power level (including overpowered), and progression
- Your strategy
- Clocks, tracks, stress, ruin, tokens, levels, or loop memory when those
  engines are in play

Graded engines pick clean, costly, or worse from the fiction already in the
chat and say why. The vow engine asks you to pick yes, no, or a twist unless
you ask the agent to choose.

## Engines

- `scene-moves` — clean, costly, or worse. The scene still changes.
- `position-clocks` — risk and impact first. Clocks of 4, 6, or 8. Stress
  can push, resist, and scar.
- `vows-progress` — a ten-box goal. Milestones fill it.
- `clue-threshold` — clues, then your theory.
- `ruin-push` — pushing a horror task marks ruin.
- `token-beats` — a strong move spends a token. A vulnerable move gains one.
- `visible-progression` — the stat line that changed.
- `stage-ranks` — a named stage changes what the character is.
- `loop-memory` — what the next loop keeps, loses, or locks.

## Usage

From the registry repository root:

```bash
npm run package:build -- --package maiconfz/narrative-rpg-starter
npm run package:validate-artifacts -- \
  --package maiconfz/narrative-rpg-starter \
  --version 1.0.0
```

The build script runs preflight validation before it writes `versions/`.
Do not edit files under `versions/` by hand.
