# NEON GRID smoke test

## Run

From this directory, start any static server, for example:

```powershell
python -m http.server 8080
```

Open <http://localhost:8080/> in desktop Chrome or Edge. WebAudio unlocks on the first interaction.

## Manual checklist

- [ ] Page loads with the isometric cyber-city, glowing S-road, portal, core, buildings, pads, HUD, bloom, scanlines, and no console errors/warnings.
- [ ] Select a pad; all four tower cards show cost, damage, range, and rate. Build each tower type and confirm its distinct model/color/attack behavior.
- [ ] Select a tower; upgrade twice and confirm visual rings plus changed stats. Sell it and receive 65% of total spend.
- [ ] Hover/select a tower and confirm its translucent range ring.
- [ ] Let the countdown expire, then use CALL between later waves and confirm the displayed early bonus.
- [ ] Confirm Scooter, Sedan, Truck, Glitch (briefly phases invisible/untargetable), and the wave-5 boss appear with HP bars and distinct silhouettes.
- [ ] Confirm Neon bolts, ramping Laser beam, Bass area pulse/slow, Holo stall, death shards, leak feedback, and rewards.
- [ ] Toggle 1x/2x and pause; countdowns, spawns, motion, cooldowns, phases, stalls, and effects all follow game time.
- [ ] Toggle mute, then verify build/shoot/kill/error/wave/leak sounds are silenced and restored.
- [ ] Allow a leak and confirm lives decrease (boss costs 5). Reach zero lives and confirm game-over/restart.
- [ ] Use `__ng.addGold(5000)` and `__ng.spawnWave()` in DevTools to accelerate a run; survive wave 20 and confirm victory/final score.
- [ ] Resize the browser; verify the canvas remains pixelated and HUD/panel remain usable.

## Debug hooks

`window.__ng` exposes `state`, `spawnWave()`, `spawnEnemy(type)`, `addGold(amount)`, and `setSpeed(1|2)`.
