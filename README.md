# Mapa 3D del Almacén

App web en 3D para localizar productos dentro de un almacén grande y hacer el
surtido de mercancía más rápido y con menos errores. Pensada para todo el
personal de bodega: se abre en el celular, se busca el producto (o su
ubicación) y el mapa marca su lugar exacto con una ruta desde la entrada.

Hecha para **Abarrotes La Violeta** (Morelia, Michoacán).

## El almacén

- **6 pasillos: A, B, C, D, E, F**, cada uno con su color.
- Cada pasillo tiene **una fila de ubicaciones arriba (N) y otra abajo (S)**.
- **Racks de 3 alturas** (niveles 1–3).
- **10 posiciones** por fila.
- Total: **360 ubicaciones**, con **300 productos** (9 reales + 291 de
  demostración) y 60 libres.
- **Área de carga** junto a la entrada, con andén y tarimas.

## Código de ubicación

Formato: `<Pasillo><Altura>-<Posición><Lado>` — ejemplo: `A2-05N`

- **Letra** = pasillo (A–F)
- **Número después de la letra** = altura / nivel del rack (1–3)
- **Posición** = bahía dentro del pasillo (01–10)
- **Lado** = `N` (fila de arriba) o `S` (fila de abajo)

Ejemplos: pasillo A, ubicaciones `A1-01N`, `A2-01N`, `A3-01N` (alturas 1, 2 y 3
en la misma bahía).

## Qué hace

- Mapa 3D con los 6 pasillos, racks, números de posición en el piso, área de
  carga y entrada.
- **Buscador por producto**: escribe el nombre y toca el resultado.
- **Buscador por ubicación**: escribe el código (ej. `A2-05N`) y el pasillo se
  pinta de **amarillo**, con el haz marcando la celda exacta y la ruta
  amarilla desde la entrada.
- Al elegir un producto se muestra su pasillo, altura, posición y lado.
- Vista 3D, vista superior y reinicio. Funciona con mouse y con táctil.

## Cómo se usa

1. Abre `index.html` en cualquier navegador moderno (celular o computadora),
   o usa la página publicada con GitHub Pages.
2. Busca el producto por nombre o escribe su ubicación.
3. Sigue la línea amarilla desde la entrada hasta el rack. El haz marca la
   celda exacta.

No necesita instalación ni servidor: es un solo archivo HTML. Usa
[Three.js](https://threejs.org/) desde CDN para el 3D.

## Agregar productos

Edita el arreglo `PRODUCTS` en `index.html`: nombre, presentación y ubicación
con el formato de arriba. Los productos ficticios se generan solos en el
código (semilla fija) para la demostración; para uso real, sustitúyelos por
el catálogo del almacén.

## Estado

Proyecto nuevo, en desarrollo. Se busca que el personal de bodega lo use a
diario para surtir pedidos sin equivocarse.
