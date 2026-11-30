# Asteroids

Clon del clásico arcade **Asteroids** implementado en canvas HTML5 puro, sin dependencias ni bundler.

## Demo:

[Asteroids demo](https://klerith.github.io/claude-asteroids/)

## Descripción del juego

Nave espacial en un campo de asteroides con envolvimiento de bordes (el espacio es toroidal). Destruye asteroides para sumar puntos: los grandes se parten en medianos, los medianos en pequeños. Incluye power-ups especiales y tipos de asteroides únicos como la estrella fugaz...

## Power-ups

- **Disparo triple** — al destruir un asteroide grande junto con todos sus fragmentos, aparece un ítem. Recógelo con la nave para disparar 3 balas en abanico durante 10 segundos. El ítem desaparece tras 8 segundos si no lo recoges.
- **Bomba nova** — ítem escaso (aprox. 1 de cada 8 veces que se destruye un asteroide grande con todos sus fragmentos, en lugar del disparo triple). Recógelo y pulsa `B` para destruir de golpe todos los asteroides en pantalla. Es de un solo uso; los asteroides destruidos no se parten ni sueltan ítems. Se conserva al morir o al pasar de nivel.

## Tecnologías

- **HTML5 Canvas** — renderizado 2D
- **JavaScript (ES6+)** — lógica del juego en un solo archivo `game.js`
- Sin frameworks, sin bundler, sin dependencias

## Cómo correr

Abre `index.html` directamente en el navegador (doble clic), o usa un servidor local:

```bash
npx serve .
```

Luego visita `http://localhost:3000`.

## Controles

| Tecla     | Acción     |
| --------- | ---------- |
| `←` `→`   | Rotar nave |
| `↑`       | Propulsar  |
| `Espacio` | Disparar   |
| `B`       | Bomba nova |

## Puntuación

| Asteroide | Puntos |
| --------- | ------ |
| Grande    | 20     |
| Mediano   | 50     |
| Pequeño   | 100    |

## Características

- 3 vidas con invencibilidad temporal al reaparecer (parpadeo)
- Asteroides se parten en fragmentos más pequeños al ser destruidos
- Partículas de explosión al destruir asteroides
- Power-up de disparo triple con temporizador visible en el HUD
- Bomba nova de un solo uso con indicador en el HUD
