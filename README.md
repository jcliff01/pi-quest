# Pi Quest

An interactive, game-style introduction to the Raspberry Pi for a teenager who already knows Python and gaming.

Open `index.html` (English) or `vi.html` (Tiếng Việt) in a browser. No install. The switch in the top bar flips language and keeps your place; XP is shared.

- **The board** – click every part of a drawn Raspberry Pi 5 to earn XP
- **History** – from the 2006 idea to 77 million sold
- **Models** – Pi 5, Zero 2 W, Pico 2, Pi 500
- **Projects** – 12 ideas, filterable by Gaming, Python, Hardware, Network, AI
- **TV console guide** (`console.html`) – full build for a Batocera game-and-movie console: parts, 8 tick-off steps (XP), what runs, upgrades, fixes
- **Python lab** – run gpiozero programs on a simulated breadboard (includes a reaction-time game)
- **Arcade** – Snake on an 8×8 Sense HAT-style LED grid, with the real Python version beside it
- **Terminal** – a pretend Pi shell to practise Linux commands
- **Setup** – first boot, step by step
- **Project picker** and **Boss fight** trivia

XP, achievements and the Snake high score are saved in the browser only. 8-bit sound effects (with a mute button), confetti, and a few hidden extras for whoever goes looking.

To host it: Settings → Pages → Deploy from a branch → `main` / root.

## Vietnamese version

`vi.html` and `console-vi.html` are generated from `index.html` and `console.html`. After editing an English page, run:

```
python3 tools/build_vi.py
```

It stops and lists any English sentence that changed, so add or update its translation in `tools/build_vi.py` and run it again.
