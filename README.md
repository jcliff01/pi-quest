# Pi Quest

An interactive, game-style introduction to the Raspberry Pi for a teenager who already knows Python and gaming.

Open `index.html` (English) or `vi.html` (Tiếng Việt) in a browser. No install. The switch in the top bar flips language and keeps your place; XP is shared.

- **The board** – click every part of a drawn Raspberry Pi 5 to earn XP
- **History** – from the 2006 idea to 77 million sold
- **Models** – Pi 5, Zero 2 W, Pico 2, Pi 500
- **Projects** – 12 ideas, filterable by Gaming, Python, Hardware, Network, AI
- **Python lab** – run gpiozero programs on a simulated breadboard (includes a reaction-time game)
- **Terminal** – a pretend Pi shell to practise Linux commands
- **Setup** – first boot, step by step
- **Project picker** and **Boss fight** trivia

XP and achievements are saved in the browser only.

To host it: Settings → Pages → Deploy from a branch → `main` / root.

## Vietnamese version

`vi.html` is generated from `index.html`. After editing the English page, run:

```
python3 tools/build_vi.py
```

It stops and lists any English sentence that changed, so add or update its translation in `tools/build_vi.py` and run it again.
