# Maracaibo · 7:00 PM

Prototipo de terror y supervivencia 2D con vista cenital, ambientado en un Maracaibo sin electricidad. Todo el arte, el mapa y el audio se generan por código dentro de un único `index.html`: no usa imágenes, librerías ni archivos de sonido externos.

La ciudad se apagó a las 7:00 PM. Solo una luz sigue ardiendo al otro lado del centro: la iglesia abandonada. Cruza las calles, evita lo que se mueve en la oscuridad y llega hasta ella.

## Cómo jugar

Abre `index.html` en un navegador moderno (Chrome, Edge o Firefox) y pulsa **EMPEZAR (7:00 PM)**. Ese clic también desbloquea el audio del navegador.

También puedes levantarlo con un servidor local:

```bash
python -m http.server 8000
# luego abre http://localhost:8000
```

Se recomienda usar audífonos.

## Controles

| Tecla | Acción |
| --- | --- |
| `WASD` / flechas | Moverse |
| Ratón | Apuntar la linterna |
| `Shift` | Correr (consume aliento y hace ruido) |
| `F` | Encender / apagar la linterna |
| `M` | Silenciar / activar audio |
| `Esc` | Pausa |
| `R` | Reiniciar tras morir o ganar |

## Objetivo

Llega al refugio de la iglesia abandonada. Si cualquier criatura te toca, la partida termina y puedes reintentar de inmediato.

## Enemigos

| Criatura | Comportamiento |
| --- | --- |
| **La Llorona** | Persigue el ruido. Correr la atrae desde lejos; su lamento llega con dirección estéreo. |
| **El Wendigo** | Patrulla despacio, pero carga si lo ilumina la linterna. |
| **El Caballo Desollado** | Recorre la avenida a gran velocidad y detecta a distancia. |
| **El Demogorgon** | Acecha en una esquina oscura de la plaza y ataca cuando te acercas. |
| **La Criatura Lovecraftiana** | Vaga de forma errática y distorsiona la pantalla cuando está cerca. |

## Características

- Mapa urbano de 64 × 48 tiles con calles, aceras, plazas, callejones, edificios coloniales e iglesia.
- Oscuridad total con linterna direccional, sombras por raycasting, parpadeo, niebla y grano.
- IA con patrullas, persecución, búsqueda y pathfinding A*.
- Audio 100 % procedural con Web Audio: drones disonantes, sub-bajo, ruido filtrado, pasos, lamentos, rugidos, latidos y golpes de susto.
- Efectos de tensión: latido y viñeta roja según la amenaza, interferencia de la criatura, flashes y sacudida de cámara.
- Pantalla de inicio, pausa, Game Over y victoria, con reinicio rápido.
- Un solo archivo, sin dependencias ni recursos externos.

## Detalles técnicos

- Render con Canvas 2D; la ciudad estática se pre-renderiza en un canvas fuera de pantalla.
- Visibilidad de la linterna por raycasting y máscara de oscuridad con `destination-out`.
- Navegación de enemigos con A* sobre la cuadrícula y movimiento con colisiones circulares.
- Audio generado en tiempo real con osciladores, buffers de ruido, filtros y paneo estéreo.
- Paleta: `#07080A`, `#16181D`, `#232124`, `#D4C38B`, `#5E1216`, `#3B4D42`, `#8A795D`.
- Verificado en Edge headless vía CDP: inicio, audio, pausa, linterna, detección de los cinco enemigos, ruta completa a la iglesia, victoria, muerte, reintento y cambio de resolución sin errores de ejecución.

## Estructura

```
.
├── index.html   # Juego completo (HTML + CSS + JavaScript)
└── README.md
```
