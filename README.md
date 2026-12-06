# Endless Rally

An endless Dakar-style desert racing game in a single HTML file. Raw WebGL, no dependencies, no build step, no menu: open it and you are already driving.

## Play

Open `index.html` in any modern browser, or serve the folder:

```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

Works on desktop and on phones (portrait and landscape).

## Features

- Endless road with a straight start, bends, and occasional tight corners, plus checkpoint gates ("bivouacs")
- Two cars: a red/white Dakar trophy truck and a white/red Mitsubishi Lancer Evolution VIII
- Manual and automatic gearbox, with reverse in both
- Tyre-based physics: slip angles, rear-wheel-drive traction and wheelspin, weight transfer, suspension travel
- ABS and stability assist, stronger above 170 km/h
- Per-car synthesized engine sound: supercharged turbo diesel V8 (truck), 2.0 L turbo petrol 4-cylinder (Evo)
- 7 camera views: chase, far chase, low chase, hood, cockpit, bumper, TV side
- Rival traffic, damage, day/night colour cycle

## Controls

| Action | Keyboard | Touch |
| --- | --- | --- |
| Steer | Left / Right | On-screen arrows, or TILT |
| Gas | Up | GAS |
| Brake | Down | BRAKE |
| Gear up / down (manual) | E or Shift / Q or Ctrl | Gear buttons |
| Auto / manual gearbox | T | Top bar button |
| Reverse (auto) | Hold Down when stopped | Hold BRAKE when stopped |
| Reverse (manual) | Q in 1st when stopped, E to leave | Gear down in 1st |
| Camera | C | CAM button |
| Switch car | V | Car button |
| Pause / sound | P / M | SND button |

## Notes

- The 3D models are embedded in `index.html` as compressed base64 data, so the file is about 1 MB.
- The car models come from third-party sources. Check their licences before redistributing the game publicly.
