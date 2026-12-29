# Chess GUI (C + raylib)

A two-player chess game written in C, with a graphical interface made with [raylib](https://www.raylib.com/).

## Features

- Legal move checks for every piece, including path blocking
- Check, checkmate and stalemate detection
- En passant
- A pawn promotion menu
- Moves that would leave your own king in check are refused

## Building

You need raylib installed. The VS Code tasks assume `C:/raylib` and its bundled `w64devkit` compiler.

```bash
make RAYLIB_PATH=C:/raylib/raylib
./game
```

Or open `main.code-workspace` in VS Code and run the build task.

## Credits

The piece sprites are in `resources/`. See `resources/LICENSE`.
