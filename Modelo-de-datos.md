# Modelo de datos: campos y definiciones

Glosario de las entidades del modelo de datos y de cada campo de catalogación, con las definiciones conceptuales (IASA, ISBD, RDA) en las que se basan los formularios.

---

## Obra

**Acceso:** Público

Elemento abstracto que hace referencia al resultado de un trabajo creativo que constituye una unidad en sí mismo.

- Título (IASA): el título propio es el nombre principal de un documento, incluyendo cualquier título alternativo, pero excluyendo los títulos paralelos, el subtítulo y la información complementaria sobre el título.
- Transcripción (IASA): el título propio se transcribe exactamente como aparece en la fuente principal de información, con acentos y signos diacríticos, aunque sin atenerse necesariamente a su puntuación o uso de mayúsculas.
- Títulos paralelos (ISBD): título en otra lengua o escritura que se presenta como equivalente del título propiamente dicho en las fuentes de información preferidas.
- Subtítulo o información complementaria (ISBD): palabra o frase unida y subordinada al título propio que califica, explica o complementa el título.
- Descripción: texto que resume de manera abreviada, objetiva y precisa aspectos como la procedencia, el tipo y las características de la obra, sin interpretación crítica.
- Tipo: medio dentro del cual se expresa una creación.
- Contenedor: indicación de si una obra contiene o no otras obras y cuáles son sus títulos.
- Asiento ligado: identificador de una segunda obra y su relación con la actual. Tiene dos campos: dirección (A-B: de la obra actual a la asiento, B-A o bi-direccional) y fuente (actor que suministra la información de la relación).
- Género forma: categoría que reúne obras musicales que comparten criterios de afinidad estructural, de función social o de contextualidad o denominación de un grupo social.
- Materia: áreas o campos del conocimiento en los que se inscribe o podría relacionarse el recurso.
- Medio sonoro: tipo de agrupación, instrumento o instrumentos (con cantidad) que caracterizan el recurso; aplica solo a recursos musicales.
- Sistema sonoro: conjunto de elementos correlacionados que definen la estructura musical (afinación, organización melódico-armónica, sistemas rítmicos); aplica solo a recursos musicales.
- Idioma: sistema o sistemas lingüísticos del recurso; puede referirse a familia, idioma o dialecto, y no coincide por completo con el estándar ISO 639-1.
- Actor: sujeto(s) que interviene(n) en el evento relacionado con la obra. Incluye las menciones de responsabilidad, pero no se limita a ellas.
- Denominación regional: nombre con el que un grupo social específico identifica la obra.
- Género forma no musical: categorías que se aplican a obras no musicales o a asuntos no musicales de obras musicales.
- Anotación cartográfico-temporal: descripción del origen, localización y ámbito de vigencia de la obra en términos cartográficos (geográfico, socio-cultural) y cronológicos.
- Descriptor libre: categoría que agrupa elementos específicos no clasificables en los demás descriptores de la base de datos.
- Proyectos asociados y Enlaces y archivos: proyectos de investigación vinculados y URLs de recursos relacionados.

**Utilidades:** IASA, ISBD, RDA


## Actor

**Acceso:** Público

Sujeto (natural o jurídico) relacionado con un registro por distintas razones.

- Nombre: nombre de pila o nombre que consiste en palabras, iniciales, letras, etc., en formato de orden directo.
- Apellidos: apellido simple o compuesto con formato de orden invertido, o nombre simple sin nombres de pila que se sabe se usa como apellido.
- Nombre corporativo: nombre de una entidad corporativa (o de su primera subordinada), de una jurisdicción bajo la que se asientan una entidad, una sección de ciudad o el título de una obra, o de una jurisdicción que corresponde a una entidad eclesiástica.
- Nombre de reunión: nombre de un conjunto de actores reunidos para un evento determinado.
- Asiento ligado: identificador de un segundo recurso y su relación con el recurso actual.
- Contenedor: actores que forman parte de una reunión.
- Anotaciones cartográfico-temporales: fechas o rangos asociados (composición, grabación, copyright) con lugar, registrados en términos geográfico-sociales y cronológicos.
- Descriptor libre y enlaces y archivos: elementos no clasificables y URLs de recursos relacionados con el actor.

**Utilidades:** RDA, IASA


## Recurso

**Acceso:** Público

Elemento tangible o intangible que forma parte de la colección y puede o no contener otros recursos. En el SIMR los recursos del Fondo son siempre elementos físicos o digitales tangibles.

- Título: título completo del documento.
- Descripción (RDA): resumen abreviado de procedencia, tipo y contenido; puede ser integral (describe el recurso como un todo), analítica (describe una parte de un recurso mayor) o jerárquica (el todo y al menos una de sus partes, nivel a nivel).
- Menciones de responsabilidad: actores responsables de la existencia del recurso (escritores, compositores, intérpretes, arreglistas, cartógrafos, programadores, investigadores principales…).
- Números normalizados: estándar que identifica unívocamente el recurso (DOI, ISAN, ISBN, ISMN, ISRC, ISSN, ISWC).
- Faceta: código alfanumérico interno de la unidad de información que identifica el recurso.
- Tipo: categoría a la que pertenece el recurso, según el tipo de soporte y el dispositivo necesario para verlo, reproducirlo o ejecutarlo.
- Fuente: datos técnicos del origen: lugar, nombre del editor/productor/distribuidor, fecha de publicación, y lugar o fecha de impresión cuando se conocen.
- Contenedor: precisión sobre si el recurso contiene o no otros recursos.
- Obras relacionadas: obras incluidas o mencionadas en el recurso.
- Material acompañante y mención de serie: material que hace parte integral del recurso, y la serie de la que hace parte.
- Descripción técnica (condensada): extensión física (número de unidades), tipo de soporte (CD, casete, disco de pasta…), duración en HH:MM:SS, tipo de grabación, código SPARS (AAA/ADD/DDD: grabación-mezcla-reproducción analógica o digital), velocidad de reproducción (rpm en discos, cm/s en cintas), n.º de pistas y canales (mono, estéreo…), sonido y color en vídeo, y las dimensiones físicas del soporte.
- Materia e idiomas: áreas del conocimiento y sistemas lingüísticos del recurso.
- Anotaciones cartográfico-temporales: origen, localización y ámbito de vigencia en términos geográfico-sociales y cronológicos.
- Descriptor libre, proyectos asociados, enlaces y archivos: elementos no clasificables, proyectos y URLs relacionados.

**Utilidades:** RDA, ISBD, IASA, SPARS


## Ejemplar

**Acceso:** Público

Cada uno de los ítems de un documento, resultado de una edición o tiraje determinada.

- Recurso: elemento tangible que forma parte de la colección y al que corresponde el ejemplar.
- Número de ejemplar: número que identifica unívocamente un ejemplar de un recurso determinado.
- Disponibilidad: palabra o frase que describe si el ejemplar está a disposición de uso y, en caso contrario, en dónde se encuentra.
- Fondo: conjunto orgánico de documentos surgidos de forma natural a lo largo de la existencia del organismo que los generó o recibió.
- Colección: conjunto de documentos reunidos según criterios subjetivos (p. ej. un tema), sin estructura orgánica.
- Procedencia: origen del ejemplar y la historia de su custodia y llegada a la colección.
- Estado: descripción del momento del ciclo de vida y las propiedades físicas actuales del ejemplar.

**Utilidades:** Descripción archivística


## Proyecto

**Acceso:** Público

Proyectos de investigación o extensión asociados a un registro.

- Nombre: identifica unívocamente el proyecto
- Estado: momento actual del ciclo de vida del proyecto.
- Actores: actores relacionados con el proyecto, con su rol y las fechas de la relación.
- Fechas: fechas ligadas al desarrollo o al objeto del proyecto.
- Descriptores libres y enlaces: elementos no clasificables y URLs relacionados.


## Fondo

**Acceso:** Público

Fondo bibliográfico de una unidad de información o parte caracterizada por su disciplina, procedencia o encuadernación. En descripción archivística es el nivel más alto de descripción.

- Nombre: identifica unívocamente el fondo documental y se asigna en el momento de su constitución.
- Fecha de creación: fecha en que se constituye formalmente el fondo.
- Tipo: categoría que describe o agrupa los tipos principales de elementos del fondo.
- Propiedad o comodato: descripción de la relación de posesión sobre el fondo y de los que la respaldan.

**Utilidades:** Descripción archivística


## Colección

**Acceso:** Público

Conjunto de elementos de la unidad de información que presenta una unidad temática; acumulación artificial de materiales unidos por una característica común.

- Nombre: identifica unívocamente la colección y se asigna en su constitución.
- Fecha: constitución formal de la colección.
- Tipo: categoría de los elementos principales de la colección.
- Propiedad o comodato: descripción de la relación de posesión y los documentos que la respaldan.


## Instrumento

**Acceso:** Público

Objeto que produce sonido y utilizado para hacer música.

- Nombre: denominación comúnmente usada para designar el instrumento.
- Clasificación: sistema de clasificación Hornbostel-Sachs.
- Nombres alternativos: otras denominaciones asociadas a un contexto sociocultural.
- Proyectos asociados: proyectos de investigación vinculados.
- Anotaciones cartográfico-temporales: origen, localización y vigencia del instrumento.
- Descriptor libre y enlaces: elementos no clasificables y URLs.

**Utilidades:** Hornbostel-Sachs


## Medio (sonoro)

**Acceso:** Público

Medio sonoro o formato: tipo de agrupación o formato en el que suele interpretarse la música.

- Nombre: denominación común del medio o formato.
- Nombres alternativos: otras denominaciones según el contexto sociocultural.
- Instrumentos: instrumentos que participan del medio, con su rol (función en el discurso sonoro) y cantidad.
- Proyectos asociados: proyectos vinculados.
- Anotaciones cartográfico-temporales: origen y vigencia del medio.
- Descriptor libre y enlaces: elementos no clasificables y URLs.


## Sistema

**Acceso:** Público

Conjunto de elementos correlacionados que definen la estructura musical respecto de un aspecto específico; aplica solo a recursos musicales.

- Nombre: denominación del sistema (afinación, organización melódico-armónica, rítmica, métrica).
- Descripción: resumen objetivo de las características del sistema.
- Nombres alternativos: otras denominaciones socio-culturales.
- Sistemas relacionados, padre e hijo: relaciones jerárquicas y no jerárquicas entre sistemas.
- Proyectos, anotaciones cartográfico-temporales, descriptores y enlaces: como en los demás módulos.


## Materia

**Acceso:** Público

Áreas o campos del conocimiento en los que se inscribe o podría relacionarse un recurso.

- Nombre: designación formal y estandarizada de la materia.
- Descripción y nombres alternativos: resumen y otras denominaciones epistemológicas o regionales.
- Relaciones: materias relacionadas (no jerárquica) y jerárquicas (padres e hijas).
- Descriptores libres y enlaces: elementos no clasificables y URLs.


## Género (musical)

**Acceso:** Público

Categoría que reúne obras musicales que comparten criterios de afinidad estructural, de función social o de género.

- Nombre y descripción: denominación y resumen del género o forma musical.
- Nombres alternativos: otras denominaciones socio-culturales.
- Relaciones: géneros relacionados, padre e hijo.
- Medios y sistemas asociados: medios sonoros donde se interpreta y sistemas de la estructura musical.
- Idiomas, proyectos, anotaciones cartográfico-temporales, descriptores y enlaces.


## Género no musical

**Acceso:** Público

Categorías de recursos no musicales con características compartidas por estructura, función o contexto.

- Nombre, descripción y nombres alternativos: como en Géneros musicales.
- Relaciones: géneros relacionados, padres e hijos.
- Idiomas: familia, idioma o dialecto de las obras no musicales.
- Anotaciones cartográfico-temporales, descriptores libres y enlaces: como en el resto de módulos.


## Diccionario

**Acceso:** Público

Diccionario del sistema: describe cada campo de la base para guiar la catalogación.

- Tabla: entidad de la base de datos a la pertenece el campo.
- Campo abreviado: abreviatura del nombre del campo.
- Campo largo: nombre extendido del campo.
- Definición: explicación que delimita el concepto del campo.


