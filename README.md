# PocketArena — Pokémon Battle Simulator

PocketArena is a small, browser-based, turn-based Pokémon battle prototype. It currently demonstrates a sample battle between Charizard and Blastoise, with move selection by touch/mouse, keyboard, or a compatible gamepad.

## Current features

- Sample Charizard vs. Blastoise battle with four moves per Pokémon.
- Turn order based on the configured Speed values.
- Basic damage calculation with a random damage modifier and move accuracy checks.
- A simplified healing action for moves marked as curative.
- Battle log and HP bars.
- Reset button to restart the sample battle.
- Keyboard navigation with arrow keys and Enter/Space.
- Gamepad navigation using D-pad up/down and the A button.

## Run locally

There is no build step or dependency installation for this prototype.

1. Clone or download the repository.
2. Open `index.html` in a modern browser.
3. Select a move to take a turn.

A static local web server can also be used, for example:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Battle interface and controls |
| `style.css` | Responsive presentation |
| `app.js` | Sample Pokémon data, turn logic, damage, UI, keyboard, and gamepad input |
| `package-info.txt` | Original project-generation note |
| `LICENSE` | MIT license |

## Controls

| Input | Action |
| --- | --- |
| Tap/click a move | Use that move |
| Arrow keys | Change selected move |
| Enter or Space | Confirm selected move |
| Gamepad D-pad up/down | Change selected move |
| Gamepad A (button 0) | Confirm selected move |
| Next button | Run a CPU-selected test turn |
| Reset button | Restore the sample battle |

The B gamepad button is not currently implemented, despite being shown in the on-screen help.

## Known limitations

This is a demonstration, not a full Pokémon battle simulator. It currently has fixed sample combatants, simplified move effects, no type effectiveness, no status conditions, no switching, no team selection, and no persistent save system. The CPU move choice is random. The Next button is a testing control rather than a full turn-based opponent phase.

The battle engine is intentionally lightweight and does not reproduce the official Pokémon damage formula or every in-game battle rule.

## License and trademarks

Licensed under the [MIT License](LICENSE).

This is an independent fan-made project and is not affiliated with, endorsed by, or sponsored by Nintendo, Game Freak, or The Pokémon Company. Pokémon names and related marks belong to their respective owners.
