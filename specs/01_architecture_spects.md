# Propuesta de Arquitectura: Sistema de Registro de Alumnos (SRA)

**Fecha de emisión:** 2026-02-03
**Versión:** 1.0
**Autor:** Senior Software Architect
**Estado:** Propuesta — Pendiente de revisión

---

## 1. Resumen de Requerimientos

### 1.1 Requerimientos Funcionales Clave

| ID  | Requerimiento                                                                 | Prioridad |
|-----|-------------------------------------------------------------------------------|-----------|
| RF-01 | Captura de datos del alumno: nombre completo, género, fecha de nacimiento, departamento de procedencia | Crítico   |
| RF-02 | Validación en tiempo real en la interfaz (campos obligatorios, formatos)      | Crítico   |
| RF-03 | Validación de integridad geográfica (9 departamentos de Bolivia)              | Crítico   |
| RF-04 | Validación de edad académica (mayor a 4 años desde la fecha de nacimiento)   | Crítico   |
| RF-05 | Prevención de doble registro (unicidad por nombre + fecha de nacimiento)     | Alto      |
| RF-06 | Feedback visual explícito al usuario: éxito o error con descripción           | Alto      |
| RF-07 | Uso de selectores (dropdowns) para datos cerrados (género, departamento)     | Medio     |

### 1.2 Requerimientos No Funcionales

| ID   | Requerimiento       | Interpretación Arquitectónica                                                      |
|------|---------------------|-------------------------------------------------------------------------------------|
| RNF-01 | Portabilidad      | El sistema completo debe ser desplegable mediante contenedores (Docker).            |
| RNF-02 | Escalabilidad     | El modelo de datos y la estructura del backend deben permitir agregar campos sin migrations destructivas ni cambios de esquema que rompa la aplicación. |
| RNF-03 | Seguridad         | Cifrado en tránsito (HTTPS/TLS). Protección contra OWASP Top 10 básicos (inyección SQL, XSS). Autenticación básica para acceso al sistema. |
| RNF-04 | Disponibilidad    | El módulo de registro debe ser independiente y operable sin dependencias externas no controladas. |
| RNF-05 | Responsividad     | La interfaz debe adaptarse automáticamente al tamaño de pantalla del dispositivo (móvil, tablet, escritorio), manteniendo usabilidad y accesibilidad en todos los casos. |

### 1.3 Suposiciones Explícitas

1. **Concurrencia baja a moderada:** Tratándose de un módulo de registro de alumnos en un contexto educativo, se asume un volumen de usuarios simultáneos bajo (estimado: 10–50 usuarios concurrentes en pico). Esta suposición es crítica: si el escenario real implica miles de usuarios simultáneos, la arquitectura requiere revisión en el backend.
2. **Un solo módulo en el alcance actual:** No existe hoy otro módulo del sistema educativo que necesite consumir estos datos en tiempo real. La frase "disponible para su consumo posterior" implica un patrón de producción de datos, no de integración sincrona inmediata.
3. **Equipo de desarrollo pequeño:** El alcance sugiere un equipo de 2–4 desarrolladores. La arquitectura no debe introduces fricción operativa innecesaria.
4. **No hay requisitos de offline/mobile nativo:** El "entorno aislado" referido en portabilidad apunta al servidor, no al cliente.
5. **Autenticación básica suficiente:** No se mencionan roles granulares ni SSO. Se asume que un mecanismo de autenticación simple (usuario/contraseña o token) es adecuado para la fase inicial.
6. **Los 9 departamentos de Bolivia son un conjunto cerrado y estático:** Chuquisaca, Cochabamba, Beni, La Paz, Oruro, Pando, Potosí, Santa Cruz, Tarija. Este dato se cataloga como configuración del sistema, no como dato dinámico.

---

## 2. Propuesta Arquitectónica

### 2.1 Decisión Arquitectónica Principal: Monólito Modular

Dado el alcance del proyecto (un solo módulo funcional, equipo pequeño, volumen de datos y concurrencia moderado), la decisión es implementar un **monólito modular** con separación clara entre capa de interfaz (frontend) y capa de lógica + persistencia (backend), comunicados mediante una API REST interna. Esta decisión se justifica plenamente en la sección de Trade-offs (sección 4).

### 2.2 Diagrama de Arquitectura de Alto Nivel

```
┌─────────────────────────────────────────────────────────────────────────┐
│                          CONTENEDOR DE DESPLIEGUE                       │
│                        (Docker Compose / Orquestador)                   │
│                                                                         │
│  ┌──────────────────┐   HTTPS    ┌──────────────────────────────────┐  │
│  │                  │ ─────────► │         NGINX / Reverse Proxy    │  │
│  │     CLIENTE      │            │    (Sirve frontend estático +    │  │
│  │   (Navegador)    │ ◄───────── │     Proxy al backend API)        │  │
│  │                  │            └────────────────┬─────────────────┘  │
│  └──────────────────┘                            │                     │
│                                                  │ HTTP (interno)      │
│                                                  ▼                     │
│                                   ┌──────────────────────────┐         │
│                                   │      BACKEND (API)       │         │
│                                   │                          │         │
│                                   │  ┌──────────────────┐    │         │
│                                   │  │  Capa de Rutas   │    │         │
│                                   │  │  (Controladores) │    │         │
│                                   │  └────────┬─────────┘    │         │
│                                   │           │              │         │
│                                   │  ┌────────▼─────────┐    │         │
│                                   │  │  Capa de Servicio│    │         │
│                                   │  │  (Reglas Neg.)   │    │         │
│                                   │  └────────┬─────────┘    │         │
│                                   │           │              │         │
│                                   │  ┌────────▼─────────┐    │         │
│                                   │  │  Capa de Datos   │    │         │
│                                   │  │  (Repositorio)   │    │         │
│                                   │  └────────┬─────────┘    │         │
│                                   └───────────┼──────────────┘         │
│                                               │                        │
│                                               │ Conexión (pool)        │
│                                               ▼                        │
│                                   ┌──────────────────────┐             │
│                                   │   BASE DE DATOS      │             │
│                                   │   (PostgreSQL)       │             │
│                                   │                      │             │
│                                   └──────────────────────┘             │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```

### 2.3 Flujo de Datos — Diagrama de Secuencia

```
  Cliente          Nginx/Proxy        Backend API         Base de Datos
    │                   │                  │                    │
    │  1. GET /         │                  │                    │
    │ ──────────────►   │                  │                    │
    │  ◄── HTML/CSS/JS ─│                  │                    │
    │                   │                  │                    │
    │  2. POST /api/alumnos               │                    │
    │ ──────────────►   │                  │                    │
    │                   │ ──── proxy ────► │                    │
    │                   │                  │  3. Validar datos  │
    │                   │                  │     (edad, dpto)   │
    │                   │                  │                    │
    │                   │                  │  4. SELECT         │
    │                   │                  │ ────────────────►  │
    │                   │                  │  ◄── resultado ──  │
    │                   │                  │  (chequeo unicidad)│
    │                   │                  │                    │
    │                   │                  │  5. INSERT         │
    │                   │                  │ ────────────────►  │
    │                   │                  │  ◄── OK ─────────  │
    │                   │                  │                    │
    │                   │ ◄── 201 Created  │                    │
    │  ◄── respuesta ── │                  │                    │
    │  6. Mostrar        │                  │                    │
    │     confirmación   │                  │                    │
    │                   │                  │                    │
```

---

## 3. Desglose de Componentes

### 3.1 Frontend (SPA — Single Page Application)

**Responsabilidad:** Renderizar la interfaz de captura de datos, ejecutar validaciones del lado del cliente, y comunicarse con el backend mediante llamadas asíncronas.

| Elemento | Detalle |
|----------|---------|
| Tipo | Aplicación estática (HTML + CSS + JS compilado) |
| Layout | Diseño responsive mediante clases de utilidad (mobile-first) |
| Validaciones client-side | Campos obligatorios, formato de fecha, selección de departamento (dropdown cerrado), selección de género (dropdown cerrado) |
| Comunicación | POST asíncrono a `/api/alumnos` |
| Feedback | Estados visuales distintos: carga, éxito, error (con mensaje descriptivo del servidor) |

**Estructura interna del frontend:**
```
frontend/
├── src/
│   ├── components/
│   │   ├── FormAlumno.tsx        # Componente principal del formulario
│   │   ├── AlertFeedback.tsx     # Componente de mensajes éxito/error
│   │   └── SelectDepartamento.tsx # Selector cerrado de departamentos
│   ├── services/
│   │   └── apiAlumnos.ts         # Abstracción de llamadas HTTP al backend
│   ├── constants/
│   │   └── departamentos.ts      # Lista de los 9 departamentos (dato cerrado)
│   └── main.tsx
├── public/
│   └── index.html
└── package.json
```

### 3.2 Reverse Proxy (Nginx)

**Responsabilidad:** Servir los archivos estáticos del frontend y actuar como proxy hacia el backend API. Punto único de entrada al sistema. Gestiona la terminación TLS.

| Configuración | Valor |
|---------------|-------|
| Puerto exterior | 443 (HTTPS) |
| Ruta estática | `/` → archivos compilados del frontend |
| Ruta API | `/api/*` → proxy hacia el backend en el puerto interno |
| TLS | Certificado servido en este nivel |

### 3.3 Backend API

**Responsabilidad:** Recibir peticiones, aplicar reglas de negocio, delegar la persistencia, y devolver respuestas estructuradas.

**Estructura interna (Arquitectura en Capas):**

```
backend/
├── app/
│   ├── routers/
│   │   └── alumnos.py              # Endpoints HTTP y orquestación
│   ├── services/
│   │   └── alumnos_service.py      # Reglas de negocio
│   ├── repositories/
│   │   └── alumnos_repo.py         # Interacción con la base de datos
│   ├── schemas/
│   │   └── alumno.py               # Modelos Pydantic (validación de entrada/salida)
│   ├── models/
│   │   └── alumno.py               # Modelos SQLAlchemy (definición de tabla)
│   ├── config/
│   │   ├── database.py             # Configuración de conexión y sesión
│   │   └── settings.py             # Variables de entorno
│   ├── middleware/
│   │   └── auth.py                 # Autenticación JWT
│   └── main.py                     # Instancia de FastAPI y montaje de routers
├── alembic/                        # Migraciones de base de datos
├── Dockerfile
└── requirements.txt
```

**Endpoints definidos:**

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/api/alumnos` | Registrar un nuevo alumno. Retorna 201 si es exitoso, 400 si hay error de validación, 409 si hay conflicto de unicidad. |
| GET | `/api/alumnos` | (Futuro) Listar alumnos registrados. Reservado por diseño, no en el alcance v1. |

**Reglas de negocio implementadas en la capa de servicio:**

1. **Validación de departamento:** El valor enviado debe estar dentro del conjunto cerrado de 9 departamentos. Si no, se retorna error 400 con descripción.
2. **Validación de edad:** Se calcula la diferencia entre la fecha actual y la fecha de nacimiento. Si la persona tiene menos de 4 años, se retorna error 400.
3. **Chequeo de unicidad:** Antes del INSERT, se ejecuta un SELECT que busca un registro existente con la misma combinación de nombre completo + fecha de nacimiento. Si existe, se retorna error 409 (Conflict).

### 3.4 Base de Datos (PostgreSQL)

**Responsabilidad:** Persistencia duradera y consistente de los datos de alumnos.

**Esquema de datos:**

```sql
CREATE TABLE alumnos (
    id                  SERIAL PRIMARY KEY,
    nombre_completo     VARCHAR(255)  NOT NULL,
    genero              VARCHAR(20)   NOT NULL CHECK (genero IN ('Masculino', 'Femenino', 'Otro')),
    fecha_nacimiento    DATE          NOT NULL,
    departamento        VARCHAR(50)   NOT NULL,
    fecha_registro      TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    created_at          TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP,
    updated_at          TIMESTAMP     NOT NULL DEFAULT CURRENT_TIMESTAMP
);

-- Índice compuesto para la validación de unicidad (rendimiento en la búsqueda)
CREATE UNIQUE INDEX idx_alumnos_unicidad
    ON alumnos (nombre_completo, fecha_nacimiento);

-- Índice para consultas futuras por departamento
CREATE INDEX idx_alumnos_departamento
    ON alumnos (departamento);
```

**Decisiones de esquema justificadas:**

- **`genero` como VARCHAR con CHECK constraint:** Permite agregar opciones en el futuro (ej. otros valores) con una simple alteración del constraint, sin necesidad de una tabla de catálogo separada en esta fase.
- **`departamento` como VARCHAR:** Dado que el conjunto es estático y pequeño (9 valores), no se crea una tabla de referencia separada. Si en futuro la lista se hace dinámica, esta es la primera columna a refactorizar hacia una tabla de catálogo.
- **Índice UNIQUE compuesto:** Implementa la restricción de unicidad a nivel de base de datos (defensa en profundidad), complementando la validación a nivel de aplicación.
- **`fecha_registro` vs `created_at`:** `fecha_registro` es el dato de negocio (cuándo se registró el alumno desde la perspectiva del proceso educativo). `created_at`/`updated_at` son metadatos técnicos de auditoría.

### 3.5 Contenedorización (Docker)

El sistema completo se encapsula en contenedores para cumplir RNF-01 (Portabilidad).

```
docker-compose.yml
├── Servicio: frontend-proxy   (Nginx + archivos estáticos del frontend)
├── Servicio: backend          (Aplicación Python/FastAPI)
└── Servicio: db               (PostgreSQL)
    └── Volumen: pgdata         (Persistencia de datos fuera del contenedor)
```

La comunicación entre servicios es sobre una red Docker interna. Solo el servicio `frontend-proxy` expone puertos al exterior.

---

## 4. Recomendaciones Tecnológicas

| Capa | Tecnología | Justificación |
|------|-----------|---------------|
| Frontend | **React 18** | Biblioteca ampliamente adoptada con ecosistema maduro. Adecuada para un formulario con estado local y llamadas HTTP. Buena integración con herramientas de formularios y validación. |
| Formularios y validación | **react-hook-form + Zod** | Combinación estándar en el ecosistema React. react-hook-form gestiona el estado del formulario de forma eficiente, Zod provee esquemas de validación type-safe. |
| Llamadas HTTP (frontend) | **Axios** | Librería ligera, soporte nativo para interceptores (útil para manejar errores globales y tokens de autenticación). |
| Estilos (CSS) | **Tailwind CSS** | Framework utility-first que facilita el diseño responsive con clases como `sm:`, `md:`, `lg:` sin escribir media queries a mano. Bajo peso en producción (tree-shaking automático). Buena integración con React. |
| Reverse Proxy | **Nginx** | El estándar de industria para este rol. Ligero, eficiente, ampliamente documentado. |
| Backend (runtime) | **Python 3.11+** | Alta legibilidad, ecosistema robusto para desarrollo web. Amplia comunidad y recursos disponibles. |
| Framework Backend | **FastAPI** | Framework moderno de alto rendimiento para APIs en Python. Validación automática mediante Pydantic, documentación OpenAPI generada automáticamente, soporte nativo para async. Ideal para este alcance. |
| ORM / Acceso a datos | **SQLAlchemy + Alembic** | SQLAlchemy es el ORM estándar en Python, maduro y flexible. Alembic gestiona migraciones versionadas, facilitando agregar campos sin romper el sistema (RNF-02). |
| Base de datos | **PostgreSQL** | Base relacional robusta, madura, y con el mejor soporte de restricciones de integridad (CHECK constraints, índices UNIQUE compuestos). Ideal para datos estructurados con reglas de validación fuertes. Amplio soporte en contenedores (imagen oficial Docker muy estable). |
| Autenticación | **JWT (PyJWT)** | Estándar ligero para autenticación stateless. FastAPI tiene soporte nativo para este patrón mediante dependencias inyectables. No requiere sesiones del servidor. |
| Contenedorización | **Docker + Docker Compose** | Docker Compose permite definir y orquestrar los 3 servicios (proxy, backend, db) en un solo archivo YAML, cumpliendo portabilidad de manera directa y simple. |
| Cifrado en tránsito | **TLS 1.2+** | Gestionado en Nginx. En desarrollo se puede usar un certificado auto-firmado; en producción se recomienda Let's Encrypt o un certificado corporativo. |

---

## 5. Análisis de Trade-offs

### 5.1 Monólito Modular vs. Microservicios

| Criterio | Monólito Modular (ELEGIDO) | Microservicios |
|----------|---------------------------|----------------|
| Complejidad de implementación | Baja. Un backend, un despliegue. | Alta. Múltiples servicios, service discovery, networking. |
| Tiempo al primer despliegue | Corto. | Largo. |
| Adecuación al alcance | Alta. Un solo módulo funcional. | Overkill evidente. |
| Escalabilidad futura | Adecuada. Si el sistema crece a múltiples módulos, se puede extraer un servicio en el futuro (modular monolith → microservices es un camino probado). | No aplicable en esta fase. |
| Operaciones (DevOps) | Simple. Docker Compose con 3 contenedores. | Requiere orquestador (Kubernetes), service mesh, etc. |

**Veredicto:** El monólito modular es la decisión correcta para este alcance. La estructura en capas (routes → controllers → services → repositories) prepara el código para una extracción futura sin que hoy se pague el costo operativo de los microservicios.

### 5.2 Validación de Unicidad: Solo en DB vs. Doble Validación (App + DB)

| Criterio | Solo en DB (UNIQUE constraint) | Doble Validación (App + DB) (ELEGIDO) |
|----------|-------------------------------|---------------------------------------|
| Seguridad | Suficiente para integridad. | Mayor, con defensa en profundidad. |
| UX | El error de la DB debe ser capturado y traducido a un mensaje amigable (error-prone). | La validación en la app puede retornar un mensaje descriptivo al usuario antes de intentar el INSERT. |
| Rendimiento | Un solo viaje a la DB (INSERT que puede fallar). | Dos viajes a la DB (SELECT + INSERT). Costo despreciable para el volumen esperado. |

**Veredicto:** Se implementa el chequeo previo en la capa de servicio (SELECT) para ofrecer un error descriptivo al usuario, y se mantiene el UNIQUE constraint en la DB como red de seguridad ante condiciones de carrera (por improbable que sean en este volumen).

### 5.3 ORM (SQLAlchemy) vs. Queries SQL crudas

| Criterio | SQLAlchemy (ELEGIDO) | Queries SQL crudas |
|----------|----------------------|--------------------|
| Velocidad de desarrollo | Alta. Modelos declarativos, queries construidas desde Python. | Menor. Cada query se escribe a mano. |
| Seguridad (inyección SQL) | Protegido por diseño (queries parametrizadas automáticas). | Requiere disciplina del desarrollador. |
| Evolución del esquema (RNF-02) | Migraciones declarativas y versionadas mediante Alembic. Agregar un campo es un cambio en el modelo + `alembic revision --autogenerate`. | Requiere escribir y versionar migraciones SQL a mano. |
| Flexibilidad | Alta. Permite queries crudas cuando sea necesario dentro del mismo contexto. | Total. |

**Veredicto:** SQLAlchemy es la herramienta correcta para este proyecto. Maduro, flexible, y la integración con Alembic cubre las necesidades de migración del esquema.

### 5.4 Autenticación: Sesiones del servidor vs. JWT

| Criterio | Sesiones (server-side) | JWT (ELEGIDO) |
|----------|------------------------|---------------|
| Stateless | No. Requiere almacenamiento de sesiones. | Sí. El token contiene toda la información. |
| Adecuación a contenedores | Menor. Si hay múltiples instancias, las sesiones deben compartirse. | Alta. Cada instancia puede validar el token independientemente. |
| Complejidad | Mayor (almacén de sesiones adicional). | Menor para este escenario. |

**Veredicto:** JWT es la opción más alineada con el modelo de despliegue en contenedores y la proyección de escalabilidad horizontal futura.

---

## 6. Evaluación de Riesgos

| ID   | Riesgo | Probabilidad | Impacto | Mitigación |
|------|--------|:------------:|:-------:|------------|
| R-01 | **Condición de carrera en unicidad:** Dos usuarios intentan registrar el mismo alumno simultáneamente. El SELECT previo no detecta el conflicto, pero el INSERT falla por el UNIQUE constraint. | Baja (volumen bajo) | Medio | El UNIQUE constraint en la DB actúa como red de seguridad. El error de la DB debe ser capturado en el backend y retornado como un 409 con mensaje amigable al usuario. |
| R-02 | **Datos estáticos desactualizados:** La lista de departamentos en el frontend y las validaciones en el backend se mantienen en dos lugares. Si se actualiza uno y no el otro, hay inconsistencia. | Media | Alto | Se centraliza la lista de departamentos en el backend (retornada por un endpoint o embebida en la validación). El frontend puede consumirla desde el backend al cargar, o al menos la validación de verdad siempre ocurre en el servidor. |
| R-03 | **Zona horaria en el cálculo de edad:** El cálculo de "mayor a 4 años" depende de la fecha actual. Si el servidor y el cliente están en zonas horarias diferentes, hay riesgo de inconsistencia. | Baja | Medio | El cálculo de edad se realiza siempre en el backend, usando la zona horaria del servidor (configurada explícitamente). El frontend puede mostrar un aviso orientativo, pero no es la fuente de verdad. |
| R-04 | **Falta de autenticación en v1:** Si se despliega sin autenticación "porque es solo registro", cualquier usuario puede insertar datos arbitrarios. | Alta (es un error común en prototypes) | Alto | La autenticación (JWT) debe estar implementada desde el despliegue inicial, no como un add-on posterior. Es parte del alcance de v1. |
| R-05 | **Pérdida de datos por reinicio del contenedor de DB:** Si el volumen de PostgreSQL no se persiste correctamente fuera del contenedor, un reinicio elimina todos los datos. | Alta (error de configuración común) | Crítico | En `docker-compose.yml`, el volumen de datos de PostgreSQL debe ser un volumen nombrado (named volume) y documentado como requisito de despliegue. Incluir un procedimiento de backup básico en la documentación operativa. |
| R-06 | **Alcance creativo (scope creep) en el esquema de datos:** La frase "disponible para su consumo posterior" puede generar expectativa de APIs de lectura complejas que no están en el alcance v1. | Media | Medio | Definir claramente en la documentación del proyecto que v1 cubre únicamente el registro (POST). Las queries de lectura se abordan en una fase posterior. El esquema y los índices ya están diseñados para soportarlas. |

---

## 7. Roadmap de Implementación

El roadmap se divide en fases secuenciales. Cada fase tiene un criterio de "Definition of Done" (DoD) antes de avanzar.

### Fase 0 — Preparación del Entorno (Día 1)

- [ ] Configurar repositorio de código (Git).
- [ ] Definir estructura de carpetas del proyecto (frontend y backend).
- [ ] Instalar dependencias base (Python 3.11+, pip, PostgreSQL local para desarrollo).
- [ ] Crear `docker-compose.yml` con los tres servicios (incluso si no se usa todavía en desarrollo, permite validar la configuración temprano).

**DoD:** El entorno de desarrollo local funciona. El contenedor de PostgreSQL levanta y es accesible.

### Fase 1 — Backend: Esquema de datos y capa de repositorio (Días 2–3)

- [ ] Configurar SQLAlchemy con los modelos según el esquema de la sección 3.4.
- [ ] Crear y ejecutar la migración inicial con Alembic, validando la creación de la tabla y los índices en PostgreSQL.
- [ ] Implementar el repositorio (`alumnos_repo.py`) con las operaciones: `crear(alumno)` y `buscar_por_nombre_y_fecha(nombre, fecha)`.

**DoD:** Se puede insertar y consultar un alumno desde un script de prueba manual contra la base de datos.

### Fase 2 — Backend: Lógica de negocio y API (Días 3–5)

- [ ] Implementar el servicio (`alumnos_service.py`) con las tres reglas de negocio: validación de departamento, validación de edad, chequeo de unicidad.
- [ ] Implementar el controlador y la ruta POST `/api/alumnos`.
- [ ] Implementar el middleware de manejo de errores centralizado (retorna errores estructurados en JSON).
- [ ] Implementar la validación de entrada mediante modelos Pydantic (integrados nativamente en FastAPI).
- [ ] Implementar el middleware de autenticación JWT (incluyendo un endpoint de login básico para obtener el token).

**DoD:** Se puede hacer una petición POST con curl/Postman y obtener respuestas correctas para los escenarios: registro exitoso, datos inválidos, alumno duplicado, y sin autenticación.

### Fase 3 — Frontend: Interfaz de registro (Días 5–7)

- [ ] Crear el componente del formulario con los campos: nombre completo (input texto), género (select), fecha de nacimiento (input date), departamento (select).
- [ ] Implementar validaciones client-side: campos obligatorios, fecha válida.
- [ ] Implementar la llamada al backend POST `/api/alumnos` desde el servicio de API.
- [ ] Implementar el componente de feedback visual (estados: carga, éxito, error con mensaje).
- [ ] Integrar el flujo de autenticación (login antes de acceder al formulario).

**DoD:** El flujo completo funciona end-to-end desde el navegador: login → rellenar formulario → submit → ver confirmación o error.

### Fase 4 — Integración, Pruebas y Despliegue (Días 7–9)

- [ ] Compilar el frontend y configurar Nginx para servirlo junto con el proxy al backend.
- [ ] Validar que `docker-compose up` levanta el sistema completo y es funcional.
- [ ] Ejecutar pruebas manuales exhaustivas de todos los escenarios de las reglas de negocio (los 9 departamentos, edades límite, nombres duplicados, campos vacíos).
- [ ] Revisar configuración de TLS.
- [ ] Crear documentación mínima de operación (cómo desplegar, cómo hacer backup de la DB).

**DoD:** El sistema se levanta desde una máquina limpia con un solo comando (`docker-compose up`), y todos los escenarios de prueba pasan.

### Fase 5 (Futura) — Extensiones Proyectadas

Las siguientes extensiones no están en el alcance de v1, pero el diseño las anticipa:

- Agregar campos al modelo de alumno (dirección, tutor, contactos) — requiere solo una migración de Alembic y la actualización del formulario.
- Endpoint GET `/api/alumnos` para listado y búsqueda.
- Exportación de datos (CSV/Excel) para reportes.
- Roles de usuario (administrador vs. usuario de registro).

---

## 8. Decisiones Clave (Key Decision Points)

Las siguientes decisiones tienen el mayor impacto a largo plazo y son las que merecen mayor revisión y consenso del equipo:

1. **Monólito Modular como punto de partida.** Si el sistema crece a 3+ módulos independientes con equipos distintos, esta es la primera decisión a revisar. La estructura en capas facilita la extracción, pero el costo de la transición no es trivial.

2. **PostgreSQL como base de datos.** Es una decisión sólida y difícil de equivocar para este tipo de datos estructurados. Si en futuro aparecen requerimientos de búsqueda full-text complejas o de datos no estructurados, se puede considerar un modelo de datos híbrido (poliglotas), pero PostgreSQL cubre el 95% de los casos de uso proyectados.

3. **SQLAlchemy como ORM.** Es el estándar en el ecosistema de Python, maduro y ampliamente documentado. Si el equipo no tiene experiencia previa con ORMs, existe una curva de aprendizaje inicial, pero la inversión se recupera rápidamente en productividad de desarrollo.

4. **Autenticación desde el día uno.** No debe ser un compromiso. Es el elemento más difícil de añadir retrospectivamente sin impacto en la seguridad de los datos ya almacenados.

---

*Fin de la propuesta. Este documento debe ser revisado por el equipo de desarrollo y el stakeholder del proyecto antes de iniciar la implementación. Cualquier cambio en las suposiciones (especialmente sobre volumen de usuarios y alcance futuro) debe provocar una re-evaluación de las decisiones en la sección 8.*
