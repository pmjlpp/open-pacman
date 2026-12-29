# SPEC 01 — Cuatro fantasmas con comportamientos clásicos

> **Estado:** Aprobado
> **Depende de:** ninguna
> **Fecha:** 2026-12-17
> **Objetivo:** Ampliar el juego a cuatro fantasmas con estrategias de IA distintas, incluyendo un perseguidor agresivo.

## Alcance

**Dentro:**

- Cuatro fantasmas en `GHOST_STARTS` con identidades y tipos: `blinky`, `pinky`, `inky`, `clyde`.
- Una estrategia de selección de dirección por tipo.
- Blinky persigue agresivamente con distancia Manhattan a la celda actual de Pac-Man.
- Pinky, Inky y Clyde siguen las reglas clásicas resumidas abajo.
- `render.js` seguirá dibujando cuatro fantasmas usando los colores existentes.

**Fuera de alcance (para specs futuras):**

- Power pellets, modo asustado ni "eat ghost".
- Nuevos estados de juego, vidas, marcador o niveles.
- Cambios en el laberinto, túnel, colisiones ni movimiento de Pac-Man.
- Tests automáticos o framework de testing.

## Modelo de datos

Cada entrada de `GHOST_STARTS` tendrá `{ x, y, kind }` con `kind` en `blinky | pinky | inky | clyde`. `game.ghosts` conservará la misma forma actual y añadirá un cuarto objeto.

Objetivos de IA, calculados en coordenadas de celda:

- `blinky`: `{ x: Math.round(p.x), y: Math.round(p.y) }`.
- `pinky`: 4 celdas en la dirección `p.dir`, aplicando `DIRS[ p.dir ]`.
- `inky`: `pinkyTarget + (pinkyTarget - blinkyPosition)`; usa la posición actual de Blinky como referencia.
- `clyde`: objetivo agresivo si la distancia Manhattan a Pac-Man es mayor o igual que 8; si es menor, objetivo aleatorio/evasivo.

Se mantiene la convención actual: origen arriba-izquierda, celdas enteras, movimiento en pasos fraccionales.

## Plan de implementación

1. Añadir el cuarto `GHOST_STARTS` en `src/js/maze.js`, conservando el cuarto color existente de `render.js`.
2. Renombrar/actualizar los tipos de `GHOST_STARTS` a `blinky`, `pinky`, `inky` y `clyde`, manteniendo la inicialización genérica de `createGame()`.
3. Extraer en `src/js/game.js` una función común de "elegir dirección hacia un objetivo" con las reglas actuales: no reversa, `canMove`, distancia Manhattan y reversa forzada en callejón.
4. Implementar los cuatro cálculos de objetivo dentro de `decideGhost()` o helper(s) cercanos, usando los datos de `game.pacman` y, para Inky, la posición de Blinky.
5. Verificar en navegador que el juego carga sin errores y que los cuatro fantasmas se mueven de forma distinguishable.

## Criterios de aceptación

- [ ] `src/index.html` carga en navegador sin errores en la consola.
- [ ] Aparecen exactamente 4 fantasmas con los colores ya definidos en `GHOST_COLORS`.
- [ ] Iniciar y reiniciar una partida crea 4 fantasmas con los 4 tipos distintos.
- [ ] Blinky elige en cada celda alineada una dirección que reduce su distancia Manhattan a la celda de Pac-Man cuando existe alguna opción válida.
- [ ] Pinky apunta 4 celdas por delante de Pac-Man según su dirección.
- [ ] Inky calcula su objetivo usando la posición de Blinky y el objetivo de Pinky.
- [ ] Clyde persigue cuando está lejos y cambia a comportamiento aleatorio/evasivo cuando está cerca.
- [ ] Los cuatro fantasmas no se detienen permanentemente en su celda de inicio.
- [ ] El juego termina por `lives <= 0` o `dotsRemaining <= 0` como antes.

## Decisiones tomadas y descartadas

- **Sí:** patrón clásico Blinky/Pinky/Inky/Clyde. Es familiar y hace que las cuatro diferencias sean verificables.
- **Sí:** Blinky con Manhattan directo a la celda actual de Pac-Man. Es la forma más simple de "persecución agresiva" en este grid.
- **Sí:** reutilizar los 4 colores actuales de `render.js`. Evita cambiar el renderer.
- **No:** A* por el laberinto. Añadiría complejidad y no es necesario para el MVP.
- **No:** power pellets ni modo asustado. Pertenecen a otra spec.
- **No:** tests automáticos. El repo no tiene framework de tests y se acordó verificación manual.

## Riesgos

- En spawn todos los fantasmas están juntos; sus primeras decisiones pueden parecer iguales hasta que se separan. Criterio: no exigir rutas distintas en el primer frame, solo comportamientos distintos tras unos segundos.
- Un objetivo fuera del laberinto o detrás de la puerta puede hacer que un fantasma se quede parado. Mitigación: la selección de dirección sigue filtrando por `canMove` y permite reversa solo cuando no hay otra salida.

## Qué **no** incluye esta spec

- Modos asustado/comestible.
- Cambios de laberinto.
- Sistema de niveles o puntuaciones extras.
- Tests automatizados.

Cada uno de esos temas, si llega a implementarse, debe hacerse en su propia spec.
