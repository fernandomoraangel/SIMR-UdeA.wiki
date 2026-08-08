# Administración

Herramientas exclusivas del rol administrador: usuarios, roles, auditoría, configuración de la nube, reemplazo masivo, importación de Excel y respaldos.

---

## Usuarios

**Acceso:** Admin · **Ruta:** `/admin/usuarios`

Gestionar cuentas de usuario: crear, editar, activar y asignar roles.


## Roles y permisos

**Acceso:** Admin · **Ruta:** `/admin/roles`

Crear y editar los roles con su prioridad, nombre visible y permisos sobre cada entidad del sistema.


## Auditoría

**Acceso:** Admin · **Ruta:** `/admin/auditoria`

Registro de todas las acciones de la plataforma (crear, actualizar, eliminar, inicio y cierre de sesión, asignación de roles) con filtros y paginación.

**Utilidades:** Filtro por entidad, acción y rango de fechas, Paginación


## Nube de archivos (config)

**Acceso:** Admin · **Ruta:** `/admin/nube-config`

Configuración de la nube de almacenamiento, por ejemplo el tamaño máximo permitido para los archivos.


## Reemplazar en BD

**Acceso:** Admin · **Ruta:** `/admin/db-replace`

Buscar un valor que aparezca en cualquier campo de la base y reemplazarlo en lote en los documentos seleccionados.


## Importar desde Excel

**Acceso:** Admin · **Ruta:** `/admin/importar-excel`

Asistente de importación de datos desde Excel: subir el archivo, enlazar cada columna con el campo del sistema, revisar las validaciones y resolver valores de referencia antes de ejecutar.

**Utilidades:** Asistente en pasos, Asignación de columnas, Detección de duplicados


## Respaldo y restauración

**Acceso:** Admin · **Ruta:** `/admin/backup-restore`

Exportar las entidades seleccionadas a un archivo de respaldo JSON y restaurar la base desde un respaldo.


