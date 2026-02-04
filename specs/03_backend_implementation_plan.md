# Plan de Implementacion del Backend -- Sistema de Registro de Alumnos (SRA)

**Versión:** 3.0
**Fecha:** 2026-02-04
**Estado:** Aprobado

---

## Convenios que aplican a todo el plan

Estos puntos aplican transversalmente a cada fase. No se repiten en cada seccion pero deben ser verificados como parte del DoD en todas ellas.

1. Todos los nombres de variables, modelos SQLAlchemy, campos Pydantic, y comentarios deben estar en español, siguiendo snake_case.
2. Cero valores hardcoded para credenciales, URLs de base de datos, secret keys, puertos, o cualquier dato de entorno. Todo se lee desde variables de entorno via Pydantic BaseSettings.
3. El motor de base de datos debe ser async (AsyncEngine / AsyncSession). FastAPI es async por naturaleza; bloquear el event loop con sesiones sincronas es un error de arquitectura.
4. Autenticacion JWT obligatoria desde el primer despliegue funcional. No existe un estado intermedio "sin auth".
5. Todas las respuestas de error deben ser JSON estructurado, nunca HTML ni stack traces en la respuesta HTTP.
6. La lista de departamentos validos es la unica fuente de verdad en el backend. El frontend puede tenerla duplicada para UX, pero la validacion final siempre ocurre en el servidor.
7. El calculo de edad siempre se realiza en el backend. La zona horaria del servidor debe estar configurada explicitamente (no depender de la zona del sistema operativo sin control).
8. La variable `ENVIRONMENT` controla comportamientos que difieren entre desarrollo y producción (ej: CORSMiddleware activo solo fuera de producción).

---

## Fase 0 -- Preparacion del Entorno y Estructura de Carpetas

### Objetivo

Establecer la estructura de carpetas, las dependencias Python, la configuracion de Alembic, el archivo `docker-compose.yml` con los tres servicios completos, la configuración de Nginx, y el middleware CORS para desarrollo local. Este es el cimiento sobre el cual se construyen las fases siguientes.

### Archivos que se crean

**`backend/requirements.txt`**

Lista de dependencias Python de producción con versiones fijas (pin) para reproducibilidad:
- `fastapi` — framework principal
- `uvicorn[standard]` — servidor ASGI
- `sqlalchemy[asyncio]` — ORM con soporte async
- `asyncpg` — driver async de PostgreSQL, requerido por SQLAlchemy async
- `alembic` — migraciones
- `pydantic` — validación, viene con FastAPI pero se fija versión
- `pydantic-settings` — BaseSettings para variables de entorno, paquete separado en Pydantic v2
- `pyjwt` — autenticación JWT
- `passlib[bcrypt]` — hashing de contraseñas para el usuario de administración
- `python-dotenv` — carga de `.env` en desarrollo local

**`backend/requirements-test.txt`**

Dependencias de testing que extienden `requirements.txt`. El archivo comienza con `-r requirements.txt` para instalar todo lo de producción primero:
- `-r requirements.txt`
- `pytest` — framework de tests
- `pytest-asyncio` — soporte para tests async
- `httpx` — cliente async para testear endpoints de FastAPI
- `aiosqlite` — driver async de SQLite, necesario para los tests del repositorio que usan base en memoria

Esta separación es deliberada: el contenedor de producción instala solo `requirements.txt`. El entorno de desarrollo y CI instalan `requirements-test.txt` y obtienen todo.

**`backend/app/__init__.py`** — Archivo vacío. Marca el paquete.

**`backend/app/config/__init__.py`** — Archivo vacío.

**`backend/app/config/settings.py`**

Clase que hereda de `pydantic_settings.BaseSettings`. Define todas las variables de entorno que el backend necesita:
- `DATABASE_URL`: string de conexion a PostgreSQL (formato asyncpg: `postgresql+asyncpg://...`).
- `SECRET_KEY`: string para firmar tokens JWT.
- `ACCESS_TOKEN_EXPIRE_MINUTES`: entero, tiempo de vida del token de acceso (valor por defecto recomendado: 60).
- `ADMIN_USERNAME`: string, nombre de usuario del administrador.
- `ADMIN_PASSWORD_HASH`: string, hash bcrypt de la contraseña del administrador.
- `ENVIRONMENT`: string, entorno actual. Valores esperados: `"development"` o `"production"`. Valor por defecto: `"development"`.
- Debe tener `model_config` con `env_file=".env"` para leer desde archivo en desarrollo local.
- Esta clase debe ser instanciada una sola vez (singleton) y consumida mediante dependency injection en el resto del backend.

**`backend/app/config/database.py`**

Configuracion de SQLAlchemy async. Contiene:
- Creacion del `AsyncEngine` a partir de `settings.DATABASE_URL`.
- Creacion de la `async_sessionmaker` (sesiones asincronas).
- La clase base declarativa (`DeclarativeBase`) que todos los modelos SQLAlchemy heredaran.
- Una funcion dependency (para usar con FastAPI `Depends`) que provee una sesion de base de datos por request, con manejo correcto de cierre y rollback en caso de excepcion. El commit se hace al final de la dependency si no hubo excepcion durante el request.

**Archivos `__init__.py` vacíos:**
- `backend/app/routers/__init__.py`
- `backend/app/services/__init__.py`
- `backend/app/repositories/__init__.py`
- `backend/app/schemas/__init__.py`
- `backend/app/models/__init__.py`
- `backend/app/middleware/__init__.py`

**`backend/app/main.py`**

Instancia de FastAPI. En esta fase contiene:
- La creacion del objeto `FastAPI` con título y versión.
- **CORSMiddleware:** Se agrega como middleware. Se configura para permitir orígenes desde el frontend en desarrollo (ej: `http://localhost:5173`). **Condicionamiento:** El middleware se monta SOLO cuando `settings.ENVIRONMENT != "production"`. En producción, Nginx es el punto único de entrada y maneja CORS de forma implícita al servir frontend y backend desde el mismo origen. Sin esta condición, en desarrollo todas las peticiones del frontend fallan con error CORS antes de llegar al endpoint.
- No monta routers aun (eso es Fase 2). Su función aquí es validar que uvicorn arranca sin errores y que el middleware CORS está activo.

**`backend/alembic.ini`** y **`backend/alembic/`**

Configuracion de Alembic generada con `alembic init`. El archivo `alembic/env.py` debe ser modificado para:
- Importar el `AsyncEngine` creado en `database.py`.
- Importar la base declarativa (para que autogenerate pueda comparar modelos).
- Usar el modo async de Alembic (mediante `run_async`).
- Leer la URL de la base de datos desde `settings`, no desde un valor hardcoded en `alembic.ini`.

**`backend/.env.example`**

Archivo de ejemplo con los 6 valores ficticios documentados. El archivo `.env` real debe estar en `.gitignore`. Nunca en el repositorio.

```
# Conexión a la base de datos (formato asyncpg)
DATABASE_URL=postgresql+asyncpg://usuario:contraseña@localhost:5432/sra_db

# Secret key para firmar tokens JWT (mínimo 32 caracteres, generado aleatoriamente)
SECRET_KEY=cambiar_por_un_valor_aleatorio_de_al_menos_32_caracteres

# Tiempo de vida del token de acceso en minutos
ACCESS_TOKEN_EXPIRE_MINUTES=60

# Usuario de administración
ADMIN_USERNAME=admin

# Hash bcrypt de la contraseña del administrador
# Se genera con: python -c "from passlib.hash import bcrypt; print(bcrypt.hash('tu_contraseña'))"
ADMIN_PASSWORD_HASH=$2b$12$cambiar_por_hash_real_generado_con_bcrypt

# Entorno de ejecución: development | production
ENVIRONMENT=development
```

**`nginx/nginx.conf`**

Configuracion de Nginx. Contenido esperado:

- **Bloque `server` principal (puerto 443, HTTPS):**
  - `listen 443 ssl;`
  - `ssl_certificate` y `ssl_certificate_key` apuntando a las rutas de los certificados dentro del contenedor (ej: `/etc/nginx/certs/cert.pem` y `/etc/nginx/certs/key.pem`).
  - `root /usr/share/nginx/html;` — directorio donde van los archivos estáticos del frontend compilado.
  - `index index.html;`
  - **`location /`:** Sirve los archivos estáticos del frontend. Incluye directiva `try_files $uri $uri/ /index.html;` — esta es la SPA fallback: cualquier ruta que no corresponda a un archivo físico se redirige a `index.html`, permitiendo que React maneje el routing lado cliente.
  - **`location /api/`:** Proxea todas las peticiones que empiezan con `/api/` hacia el backend. Contiene:
    - `proxy_pass http://backend:8000;` — usa el nombre del servicio de Docker como hostname, ya que están en la misma red interna.
    - `proxy_set_header Host $host;`
    - `proxy_set_header X-Real-IP $remote_addr;`
    - `proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;`
    - `proxy_set_header X-Forwarded-Proto $scheme;`

- **Bloque `server` secundario (puerto 80, HTTP → HTTPS redirect):**
  - `listen 80;`
  - `return 301 https://$host$request_uri;`
  - Su única función es redirigir cualquier petición HTTP al esquema HTTPS.

- **Nota sobre TLS en desarrollo:** En desarrollo local se genera un certificado auto-firmado con: `openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes`. Estos archivos se colocan en una carpeta `certs/` en la raíz del proyecto y se montan como volumen en el contenedor nginx. En producción se reemplaza por un certificado válido (Let's Encrypt o corporativo).

**`docker-compose.yml`** (en la raíz del proyecto)

Define los tres servicios del sistema. La comunicación entre servicios es sobre una red Docker interna. Solo el servicio `frontend-proxy` expone puertos al exterior.

- **Servicio `db`:**
  - Imagen: `postgres:16` (versión fija para reproducibilidad).
  - Variables de entorno: `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` — se leen desde un archivo `.env` en la raíz del proyecto (no hardcodeadas en docker-compose.yml).
  - Volumen named: `pgdata` montado en `/var/lib/postgresql/data`. Este es el dato crítico de R-05: sin este volumen named, los datos se pierden al reiniciar el contenedor.
  - Puerto expuesto: se expone un puerto al host solo para desarrollo local (ej: `5432:5432`) para poder conectarse con psql o un cliente GUI. En producción este puerto no debe estar expuesto.

- **Servicio `backend`:**
  - Build: contexto `./backend`, Dockerfile en `./backend/Dockerfile`.
  - `depends_on: db` — el contenedor de backend no inicia hasta que el de db esté en estado "started". Nota: esto no garantiza que PostgreSQL esté listo para conexiones; la aplicación debe manejar reintentos de conexión o el contenedor debe usar un healthcheck.
  - Variables de entorno inyectadas: `DATABASE_URL` con el hostname `db` (nombre del servicio en la red Docker interna), ej: `postgresql+asyncpg://usuario:contraseña@db:5432/sra_db`. También: `SECRET_KEY`, `ACCESS_TOKEN_EXPIRE_MINUTES`, `ADMIN_USERNAME`, `ADMIN_PASSWORD_HASH`, `ENVIRONMENT=production`.
  - **Puertos:** No expone puertos al exterior. El tráfico al backend llega exclusivamente a través de Nginx via la red Docker interna.

- **Servicio `frontend-proxy`:**
  - Imagen: `nginx:alpine` (imagen ligera).
  - `depends_on: backend`.
  - Volúmenes montados:
    - `./nginx/nginx.conf` → `/etc/nginx/conf.d/default.conf` — la configuración de Nginx.
    - `./frontend/dist` → `/usr/share/nginx/html` — los archivos estáticos del frontend compilado. Prerequisito: `npm run build` debe haber sido ejecutado antes de `docker-compose up`.
    - `./certs` → `/etc/nginx/certs` — los certificados TLS.
  - Puertos expuestos: `443:443` y `80:80`. El puerto 80 existe solo para el redirect HTTP→HTTPS.

- **Volumen named declarado a nivel raíz:**
  - `pgdata:` — declarado para que Docker lo gestione como volumen persistente fuera del ciclo de vida de los contenedores.

**`backend/Dockerfile`**

Imagen base Python 3.11 slim. Instala dependencias desde `requirements.txt` (no `requirements-test.txt` — la imagen de producción no necesita pytest). Copia el codigo. Expone el puerto 8000. Entrypoint que ejecuta `uvicorn app.main:app --host 0.0.0.0 --port 8000`.

### Dependencias entre fases

Esta fase no tiene dependencia hacia atrás. Es el punto de partida.

### Definition of Done (DoD)

- La estructura de carpetas existe completa y coincide con la especificada.
- `pip install -r requirements.txt` resuelve sin errores.
- `pip install -r requirements-test.txt` resuelve sin errores.
- `uvicorn app.main:app --reload` arranca sin errores desde la carpeta `backend/`.
- `docker-compose up` levanta los tres contenedores: db, backend, y frontend-proxy.
- El contenedor de PostgreSQL es accesible desde el host (si el puerto de desarrollo está expuesto).
- El contenedor de backend arranca sin errores.
- El contenedor de frontend-proxy (Nginx) arranca sin errores.
- No hay ninguna credencial hardcoded en el codigo. Todo lo que requiere configuracion sale de variables de entorno.

---

## Fase 1 -- Modelo de Datos, Migracion Inicial y Repositorio

### Objetivo

Crear el modelo SQLAlchemy que representa la tabla `alumnos`, generar y ejecutar la migracion con Alembic, y construir la capa de repositorio con las operaciones de base de datos necesarias para la fase siguiente.

### Prerequisito

Fase 0 completada y verificada.

### Archivos que se crean o modifican

**`backend/app/models/alumno.py`** -- CREAR

Modelo SQLAlchemy que representa la tabla `alumnos`. Debe contener exactamente estos campos:

- `id`: Mapped[int], mapped_column con Integer, PrimaryKey, autoincrement=True. Equivalente a SERIAL en PostgreSQL.
- `nombre_completo`: Mapped[str], mapped_column con String(255), nullable=False.
- `genero`: Mapped[str], mapped_column con String(20), nullable=False. Debe tener un CheckConstraint a nivel de columna que restringe los valores a exactamente: `'Masculino'`, `'Femenino'`, `'Otro'`.
- `fecha_nacimiento`: Mapped[date], mapped_column con Date, nullable=False. Tipo Python: `datetime.date`.
- `departamento`: Mapped[str], mapped_column con String(50), nullable=False.
- `fecha_registro`: Mapped[datetime], mapped_column con DateTime con timezone=True, nullable=False, server_default=`func.now()`. Dato de negocio (cuándo se registró el alumno desde la perspectiva del proceso educativo).
- `created_at`: Mapped[datetime], mapped_column con DateTime con timezone=True, nullable=False, server_default=`func.now()`. Metadato técnico de auditoría.
- `updated_at`: Mapped[datetime], mapped_column con DateTime con timezone=True, nullable=False, server_default=`func.now()`. Metadato técnico. En v1 no se implementa la actualización automática de este campo (no hay endpoints de UPDATE), pero el campo existe en la tabla.

Restricciones a nivel de tabla (definidas en `__table_args__`):
- UniqueConstraint sobre las columnas (`nombre_completo`, `fecha_nacimiento`). Esto genera el índice UNIQUE compuesto `idx_alumnos_unicidad`.
- Index sobre la columna `departamento`. Esto genera el índice `idx_alumnos_departamento`.
- El `__tablename__` debe ser `"alumnos"`.

El modelo hereda de la base declarativa definida en `database.py`.

**`backend/alembic/versions/XXXX_crear_tabla_alumnos.py`** -- GENERAR

Migración inicial. Se genera mediante `alembic revision --autogenerate -m "crear_tabla_alumnos"`. Antes de ejecutar la migración, el archivo generado debe ser revisado manualmente para verificar que:
- La tabla se crea con todos los campos y tipos correctos.
- El CheckConstraint sobre `genero` está presente.
- El UniqueConstraint compuesto sobre `nombre_completo` + `fecha_nacimiento` está presente.
- El Index sobre `departamento` está presente.
- Los server_default de los campos timestamp están correctos.

Solo tras esta revisión se ejecuta `alembic upgrade head`.

**`backend/app/repositories/alumnos_repo.py`** -- CREAR

Capa de acceso a datos. Recibe una `AsyncSession` como parámetro (inyectada por dependency injection, no creada internamente). Contiene dos métodos:

- `crear(sesion: AsyncSession, alumno: Alumno) -> Alumno`: Recibe una instancia del modelo SQLAlchemy `Alumno`. La agrega a la sesion, hace flush (no commit — el manejo de transacciones es responsabilidad de la dependency de sesión), y la retorna con el id asignado por la base de datos.
- `buscar_por_nombre_y_fecha(sesion: AsyncSession, nombre_completo: str, fecha_nacimiento: date) -> Alumno | None`: Ejecuta un SELECT sobre la tabla alumnos filtrando por ambas columnas. Retorna la instancia del modelo si existe, o None si no.

Ambos métodos deben usar las construcciones de consulta de SQLAlchemy 2.0 (`select()`, `session.execute()`), no el API legacy (`session.query()`).

---

### Archivos de test de la Fase 1

**`backend/tests/conftest.py`** -- CREAR

Fixtures compartidos para los tests del backend. En esta fase contiene:
- Fixture que crea un `AsyncEngine` conectado a una base de datos **SQLite in-memory** (usando `aiosqlite` como driver). SQLite in-memory es la opción correcta para tests del repositorio: es una base real (no un mock), es rápida, y no requiere un servidor externo.
- Fixture que crea todas las tablas (usando la base declarativa) contra esa base SQLite antes de cada test, y las elimina después. Esto garantiza aislamiento entre tests.
- Fixture que provee una `AsyncSession` conectada a esa base, lista para ser usada en los tests.

**`backend/tests/test_alumnos_repo.py`** -- CREAR

Testa las operaciones del repositorio contra una base real (SQLite in-memory).

**Que se mockea:** Nada. El punto de testear un repositorio es validar la interacción con el ORM y la base de datos. Mockear la base haría el test inútil.

**Escenarios:**

| Escenario | Tipo | Que verifica |
|---|---|---|
| `crear` inserta un alumno y retorna la instancia con id asignado | Happy path | Se crea una instancia del modelo con datos válidos, se pasa al método `crear`. Se verifica que el id no es None y que los campos retornados coinciden con los datos enviados. |
| `buscar_por_nombre_y_fecha` retorna el alumno cuando existe | Happy path | Se inserta un alumno, luego se busca por su nombre y fecha. Se verifica que la instancia retornada no es None y que sus datos coinciden. |
| `buscar_por_nombre_y_fecha` retorna None cuando no existe | Edge case | Se busca por un nombre y fecha que no existen en la base. Se verifica que el resultado es None. |

### Dependencias entre fases

Depende de Fase 0 (estructura de carpetas, configuración de base de datos, alembic configurado).

### Definition of Done (DoD)

- `alembic upgrade head` ejecuta exitosamente contra la base de datos de PostgreSQL.
- La tabla `alumnos` existe en la base de datos con todos los campos, tipos, y restricciones correctos (verificable con `\d alumnos` en psql).
- El índice UNIQUE compuesto y el índice sobre departamento existen (verificable con `\di` en psql).
- `pytest tests/test_alumnos_repo.py` pasa todos los tests.

---

## Fase 2 -- Schemas Pydantic, Servicio de Negocio, Router HTTP y Autenticacion JWT

### Objetivo

Completar el backend funcional. Esta fase se descompone en sub-etapas con orden de implementación recomendado (cada sub-etapa depende de la anterior donde se indica).

### Prerequisito

Fase 1 completada y verificada.

---

### Sub-etapa 2.1 -- Schemas Pydantic

**`backend/app/schemas/alumno.py`** -- CREAR

Modelos Pydantic v2 para validación de entrada y serialización de salida. Se siguen los patrones Base/Create/Read:

- `AlumnoBase`: Schema base con los campos compartidos. Contiene: `nombre_completo` (str), `genero` (str), `fecha_nacimiento` (date), `departamento` (str). Todos obligatorios. Puede tener validaciones básicas de tipo aquí (ej: que nombre_completo no sea string vacío).
- `AlumnoCreate(AlumnoBase)`: Hereda de AlumnoBase. Es el esquema que FastAPI usará para parsear el body del POST. En esta fase no agrega campos adicionales, pero su existencia permite que en futuro se agreguen campos que solo apliquen a la creación sin tocar AlumnoBase.
- `AlumnoRead(AlumnoBase)`: Es el esquema de respuesta. Agrega los campos que vienen de la base de datos: `id` (int), `fecha_registro` (datetime), `created_at` (datetime), `updated_at` (datetime). Debe tener `model_config = ConfigDict(from_attributes=True)` para que Pydantic pueda leer los valores directamente del objeto ORM sin conversión manual.

**Nota:** Las validaciones de reglas de negocio (departamento válido, edad mayor a 4 años) NO van aquí. Son responsabilidad de la capa de servicio. Los schemas Pydantic solo validan tipos y formato.

### Sub-etapa 2.2 -- Excepciones y Middleware de Errores

**`backend/app/middleware/errors.py`** -- CREAR

Define las excepciones del dominio:
- `ValidationException`: Para errores de validación de negocio (departamento inválido, edad insuficiente). Se mapea a HTTP 400.
- `DuplicateAlumnoException`: Para el conflicto de unicidad. Se mapea a HTTP 409.

Cada excepción debe poder cargar un `message` descriptivo.

**`backend/app/main.py`** -- MODIFICAR

Se registran exception handlers de FastAPI (mediante `@app.exception_handler`) para cada excepción del dominio. Cada handler retorna una `JSONResponse` con un cuerpo estructurado:
```
{
  "detail": "<mensaje legible para el usuario>"
}
```

Este formato mantiene compatibilidad con el formato por defecto de FastAPI para HTTPException, evitando inconsistencias en las respuestas de error.

Se agrega también un handler para `IntegrityError` de SQLAlchemy. Este handler captura el error que se lanza cuando falla el UNIQUE constraint por condición de carrera (R-01) y retorna un 409 con un mensaje genérico amigable. **No revela detalles internos de la base de datos al cliente.**

### Sub-etapa 2.3 -- Autenticacion JWT

**`backend/app/middleware/auth.py`** -- CREAR

- El usuario de administración se configura exclusivamente desde variables de entorno: `ADMIN_USERNAME` y `ADMIN_PASSWORD_HASH` (hash bcrypt). No hay usuarios hardcodeados en código.
- `crear_token_acceso(data: dict) -> str`: Toma un payload, agrega el claim `exp` calculado a partir de `ACCESS_TOKEN_EXPIRE_MINUTES`, y firma el token con `SECRET_KEY` usando algoritmo HS256 via PyJWT.
- `obtener_usuario_actual(token: str) -> dict`: Decodifica el token, valida el claim `exp` (PyJWT lo hace automáticamente si se le indica). Se pasa `algorithms=["HS256"]` explícitamente — nunca se deja abierto el parámetro de algoritmos. Si el token es inválido o expirado, lanza una excepción que se mapea a HTTP 401.
- Una dependency de FastAPI (para usar con `Depends`) que extrae el token del header `Authorization: Bearer <token>`, lo pasa a `obtener_usuario_actual`, y retorna el usuario. Si no hay token o es inválido, retorna 401.

**`backend/app/routers/auth.py`** -- CREAR

Router con un solo endpoint:
- `POST /api/auth/login`: Recibe en el body un JSON con `usuario` y `contraseña`. Valida contra el usuario configurado usando `passlib.hash.bcrypt.verify()` (comparación de hash, nunca de strings planos). Si es correcto, retorna un JSON con el `access_token` y el `token_type` ("bearer"). Si es incorrecto, retorna 401.

Este router se monta en `main.py`.

### Sub-etapa 2.4 -- Constantes centralizadas

**`backend/app/config/constantes.py`** -- CREAR

Módulo que contiene la lista de departamentos válidos como una constante inmutable:

```python
DEPARTAMENTOS_VALIDOS = frozenset({
    "Beni", "Chuquisaca", "Cochabamba", "La Paz",
    "Oruro", "Pando", "Potosí", "Santa Cruz", "Tarija"
})
```

`Potosí` lleva tilde en la i. Este es el valor que el frontend debe enviar en el payload del POST. Frozenset para señalar que es inmutable. El servicio de negocio importa esta constante de aquí.

### Sub-etapa 2.5 -- Servicio de Negocio

**`backend/app/services/alumnos_service.py`** -- CREAR

Capa de lógica de negocio. Recibe una `AsyncSession` y una instancia de `AlumnoCreate` (el schema Pydantic de entrada). Implementa las tres reglas de negocio en este orden exacto (el orden importa: validaciones baratas primero, consulta a DB al final antes del insert):

1. **Validación de departamento:** Compara `alumno_create.departamento` contra `DEPARTAMENTOS_VALIDOS`. Si el departamento no está en el conjunto, lanza `ValidationException` con un mensaje que indique cuáles son los departamentos permitidos.

2. **Validación de edad:** Calcula la edad del alumno restando `fecha_nacimiento` de la fecha actual. La fecha actual debe obtenerse de forma explícita con awareness de zona horaria: `datetime.now(timezone.utc)`. Si la edad calculada es menor o igual a 4 años (la persona debe tener MÁS de 4 años, no exactamente 4), lanza `ValidationException` con un mensaje descriptivo.

3. **Chequeo de unicidad:** Llama al método `buscar_por_nombre_y_fecha` del repositorio. Si retorna un resultado (no None), lanza `DuplicateAlumnoException` con un mensaje que indique que ya existe un alumno con ese nombre y fecha de nacimiento.

Si todas las validaciones pasan, construye una instancia del modelo SQLAlchemy `Alumno` a partir de los datos del schema, y la pasa al método `crear` del repositorio. Retorna la instancia creada (con el id asignado por la DB).

**Nota crítica:** El servicio NO hace commit de la sesión. El manejo de la transacción (commit en caso de éxito, rollback en caso de error) es responsabilidad de la dependency que provee la sesión (definida en `database.py`).

### Sub-etapa 2.6 -- Router de Alumnos

**`backend/app/routers/alumnos.py`** -- CREAR

Router que define el endpoint POST:
- `POST /api/alumnos`: Recibe el body parseado como `AlumnoCreate` (FastAPI lo hace automáticamente). Tiene como dependency inyectada: la sesión de base de datos (de `database.py`) y la dependency de autenticación (de `auth.py`). La dependency de autenticación garantiza que la petición tiene un token válido; si no, FastAPI retorna 401 antes de ejecutar la lógica del endpoint.
- Llama al servicio (`alumnos_service`) pasando la sesión y el schema.
- Convierte el resultado (modelo ORM) al schema de respuesta `AlumnoRead` usando `AlumnoRead.model_validate(resultado)`.
- Retorna la respuesta con status code 201.
- No contiene lógica de negocio ni acceso directo a la base de datos. Su responsabilidad es estrictamente HTTP: parsear request, delegar al servicio, serializar response.

**`backend/app/main.py`** -- MODIFICAR

- Montar el router de `auth` (prefijo `/api`).
- Montar el router de `alumnos` (prefijo `/api`).
- Los exception handlers registrados en sub-etapa 2.2 deben estar activos.

---

### Archivos de test de la Fase 2

**`backend/tests/test_alumnos_service.py`** -- CREAR

Testa la lógica de negocio en aislamiento.

**Que se mockea:** El módulo de repositorio (`alumnos_repo`). Sus métodos son reemplazados por `AsyncMock`. El punto es validar las reglas de negocio aisladas, no re-testear la base de datos.

**Escenarios:**

| # | Escenario | Tipo | Detalle |
|---|-----------|------|---------|
| 1 | Departamento no permitido | Edge case | Se envía un departamento fuera de los 9. El servicio lanza `ValidationException`. El repositorio nunca se invoca. |
| 2 | Todos los 9 departamentos válidos | Happy path | Se itera sobre los 9 departamentos (incluyendo `Potosí` con tilde). Para cada uno, se verifica que la validación de departamento no lanza excepción. Esto confirma que la comparación funciona correctamente con caracteres acentuados. |
| 3 | Edad menor a 4 años | Edge case | La fecha de nacimiento se setea a hoy menos 3 años. La fecha actual se parchea con un valor controlado. El servicio lanza `ValidationException`. |
| 4 | Edad exactamente 4 años | Edge case (boundary) | La fecha de nacimiento se setea a exactamente 4 años antes de la fecha actual parcheada. El servicio lanza `ValidationException`. La regla es "más de 4 años", no "4 años o más". Este es el caso más fácil de implementar incorrectamente (usar `>=` en lugar de `>`). |
| 5 | Edad 4 años más un día | Happy path (boundary) | La fecha de nacimiento se setea a 4 años y 1 día antes de la fecha actual parcheada. El servicio NO lanza excepción por edad. Este es el valor mínimo que debe pasar la validación. |
| 6 | Alumno duplicado (unicidad) | Edge case | El mock de `buscar_por_nombre_y_fecha` retorna una instancia (no None). El servicio lanza `DuplicateAlumnoException`. El método `crear` del repositorio nunca se invoca. |
| 7 | Registro exitoso (happy path completo) | Happy path | Departamento válido, edad suficiente, `buscar_por_nombre_y_fecha` retorna None, `crear` retorna la instancia con id. El servicio retorna la instancia sin lanzar excepciones. |

**`backend/tests/test_endpoint_alumnos.py`** -- CREAR

Testa el contrato HTTP del endpoint POST.

**Que se mockea:** La dependency de sesión de DB y la dependency de autenticación JWT mediante `dependency_overrides` de FastAPI. El módulo de servicio (`alumnos_service`) también se mockea. Esto permite testear la capa HTTP sin re-testear el servicio ni la base.

**Nota sobre los escenarios #1 y #2:** Estos dos escenarios testean el comportamiento real de la dependency de autenticación. Por lo tanto, el override de la dependency de auth NO se aplica en ellos: la dependency original se ejecuta y valida (o rechaza) el token por sí misma. En el escenario #1 no se envía header `Authorization`, y en el #2 se envía un token inválido o expirado. Los escenarios #3 a #8, por contraparte, sí aplican el override que bypassa la autenticación, porque en ellos el objeto bajo test es la lógica del endpoint y del servicio, no la validación del token.

**Escenarios:**

| # | Escenario | Tipo | Código HTTP esperado |
|---|-----------|------|---------------------|
| 1 | Sin token de autenticación | Edge case | 401 |
| 2 | Token inválido o expirado | Edge case | 401 |
| 3 | Registro exitoso con datos válidos | Happy path | 201. El body de respuesta tiene el formato `AlumnoRead` (incluyendo id, timestamps). |
| 4 | Departamento inválido | Edge case | 400 con mensaje descriptivo |
| 5 | Edad insuficiente | Edge case | 400 con mensaje descriptivo |
| 6 | Alumno duplicado (chequeo de servicio) | Edge case | 409 con mensaje descriptivo |
| 7 | **Condición de carrera (R-01):** El mock de `buscar_por_nombre_y_fecha` retorna None (no detecta duplicado), pero el mock de `crear` lanza `IntegrityError` de SQLAlchemy (simula que el UNIQUE constraint falla en la DB). El endpoint debe capturar ese IntegrityError y retornar 409 con un mensaje genérico amigable. **Se verifica que el mensaje NO revela detalles internos de la base de datos.** | Edge case (R-01) | 409 |
| 8 | Body malformado o campos faltantes | Edge case | 422 (validación automática de Pydantic/FastAPI) |

**`backend/tests/test_auth.py`** -- CREAR

Testa el endpoint de login.

**Escenarios:**

| Escenario | Tipo | Detalle |
|---|---|---|
| Login exitoso | Happy path | POST con credenciales correctas (username y contraseña que matchean el hash bcrypt configurado). Retorna 200 con body que contiene `access_token` (string no vacío) y `token_type: "bearer"`. |
| Credenciales incorrectas | Edge case | POST con contraseña incorrecta. Retorna 401. |

---

### Dependencias entre sub-etapas dentro de Fase 2

- 2.1 (Schemas) puede implementarse en paralelo con 2.2 y 2.3. No tiene dependencias hacia atrás dentro de esta fase (solo hacia Fase 1).
- 2.2 (Errores) debe estar listo antes de 2.5.
- 2.3 (Auth) debe estar listo antes de 2.6.
- 2.4 (Constantes) debe estar listo antes de 2.5.
- 2.5 (Servicio) depende de 2.1 (necesita AlumnoCreate), 2.2 (necesita las excepciones), y 2.4 (necesita DEPARTAMENTOS_VALIDOS).
- 2.6 (Router) depende de 2.5, 2.3, y 2.1.

### Definition of Done (DoD)

- `pytest tests/` pasa todos los tests: repositorio, servicio, endpoint, y auth.
- Todos los escenarios de la tabla de `test_endpoint_alumnos.py` pasan, incluyendo el test de condición de carrera (R-01).
- El handler de IntegrityError no revela detalles internos de la base al cliente.

---

## Resumen de la estructura de archivos al final de Fase 2

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                         # Instancia FastAPI, CORSMiddleware, routers, exception handlers
│   ├── routers/
│   │   ├── __init__.py
│   │   ├── alumnos.py                  # POST /api/alumnos
│   │   └── auth.py                     # POST /api/auth/login
│   ├── services/
│   │   ├── __init__.py
│   │   └── alumnos_service.py          # 3 reglas de negocio + creación
│   ├── repositories/
│   │   ├── __init__.py
│   │   └── alumnos_repo.py             # crear(), buscar_por_nombre_y_fecha()
│   ├── schemas/
│   │   ├── __init__.py
│   │   └── alumno.py                   # AlumnoBase, AlumnoCreate, AlumnoRead
│   ├── models/
│   │   ├── __init__.py
│   │   └── alumno.py                   # Modelo SQLAlchemy tabla alumnos
│   ├── config/
│   │   ├── __init__.py
│   │   ├── database.py                 # AsyncEngine, sesión, base declarativa, dependency
│   │   ├── settings.py                 # BaseSettings con 6 variables de entorno
│   │   └── constantes.py               # DEPARTAMENTOS_VALIDOS (frozenset, con Potosí)
│   └── middleware/
│       ├── __init__.py
│       ├── auth.py                     # JWT: crear token, validar token, dependency
│       └── errors.py                   # Excepciones del dominio
├── tests/
│   ├── conftest.py                     # Fixtures: SQLite in-memory, sesión async
│   ├── test_alumnos_repo.py            # Tests del repositorio
│   ├── test_alumnos_service.py         # Tests del servicio (reglas de negocio + boundary de edad)
│   ├── test_endpoint_alumnos.py        # Tests del endpoint POST (contrato HTTP + R-01)
│   └── test_auth.py                    # Tests del endpoint de login
├── alembic/
│   ├── env.py                          # Configurado para async + autoimport de modelos
│   └── versions/
│       └── XXXX_crear_tabla_alumnos.py # Migración inicial
├── alembic.ini
├── Dockerfile
├── requirements.txt                    # Dependencias de producción (incluye passlib[bcrypt])
├── requirements-test.txt               # Dependencias de testing (-r requirements.txt + pytest, httpx, aiosqlite)
├── .env.example                        # 6 variables documentadas con valores ficticios
└── .env                                # En .gitignore, nunca en el repositorio
```

Estructura de infraestructura (nivel raíz del proyecto):
```
/
├── nginx/
│   └── nginx.conf                      # Configuración Nginx: estáticos, proxy /api/*, TLS, redirect HTTP→HTTPS
├── certs/
│   ├── cert.pem                        # Certificado TLS (auto-firmado en desarrollo)
│   └── key.pem                         # Clave privada TLS
├── docker-compose.yml                  # 3 servicios: db, backend, frontend-proxy
├── .env                                # Variables de entorno para docker-compose (En .gitignore)
├── frontend/                           # (plan del frontend)
├── backend/                            # (este plan)
└── specs/                              # Documentación
```

---

## Diagrama de dependencias entre modulos (flujo de una petición POST exitosa)

```
HTTP Request
    |
    v
main.py  -->  dependency auth.py (valida JWT, retorna 401 si falla)
    |
    v
routers/alumnos.py  (parsea body como AlumnoCreate via Pydantic)
    |
    v
services/alumnos_service.py
    |--- valida departamento contra config/constantes.py
    |--- calcula edad contra fecha actual (timezone UTC)
    |--- llama a repositories/alumnos_repo.py :: buscar_por_nombre_y_fecha()
    |       |
    |       v
    |   base de datos (SELECT)
    |
    |--- llama a repositories/alumnos_repo.py :: crear()
    |       |
    |       v
    |   base de datos (INSERT)
    |
    v
routers/alumnos.py  (convierte ORM -> AlumnoRead, retorna 201)
```

En caso de IntegrityError durante el INSERT (condición de carrera R-01):
```
repositories/alumnos_repo.py :: crear()  --> lanza IntegrityError
    |
    v
main.py :: handler de IntegrityError  --> retorna 409 con mensaje genérico
```

---

## Estrategia de mocking en tests -- resumen

| Capa testeada | Archivo de test | Que se mockea | Por que |
|---|---|---|---|
| Repositorio | test_alumnos_repo.py | Nada (usa SQLite in-memory) | El punto es validar la interacción ORM. Mockear la DB haría el test inútil. |
| Servicio | test_alumnos_service.py | Repositorio | El punto es validar las reglas de negocio aisladas. No se re-testea la DB. |
| Endpoint | test_endpoint_alumnos.py | Sesión de DB + Auth dependency + Servicio | El punto es validar el contrato HTTP. No se re-testean las capas internas. |
| Auth | test_auth.py | Hash bcrypt (se usa un hash conocido) | El punto es validar el flujo login end-to-end a nivel de endpoint. |

---

## Consideraciones de seguridad específicas del plan

1. **Inyección SQL:** Mitigada por diseño al usar SQLAlchemy con queries parametrizadas. Nunca se debe construir SQL concatenando strings con datos del usuario.
2. **Exposición de datos internos:** El handler de `IntegrityError` debe capturar la excepción y retornar un mensaje genérico (ej: "Ya existe un alumno registrado con ese nombre y fecha de nacimiento"). No debe retornar el texto del error de PostgreSQL al cliente.
3. **Token JWT:** El SECRET_KEY debe ser un valor de longitud suficiente (mínimo 32 caracteres) generado aleatoriamente. Nunca un valor como "secret" o "default". Se agrega `algorithms=["HS256"]` explícitamente en la llamada a `jwt.decode()` — nunca se deja abierto el parámetro de algoritmos.
4. **Contraseña del usuario de administración:** Se almacena como hash bcrypt. La variable de entorno contiene el hash, no la contraseña en plano. El método de comparación es `passlib.hash.bcrypt.verify()`, nunca una comparación de strings.
5. **CORS:** El middleware CORSMiddleware está activo solo cuando `ENVIRONMENT != "production"`. En producción, Nginx es el punto único de entrada y el origen es siempre el mismo.
6. **Volumen de PostgreSQL:** El volumen `pgdata` es un named volume en docker-compose. Sin él, los datos se pierden al reiniciar el contenedor (R-05).
7. **TLS:** Nginx termina TLS en el puerto 443. En desarrollo se usa certificado auto-firmado. En producción se debe usar un certificado válido (Let's Encrypt o corporativo).

---

## Consideraciones para fases futuras (fuera del alcance de este plan)

- **GET /api/alumnos:** El índice sobre `departamento` y el modelo ya existen. Solo se necesita agregar un método al repositorio, un endpoint al router, y un schema de respuesta paginada.
- **Nuevos campos en el modelo:** Solo requiere modificar `models/alumno.py`, generar una nueva migración con Alembic, y actualizar los schemas Pydantic correspondientes. No rompe la estructura existente.
- **Roles de usuario:** El payload del JWT ya puede incluir un campo de rol. La dependency de autenticación puede ser extendida para verificar roles sin cambiar la estructura base.
- **Tabla de usuarios real:** Cuando la autenticación supere el modelo de usuario único, se agrega un modelo SQLAlchemy para usuarios, se crea su migración, y el repositorio/servicio de auth se expande. La dependency externa (la que los routers consumen) permanece con la misma interfaz.
