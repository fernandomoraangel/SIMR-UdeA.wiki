# Arquitectura y tecnología

Cómo está construido el SIMR por dentro: arquitectura, pilas, servicios, despliegue y estructura del código. Información para perfiles técnicos, actualizada a la versión actual.

---

## Vista general de la arquitectura

**Acceso:** Público

El sistema es una arquitectura MEAN: MongoDB (M), Express (E), Angular (A) y Node (N), más una nube privada de archivos compatible con S3 (MinIO).

- La API (Express) expone los endpoints de catalogación, búsqueda y configuración sobre MongoDB.
- La interfaz está hecha en Angular (componentes standalone) y se sirve a través de Nginx, que también actúa como proxy inverso de la API.
- Los archivos se suben a MinIO (nube privada) y sus metadatos quedan registrados en la base de datos.
- Cada módulo del front se organiza en «features/<modulo>» con el mismo patrón: datos, dominio y presentación.

**Campos:** Angular, Express, MongoDB, MinIO, Node.js, Nginx


## Stack del front-end

**Acceso:** Público

Estado actual: Angular 20+ (v21) con componentes standalone, Angular Material con un tema propio de la identidad SIMR, estado con @ngrx/signals y visualizaciones web con MapLibre, D3, Chart.js y ngx-timeline.

- Angular 21 compilado con el builder @angular/build.
- Formularios reactivos como estándar de todos los módulos.
- Rutas lazy con loadComponent y guards de permisos.
- Estado de listas, filtros y paginación en SignalStore.
- Mapas con MapLibre GL (WebGL) y popups en hover; línea de tiempo con ngx-timeline.
- Gráficos con Chart.js y grafo con D3.js v7.

**Campos:** Angular Material, @ngrx/signals, MapLibre GL, D3.js, Chart.js, ngx-timeline


## Stack del back-end

**Acceso:** Público

El back-end está en Node.js con Express 4 y Mongoose: modelos Mongo, controladores REST, autenticación Passport (JWT y cookies), servicios de archivos y auditoría.

- Autenticación con JWT y refresh token en cookies; soporta Google OAuth.
- Modelos de todas las entidades: obras, actores, recursos, ejemplares y demás.
- Endpoints: /api/<entidad> y servicios transversales como /api/search, /api/opac, /api/graph, /api/stats, /api/import, /api/backup y /api/files.
- Todas las acciones relevantes se registran en la colección de auditoría.

**Campos:** Express, Mongoose, Passport (JWT, OAuth), Multer, MinIO SDK, jsonwebtoken


## Base de datos MongoDB

**Acceso:** Público

La base es MongoDB; las colecciones principales reflejan los módulos de catalogación y las colecciones de sistema gestionan acceso y auditoría.

- Colecciones de módulos: obras, actores, recursos, ejemplares, materias, medios, sistemas, instrumentos, géneros, idiomas…
- Colecciones de sistema: usuarios, roles, permisos, auditlogs, soporte, listas.
- Los registros se guardan como documentos JSON flexibles; las relaciones suelen guardarse como referencias entre documentos.


## Despliegue y entorno

**Acceso:** Público

El proyecto se despliega con Docker Compose: MongoDB, MinIO, front, back y Nginx se definen como servicios y se levantan juntos.

- docker-compose.dev.yml define: mongodb, minio, minio-init, simr-back, simr-front y web_server (nginx).
- Puertos típicos: MongoDB 27017, MinIO 9000/9001, backend 3000, front 4200 (desarrollo), web 80.
- La persistencia se guarda en volúmenes de Docker.


## Puesta en marcha (desarrollo)

**Acceso:** Público

Para levantar todo el entorno (comandos para el equipo técnico):

- docker compose -f docker-compose.dev.yml up -d --build
- docker compose -f docker-compose.dev.yml logs -f simr-front
- docker compose -f docker-compose.dev.yml down
- Tras cambios en el front puede ser necesario reconstruir el contenedor para limpiar la caché de Angular.


