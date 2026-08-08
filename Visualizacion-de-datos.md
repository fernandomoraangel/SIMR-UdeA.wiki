# Visualización de datos

Herramientas para analizar el conjunto del catálogo de forma visual. Son públicas: no se necesita sesión para consultarlas.

---

## Grafo de base de datos

**Acceso:** Público · **Ruta:** `/graph`

Visualiza todo el grafo de la base: nodos de obras, actores, recursos, géneros, materias y más, unidos por sus relaciones. Haz clic en un nodo para ir a su ficha.

**Utilidades:** Gráfico de fuerzas D3, Zoom, desplazamiento y arrastre, Tooltip de nodos, Filtrado por entidad


## Mapa visualizador global

**Acceso:** Público · **Ruta:** `/mapa-visualizador`

Visualizador cartográfico global: todas las anotaciones con coordenadas del catálogo en un mapa, con filtros por entidad y búsqueda de texto.

**Utilidades:** MapLibre GL, Filtros por entidad con colores, Popups en hover


## Línea de tiempo global

**Acceso:** Público · **Ruta:** `/linea-tiempo`

Línea de tiempo con todas las anotaciones temporales del catálogo; cada anotación muestra su detalle: lugar, fechas, precisión, evidencia y coordenadas.

**Utilidades:** ngx-timeline, Filtro por tipo y texto, Detalle desplegable


## Estadísticas

**Acceso:** Público · **Ruta:** `/estadisticas`

Estadísticas del estado del catálogo: cuántos registros hay por tipo, qué campos están completos y búsqueda directa hasta los registros reales.

**Utilidades:** Gráficos Chart.js, Tarjetas de resumen, Drill-down por campo y completitud


