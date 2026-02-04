# Plan de Implementación del Backend — Sistema de Registro de Alumnos (SRA)

**Revisión:** 3
**Fecha:** 2026-02-04
**Estado:** Aprobado para implementación

---

## Convenios que aplican a todo el plan

Estos puntos aplican transversalmente a cada fase. Son parte del Definition of Done en todas ellas sin excepción.

1. Nombres de variables, modelos, campos y comentarios en español. snake_case para archivos y funciones.
2. Cero valores hardcodeados para credenciales, URLs, secret keys, puertos. Todo vía variables de entorno a través de Pydantic `BaseSettings`.
3. Motor de base de datos async (`AsyncEngine` / `AsyncSession`). No bloquear el event loop.
4. Autenticación JWT obligatoria desde el primer despliegue funcional.
5. Todas las respuestas de error son JSON estructurado. Nunca HTML ni stack traces expuestos al cliente.
6. La lista de departamentos válidos es la única fuente de verdad en el backend. El frontend puede tenerla duplicada para UX, pero la validación real siempre ocurre en el servidor.
7. El cálculo de edad siempre se realiza en el backend con zona horaria configurada explícitamente.
8. En tests, nunca se conecta a una base de datos real de producción. Se usa SQLite en memoria o se mocka la sesión según corresponda por capa.

---

## Fase 0 — Preparación del Entorno y Estructura de Carpetas

### Objetivo

Establecer la estructura de carpetas, las dependencias Python de producción y de testing, la configuración de Alembic, el archivo `docker-compose.yml` con los tres servicios completos, la configuración de Nginx, y una instancia mínima de FastAPI con `CORSMiddleware` activo para desarrollo local. Esta fase entrega infraestructura funcional. No hay lógica de negocio aún.

### Prerequisito

Ninguno. Es el punto de partida.

---

### Archivos que se crean

#### `backend/requirements.txt`

Dependencias de producción con versiones fijas (pin). Cada paquete y su justificación:

- `fastapi` — Framework de la API.
- `uvicorn[standard]` — Servidor ASGI. La variante `[standard]` incluye soporte para websockets y recarga automática.
- `sqlalchemy[asyncio]` — ORM con soporte async.
- `asyncpg` — Driver async de PostgreSQL, requerido por SQLAlchemy cuando se usa `AsyncEngine` con PostgreSQL.
- `alembic` — Migraciones de base de datos.
- `pydantic` — Validación de datos.
- `pydantic-settings` — Paquete separado en Pydantic v2 que provee `BaseSettings` para lectura de variables de entorno.
- `pyjwt` — Librería para codificar y decodificar tokens JWT.
- `passlib[bcrypt]` — Librería de hashing de contraseñas. El extra `[bcrypt]` instala el backend bcrypt automáticamente. Se usa para hashear y verificar la contraseña del usuario de administración.
- `python-dotenv` — Carga automática de archivos `.env` en desarrollo local.

#### `backend/requirements-test.txt`

Dependencias de testing. Este archivo extiende `requirements.txt` mediante una línea `-r requirements.txt` al inicio, de modo que instalar este archivo provee todo: producción más testing. Se instala en el entorno de desarrollo y en CI. No se incluye en la imagen Docker de producción.

Paquetes de testing:

- `pytest` — Framework de testing.
- `pytest-asyncio` — Plugin que permite ejecutar funciones de test async con pytest. Necesario porque repositorio, servicio y endpoints son todos async.
- `httpx` — Cliente HTTP async. Es la herramienta recomendada por FastAPI para testear endpoints mediante su `AsyncClient`.
- `aiosqlite` — Driver async de SQLite. Necesario porque los tests del repositorio usan una base SQLite en memoria con `AsyncEngine`.

#### `backend/app/__init__.py`

Archivo vacío. Marca el paquete.

#### `backend/app/config/__init__.py`

Archivo vacío.

#### `backend/app/config/settings.py`

Clase que hereda de `pydantic_settings.BaseSettings`. Define todas las variables de entorno que el backend necesita durante todo el ciclo de vida del proyecto:

- `DATABASE_URL` (str): URL de conexión a PostgreSQL en formato asyncpg (`postgresql+asyncpg://usuario:contrasena@host:puerto/nombre_db`).
- `SECRET_KEY` (str): Clave para firmar tokens JWT. Debe ser mínimo 32 caracteres aleatorios.
- `ACCESS_TOKEN_EXPIRE_MINUTES` (int): Tiempo de vida del token de acceso. Valor por defecto: 60.
- `ADMIN_USERNAME` (str): Nombre de usuario del administrador para el login básico de v1.
- `ADMIN_PASSWORD_HASH` (str): Hash bcrypt de la contraseña del administrador. La variable contiene el hash, nunca la contraseña en plano. Se genera una sola vez con passlib y se coloca en el archivo `.env`.
- `ENVIRONMENT` (str): Indica el entorno de ejecución. Valores esperados: `"development"` o `"production"`. Valor por defecto: `"development"`. Se usa para condicionar comportamientos que difieren entre entornos (CORS, entre otros).

`model_config` configurado con `env_file=".env"` para carga automática en desarrollo local.

Esta clase se instancia una sola vez a nivel de módulo y se consume mediante dependency injection en el resto del backend. Nunca se instancia más de una vez en el mismo proceso.

#### `backend/app/config/database.py`

- Creación del `AsyncEngine` a partir de `settings.DATABASE_URL`.
- Creación de la `async_sessionmaker` configurada para usar `AsyncSession`.
- La clase base declarativa (`DeclarativeBase`) que todos los modelos SQLAlchemy heredan. Se define aquí porque Alembic necesita importarla para autogenerate.
- Una función dependency (para usar con FastAPI `Depends`) que provee una sesión de base de datos por request. El patrón es: crear la sesión, hacer yield (entregarla al endpoint), y en el bloque finally hacer commit si no hubo excepción, rollback si hubo excepción, y cerrar la sesión en cualquier caso.

#### Archivos `__init__.py` vacíos

Se crean en: `backend/app/routers/`, `backend/app/services/`, `backend/app/repositories/`, `backend/app/schemas/`, `backend/app/models/`, `backend/app/middleware/`.

#### `backend/app/main.py`

Instancia de FastAPI. En esta fase contiene:

- La creación del objeto `FastAPI` con título y versión del proyecto.
- La configuración del `CORSMiddleware`. Este middleware es un entregable obligatorio de esta fase, no una consideración futura. Durante desarrollo local el frontend corre en un puerto diferente al backend (ejemplo: Vite en 5173, FastAPI en 8000). Sin CORS todas las peticiones del frontend fallarán con error de política de origen. La configuración se condiciona por la variable `ENVIRONMENT`: si el valor es `"development"`, el middleware se monta permitiendo origen `http://localhost:5173`. Si el valor es `"production"`, el middleware no se monta porque en producción Nginx es el único punto de entrada y resuelve esto a nivel de proxy (el backend nunca ve peticiones de origen cruzado en producción). Esto se implementa leyendo `settings.ENVIRONMENT` durante la instancia de la app y ejecutando la línea de montaje del middleware solo si el valor no es `"production"`.
- No monta routers de negocio aún. Su función en esta fase es validar que uvicorn arranca y que el middleware CORS está activo.

#### `backend/alembic.ini` y `backend/alembic/env.py`

Generados por `alembic init` y luego modificados:

- `env.py` importa el `AsyncEngine` de `database.py`.
- `env.py` importa la base declarativa para que autogenerate pueda comparar modelos contra el estado de la base.
- Se usa el modo async de Alembic mediante `run_async`.
- La URL de la base de datos se lee desde `settings.DATABASE_URL`, no desde un valor hardcodeado en `alembic.ini`. La línea `sqlalchemy.url` en `alembic.ini` puede dejarse como placeholder; lo que importa es que `env.py` use el engine de settings.

#### `backend/.env.example`

Archivo de plantilla que documenta TODAS las variables de entorno del proyecto. Se incluye en el repositorio. El archivo `.env` real (con valores reales) está en `.gitignore` y nunca se sube al repositorio.

Contenido esperado:

```
# Base de datos
DATABASE_URL=postgresql+asyncpg://usuario:contrasena@localhost:5432/sra_db

# Autenticación JWT
SECRET_KEY=cambia_esto_por_una_clave_aleatoria_de_minimo_32_caracteres
ACCESS_TOKEN_EXPIRE_MINUTES=60

# Usuario de administración (login básico v1)
ADMIN_USERNAME=admin
ADMIN_PASSWORD_HASH=cambia_esto_por_un_hash_bcrypt_valido

# Entorno de ejecución: development o production
ENVIRONMENT=development
```

#### `backend/Dockerfile`

Imagen base Python 3.11 slim. Instala dependencias desde `requirements.txt` (solo producción, no `requirements-test.txt`). Copia el código de la app. Define el directorio de trabajo. Entrypoint que ejecuta uvicorn apuntando a `app.main:app` en el puerto 8000. Se usa imagen slim para reducir tamaño de la imagen final.

#### `nginx/nginx.conf`

Archivo de configuración de Nginx. Este archivo es un entregable de esta fase porque `docker-compose` lo monta como volumen en el contenedor `frontend-proxy`.

Contenido esperado, detallado por bloques:

**Bloque `server` principal (puerto 443, HTTPS):**

- Directiva `listen 443 ssl;` — Escucha en el puerto 443 con TLS habilitado.
- Directivas `ssl_certificate` y `ssl_certificate_key` apuntando a las rutas dentro del contenedor donde se montan los certificados (`/etc/nginx/certs/cert.pem` y `/etc/nginx/certs/key.pem`). En desarrollo estos son certificados auto-firmados generados con openssl. En producción se reemplazan por certificados válidos (Let's Encrypt o corporativos).
- Directiva `root /usr/share/nginx/html;` — Apunta al directorio dentro del contenedor donde viven los archivos estáticos compilados del frontend.
- Directiva `index index.html;` — Archivo por defecto para rutas sin archivo especificado.
- Bloque `location /` con directiva `try_files $uri $uri/ /index.html;` — Sirve archivos estáticos. El fallback a `index.html` es necesario porque el frontend es una SPA: cualquier ruta que no corresponda a un archivo físico debe retornar `index.html` para que el router del frontend (React) maneje la navegación client-side.
- Bloque `location /api/` con directiva `proxy_pass http://backend:8000;` — Todo tramo que comience con `/api/` se reenvía al servicio backend en el puerto 8000. El nombre `backend` es el nombre del servicio en docker-compose y se resuelve por la red Docker interna. Se agregan también las directivas `proxy_set_header Host $host;` y `proxy_set_header X-Real-IP $remote_addr;` para que el backend pueda ver la IP real del cliente y el host original.

**Bloque `server` de redirección HTTP a HTTPS (opcional, recomendado):**

- Escucha en puerto 80.
- Redirige todas las peticiones a `https://$host$request_uri` con código 301 (redirección permanente).

#### `nginx/certs/`

Directorio que contiene los certificados TLS. En desarrollo se genera un certificado auto-firmado con el comando:

```
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes
```

En producción este directorio se reemplaza por certificados válidos. El contenido de este directorio no se sube al repositorio (se agrega a `.gitignore`); solo la estructura del directorio y una instrucción de generación se documentan.

#### `docker-compose.yml`

En la raíz del proyecto. Define los tres servicios completos.

**Servicio `db`:**

- Imagen: `postgres:16` (imagen oficial, versión fija para reproducibilidad).
- Variables de entorno: `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB`. Estos valores se leen desde un archivo `.env` en la raíz del proyecto mediante la sintaxis `${VARIABLE}` en el archivo YAML. No se hardcodean.
- Volumen: Named volume `pgdata` montado en `/var/lib/postgresql/data`. Este es el directorio donde PostgreSQL almacena los datos. Al ser un named volume, persiste fuera del contenedor y sobrevive a reinicios. Este punto es crítico según R-05.
- Puerto: Expone el puerto 5432 al host SOLO para desarrollo local (permite conectarse con psql o un cliente GUI desde la máquina del desarrollador). En producción esta línea se comentaría o se eliminaría; el backend accede a la base por la red Docker interna sin necesidad de exponer puertos al exterior.
- Red: Parte de la red interna de Docker Compose (por defecto todos los servicios comparten una).

**Servicio `backend`:**

- Se construye desde `backend/Dockerfile` (directiva `build: ./backend`).
- Depende de `db` (directiva `depends_on: db`). Nota: `depends_on` solo garantiza que el contenedor de db inicia antes, no que PostgreSQL esté listo para aceptar conexiones. Si el backend falla al conectar en el arranque porque PostgreSQL aún está inicializándose, la solución es reiniciar el contenedor de backend manualmente o implementar un mecanismo de retry en la aplicación. Para v1 esto es aceptable.
- Variables de entorno: Se inyectan las mismas que `.env.example` describe. La variable `DATABASE_URL` debe usar como host el nombre del servicio `db` (no `localhost`), porque dentro de la red Docker el backend se comunica con la base por el nombre del servicio. Ejemplo: `postgresql+asyncpg://usuario:contrasena@db:5432/sra_db`.
- Puerto: El backend escucha internamente en 8000 pero NO expone ese puerto al host. El tráfico externo entra por Nginx en 443. El backend solo necesita ser accesible desde dentro de la red Docker (por Nginx). En docker-compose esto se logra simplemente no incluir la sección `ports:` para este servicio.
- Red: Parte de la red interna compartida.

**Servicio `frontend-proxy`:**

- Imagen: `nginx:alpine` (imagen oficial, variante alpine para tamaño reducido).
- Depende de `backend` (directiva `depends_on: backend`). Esto asegura que el backend inicie antes que Nginx intente hacer proxy hacia él.
- Volumen de configuración: Monta el archivo `nginx/nginx.conf` del host dentro del contenedor en la ruta `/etc/nginx/nginx.conf`. Este es el archivo que Nginx lee al arrancar.
- Volumen de estáticos del frontend: Monta el directorio `frontend/dist/` del host dentro del contenedor en `/usr/share/nginx/html/`. Este es el directorio que la directiva `root` en nginx.conf apunta. La estrategia es que el frontend se compile ANTES de hacer `docker-compose up` (el comando es `cd frontend && npm run build`). El output compilado vive en `frontend/dist/` y se monta como volumen. Esta estrategia es más simple que un multi-stage Dockerfile para este proyecto y el equipo pequeño que lo desarrolla.
- Volumen de certificados TLS: Monta el directorio `nginx/certs/` del host dentro del contenedor en `/etc/nginx/certs/`. En desarrollo este directorio contiene el certificado auto-firmado generado con openssl. En producción se reemplaza por certificados válidos.
- Puertos: Expone el puerto 443 al host (el único puerto que el exterior ve). Opcionalmente expone el puerto 80 para la redirección HTTP a HTTPS.
- Red: Parte de la red interna compartida.

**Volumen nombrado** `pgdata` declarado a nivel superior en docker-compose (sección `volumes:`).

---

### DoD Fase 0

- La estructura de carpetas existe completa y coincide con la especificada en `claude.md` más las adiciones de esta fase (`nginx/`, `tests/`).
- `pip install -r requirements.txt` resuelve sin errores.
- `pip install -r requirements-test.txt` resuelve sin errores.
- `uvicorn app.main:app --reload` arranca sin errores desde la carpeta `backend/`. El `CORSMiddleware` está activo (verificable en los logs de uvicorn al arrancar o al hacer una petición OPTIONS desde el navegador).
- `docker-compose up --build` levanta los tres contenedores. El contenedor `db` (PostgreSQL) es accesible desde el host en el puerto expuesto. El contenedor `frontend-proxy` (Nginx) escucha en 443.
- No hay credenciales hardcodeadas en código ni en `docker-compose.yml`. Todo lo que requiere configuración sale de variables de entorno.
- El archivo `.env.example` contiene todas las variables del proyecto con valores ficticios.
- `pytest` es ejecutable desde la carpeta `backend/` sin errores de importación (aún no hay tests que correr, pero el framework debe estar funcional).

---

## Fase 1 — Modelo de Datos, Migración Inicial, Repositorio y Tests del Repositorio

### Objetivo

Crear el modelo SQLAlchemy que representa la tabla `alumnos`, generar y ejecutar la migración con Alembic, construir la capa de repositorio con las operaciones de base de datos necesarias, y escribir los tests que validan que el repositorio interactúa correctamente con la base de datos.

### Prerequisito

Fase 0 completada y verificada.

---

### Archivos de producción que se crean o modifican

#### `backend/app/models/alumno.py`

Modelo SQLAlchemy que representa la tabla `alumnos`. Hereda de la base declarativa definida en `database.py`. Campos con sus características técnicas:

- `id`: `Mapped[int]`, `mapped_column` con `Integer`, `PrimaryKey`, `autoincrement=True`. Equivalente a SERIAL en PostgreSQL.
- `nombre_completo`: `Mapped[str]`, `mapped_column` con `String(255)`, `nullable=False`.
- `genero`: `Mapped[str]`, `mapped_column` con `String(20)`, `nullable=False`. Tiene un `CheckConstraint` a nivel de columna que restringe los valores a exactamente tres opciones: `'Masculino'`, `'Femenino'`, `'Otro'`.
- `fecha_nacimiento`: `Mapped[date]`, `mapped_column` con `Date`, `nullable=False`. Tipo Python: `datetime.date`.
- `departamento`: `Mapped[str]`, `mapped_column` con `String(50)`, `nullable=False`.
- `fecha_registro`: `Mapped[datetime]`, `mapped_column` con `DateTime(timezone=True)`, `nullable=False`, `server_default=func.now()`. Tipo Python: `datetime.datetime`. Significado de negocio: cuándo se registró el alumno desde la perspectiva del proceso educativo.
- `created_at`: `Mapped[datetime]`, `mapped_column` con `DateTime(timezone=True)`, `nullable=False`, `server_default=func.now()`. Metadato técnico de auditoría.
- `updated_at`: `Mapped[datetime]`, `mapped_column` con `DateTime(timezone=True)`, `nullable=False`, `server_default=func.now()`. Metadato técnico. No se actualiza automáticamente en v1 (no hay endpoints de UPDATE en este alcance), pero el campo existe en la tabla desde el inicio por anticipación de fases futuras.

Restricciones a nivel de tabla, definidas en `__table_args__`:

- `UniqueConstraint` sobre las columnas (`nombre_completo`, `fecha_nacimiento`). Esto genera el índice UNIQUE compuesto que la arquitectura llama `idx_alumnos_unicidad`. Es la red de seguridad contra condiciones de carrera (R-01).
- `Index` sobre la columna (`departamento`). Esto genera el índice `idx_alumnos_departamento` para consultas futuras por departamento.

`__tablename__ = "alumnos"`.

#### `backend/alembic/versions/XXXX_crear_tabla_alumnos.py`

Migración inicial. Se genera mediante el comando `alembic revision --autogenerate -m "crear_tabla_alumnos"`. Antes de ejecutar la migración, el archivo generado debe ser revisado manualmente para verificar que contiene exactamente:

- La tabla `alumnos` con todos los campos y tipos correctos.
- El `CheckConstraint` sobre la columna `genero` con los tres valores permitidos.
- El `UniqueConstraint` compuesto sobre `nombre_completo` y `fecha_nacimiento`.
- El `Index` sobre `departamento`.
- Los `server_default` en los campos de tipo timestamp.

Solo tras esta revisión manual se ejecuta `alembic upgrade head`.

#### `backend/app/repositories/alumnos_repo.py`

Capa de acceso a datos. Responsable de todas las interacciones con la tabla `alumnos`. Recibe una `AsyncSession` como parámetro en cada método; nunca la crea internamente. Ambos métodos usan el API de consulta de SQLAlchemy 2.0 (`select()`, `session.execute()`), no el API legacy (`session.query()`).

Métodos:

- `crear(sesion: AsyncSession, alumno: Alumno) -> Alumno`: Recibe una instancia del modelo ORM `Alumno` ya construida por la capa superior. La agrega a la sesión con `session.add()`, hace `await session.flush()` para que la base asigne el `id` sin hacer commit, y la retorna. El commit es responsabilidad de la dependency de sesión definida en `database.py`.
- `buscar_por_nombre_y_fecha(sesion: AsyncSession, nombre_completo: str, fecha_nacimiento: date) -> Alumno | None`: Ejecuta un SELECT sobre la tabla `alumnos` filtrando por ambas columnas simultáneamente. Retorna la instancia del modelo si existe un registro que coincida, o `None` si no existe ninguno.

---

### Archivos de test que se crean en esta fase

#### `backend/tests/__init__.py`

Archivo vacío. Marca el paquete de tests.

#### `backend/tests/conftest.py`

Archivo de configuración compartida de pytest para toda la suite de tests del proyecto. Contiene los fixtures que son reutilizados por múltiples archivos de test.

Fixtures que define:

- `engine_test`: Fixture async que crea un `AsyncEngine` conectado a una base de datos SQLite en memoria. El driver es `aiosqlite`. Se usa SQLite en memoria porque es rápido (no requiere servidor externo), se crea y se destruye automáticamente por cada test, y cada test parte de un estado completamente limpio. La URL de conexión es `sqlite+aiosqlite:///` (tres barras, sin nombre de archivo, indica en memoria).
- `tablas_test`: Fixture async que depende de `engine_test`. Crea todas las tablas definidas por los modelos SQLAlchemy utilizando `metadata.create_all` de la base declarativa. Esto replica el esquema de producción sin necesidad de correr Alembic en los tests. Se ejecuta una vez antes de cada test que lo necesite.
- `sesion_test`: Fixture async que depende de `engine_test` y `tablas_test`. Crea una `AsyncSession` conectada al engine de SQLite en memoria. Esta sesión es la que los tests del repositorio reciben como parámetro en lugar de la sesión real de producción.

Nota técnica sobre SQLite vs PostgreSQL en tests: SQLite no soporta todos los features de PostgreSQL. En particular, el comportamiento exacto del UNIQUE constraint en condiciones de carrera (R-01) no puede simularse en SQLite porque SQLite tiene un modelo de concurrencia diferente. Los tests del repositorio validan la lógica de interacción ORM (crear, buscar, retornar None cuando no existe). Las restricciones específicas de PostgreSQL se validan en la verificación manual durante el despliegue con docker-compose.

#### `backend/tests/test_alumnos_repo.py`

Tests del repositorio. Cada test recibe la fixture `sesion_test` como parámetro.

**Qué se mocka y por qué:** Nada se mocka en estos tests. El objetivo específico de los tests del repositorio es validar que la interacción con el ORM y la base de datos funciona correctamente. Se usa una base real (SQLite en memoria) porque si se mockeara la sesión, los tests no validarían nada útil; solo validarían que el mock retorna lo que le decimos que retorne.

**Escenarios que cubre:**

Happy path:

1. `test_crear_alumno_exitoso`: Crea una instancia del modelo Alumno con datos válidos, la pasa a `crear()`, verifica que la instancia retornada tiene un `id` asignado (no None), y que al hacer un SELECT posterior el registro existe en la base con los datos correctos.
2. `test_buscar_por_nombre_y_fecha_encontrado`: Inserta un alumno en la base, luego llama a `buscar_por_nombre_y_fecha` con el mismo nombre y fecha de nacimiento. Verifica que retorna la instancia correcta (no None, y los campos coinciden con los insertados).

Edge cases:

3. `test_buscar_por_nombre_y_fecha_no_encontrado`: Llama a `buscar_por_nombre_y_fecha` con un nombre y fecha que no existen en la base (la base está vacía). Verifica que retorna None.
4. `test_buscar_nombre_correcto_fecha_incorrecta`: Inserta un alumno. Busca con el mismo nombre pero una fecha de nacimiento diferente. Verifica que retorna None. Esto valida que la búsqueda requiere la coincidencia de AMBAS columnas, no solo una.
5. `test_buscar_fecha_correcta_nombre_incorrecto`: El inverso del test anterior. Misma fecha de nacimiento, diferente nombre. Verifica que retorna None.
6. `test_crear_dos_alumnos_distintos_exitoso`: Crea dos alumnos con datos totalmente diferentes. Verifica que ambos existen en la base con ids distintos y que no hay conflicto. Valida que el repositorio no introduce restricciones artificiales más allá de las que la base impone.

---

### DoD Fase 1

- `alembic upgrade head` ejecuta exitosamente contra PostgreSQL.
- La tabla `alumnos` existe en la base de datos con todos los campos, tipos, restricciones e índices correctos. Verificable con `\d alumnos` y `\di` en psql.
- El índice UNIQUE compuesto y el índice sobre departamento existen.
- `pytest tests/test_alumnos_repo.py` ejecuta y todos los tests pasan en verde.
- No hay conexión a base de datos de producción durante la ejecución de tests.

---

## Fase 2 — Schemas Pydantic, Excepciones, Autenticación JWT, Servicio de Negocio, Router HTTP y sus Tests

### Objetivo

Completar el backend funcional. Esto incluye los schemas de validación y serialización, las excepciones del dominio y el middleware de errores centralizado, el sistema de autenticación JWT con endpoint de login, la lógica de negocio en el servicio, el endpoint POST `/api/alumnos`, y la suite completa de tests automatizados que cubre todos los escenarios que en versiones anteriores del plan requerían verificación manual con curl.

### Prerequisito

Fase 1 completada y verificada.

Esta fase se descompone en sub-etapas con orden de implementación recomendado. Las dependencias entre sub-etapas se detalan al final de la sección.

---

### Sub-etapa 2.1 — Constantes Centralizadas

#### `backend/app/config/constantes.py`

Módulo que contiene la lista de departamentos válidos como una constante inmutable. Esta es la ÚNICA fuente de verdad para los 9 departamentos en todo el backend. Nada más en el codebase define esta lista. El tipo debe ser `frozenset` (no `list` ni `set`) para señalar explícitamente que el valor no debe ser modificado en runtime.

La constante contiene exactamente estos 9 valores, con tildes correctas según la fuente de verdad del proyecto (`claude.md`):

```
DEPARTAMENTOS_VALIDOS = frozenset({
    "Beni",
    "Chuquisaca",
    "Cochabamba",
    "La Paz",
    "Oruro",
    "Pando",
    "Potosí",
    "Santa Cruz",
    "Tarija",
})
```

El servicio de negocio importa esta constante desde este módulo. Ninguna otra parte del backend replica esta lista.

---

### Sub-etapa 2.2 — Schemas Pydantic

#### `backend/app/schemas/alumno.py`

Modelos Pydantic v2 para validación de entrada y serialización de salida. Se sigue el patrón Base/Create/Read para maximizar reutilización y desacoplar el contrato de entrada del de salida.

- `AlumnoBase`: Schema base con los campos compartidos entre request y response. Campos: `nombre_completo` (str), `genero` (str), `fecha_nacimiento` (date), `departamento` (str). Todos obligatorios. Validación de tipo únicamente; las reglas de negocio (departamento válido, edad suficiente) NO van aquí, son responsabilidad de la capa de servicio.
- `AlumnoCreate(AlumnoBase)`: Hereda de `AlumnoBase`. Es el esquema que FastAPI usa para parsear el body del POST `/api/alumnos`. No agrega campos en v1, pero su existencia permite agregar campos específicos de creación en fases futuras sin tocar `AlumnoBase`.
- `AlumnoRead(AlumnoBase)`: Schema de respuesta. Agrega los campos que vienen de la base de datos tras la inserción: `id` (int), `fecha_registro` (datetime), `created_at` (datetime), `updated_at` (datetime). Tiene `model_config = ConfigDict(from_attributes=True)` para que Pydantic pueda leer los valores directamente del objeto ORM sin conversión manual.

---

### Sub-etapa 2.3 — Excepciones y Middleware de Errores

#### `backend/app/middleware/errors.py`

Define las excepciones del dominio del proyecto:

- `ValidationException`: Para errores de validación de reglas de negocio (departamento inválido, edad insuficiente). Se mapea a HTTP 400. Carga un atributo `message` (str) con el texto descriptivo del error.
- `DuplicateAlumnoException`: Para el conflicto de unicidad cuando el SELECT previo detecta que ya existe un alumno con ese nombre y fecha de nacimiento. Se mapea a HTTP 409. Carga un atributo `message` (str) con el texto descriptivo.

#### `backend/app/main.py` — MODIFICAR

Se registran exception handlers mediante el decorador `@app.exception_handler` de FastAPI para los siguientes casos:

- `ValidationException` → `JSONResponse` con `status_code` 400 y body `{"detail": "<mensaje de la excepción>"}`.
- `DuplicateAlumnoException` → `JSONResponse` con `status_code` 409 y body `{"detail": "<mensaje de la excepción>"}`.
- `IntegrityError` de SQLAlchemy (importado desde `sqlalchemy.exc`) → `JSONResponse` con `status_code` 409 y body con un mensaje GENÉRICO y amigable, por ejemplo: `{"detail": "Ya existe un alumno registrado con ese nombre y fecha de nacimiento."}`. Este handler es la mitigación de R-01: captura el error que PostgreSQL lanza cuando el INSERT falla por el UNIQUE constraint en una condición de carrera. El mensaje retornado al cliente no debe contener ninguna parte del texto del error interno de PostgreSQL; eso sería revelar detalles de la implementación.

El formato de respuesta de error `{"detail": "..."}` es deliberado: coincide con el formato que FastAPI usa por defecto para `HTTPException` y para los errores de validación Pydantic (422). Esto resulta en una API donde todos los errores tienen el mismo contrato de respuesta, simplificando el consumo desde el frontend.

---

### Sub-etapa 2.4 — Autenticación JWT

#### `backend/app/middleware/auth.py`

Contiene toda la lógica de autenticación del proyecto. Se descompone en estas responsabilidades:

**Lectura de credenciales configuradas:** Lee `ADMIN_USERNAME` y `ADMIN_PASSWORD_HASH` desde settings. Estos son los únicos usuarios válidos en v1.

**Generación de tokens:** Una función `crear_token_acceso(data: dict) -> str` que recibe un payload base (típicamente `{"sub": username}`), agrega el claim `exp` calculado sumando `ACCESS_TOKEN_EXPIRE_MINUTES` minutos a la fecha/hora actual (con timezone UTC), y firma el token con `SECRET_KEY` usando algoritmo HS256 vía PyJWT.

**Validación de tokens:** Una función `obtener_usuario_actual(token: str) -> dict` que decodifica el token usando PyJWT. El parámetro `algorithms` se especifica explícitamente como `["HS256"]`; nunca se deja abierto. PyJWT valida automáticamente el claim `exp` al decodificar; si el token está expirado lanza `ExpiredSignatureError`. Si cualquier parte de la decodificación falla (token malformado, firma inválida, expirado), se lanza una excepción que se convierte en respuesta HTTP 401.

**Dependency de FastAPI:** Una función que actúa como dependency inyectable (para usar con `Depends`). Su responsabilidad es extraer el token del header HTTP `Authorization`. El formato esperado es `Bearer <token>`. Si el header no existe o no tiene el formato esperado, retorna 401 inmediatamente sin intentar decodificar. Si existe, extrae el token y lo pasa a `obtener_usuario_actual`. El resultado (el payload decodificado) se retorna como valor de la dependency.

#### `backend/app/routers/auth.py`

Router con un solo endpoint:

- `POST /api/auth/login`: Recibe en el body un JSON con dos campos: `username` (str) y `contrasena` (str). Compara `username` contra `ADMIN_USERNAME`. Si coincide, verifica `contrasena` contra `ADMIN_PASSWORD_HASH` usando la función de verificación de passlib bcrypt (no comparación de strings en plano). Si ambas verificaciones pasan, genera un token con `crear_token_acceso` y retorna `{"access_token": "<token>", "token_type": "bearer"}` con status 200. Si cualquier verificación falla, retorna 401. El endpoint no debe revelar si fue el username o la contraseña lo que falló; ambos casos retornan el mismo error genérico.

Este router se monta en `main.py` con prefijo `/api`.

---

### Sub-etapa 2.5 — Servicio de Negocio

#### `backend/app/services/alumnos_service.py`

Capa de lógica de negocio. Es la única parte del sistema que conoce las reglas del dominio. Recibe una `AsyncSession` (inyectada por la capa superior) y una instancia de `AlumnoCreate` (el schema Pydantic de entrada ya validado por FastAPI). Implementa las tres reglas de negocio en este orden exacto. El orden importa: las validaciones que no necesitan la base de datos se ejecutan primero (barato), la consulta SELECT se ejecuta al final antes del INSERT (costoso en comparación relativa).

**1. Validación de departamento:** Compara `alumno_create.departamento` contra `DEPARTAMENTOS_VALIDOS` importado de `constantes.py`. Si el valor no está en el frozenset, lanza `ValidationException` con un mensaje que indique cuáles son los departamentos permitidos. El repositorio no se llama en este caso.

**2. Validación de edad:** Calcula la edad del alumno como la diferencia entre la fecha actual y `alumno_create.fecha_nacimiento`. La fecha actual se obtiene de forma explícita con awareness de zona horaria: `datetime.now(timezone.utc)`. La condición es estricta: el alumno debe tener MÁS de 4 años, no exactamente 4. Es decir, si hoy es exactamente el día de su 4to cumpleaños, la validación falla. Si es un día después de su 4to cumpleaños, pasa. Si la edad es menor o igual a 4 años, lanza `ValidationException` con mensaje descriptivo. El repositorio no se llama en este caso.

**3. Chequeo de unicidad:** Llama al método `buscar_por_nombre_y_fecha` del repositorio, pasando la sesión y los valores de nombre y fecha del schema. Si retorna una instancia (no None), lanza `DuplicateAlumnoException` con un mensaje que indique que ya existe un alumno registrado con esa combinación. El método `crear` del repositorio no se llama en este caso.

Si las tres validaciones pasan: Construye una instancia del modelo ORM `Alumno` a partir de los datos del schema `AlumnoCreate`. La pasa al método `crear` del repositorio. Retorna la instancia creada (que ya tiene el `id` asignado por la base tras el flush).

El servicio no hace commit ni rollback de la sesión. Esa responsabilidad pertenece a la dependency de sesión definida en `database.py`.

---

### Sub-etapa 2.6 — Router de Alumnos

#### `backend/app/routers/alumnos.py`

Router que define el endpoint POST:

- `POST /api/alumnos`: El body se parsea automáticamente como `AlumnoCreate` por FastAPI (validación Pydantic). Si el body no cumple con el esquema (campos faltantes, tipos incorrectos), FastAPI retorna 422 automáticamente sin que el código del endpoint se ejecute. Las dependencies inyectadas son: la sesión de base de datos (de `database.py`) y la dependency de autenticación (de `auth.py`). La dependency de autenticación se ejecuta primero; si no hay token válido, FastAPI retorna 401 antes de ejecutar cualquier otra lógica. El cuerpo del endpoint llama al servicio pasando la sesión y el schema, convierte el resultado (modelo ORM) al schema de respuesta `AlumnoRead` usando `AlumnoRead.model_validate(resultado)`, y retorna la respuesta con status code 201.
- No contiene lógica de negocio ni acceso directo a la base de datos. Su responsabilidad es exclusivamente HTTP: parsear request, delegar al servicio, serializar response.

#### `backend/app/main.py` — MODIFICAR

Monta el router de `auth` con prefijo `/api` y el router de `alumnos` con prefijo `/api`.

---

### Archivos de test que se crean en esta fase

#### `backend/tests/test_auth.py`

Tests del endpoint de login y de la lógica de generación y validación de tokens.

**Qué se mocka y por qué:** Se mocka la lectura de `ADMIN_USERNAME` y `ADMIN_PASSWORD_HASH` desde settings, para que los tests no dependan de variables de entorno del entorno de desarrollo. Se proveen valores conocidos y fijos en cada test.

**Escenarios que cubre:**

Happy path:

1. `test_login_credenciales_correctas_retorna_200_con_token`: POST a `/api/auth/login` con username y contraseña correctas. Verifica status 200. Verifica que el body contiene `access_token` (string no vacío) y `token_type` con valor exacto `"bearer"`.
2. `test_token_generado_es_decodificable`: Toma el token retornado por el login exitoso y lo decodifica con PyJWT usando la misma `SECRET_KEY` configurada. Verifica que el payload contiene el claim `sub` con el username correcto y el claim `exp` con una fecha en el futuro.

Edge cases:

3. `test_login_contrasena_incorrecta_retorna_401`: Username correcto, contraseña equivocada. Verifica status 401.
4. `test_login_username_incorrecto_retorna_401`: Username que no existe. Verifica status 401.
5. `test_login_body_vacio_retorna_422`: POST sin body o con body que no es JSON válido. Verifica status 422.

---

#### `backend/tests/test_alumnos_service.py`

Tests del servicio de negocio. Esta es la suite más crítica del proyecto: cubre las tres reglas de negocio y sus variantes en aislamiento completo de la base de datos.

**Qué se mocka y por qué:**

- La `AsyncSession` y los métodos del repositorio (`crear`, `buscar_por_nombre_y_fecha`) se mockan mediante `unittest.mock.AsyncMock`. El motivo es aislamiento: los tests del servicio validan la lógica de negocio, no la interacción con la base de datos. Esa responsabilidad ya fue testeada en `test_alumnos_repo.py`. Si se usara una base real aquí, los tests serían más lentos, más frágiles (dependientes de estado preexistente), y no validarían la lógica en aislamiento.
- La fecha actual se mocka mediante `unittest.mock.patch` sobre la llamada que el servicio hace para obtener "hoy". Esto permite controlar exactamente qué fecha es "hoy" en cada test, eliminando flakiness por paso del tiempo real. Sin esta mock, un test que pasa hoy podría fallar mañana si la fecha límite cambia.

**Escenarios que cubre (los 9 escenarios principales que reemplazan la verificación manual):**

Happy path:

1. `test_crear_alumno_exitoso`: Datos válidos en todos los campos. El mock de `buscar_por_nombre_y_fecha` retorna None (no existe duplicado). El mock de `crear` retorna una instancia con id asignado. Verifica que el servicio retorna esa instancia sin lanzar excepción. Verifica que `crear` fue llamado exactamente una vez con los datos correctos.

Validación de departamento (regla 1):

2. `test_departamento_invalido_lanza_validation_exception`: El campo departamento contiene un valor fuera de los 9 permitidos (ejemplo: `"Buenos Aires"`). Verifica que se lanza `ValidationException`. Verifica que el mensaje de error menciona los departamentos permitidos. Verifica que el repositorio NO fue llamado en ninguno de sus métodos (la validación falla antes de tocar la DB).
3. `test_departamento_valido_todos_los_9`: Ejecuta el servicio una vez por cada uno de los 9 departamentos válidos (incluyendo `"Potosí"` con tilde). Verifica que ninguno lanza `ValidationException` por departamento. Esto valida que la constante `DEPARTAMENTOS_VALIDOS` está correcta y completa, y que la comparación funciona con caracteres especiales como tildes.

Validación de edad (regla 2):

4. `test_edad_menor_a_4_anos_lanza_validation_exception`: La fecha de nacimiento se setea (mediante la mock de "hoy") para que la edad calculada sea 3 años. Verifica que se lanza `ValidationException` con mensaje sobre edad insuficiente.
5. `test_edad_exactamente_4_anos_lanza_validation_exception`: La fecha de nacimiento se setea para que la edad sea exactamente 4 años (hoy es exactamente el día de su 4to cumpleaños). Verifica que se lanza `ValidationException`. Este es el caso límite más crítico: la regla dice "más de 4 años", no "4 años o más". Si la implementación usa `<=` cuando debe usar `<`, o viceversa, este test lo detecta.
6. `test_edad_4_anos_y_un_dia_exitoso`: La fecha de nacimiento se setea para que la edad sea 4 años y 1 día (el día siguiente al 4to cumpleaños). Verifica que NO se lanza excepción por edad y que el flujo continúa al chequeo de unicidad. Este es el primer valor que debe pasar la validación.

Chequeo de unicidad (regla 3):

7. `test_alumno_duplicado_lanza_duplicate_exception`: El mock de `buscar_por_nombre_y_fecha` retorna una instancia existente (no None). Verifica que se lanza `DuplicateAlumnoException` con mensaje descriptivo. Verifica que el mock de `crear` NO fue llamado (no se intenta el INSERT).
8. `test_alumno_no_duplicado_cuando_buscar_retorna_none`: El mock de `buscar_por_nombre_y_fecha` retorna None. Verifica que el servicio NO lanza excepción de duplicado y continúa al INSERT.

Condición de carrera (R-01, nivel de propagación):

9. `test_integrity_error_se_propaga`: Se simula el escenario donde el SELECT previo retornó None (no hay duplicado aparente) pero el INSERT falla con un `IntegrityError` de SQLAlchemy (por el UNIQUE constraint en la DB). El mock de `crear` se configura para lanzar `IntegrityError` al ser llamado. Verifica que esta excepción se propaga sin ser swallowed ni transformada por el servicio. La responsabilidad de convertirla en respuesta HTTP 409 pertenece al exception handler registrado en `main.py`, y se valida por separado en `test_endpoint_alumnos.py`.

---

#### `backend/tests/test_endpoint_alumnos.py`

Tests de integración del endpoint POST `/api/alumnos`. Estos tests levantan la aplicación FastAPI completa en memoria usando `httpx.AsyncClient` como cliente HTTP y prueban el contrato HTTP completo: status codes, headers, formato del body de respuesta.

**Qué se mocka y por qué:**

- La dependency de sesión de base de datos se reemplaza mediante `app.dependency_overrides` de FastAPI por una mock. El interés aquí está en el contrato HTTP, no en la persistencia real.
- La dependency de autenticación se reemplaza también mediante `dependency_overrides`. En los tests donde la autenticación debe pasar, la dependency se reemplaza por una que retorna un usuario ficticio sin necesidad de generar y validar tokens reales. En los tests donde debe fallar, se reemplaza por una que lanza la excepción de 401.
- El servicio de negocio NO se mocka. Se ejecuta la lógica real del servicio para validar la integración router-servicio. Esto significa que los métodos del repositorio (que el servicio llama) sí se mockan, por la misma razón que en `test_alumnos_service`: aislamiento de la DB real.

**Escenarios que cubre:**

Autenticación:

1. `test_post_sin_token_retorna_401`: Petición POST a `/api/alumnos` sin header Authorization. Verifica status 401.
2. `test_post_con_token_invalido_retorna_401`: Petición POST con header `Authorization: Bearer <valor_malformado>`. Verifica status 401.

Registro exitoso:

3. `test_post_registro_exitoso_retorna_201`: Petición POST con token válido (dependency mockeada como autenticada) y todos los datos correctos (departamento válido, edad mayor a 4 años, no duplicado). Verifica status 201. Verifica que el body de respuesta contiene todos los campos de `AlumnoRead`: `id` (entero positivo), `nombre_completo`, `genero`, `fecha_nacimiento`, `departamento`, `fecha_registro`, `created_at`, `updated_at`.

Errores de validación de negocio (400):

4. `test_post_departamento_invalido_retorna_400`: Datos correctos excepto departamento fuera de los 9 permitidos. Verifica status 400. Verifica que el body contiene el campo `detail` con un mensaje descriptivo.
5. `test_post_edad_insuficiente_retorna_400`: Datos correctos excepto fecha de nacimiento que implica edad menor o igual a 4 años. Verifica status 400 y mensaje en `detail`.

Conflicto de unicidad detectado por el servicio (409):

6. `test_post_alumno_duplicado_retorna_409`: El mock del repositorio `buscar_por_nombre_y_fecha` está configurado para retornar una instancia existente. Verifica status 409 y mensaje en `detail`.

Condición de carrera (R-01) — test explícito:

7. `test_post_condicion_de_carrera_integrity_error_retorna_409`: Este test simula específicamente el escenario descrito en R-01 de la arquitectura. El mock del repositorio `buscar_por_nombre_y_fecha` retorna None (el SELECT previo no detecta el duplicado). El mock del repositorio `crear` lanza un `IntegrityError` de SQLAlchemy (simula que el INSERT falla por el UNIQUE constraint en la base de datos, porque otro usuario insertó el mismo alumno entre el SELECT y el INSERT). Verifica que el exception handler de `main.py` captura este `IntegrityError` y retorna status 409. Verifica que el body contiene un mensaje genérico amigable en `detail` y que NO contiene ninguna parte del traceback ni del mensaje interno de PostgreSQL. Este test es la verificación automatizada directa de la mitigación de R-01.

Validación Pydantic automática (422):

8. `test_post_body_vacio_retorna_422`: Petición POST con body vacío. Verifica status 422.
9. `test_post_campo_faltante_retorna_422`: Petición POST con body que le falta un campo obligatorio (ejemplo: sin `genero`). Verifica status 422.

---

### Dependencias entre sub-etapas dentro de Fase 2

- 2.1 (Constantes), 2.2 (Schemas), 2.3 (Excepciones): Pueden implementarse en paralelo entre sí. No tienen dependencias mutuas.
- 2.4 (Auth): Puede implementarse en paralelo con 2.1, 2.2, 2.3. Sus tests (`test_auth.py`) se escriben en el momento en que 2.4 está listo.
- 2.5 (Servicio): Depende de 2.1 (necesita `DEPARTAMENTOS_VALIDOS`), 2.2 (necesita `AlumnoCreate`), y 2.3 (necesita `ValidationException` y `DuplicateAlumnoException`). Sus tests (`test_alumnos_service.py`) se escriben justo después de que el servicio está implementado.
- 2.6 (Router): Depende de 2.5, 2.4, y 2.2. Sus tests (`test_endpoint_alumnos.py`) se escriben al final de la fase cuando todo está conectado.

---

### DoD Fase 2

- `pytest tests/` ejecuta la suite completa y todos los tests pasan en verde. Esto incluye los tests de Fase 1 (`test_alumnos_repo.py`) y los de Fase 2 (`test_auth.py`, `test_alumnos_service.py`, `test_endpoint_alumnos.py`).
- Los siguientes escenarios están cubiertos por tests automatizados y pasan: autenticación ausente (401), token inválido (401), login exitoso (200 con token), registro exitoso (201 con `AlumnoRead`), departamento inválido (400), edad insuficiente (400), alumno duplicado detectado por servicio (409), condición de carrera R-01 con `IntegrityError` (409 con mensaje genérico), body vacío (422), campo faltante (422).
- El endpoint POST `/api/alumnos` funciona correctamente cuando se verifica manualmente con curl o Postman contra el servidor local conectado a PostgreSQL real. Esta verificación manual es complementaria a los tests (valida la integración end-to-end con la base real, algo que los tests no hacen).
- No hay stack traces ni detalles internos de la base de datos expuestos en ninguna respuesta HTTP de error.
- La autenticación JWT está activa. Sin token válido no se puede acceder a POST `/api/alumnos`.

---

## Estructura de archivos completa al final de Fase 2

```
/
├── nginx/
│   ├── nginx.conf                          # Configuración de Nginx (server, proxy, TLS)
│   └── certs/                              # Certificados TLS (auto-firmados en dev, en .gitignore)
│       ├── cert.pem
│       └── key.pem
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                         # Instancia FastAPI, CORS, routers, exception handlers
│   │   ├── routers/
│   │   │   ├── __init__.py
│   │   │   ├── alumnos.py                  # POST /api/alumnos
│   │   │   └── auth.py                     # POST /api/auth/login
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   └── alumnos_service.py          # 3 reglas de negocio + creación
│   │   ├── repositories/
│   │   │   ├── __init__.py
│   │   │   └── alumnos_repo.py             # crear(), buscar_por_nombre_y_fecha()
│   │   ├── schemas/
│   │   │   ├── __init__.py
│   │   │   └── alumno.py                   # AlumnoBase, AlumnoCreate, AlumnoRead
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   └── alumno.py                   # Modelo SQLAlchemy tabla alumnos
│   │   ├── config/
│   │   │   ├── __init__.py
│   │   │   ├── database.py                 # AsyncEngine, sesión, base declarativa, dependency
│   │   │   ├── settings.py                 # BaseSettings con todas las variables de entorno
│   │   │   └── constantes.py               # DEPARTAMENTOS_VALIDOS (frozenset, 9 valores)
│   │   └── middleware/
│   │       ├── __init__.py
│   │       ├── auth.py                     # JWT: crear token, validar token, dependency
│   │       └── errors.py                   # ValidationException, DuplicateAlumnoException
│   ├── tests/
│   │   ├── __init__.py
│   │   ├── conftest.py                     # Fixtures: engine SQLite en memoria, sesión, tablas
│   │   ├── test_alumnos_repo.py            # 6 tests del repositorio (Fase 1)
│   │   ├── test_alumnos_service.py         # 9 tests del servicio (Fase 2)
│   │   ├── test_endpoint_alumnos.py        # 9 tests del endpoint POST (Fase 2)
│   │   └── test_auth.py                    # 5 tests de login y tokens (Fase 2)
│   ├── alembic/
│   │   ├── env.py                          # Configurado para async + autoimport de modelos
│   │   └── versions/
│   │       └── XXXX_crear_tabla_alumnos.py # Migración inicial
│   ├── alembic.ini
│   ├── Dockerfile
│   ├── requirements.txt                    # Dependencias de producción
│   ├── requirements-test.txt               # Dependencias de testing (-r requirements.txt + pytest, etc)
│   ├── .env.example                        # Plantilla de variables de entorno (en el repo)
│   └── .env                                # En .gitignore. Nunca en el repositorio.
├── frontend/
│   └── (estructura del frontend — fuera del alcance de este plan)
├── docker-compose.yml                      # 3 servicios completos: db, backend, frontend-proxy
├── specs/
│   ├── 00_functional_specs.md
│   └── 01_architecture_spects.md
└── claude.md
```

---

## Diagrama de dependencias entre módulos

Flujo de una petición POST exitosa desde el cliente hasta la base de datos y de vuelta:

```
HTTP Request (puerto 443)
    │
    ▼
nginx/nginx.conf  ── TLS termination ── proxy /api/* → backend:8000
    │
    ▼
main.py  →  dependency auth.py
            (extrae token del header Authorization)
            (decodifica y valida JWT)
            (retorna 401 si falla cualquier paso)
    │
    ▼  (token válido)
routers/alumnos.py
    (parsea body como AlumnoCreate vía Pydantic)
    (retorna 422 automáticamente si el body no cumple el esquema)
    │
    ▼
services/alumnos_service.py
    │
    ├── valida departamento contra config/constantes.py     → 400 si falla
    │
    ├── calcula edad contra fecha actual (UTC)              → 400 si falla
    │
    ├── llama a repositories/alumnos_repo.py
    │       └── buscar_por_nombre_y_fecha()
    │               │
    │               ▼
    │           base de datos (SELECT)                      → 409 si existe
    │
    └── llama a repositories/alumnos_repo.py
            └── crear()
                    │
                    ▼
                base de datos (INSERT)                      → 409 si IntegrityError (R-01)
    │
    ▼  (todas las validaciones pasaron, INSERT exitoso)
routers/alumnos.py
    (convierte modelo ORM → AlumnoRead)
    (retorna respuesta con status 201)
```

---

## Resumen de cobertura de tests por capa

| Capa | Archivo de test | Base de datos | Qué se mocka | Qué valida |
|---|---|---|---|---|
| Repositorio | `test_alumnos_repo.py` | SQLite en memoria (real, no mock) | Nada | Interacción ORM: crear, buscar, None cuando no existe |
| Servicio | `test_alumnos_service.py` | No conecta | Sesión, repositorio, fecha actual | Lógica de negocio aislada: departamento, edad (incluyendo límites), unicidad, propagación de IntegrityError |
| Endpoint | `test_endpoint_alumnos.py` | No conecta | Dependency sesión, dependency auth, repositorio | Contrato HTTP: status codes, formato respuesta, R-01 como 409 |
| Auth | `test_auth.py` | No conecta | Settings (username/hash) | Login, generación de token, estructura del payload |

---

## Consideraciones de seguridad

1. **Inyección SQL:** Mitigada por diseño al usar SQLAlchemy con queries parametrizadas automáticas. Nunca se construye SQL concatenando strings con datos del usuario.
2. **Exposición de datos internos:** El handler de `IntegrityError` retorna un mensaje genérico. El test `test_post_condicion_de_carrera_integrity_error_retorna_409` verifica explícitamente que el mensaje no contiene detalles del error interno de PostgreSQL.
3. **Token JWT:** `SECRET_KEY` debe ser mínimo 32 caracteres aleatorios. Se especifica `algorithms=["HS256"]` explícitamente en `jwt.decode()`. Nunca se deja abierto el parámetro de algoritmos.
4. **Contraseña del admin:** Se almacena como hash bcrypt en variable de entorno. La comparación usa la función de verificación de passlib, no comparación de strings. El endpoint de login retorna el mismo error genérico tanto si falla el username como si falla la contraseña.
5. **CORS:** Solo activo en entorno de desarrollo. En producción Nginx es el punto único de entrada y el backend nunca ve peticiones de origen cruzado.
6. **TLS:** Terminado en Nginx en el puerto 443. En desarrollo se usa certificado auto-firmado. En producción se reemplaza por certificado válido.
7. **Volumen PostgreSQL:** Named volume en docker-compose según R-05. La persistencia de datos no depende del ciclo de vida del contenedor.

---

## Consideraciones para fases futuras

Las siguientes extensiones no están en el alcance de v1, pero el diseño las anticipa:

- **GET `/api/alumnos`:** El índice sobre `departamento` y el modelo ya existen. Se agrega método al repositorio, endpoint al router, schema de respuesta paginada, y sus tests correspondientes.
- **Nuevos campos en el modelo:** Solo requiere modificar `models/alumno.py`, generar una nueva migración con Alembic, y actualizar los schemas Pydantic. Los tests existentes no se rompen.
- **Roles de usuario:** El payload del JWT puede incluir un campo de rol. La dependency de auth se extiende para verificar roles sin cambiar su interfaz externa.
- **Tabla de usuarios real:** Se agrega modelo, migración, repositorio y servicio de usuarios. El middleware `auth.py` se refactoriza pero su interfaz externa (la dependency) permanece igual, minimizando impacto en tests existentes.
- **Exportación de datos (CSV/Excel):** Se agrega como endpoint separado o como funcionalidad dentro del GET de listado. El esquema y los índices ya soportan las consultas necesarias.
