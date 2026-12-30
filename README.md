# learning-blood

Learning the Blood language: a simple tower defense game.

This is a small terminal game written in [Blood](https://blood-lang.org/) **0.0.28**. Enemies walk a fixed dirt road. You spend gold on towers, towers shoot the creep furthest along the path, leaked enemies cost lives, and you win after four waves.

A native `pkg/ui` / browser build was the first plan. On this Linux setup Blood's UI needs Clang 19+, `wgpu-native`, and a working `wasm-ld`. Those were missing, so the playable build is the terminal fallback.

## Install Blood

```sh
curl -fsSL https://blood-lang.org/install.sh | sh
export PATH="$HOME/.blood/bin:$PATH"
blood --version   # should print 0.0.28
```

The compiler pin lives in `package.blood` (`toolchain: "0.0.28"`).

## Build, test, play

```sh
export PATH="$HOME/.blood/bin:$PATH"
blood test
blood build -o ./tower-defense
./tower-defense
```

Or run without writing a binary:

```sh
blood run
```

### How to play

| Command | What it does |
|---|---|
| `place X Y` | Build a tower on grass. Costs 25 gold. |
| `start` | Send the next wave. |
| `help` | Show the command list. |
| `quit` | Leave. |

You start with 50 gold and 8 lives. Towers cannot sit on the path (`#`, `S`, `X`). Place them beside the road, for example `place 2 2` and `place 2 4`, then `start`. Kills pay 8 gold, so add more towers between later waves.

Map keys: `S` start, `X` exit, `#` path, `T` tower, `E` enemy, `.` grass.

## Hosting

This playable build is a native terminal program. It is not a browser app, so there is no static folder of `index.html` plus wasm/js for a Render free static site.

If a later Blood UI/WASM build lands, it should emit a folder of static files (`index.html`, `.wasm`, and `.js`) that Render can serve as a static site. At that point this README should name the build command and the publish directory.

## What I learned about Blood

- **Ownership.** Function parameters borrow by default. `mut game: Game` is an exclusive borrow, so `place_tower` and `tick` can edit the same game without a garbage collector. Returning a `Vec` moves it. Copy types use `@derive(Copy)`.
- **Effects.** `needs { std.sys.Stdio }` lists the services a function uses. `main` wires them with `provide { std.sys.Host }`. Tests can swap those services later without changing game logic.
- **Failures.** `place_tower` uses `fails { PlaceError }` instead of a result value. Callers write `place_tower(...)?` or `try { ... } catch { e => ... }`.
- **`@derive`.** `@derive(Copy, Eq)` writes copy and equality for `Cell`, `Enemy`, `Tower`, and the small enums. Blood does not want a hand-written `clone` impl.
- **No imports.** Files in one package share a namespace. `std.text.trim` and `std.num.parse_u64` are named in full.
- **Tests.** `blood test` runs `test "..."` blocks. Game rules live in `game.blood` so pathing, waves, targeting, and gold can be checked without a terminal.
- **Tooling.** `blood check` typechecks, `blood lint` catches unused exports and silent catches, and `blood build` makes a native binary. The language is still pre-alpha, so the installed docs beat memory.

## Files

- `game.blood` — map, waves, targeting, economy, ASCII render
- `game_tests.blood` — `blood test` coverage for those rules
- `main.blood` — terminal command loop
- `package.blood` — package name, entry, Blood 0.0.28 pin
