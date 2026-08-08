# Vocabularios controlados

Tesauros y listas controladas que alimentan la catalogación: materias, medios y sistemas sonoros, instrumentos, géneros, idiomas, diccionario y listas cerradas. Requieren sesión para editar.

---

## Materias

**Acceso:** Con sesión · **Ruta:** `/materias`

Registro de materias o temas controlados con relaciones jerárquicas (padres, hijos, relacionadas).

**Campos:** Nombre, Alias, Relaciones, Descripción, Descriptores

**Utilidades:** Selector de columnas con preferencias, Relaciones jerárquicas


## Medios sonoros

**Acceso:** Con sesión · **Ruta:** `/medios`

Registro de medios sonoros (formatos de difusión sonora): instrumentos asociados con cantidad y rol, proyectos y anotaciones cartográfico-temporales.

**Campos:** Nombre, Alias, Instrumentos con cantidad y rol, Proyectos

**Utilidades:** Mapa y línea de tiempo, Patrón visual de la plataforma


## Sistemas sonoros

**Acceso:** Con sesión · **Ruta:** `/sistemas`

Registro de sistemas sonoros con relaciones entre sí: sistemas padre, hijo y relacionados.

**Campos:** Nombre, Descripción, Alias, Relaciones, Proyectos

**Utilidades:** Relaciones padre/hijo/relacionado, Mapa y línea de tiempo


## Instrumentos

**Acceso:** Con sesión · **Ruta:** `/instrumentos`

Catalogación de instrumentos musicales con clasificación académica Hornbostel-Sachs: asistente guiado, árbol jerárquico y auto-detección universal al escribir el nombre.

**Campos:** Nombre, Clasificación Hornbostel-Sachs, Alias, Proyectos

**Utilidades:** Asistente HS con 643 nodos desde MIMO, Auto-detect con más de 1760 instrumentos universales, Sufijos: -6 con púa, -8 con teclado


## Géneros o formas

**Acceso:** Con sesión · **Ruta:** `/generos`

Registro de géneros o formas musicales con relaciones padre/hijo/relacionado, idiomas, sistemas y medios sonoros, proyectos y anotaciones.

**Campos:** Nombre, Descripción, Alias, Relaciones, Idiomas, Sistemas y medios sonoros, Proyectos

**Utilidades:** Relaciones jerárquicas completas, Mapa y línea de tiempo


## Géneros no musicales

**Acceso:** Con sesión · **Ruta:** `/generos-no-musicales`

Registro de formas no musicales con una estructura similar a Géneros, pero sin sistemas sonoros ni medios sonoros ni proyectos.

**Campos:** Nombre, Descripción, Alias, Relaciones, Idiomas

**Utilidades:** Mapa y línea de tiempo


## Idiomas

**Acceso:** Con sesión · **Ruta:** `/idiomas`

Registro de lenguas con una perspectiva decolonial: glottocode, código ISO, endónimo y exónimo en español, familia lingüística, transmisión y contexto territorial.

**Campos:** Nombre, Glottocode, Código ISO, Endónimo, Exónimo en español, Familia, Transmisión, Contexto territorial

**Utilidades:** Carga inicial de 334 lenguas de América (botón Semillero), Ayudas contextuales con definiciones del diccionario


## Diccionario

**Acceso:** Con sesión · **Ruta:** `/diccionarios`

Diccionario del sistema: definiciones de términos para guiar la catalogación. Alimenta las ayudas contextuales (help-popup) de otros módulos.

**Campos:** Tabla, Campo, Campo largo, Definición


## Listas

**Acceso:** Con sesión · **Ruta:** `/listas`

Mantenimiento de listas cerradas que alimentan los formularios (como la de números normalizados).

**Campos:** Nombre de la lista, Elementos (sigla, frase, texto)


