# SPEC 02 — Fantasmas inician fuera del pen

> **Estado:** Aprobado
> **Depende de:** SPEC 01
> **Fecha:** 2026-12-31
> **Objetivo:** Hacer que los cuatro fantasmas aparezcan fuera de la jaula al iniciar y al reiniciar para que entren al mapa sin quedar atrapados.

## Alcance

**Dentro:**

- Ajustar las coordenadas de `GHOST_STARTS` en `src/js/maze.js` para que los 4 fantasmas arranquen en celdas transitables fuera del pen.
- Mantener la correspondencia de identidad/color ya definida: `blinky`, `inky`, `pinky`, `clyde`.
- Asegurar que el reinicio tras perder una vida use las mismas posiciones (comportamiento actual de `resetPositions()`).

**Fuera de alcance (para specs futuras):**

- Salida escalonada/clásica desde dentro del pen (Blinky fuera y otros esperando).
- Impedir que los fantasmas vuelvan a entrar al pen durante la partida.
- Cambios en la IA, velocidades, colisiones, puntuación, vidas o estados de juego.
- Cambios en la geometría del laberinto, la puerta (`3`) o el túnel.
- Tests automáticos.

## Modelo de datos

Esta feature no introduce nuevas estructuras de datos. Solo actualiza los valores de `GHOST_STARTS` en `src/js/maze.js`.

```js
const GHOST_STARTS = [
  { x: 13, y: 11, kind: 'blinky' }, // rojo
  { x: 14, y: 11, kind: 'inky' },   // cian
  { x: 12, y: 11, kind: 'pinky' },  // rosa
  { x: 15, y: 11, kind: 'clyde' },  // naranja
];
```

Convenciones (sin cambios): origen arriba-izquierda, coordenadas de celda enteras, fila 11 = corredor transitable sobre la puerta del pen.

## Plan de implementación

1. En `src/js/maze.js`, cambiar las coordenadas `y` de los 4 elementos de `GHOST_STARTS` de `14` a `11` (manteniendo `x` y `kind`).
2. Verificar que `createGame()` y `resetPositions()` en `src/js/game.js` no requieren cambios porque ya consumen `GHOST_STARTS`.
3. Prueba manual en navegador: abrir `src/index.html`, iniciar partida y confirmar que los 4 fantasmas se mueven por el mapa sin quedar encerrados en el pen.
4. Prueba manual de reinicio: dejar que un fantasma colisione con Pac-Man y confirmar que, al reubicar, los 4 fantasmas reaparecen en las nuevas posiciones fuera del pen.

## Criterios de aceptación

- [ ] `src/index.html` carga en navegador sin errores en la consola.
- [ ] Al iniciar la partida, aparecen exactamente 4 fantasmas en las celdas `(13,11)`, `(14,11)`, `(12,11)`, `(15,11)`.
- [ ] Al iniciar la partida, los 4 fantasmas se mueven por el mapa y ninguno queda encerrado dentro del pen.
- [ ] Tras perder una vida (y mientras queden vidas), los 4 fantasmas se reubican en esas mismas posiciones fuera del pen.
- [ ] La puerta del pen (`-`, tile `3`) y la geometría del laberinto permanecen sin cambios.
- [ ] El juego sigue terminando por `lives <= 0` (`lost`) o `dotsRemaining <= 0` (`won`) como antes.

## Decisiones

- **Sí:** mover los 4 `GHOST_STARTS` fuera del pen (opción A). Es el cambio mínimo, determinista y corrige el encierro reportado.
- **Sí:** usar fila 11, columnas 12-15 (corredor existente sobre la puerta). Mantiene a los fantasmas cerca del pen pero ya en el mapa.
- **Sí:** reutilizar las mismas posiciones en reinicio (`resetPositions()` ya usa `GHOST_STARTS`). Evita repetir el bug tras una colisión.
- **Sí:** mantener puerta/geometría sin cambios. No son necesarios para corregir el síntoma.
- **No:** salida escalonada desde dentro del pen. Más compleja y no fue solicitada.
- **No:** impedir reingreso al pen. Ajuste de IA separado; esta spec solo corrige el inicio.

## Riesgos

| Riesgo | Mitigación |
| --- | --- |
| Los 4 fantasmas arrancan juntos en el corredor y pueden tomar rutas similares al inicio | Aceptable para el MVP; la IA existente los separa tras pocas decisiones. No es regresión del bug reportado. |
| Una coordenada mal puesta podría caer en muro/puerta | Las celdas `(12-15,11)` son transitables (`.`) en `MAZE_STR`; verificar manualmente al cargar. |

## Qué **no** incluye esta spec

- Salida escalonada/clásica por temporizador desde dentro del pen.
- Bloqueo de reingreso de fantasmas al pen.
- Cambios de IA, movimiento, colisiones o reglas de juego.
- Cambios visuales/render.

Cada uno de esos temas, si llega a implementarse, debe hacerse en su propia spec.
