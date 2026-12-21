# Copia y archivo fotográfico · Calculadora de luz · ARA 3586

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Calcula la luz para fotos archivadas: valor de exposición, pasos de ISO y pares equivalentes apertura/velocidad.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Calcula la luz para fotos archivadas: valor de exposición, pasos de ISO y pares equivalentes apertura/velocidad. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Un paso duplica o divide la luz; el EV cuenta esos pasos.
- Los pares equivalentes mantienen la exposición y cambian el aspecto: profundidad o movimiento.
- El ISO no crea luz; amplifica lo que llegó, ruido incluido.
- Un filtro ND compra velocidad lenta con luz fuerte, paso a paso.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:35860> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Apertura (número f)** = `5.6`
- **Velocidad (1/x s, escribe x)** = `250.0`
- **ISO** = `200.0`
- **Filtro ND (pasos)** = `0.0`

Salidas:

- **Valor de exposición EV (ISO 100)**: `12.94`
- **Pasos de ISO sobre 100**: `1.0`
- **Velocidad equivalente a f/8 (1/x)**: `122.5`
- **Apertura equivalente a 1/250 (f)**: `5.6`

```console
$ ./bin/ara3586 demo
Backup & Photo Archive Light Calculator
{"agent": "ara3586", "name": "Backup & Photo Archive Light Calculator", "inputs": [5.6, 250.0, 200.0, 0.0], "result": [12.94, 1.0, 122.5, 5.6]}
$ ./bin/ara3586 calculate 5.6 250.0 200.0 0.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3586","port":35860}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no fotómetro: la matemática de exposición es exacta para el modelo (EV, pasos, pares equivalentes), pero la escena real, la medición y el gusto deciden el fotograma. Almacenamiento e impresión son estimaciones: verifica copias e impresiones de prueba. Tus fotos nunca salen de esta máquina.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (35xx · Photography, Light & Image).
