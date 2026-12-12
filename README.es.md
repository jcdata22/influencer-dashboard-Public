# Dashboard de la influencer

Dashboard que consolida comisiones, ventas, conversión y engagement de Instagram, TikTok y YouTube. Los datos son de ejemplo.

## Qué responde
- ¿Cuánto genero en comisiones? → 3.285 € (15 % de 21.900 € vendidos)
- ¿Qué productos generan más ingresos? → Producto A
- ¿Qué tan bien convierten los anuncios? → 0,082 % (ventas / alcance)
- ¿Qué plataforma da mejor retorno? → TikTok, 4,45x (comisiones / costes)
- ¿Cuál es el engagement por plataforma y producto? → Tablas del bloque "Detalle"

## Estructura
1. **KPIs:** comisiones, ventas, conversión, engagement y retorno.
2. **Drivers:** comisiones por plataforma, por producto y embudo de conversión.
3. **Detalle:** tablas de plataformas y productos, y alertas.

## Tecnologías
- HTML semántico (`header`, `nav`, `main`, `section`, `article`, `table`)
- Tailwind CSS v4 (CDN `@tailwindcss/browser@4`), sin CSS personalizado

## Responsive (mobile first)
Las media queries están hechas con los prefijos de Tailwind:
- Base (móvil): todo en 1 columna
- `sm:` (640px): KPIs en 2 columnas
- `md:` (768px): KPIs en 3 columnas, drivers en 2 y cabecera en fila
- `lg:` (1024px): KPIs en 5 columnas y drivers en 3

## Cómo verlo
Abre `index.html` en el navegador o usa la extensión Live Preview de VS Code.


