# Backup & Photo Archive Light Calculator · ARA 3586

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Works the light for archived photos: exposure value, ISO stops and equivalent aperture/shutter pairs.** Crystal, local-first, trilingual (EN/PT/ES).

## What it does

Works the light for archived photos: exposure value, ISO stops and equivalent aperture/shutter pairs. The demo is offline and deterministic: same input, same output, every time.

- One stop doubles or halves the light; EV counts those stops.
- Equivalent pairs keep the exposure and change the look: depth or motion.
- ISO does not create light; it amplifies what arrived, noise included.
- An ND filter buys slow shutter in bright light, stop by stop.

![Screenshot](assets/print.png)

## Run it

You need [Crystal](https://crystal-lang.org/install/) 1.10+ (no shards, stdlib only).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Then open <http://127.0.0.1:35860> — EN by default, PT/ES in the selector (preference saved).

## Real example (deterministic demo)

Inputs (see `exemplo/entrada.json`):

- **Aperture (f-number)** = `5.6`
- **Shutter (1/x s, enter x)** = `250.0`
- **ISO** = `200.0`
- **ND filter (stops)** = `0.0`

Outputs:

- **Exposure value EV (ISO 100)**: `12.94`
- **ISO stops above 100**: `1.0`
- **Equivalent shutter at f/8 (1/x)**: `122.5`
- **Equivalent aperture at 1/250 (f)**: `5.6`

```console
$ ./bin/ara3586 demo
Backup & Photo Archive Light Calculator
{"agent": "ara3586", "name": "Backup & Photo Archive Light Calculator", "inputs": [5.6, 250.0, 200.0, 0.0], "result": [12.94, 1.0, 122.5, 5.6]}
$ ./bin/ara3586 calculate 5.6 250.0 200.0 0.0 3
```

![Headline figure by variant](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3586","port":35860}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Architecture

Single Crystal program: pure calculation core, CLI, and a stdlib `HTTP::Server` bound to `127.0.0.1` only. The trilingual page (EN default, PT, ES, preference saved in `localStorage`) is embedded in the binary; the same formula runs in the browser, the CLI and `POST /api/calculate`, and specs pin all three to the same numbers.

## Privacy

Local-first and private: no account, no cloud, no telemetry, no external requests. Your numbers never leave this machine.

## Honest limits

Planning aid, not a light meter: exposure math is exact for the model (EV, stops, equivalent pairs), but real scenes, metering and taste decide the frame. Storage and print figures are estimates - verify backups and test prints. Your photos never leave this machine.

## Tests

`make check` runs `crystal tool format --check`, `crystal spec` (core math, variant factor, validation, trilingual page, linked READMEs, deterministic chart), the demo, a chart diff and a clean build.

## License

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
