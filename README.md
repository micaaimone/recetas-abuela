# Las recetas de Ana

Página con las recetas manuscritas de la abuela: lectura continua, buscador por nombre y filtro Salados / Dulces.

## Cómo está armada

- `index.html`: toda la página (HTML + CSS + JS, sin dependencias).
- `recetas.json`: lista de recetas (id, título, tipo, palabras extra para buscar, imagen).
- `img/`: una imagen por receta (la letra de la abuela, con fondo transparente).
- `icons/`: iconos decorativos.

## Probarla en tu compu

    python3 -m http.server 8000

y abrir http://localhost:8000

## Publicarla en Vercel

1. En Vercel: **Add New → Project** e importar este repositorio.
2. *Framework Preset*: **Other**. Sin *Build Command* y sin *Output Directory* (se sirve la raíz tal cual).
3. **Deploy**. En *Settings → Domains* se puede cambiar el nombre de la dirección.

La página lleva `noindex` y `robots.txt` para que Google no la muestre.
