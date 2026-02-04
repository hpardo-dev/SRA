# Sistema de Registro de Alumnos (SRA)

## Objetivo
Centralizar y estandarizar el registro de nuevos alumnos mediante una interfaz web responsive, con validaciones en tiempo real y persistencia en una base de datos relacional. La información capturada debe estar disponible para su consumo posterior por otros servicios del sistema educativo.

---

## Stack tecnológico

### Frontend
- **React 18** — biblioteca de interfaz
- **Tailwind CSS** — estilos responsive (mobile-first)
- **react-hook-form + Zod** — formularios y validación client-side
- **Axios** — llamadas HTTP al backend

### Backend
- **Python 3.11+** con **FastAPI** — framework de la API
- **SQLAlchemy** — ORM
- **Alembic** — migraciones de base de datos
- **Pydantic** — validación de datos (integrado nativament en FastAPI)
- **PyJWT** — autenticación stateless

### Infraestructura
- **PostgreSQL** — base de datos relacional
- **Nginx** — reverse proxy (sirve el frontend estático y hace proxy al backend)
- **Docker + Docker Compose** — contenedorización del sistema completo

---

## Estructura del proyecto

```
/
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── FormAlumno.tsx          # Formulario principal
│   │   │   ├── AlertFeedback.tsx       # Mensajes éxito/error
│   │   │   └── SelectDepartamento.tsx  # Dropdown de departamentos
│   │   ├── services/
│   │   │   └── apiAlumnos.ts           # Llamadas HTTP al backend
│   │   ├── constants/
│   │   │   └── departamentos.ts        # Lista de 9 departamentos (dato cerrado)
│   │   └── main.tsx
│   ├── public/
│   │   └── index.html
│   └── package.json
├── backend/
│   ├── app/
│   │   ├── routers/
│   │   │   └── alumnos.py              # Endpoints HTTP
│   │   ├── services/
│   │   │   └── alumnos_service.py      # Reglas de negocio
│   │   ├── repositories/
│   │   │   └── alumnos_repo.py         # Interacción con la DB
│   │   ├── schemas/
│   │   │   └── alumno.py               # Modelos Pydantic (validación)
│   │   ├── models/
│   │   │   └── alumno.py               # Modelos SQLAlchemy (tabla)
│   │   ├── config/
│   │   │   ├── database.py             # Conexión y sesión DB
│   │   │   └── settings.py             # Variables de entorno
│   │   ├── middleware/
│   │   │   └── auth.py                 # Autenticación JWT
│   │   └── main.py                     # Instancia FastAPI
│   ├── alembic/                        # Migraciones
│   ├── Dockerfile
│   └── requirements.txt
├── docker-compose.yml                  # 3 servicios: frontend-proxy, backend, db
├── specs/
│   ├── 00_functional_specs.md          # Especificaciones funcionales
│   └── 01_architecture_spects.md       # Propuesta de arquitectura
└── claude.md                           # Este archivo
```

---

## Comandos principales

### Frontend
```bash
cd frontend
npm install           # Instalar dependencias
npm run dev           # Servidor de desarrollo
npm run build         # Build de producción
```

### Backend
```bash
cd backend
pip install -r requirements.txt        # Instalar dependencias
uvicorn app.main:app --reload          # Servidor de desarrollo
alembic upgrade head                   # Aplicar migraciones pendientes
alembic revision --autogenerate -m "descripción"  # Generar nueva migración
```

### Docker (sistema completo)
```bash
docker-compose up --build             # Levantar todos los servicios
docker-compose down                   # Derribar servicios
docker-compose logs -f backend        # Logs del backend en tiempo real
```

---

## Reglas de negocio

1. **Integridad geográfica:** Solo se permiten los 9 departamentos oficiales de Bolivia: Beni, Chuquisaca, Cochabamba, La Paz, Oruro, Pando, Potosí, Santa Cruz, Tarija. Este conjunto es estático y cerrado.
2. **Restricción de edad:** El alumno debe tener más de 4 años. Se calcula en el backend contra la fecha de nacimiento.
3. **Unicidad:** No se permite el doble registro. Se valida por la combinación `nombre_completo + fecha_nacimiento`. Se implementa en dos niveles:
   - **Servicio (backend):** SELECT previo que retorna error 409 con mensaje descriptivo.
   - **Base de datos:** UNIQUE INDEX compuesto como red de seguridad ante condiciones de carrera.

---

## API

| Método | Ruta | Códigos de respuesta |
|--------|------|----------------------|
| POST | `/api/auth/login` | 200 (token retornado), 401 (credenciales incorrectas). Body: `{ usuario, contraseña }` |
| POST | `/api/alumnos` | 201 (creado), 400 (validación), 409 (duplicado), 401 (no autenticado) |
| GET | `/api/alumnos` | Futuro — no en alcance v1 |

---

## Esquema de datos

| Campo | Tipo | Restricciones |
|-------|------|---------------|
| id | SERIAL | PK, auto-incremento |
| nombre_completo | VARCHAR(255) | NOT NULL |
| genero | VARCHAR(20) | NOT NULL, CHECK IN ('Masculino', 'Femenino', 'Otro') |
| fecha_nacimiento | DATE | NOT NULL |
| departamento | VARCHAR(50) | NOT NULL |
| fecha_registro | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |
| created_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |
| updated_at | TIMESTAMP | DEFAULT CURRENT_TIMESTAMP |

**Índices:** `UNIQUE (nombre_completo, fecha_nacimiento)` | `INDEX (departamento)`

---

## Convenciones

- El dominio del código (nombres de variables, modelos, endpoints) está en **español**, alineado con las especificaciones del proyecto.
- **Backend:** snake_case para archivos y funciones (convención Python).
- **Frontend:** PascalCase para componentes (`.tsx`), camelCase para servicios y constantes (`.ts`).
- **Validación en 3 niveles:** frontend (UX inmediata) → backend/Pydantic (fuente de verdad) → base de datos (restricciones de integridad).
- **Autenticación JWT** debe estar activa desde el primer despliegue. No es opcional.
- **Variables de entorno** para cualquier dato de configuración (credenciales DB, secret key JWT, puertos). Nunca en código.

---

## Requerimientos no funcionales

| ID | Requerimiento | Implementación |
|----|---------------|----------------|
| RNF-01 | Portabilidad | Todo el sistema corre en contenedores Docker. Despliegue con un solo comando (`docker-compose up`). |
| RNF-02 | Escalabilidad | Agregar campos al modelo requiere solo una migración de Alembic, sin romper la aplicación. |
| RNF-03 | Seguridad | TLS 1.2+ en tránsito (Nginx). JWT para autenticación. Protección contra OWASP Top 10. |
| RNF-04 | Disponibilidad | El módulo de registro opera independientemente de otros módulos del sistema educativo. |
| RNF-05 | Responsividad | La interfaz se adapta a cualquier dispositivo y tamaño de pantalla (mobile-first, Tailwind CSS). |
