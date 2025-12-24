# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Development Commands

This is a Cargo Workspace. All crates share a single `target/` directory at the root.

```bash
# From root directory
cargo run -p day_30           # run specific day
cargo check -p day_2          # check specific day
cargo fmt --all               # format all crates
cargo clippy --all -- -D warnings  # lint all crates

# Or from subdirectory
cd day_30 && cargo run

# Hot-reload (requires cargo-watch)
cargo watch -x "run -p day_30"
```

## Project Architecture

This is a 30-day Bevy roguelite game development challenge. Each `day_xx` folder represents incremental progress, with `day_30` being the final version.

**Tech Stack**: Bevy 0.16.1, Rust edition 2024, serde for save/load

### ECS Structure (in day_30/src/)

```
src/
├── main.rs           # App entry, plugin registration
├── constants.rs      # All game parameters (player stats, UI sizes, etc.)
├── components/       # ECS data (Player, Enemy, Health, Equipment, etc.)
├── systems/          # ECS logic (movement, attack, enemy AI, collision)
├── plugins/          # Feature modules (PlayerPlugin, EnemyPlugin, etc.)
└── resources/        # Global state (GameSession, SaveData, WorldBounds)
```

### Key Architectural Patterns

- **Plugin-based organization**: Each gameplay feature is a Bevy Plugin that registers its own systems, events, and resources
- **Event-driven communication**: Systems communicate via events (`AttackInputEvent`, `PlayerDamagedEvent`, `LevelAdvanceRequestEvent`)
- **Three-phase game state**: `MainMenu` -> `Playing` -> `Paused` (managed in `GameSession` resource)
- **Constants centralization**: All tunable values in `constants.rs` for easy balancing

### Core Game Systems

| System | Location | Purpose |
|--------|----------|---------|
| Input handling | `systems/input.rs` | Keyboard -> game events |
| Player movement | `systems/movement.rs` | Velocity-based movement |
| Combat | `systems/attack.rs` | Hit detection, damage calculation |
| Enemy AI | `systems/enemy.rs` | Patrol -> Chase -> Attack behaviors |
| World generation | `systems/world.rs` | Room layout, door placement |
| Save/Load | `resources/game_session.rs` | JSON serialization to `saves/` |

### Assets Structure

```
assets/
├── characters/     # Player and enemy sprites
├── environment/    # Background tiles
├── items/          # Potions, equipment
├── sounds/         # BGM and SFX
├── fonts/          # UI fonts
└── walls/, floors/, doors/  # Tileset variants
```

## Naming Conventions

- Files/modules: `snake_case`
- Structs/enums: `CamelCase`
- Constants: `SCREAMING_SNAKE_CASE`
- System functions: `<feature>_system` (e.g., `movement_system`, `attack_system`)

## Web Build Support

day_30 supports WASM builds. See `day_30/scripts/` for build scripts and `day_30/web/` for HTML template.

## Documentation

- `AGENTS.md` - Development conventions and guidelines
- `posts/` - Daily development journal entries
