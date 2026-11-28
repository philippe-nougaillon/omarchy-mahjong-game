# Mahjong for Omarchy Game Vibes

A clean, flat 2D Mahjong Solitaire game inspired by GNOME Mahjongg, built for [Omarchy](https://omarchy.org/) **Game Vibes**.

## Features

- Pure 2D HTML5 Canvas rendering — crisp tiles at 60 FPS with no WebGL required
- Follows your Omarchy desktop theme automatically (light and dark modes)
- 3 guaranteed-solvable 144-tile layouts: **Turtle**, **Pyramid**, and **Fortress**
- Hint (`H`), Undo (`U`), and Reshuffle (`R`, 3 per game)
- Keyboard + mouse play, synthesized sound effects, and best-time tracking

## Install on Omarchy

From the Omarchy menu (**Install > Gaming > Game Vibes**), or via CLI:

```bash
omarchy games vibes install https://github.com/philippe-nougaillon/omarchy-mahjong-game
```

## Controls

| Key | Action |
|---|---|
| Mouse / Arrows / WASD | Aim cursor over tiles (`← →` picks layout on title screen) |
| Click / Space / Enter | Select or match free tile |
| Right-click | Deselect current tile |
| `H` | Show a matching pair hint |
| `U` / `Backspace` | Undo last match |
| `R` | Reshuffle remaining tiles (3 per game) |
| `Esc` / `P` | Pause / Resume (`Q` while paused returns to Game Vibes) |
| `M` | Sound on or off |
| `?` | Controls help |
