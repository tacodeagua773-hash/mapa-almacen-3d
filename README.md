# Mapa 3D del Almacén

App web en 3D para localizar productos dentro de un almacén grande y hacer el
surtido de mercancía más rápido y con menos errores. Pensada para todo el
personal de bodega: se abre en el celular, se busca el producto y el mapa
marca su ubicación exacta con una ruta desde la entrada.

Hecha para **Abarrotes La Violeta** (Morelia, Michoacán).

## Qué hace

- Mapa 3D del almacén con pasillos (A42, A43, A44, A45, A48) y niveles.
- Buscador de productos por nombre.
- Al elegir un producto, marca su celda con un haz de luz y dibuja la ruta
  amarilla desde la entrada hasta el rack.
- Vista 3D, vista superior y reinicio. Funciona con mouse y con táctil.
- Datos reales de ejemplo: embarque S1000230120, con ubicaciones en formato
  `TPC-<pasillo>-<nivel>-<posición>` (ej. `TPC-A48-6-1`).

## Cómo se usa

1. Abre `index.html` en cualquier navegador moderno (celular o computadora).
2. Busca el producto o tócalo en la lista.
3. Sigue la línea amarilla hasta el pasillo y el haz marca la celda exacta.

No necesita instalación ni servidor: es un solo archivo HTML. Usa
[Three.js](https://threejs.org/) desde CDN para el 3D.

## Agregar productos

Edita el arreglo `PRODUCTS` en `index.html`: nombre, presentación y
ubicación `TPC-<pasillo>-<nivel>-<posición>`. Para agregar un pasillo nuevo,
añádelo al arreglo `AISLES` con su color en `AISLE_COLORS`.

## Estado

Proyecto nuevo, en desarrollo. Se busca que el personal de bodega lo use a
diario para surtir pedidos sin equivocarse.
