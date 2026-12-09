# Trabajo Práctico Intermedio — Diseño de Esquema de Base de Datos

## 1. Elección del dominio

Catálogo web y API de estaciones ferroviarias consultado por usuarios visualizadores y administrado por usuarios administradores para centralizar información operativa, técnica y de infraestructura de cada estación.

---

## 2. Diagrama del modelo

En el modelo se definen 3 colecciones principales:

* **`usuarios`** *(Entidad Usuarios)*: gestiona cuentas, credenciales y roles (`visualizador`, `administrador`).
* **`estaciones`** *(Entidad Principal)*: representa cada estación ferroviaria con sus datos operativos, técnicos y de ubicación.
* **`lineas_ferroviarias`** *(Entidad Referenciada)*: catálogo separado de líneas ferroviarias al que referencia cada estación mediante `ObjectId` (relación **1:N**: una línea tiene muchas estaciones).

Además, se incluye una relación **1:N** entre `usuarios` y `estaciones` (`creadaPor` y `actualizadaPor` vía `ObjectId`) para registrar trazabilidad de creación y modificación.

![alt text](image.png)

---

## 3. Justificación de embeber vs. referenciar

* **Por qué `lineas_ferroviarias` se modela como colección referenciada (`lineaId: ObjectId`) y no embebida:**
  * **Evita duplicación y mantiene consistencia:** múltiples estaciones pertenecen a una misma línea ferroviaria. Si los datos de la línea estuvieran embebidos dentro de cada estación, actualizar el nombre, código u operador principal implicaría modificar decenas de documentos y expondría la base a inconsistencias.
  * **Reutilización y consultas independientes:** mantener `lineas_ferroviarias` en su propia colección permite administrar el catálogo de líneas por separado y filtrar rápidamente todas las estaciones asociadas a una línea mediante `lineaId`.

* **Por qué se embeben ciertos datos dentro de `estaciones`:**
  * **`ubicacion` (`Object` embebido):** agrupa `ciudadPartido` y `provincia`, atributos propios del emplazamiento físico de cada estación que no se reutilizan como entidad independiente en este alcance y siempre se leen junto con el documento padre.
  * **`accesibilidad` (`Object` embebido):** agrupa `rampaAcceso` y `ascensor`, indicadores puntuales de infraestructura de esa estación que carecen de ciclo de vida propio fuera de ella.
  * **`tiposServicios` (`Array` de `String`):** almacena la lista acotada de servicios que presta la estación (por ejemplo, `["pasajeros_amba", "cargas"]`), datos que siempre se consultan junto con la estación.

---

## 4. Índices propuestos

* **`usuarios.email` (índice único `unique: true`):** garantiza que no existan dos usuarios registrados con el mismo correo electrónico y acelera la búsqueda durante el inicio de sesión.
* **`usuarios.rol`:** agiliza el filtrado de usuarios según su perfil de permisos (`visualizador`, `administrador`).
* **`estaciones.codigoEstacion` (índice único `unique: true`):** evita estaciones duplicadas por código operativo y permite búsquedas directas por identificador de estación.
* **`estaciones.lineaId`:** acelera las consultas y filtros de estaciones pertenecientes a una línea ferroviaria específica.
* **`estaciones.ubicacion.ciudadPartido`:** mejora el rendimiento de las búsquedas de estaciones por ciudad o partido.
* **`estaciones.operador`:** facilita filtrar estaciones según el operador ferroviario.
* **`estaciones.estadoOperativo`:** optimiza las consultas filtradas por estado de servicio (`"operativa"`, `"en_obra"`, `"clausurada"`).

---

## 5. Documentos de ejemplo

### Colección `lineas_ferroviarias`

```json
[
  {
    "_id": "6756a1000000000000000001",
    "nombre": "Línea Sarmiento",
    "codigoLinea": "SAR",
    "operadorPrincipal": "Trenes Argentinos Operaciones",
    "trochaPredominanteMm": 1676,
    "activa": true
  },
  {
    "_id": "6756a1000000000000000002",
    "nombre": "Línea Mitre",
    "codigoLinea": "MIT",
    "operadorPrincipal": "Trenes Argentinos Operaciones",
    "trochaPredominanteMm": 1676,
    "activa": true
  },
  {
    "_id": "6756a1000000000000000003",
    "nombre": "Línea Belgrano Norte",
    "codigoLinea": "BGN",
    "operadorPrincipal": "Ferrovías",
    "trochaPredominanteMm": 1000,
    "activa": true
  }
]
```

### Colección `usuarios`

```json
[
  {
    "_id": "6756a2000000000000000001",
    "nombre": "Lucía Fernández",
    "email": "lucia.visualizador@ferrocat.ar",
    "passwordHash": "$2b$10$ejemploHashVisualizador1234567890",
    "rol": "visualizador",
    "activo": true,
    "creadoEn": "2026-11-10T10:00:00.000Z"
  },
  {
    "_id": "6756a2000000000000000002",
    "nombre": "Sofía Pereyra",
    "email": "sofia.admin@ferrocat.ar",
    "passwordHash": "$2b$10$ejemploHashAdmin12345678901234",
    "rol": "administrador",
    "activo": true,
    "creadoEn": "2026-11-10T10:15:00.000Z"
  },
  {
    "_id": "6756a2000000000000000003",
    "nombre": "Martín Gómez",
    "email": "martin.admin@ferrocat.ar",
    "passwordHash": "$2b$10$ejemploHashAdmin23456789012345",
    "rol": "administrador",
    "activo": true,
    "creadoEn": "2026-11-10T10:30:00.000Z"
  }
]
```

### Colección `estaciones`

```json
[
  {
    "_id": "6756a3000000000000000001",
    "nombre": "Haedo",
    "codigoEstacion": "SAR-HDO",
    "lineaId": "6756a1000000000000000001",
    "tiposServicios": ["pasajeros_amba", "cargas"],
    "trochaMm": 1676,
    "cantidadAndenes": 5,
    "pkKm": 18.2,
    "operador": "Trenes Argentinos Operaciones",
    "estadoOperativo": "operativa",
    "accesibilidad": {
      "rampaAcceso": true,
      "ascensor": true
    },
    "ubicacion": {
      "ciudadPartido": "Morón",
      "provincia": "Buenos Aires"
    },
    "activa": true,
    "creadaPor": "6756a2000000000000000002",
    "actualizadaPor": "6756a2000000000000000003",
    "actualizadaEn": "2026-11-15T14:20:00.000Z"
  },
  {
    "_id": "6756a3000000000000000002",
    "nombre": "General Rodríguez",
    "codigoEstacion": "SAR-GRO",
    "lineaId": "6756a1000000000000000001",
    "tiposServicios": ["pasajeros_amba", "larga_distancia"],
    "trochaMm": 1676,
    "cantidadAndenes": 3,
    "pkKm": 52.8,
    "operador": "Trenes Argentinos Operaciones",
    "estadoOperativo": "operativa",
    "accesibilidad": {
      "rampaAcceso": true,
      "ascensor": false
    },
    "ubicacion": {
      "ciudadPartido": "General Rodríguez",
      "provincia": "Buenos Aires"
    },
    "activa": true,
    "creadaPor": "6756a2000000000000000002",
    "actualizadaPor": "6756a2000000000000000003",
    "actualizadaEn": "2026-11-16T09:45:00.000Z"
  },
  {
    "_id": "6756a3000000000000000003",
    "nombre": "Retiro Mitre",
    "codigoEstacion": "MIT-RET",
    "lineaId": "6756a1000000000000000002",
    "tiposServicios": ["pasajeros_amba", "larga_distancia"],
    "trochaMm": 1676,
    "cantidadAndenes": 8,
    "pkKm": 0.0,
    "operador": "Trenes Argentinos Operaciones",
    "estadoOperativo": "operativa",
    "accesibilidad": {
      "rampaAcceso": true,
      "ascensor": true
    },
    "ubicacion": {
      "ciudadPartido": "Comuna 1 (Retiro)",
      "provincia": "CABA"
    },
    "activa": true,
    "creadaPor": "6756a2000000000000000002",
    "actualizadaPor": "6756a2000000000000000002",
    "actualizadaEn": "2026-11-17T16:10:00.000Z"
  },
  {
    "_id": "6756a3000000000000000004",
    "nombre": "Boulogne Sur Mer",
    "codigoEstacion": "BGN-BOU",
    "lineaId": "6756a1000000000000000003",
    "tiposServicios": ["pasajeros_amba"],
    "trochaMm": 1000,
    "cantidadAndenes": 2,
    "pkKm": 22.6,
    "operador": "Ferrovías",
    "estadoOperativo": "en_obra",
    "accesibilidad": {
      "rampaAcceso": false,
      "ascensor": false
    },
    "ubicacion": {
      "ciudadPartido": "San Isidro",
      "provincia": "Buenos Aires"
    },
    "activa": true,
    "creadaPor": "6756a2000000000000000002",
    "actualizadaPor": "6756a2000000000000000003",
    "actualizadaEn": "2026-11-18T11:05:00.000Z"
  }
]
```