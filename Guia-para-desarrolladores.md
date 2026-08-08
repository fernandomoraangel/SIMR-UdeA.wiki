# Guía para desarrolladores

Buenas prácticas, estructura de los módulos, componentes compartidos y comandos útiles para editar y mantener el código del SIMR.

---

## Patrón de cada módulo CRUD

**Acceso:** Público

Cada módulo de catalogación sigue el mismo patrón para mantener estilo y comportamiento consistente: ruta lazy, listado, formulario, detalle y servicio de datos.

- 1. Entrada del menú con ruta «/<modulo>» usando loadComponent y guards de permisos.
- 2. Listado: tabla o rejilla de tarjetas con filtros y selector de columnas.
- 3. Formulario: formularios reactivos, secciones con CollapsibleSection y guardado.
- 4. Detalle: ficha completa en secciones con anotaciones y archivos.
- 5. Servicio: HttpClient hacia el endpoint, con estado de listado en @ngrx/signals.


## Componentes compartidos reutilizables

**Acceso:** Público

Componentes compartidos para no reinventar la rueda en cada módulo:

- CollapsibleSectionComponent: secciones plegables en formularios y fichas.
- AnotacionesCartograficasComponent: mapa + línea de tiempo para anotaciones.
- ArchivoManagerComponent: gestión de archivos en MinIO.
- ColumnSelectorComponent: elegir columnas visibles en las tablas.
- ListEditorComponent: edición de listas con etiquetas.
- AutocompleteCreate: autocompletar y crear el registro con un clic.
- HsWizardComponent y HsClassificationService: asistente Hornbostel-Sachs.


## Convenciones de código

**Acceso:** Público

Convenciones para mantener el código del simr-front coherente:

- TypeScript en modo estricto; código standalone para componentes nuevos.
- Estilo visual con las variables CSS de :root (--simr-…).
- Formularios siempre en modo reactivo (no mezclar con ngModel).
- Rutas lazy con loadComponent; evitar módulos pesados cargados al inicio.
- Los colores y tipografías siguen la identidad del archivo.


## Git y versionado

**Acceso:** Público

El flujo de trabajo con Git tiene rama de desarrollo activa; la versión de la aplicación se mantiene en package.json (visible en «Acerca de»).

- Rama principal de desarrollo: migracion; main para producción.
- Commits pequeños y mensajes descriptivos siguiendo el estilo del repositorio.
- La versión se actualiza con npm version (<mayor|menor|parche>) y aparece automáticamente en Acerca de.


