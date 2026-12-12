# SPEC 01 — Cuatro fantasmas con personalidades propias

> **Estado:** Approved
> **Depende de:** —
> **Fecha:** 2026-12-12
> **Objetivo:** Reemplazar los 2 fantasmas actuales por 4 fantasmas, cada uno con una personalidad de persecución distinta, incluido Blinky que persigue agresivamente a Pac-Man.

## Alcance

**Dentro:**

- 4 fantasmas definidos en `src/js/maze.js` (`GHOST_STARTS`) con `kind` clásico: `blinky`, `pinky`, `inky`, `clyde`.
- Cuatro personalidades implementadas con targeting por distancia Manhattan en cada cruce:
  - **Blinky:** apunta al tile actual de Pac-Man (persecución agresiva directa).
  - **Pinky:** apunta 4 celdas por delante de Pac-Man según su dirección.
  - **Inky:** apunta al punto opuesto a Blinky respecto a 2 celdas por delante de Pac-Man (`2*pivote - blinky`).
  - **Clyde:** si está a más de 8 celdas Manhattan, persigue a Pac-Man; si está a 8 o menos, huye a la esquina inferior-izquierda.
- Secuencia determinista de salida de la pen: cada fantasma sube por su columna hasta la fila 11 y recién entonces activa su personalidad.
- Al perder una vida, los 4 vuelven a la pen y repiten la salida explícita.
- Color distinto por `kind` en `src/js/render.js`.
- Todos los fantasmas con la misma velocidad (`GHOST_SPEED = 0.1`).

**Fuera de alcance (para futuras specs):**

- Modo scatter periódico (alternancia persecución/retirada a esquinas).
- Modo asustado (`frightened`) y power pellets.
- Pathfinding real por pasillos (BFS/A*) en lugar de Manhattan.
- Velocidades distintas por personalidad.
- Temporizadores escalonados de salida estilo arcade.
- Cambios en puntaje, vidas, condición de victoria o dibujo del laberinto.

## Modelo de datos

```js
// src/js/maze.js
const GHOST_STARTS = [
  { x: 13, y: 13, kind: 'blinky' }, // rojo, persecución directa
  { x: 14, y: 13, kind: 'pinky' },  // rosa, emboscada
  { x: 13, y: 15, kind: 'inky' },   // cian, flanqueo
  { x: 14, y: 15, kind: 'clyde' },  // naranja, errático
];
const PEN_EXIT_ROW = 11; // fila sobre la puerta; allí el fantasma queda "activo"
```

```js
// src/js/game.js — objeto de cada fantasma en createGame()
{
  x, y,
  dir: 'up',
  speed: GHOST_SPEED, // 0.1
  kind: 'blinky' | 'pinky' | 'inky' | 'clyde',
  state: 'exiting' | 'active',
}
```

```js
// src/js/game.js — constantes de personalidad
const PINKY_AHEAD = 4;
const INKY_AHEAD = 2;
const CLYDE_RADIUS = 8;
const CLYDE_CORNER = { x: 0, y: 30 }; // esquina inferior-izquierda

// src/js/render.js — color por kind
const GHOST_COLORS = {
  blinky: '#ff0000',
  pinky:  '#ffb8ff',
  inky:   '#00ffff',
  clyde:  '#ffb852',
};
```

Notas:

- Se conservan las coordenadas fraccionarias y el contrato de `aligned()` (decidir dirección solo en celdas alineadas).
- El targeting se calcula en cada cruce con la posición/dirección actuales de Pac-Man y, para Inky, con la posición actual de Blinky (`game.ghosts`).

## Plan de implementación

1. En `src/js/maze.js`, reemplazar `GHOST_STARTS` por las 4 entradas con `kind` y exportar `PEN_EXIT_ROW`. Prueba manual: la página carga y se dibujan 4 fantasmas (aún con comportamiento previo).
2. En `src/js/game.js`, añadir `state: 'exiting'` en `createGame` y `resetPositions`, y en `moveGhost` hacer que un fantasma `exiting` suba por su columna hasta `PEN_EXIT_ROW`, donde pasa a `active`. Prueba manual: los 4 salen de la pen hacia arriba.
3. En `src/js/game.js`, añadir `targetFor( game, g )` con las 4 personalidades y reescribir `decideGhost` para elegir, entre las direcciones válidas (sin reversa salvo callejón), la de menor distancia Manhattan al objetivo. Prueba manual: se distinguen los 4 comportamientos.
4. En `src/js/render.js`, cambiar el color de cada fantasma a `GHOST_COLORS[ g.kind ]`. Prueba manual: rojo, rosa, cian y naranja.

## Criterios de aceptación

- [ ] La página carga sin errores en consola y se dibujan exactamente 4 fantasmas.
- [ ] Cada fantasma tiene color propio: Blinky rojo, Pinky rosa, Inky cian, Clyde naranja.
- [ ] Blinky elige en cada cruce la dirección que reduce la distancia Manhattan al tile actual de Pac-Man.
- [ ] Pinky apunta a la celda 4 posiciones por delante de Pac-Man, según su dirección.
- [ ] Inky usa la posición de Blinky y apunta a `2*pivote - blinky`, con `pivote` = 2 celdas por delante de Pac-Man.
- [ ] Clyde persigue a Pac-Man cuando está a más de 8 celdas Manhattan y huye hacia `(0,30)` cuando está a 8 o menos.
- [ ] Los 4 fantasmas suben y salen de la pen antes de activar su personalidad.
- [ ] Ningún fantasma da media vuelta salvo cuando no hay otra salida.
- [ ] Los 4 fantasmas se mueven a la misma velocidad (`0.1`).
- [ ] Al perder una vida, los 4 vuelven a la pen y repiten la salida.
- [ ] Puntaje, vidas, condición de victoria y túnel siguen funcionando igual.

## Decisiones tomadas y descartadas

- **Sí:** personalidades clásicas de Pac-Man. Reutilizan la lógica greedy Manhattan ya existente y dan comportamientos claramente distintos.
- **Sí:** persecución directa al tile actual para Blinky (sin aumentar velocidad). Mantiene el balance y cumple "agresivo" como targeting constante.
- **No:** pathfinding BFS/A*. La distancia Manhattan sobre direcciones válidas basta para este MVP.
- **No:** scatter y frightened. Requieren modos temporales y power pellets; quedan para otra spec.
- **Sí:** salida explícita por columna fija hasta `PEN_EXIT_ROW`. Determinista y verificable, sin temporizadores.
- **Sí:** misma velocidad para los 4. La diferenciación es por comportamiento.
- **Sí:** `kind` en inglés (`blinky`/`pinky`/`inky`/`clyde`) con color por `kind` en render. Alinea datos y dibujo.
- **Sí:** al perder vida, reinician pen y re-salida. Consistente con el estado inicial.

## Riesgos

| Riesgo | Mitigación |
| --- | --- |
| Fantasmas superpuestos al salir por las mismas columnas | Aceptable visualmente (estilo arcade); salen desde filas distintas. |
| Inky necesita a Blinky | Blinky siempre existe en `GHOST_STARTS`; `targetFor` lo lee de `game.ghosts`. |
| Greedy Manhattan puede quedar oscilando | Se mantiene la regla de no reversa salvo callejón, igual que la lógica actual. |

## Qué **no** está en esta spec

- Modo scatter ni modo asustado.
- Power pellets.
- Pathfinding real por pasillos.
- Velocidades o temporizadores distintos por fantasma.
- Cambios en puntaje, vidas o laberinto.

Cada uno, si llega, va en su propia spec.
