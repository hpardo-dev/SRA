# Plan de Implementacion del Frontend -- Sistema de Registro de Alumnos (SRA)

**Versión:** 3.0
**Fecha:** 2026-02-04
**Estado:** Aprobado

---

## Observaciones previas al plan

Estas tres observaciones condicionan decisiones en todo el plan. Se reiteran porque el plan se presenta completo y debe ser autosuficiente.

**Punto 1 -- Autenticacion como precondicion.** El roadmap arquitectonico (Fase 3, item 5) y la decision clave R-04 establecen que la autenticacion JWT debe estar activa desde el primer despliegue. El frontend necesita un flujo de login y un mecanismo de almacenamiento del token antes de poder hacer la llamada POST. Este plan trata la autenticacion como un bloque independiente y dependencia bloqueante del formulario.

**Punto 2 -- Dato cerrado vs. dato dinamico en departamentos.** El riesgo R-02 documenta que la lista de departamentos existe en dos lugares. En v1, la lista se trata como dato cerrado y estatico en el frontend. La validacion real ocurre en el backend. Este plan no incluye un endpoint GET para obtener la lista desde el servidor.

**Punto 3 -- Estructura de carpetas es prescriptiva.** La estructura definida en claude.md no tiene flexibilidad para los archivos de produccion. Los archivos de test se colocan como archivos hermanos de la unidad que testean (patron colocado, convención estándar en proyectos Vite + Vitest). Los archivos `.env` van en la raiz de `frontend/`.

---

## Decisiones de tooling de testing -- justificacion

Esta seccion documenta las herramientas de testing y por que. Impacta directamente el `package.json` de la Fase 0.

| Herramienta | Rol | Justificacion |
|---|---|---|
| **Vitest** | Test runner y framework de aserciones | Runner nativo de Vite. No requiere configuracion adicional separada. Compatible con la API de Jest (describe, it, expect, vi). Mas rapido que Jest en proyectos Vite porque reutiliza el mismo pipeline de compilacion. |
| **@testing-library/react** | Renderizado de componentes React en tests | Provee `render`, `screen`, y queries semanticas (getByLabelText, getByRole). Testea desde la perspectiva del usuario, no de la implementacion interna. |
| **@testing-library/jest-dom** | Matchers de aserciones de DOM | Agrega matchers como `toBeInTheDocument`, `toBeDisabled`, `toHaveTextContent`. Sin esto las aserciones sobre el DOM son verbosas y propensas a errores. |
| **@testing-library/user-event** | Simulacion de interacciones del usuario | Simula eventos como un usuario real (focus, blur, input, change en secuencia correcta). Critico para testear react-hook-form, que depende de la secuencia de eventos del navegador para disparar validaciones. `fireEvent.change` a secas no reproduce el comportamiento real. |
| **vi.mock** (built-in de Vitest) | Mockeo de modulos | Vitest incluye su propia API de mocking. Axios se mockea a nivel de modulo: el test importa el modulo real pero Vitest reemplaza sus exports con funciones mock. No se necesita una libreria externa. |
| **jsdom** | Entorno de ejecucion del DOM | Los tests de componentes necesitan un entorno que simule `document` y `window`. jsdom es el entorno estándar para esto en Vitest. |

Una nota sobre MSW (Mock Service Worker): MSW es excelente para interceptar peticiones HTTP a nivel de red. Sin embargo para este proyecto no es necesaria. La capa de servicio (`apiAlumnos.ts`) es una funcion pequeña que se puede mockear directamente a nivel de modulo. Agregar MSW introduce infraestructura de test que no aporta valor adicional cuando el componente no hace la llamada HTTP directamente -- el componente llama al servicio, y el servicio se mockea. Si en futuro los tests necesitaran validar el comportamiento de los interceptores de Axios o la integracion real con la red, MSW se convierte en la herramienta correcta. En v1 no lo es.

---

## Estructura de carpetas con tests y archivos de entorno

La estructura prescriptiva del proyecto se mantiene intacta para los archivos de produccion. Los archivos de test se agregan como hermanos. Los archivos `.env` van en la raiz de `frontend/`.

```
frontend/
├── src/
│   ├── components/
│   │   ├── FormAlumno.tsx
│   │   ├── FormAlumno.test.tsx
│   │   ├── AlertFeedback.tsx
│   │   ├── AlertFeedback.test.tsx
│   │   ├── SelectDepartamento.tsx
│   │   ├── SelectDepartamento.test.tsx
│   │   ├── LoginForm.tsx
│   │   └── LoginForm.test.tsx
│   ├── services/
│   │   ├── apiAlumnos.ts
│   │   └── apiAlumnos.test.ts
│   ├── constants/
│   │   ├── departamentos.ts
│   │   └── departamentos.test.ts
│   ├── setupTests.ts
│   └── main.tsx
├── public/
│   └── index.html
├── .env.development
├── .env.production
├── vite.config.ts
└── package.json
```

---

## Fase 0 -- Scaffold del proyecto y dependencias

**Proposito:** Crear la estructura base del proyecto frontend, instalar paquetes, configurar herramientas de compilacion y testing, y definir las variables de entorno para desarrollo y produccion. Sin esta fase no existe proyecto y no existen tests.

**Archivos que se crean o modifican:**

| Archivo | Accion | Contenido esperado |
|---|---|---|
| `frontend/package.json` | Crear | **dependencies:** `react`, `react-dom`, `axios`, `react-hook-form`, `zod`, `@hookform/resolvers`, `tailwindcss`, `@tailwindcss/vite`. **devDependencies:** `typescript`, `vite`, `@types/react`, `@types/react-dom`, `vitest`, `@testing-library/react`, `@testing-library/jest-dom`, `@testing-library/user-event`, `jsdom`. **Scripts:** `dev` (apunta a `vite`), `build` (apunta a `vite build`, output por defecto en `dist/`), `test` (apunta a `vitest`), `test:coverage` (apunta a `vitest --coverage`). |
| `frontend/vite.config.ts` | Crear | Plugin de React. Configuracion de Vitest integrada aqui mismo (Vitest soporta leerla desde vite.config.ts, evita duplicar configuracion). Se agrega `test: { environment: 'jsdom', globals: true, setupFiles: ['./src/setupTests.ts'] }`. |
| `frontend/src/setupTests.ts` | Crear | Un solo import: `import '@testing-library/jest-dom'`. Este archivo se ejecuta antes de cada archivo de test y registra los matchers customos de jest-dom en el entorno de Vitest. |
| `frontend/.env.development` | Crear | Contiene `VITE_API_URL=http://localhost:8000/api`. Este archivo es leido automaticamente por Vite cuando se ejecuta `npm run dev`. El valor apunta al backend en desarrollo local, que escucha en el puerto 8000 por defecto (convención de FastAPI con uvicorn). |
| `frontend/.env.production` | Crear | Contiene `VITE_API_URL=/api`. Este archivo es leido automaticamente por Vite cuando se ejecuta `npm run build`. El valor es una ruta relativa porque en produccion el frontend y el backend son servidos por el mismo origen (Nginx en 443). Las peticiones a `/api` van directamente a Nginx, que las proxea al backend. No se necesita una URL absoluta con host ni puerto. |
| `frontend/tsconfig.json` | Crear | Configuracion de TypeScript con `strict: true`. |
| `frontend/tailwind.config.ts` | Crear | Configuracion base de Tailwind. |
| `frontend/src/index.css` | Crear | Directivas de Tailwind base. |
| `frontend/public/index.html` | Crear | HTML base con `<div id="root">`. Lang en `es`. Meta viewport para responsive. |
| `frontend/src/main.tsx` | Crear | Montaje de la app React. Placeholder en esta fase. |

**Nota sobre los archivos `.env` y Vite:** Vite embeds las variables de entorno que empiezan con `VITE_` directamente en el codigo JavaScript en el momento del build. Esto significa que el valor de `VITE_API_URL` se convierte en un literal en el JavaScript compilado. En desarrollo (`npm run dev`), Vite lee `.env.development` y reemplaza `import.meta.env.VITE_API_URL` con `http://localhost:8000/api` en tiempo real. En produccion (`npm run build`), Vite lee `.env.production` y el valor `/api` queda literalmente en el bundle de `dist/`. Este comportamiento es by-design de Vite y es la razón por la que se necesitan dos archivos `.env` y no uno solo.

**Dependencias entre fases:** Todas las fases posteriores dependen de esta.

**Definition of Done:**
- `npm install` termina sin errores.
- `npm run dev` levanta el servidor de desarrollo.
- `npm run test` ejecuta Vitest y reporta que no encontro archivos de test (salida esperada en esta fase: cero tests, cero errores).
- TypeScript no reporta errores en la configuracion base.
- Los archivos `.env.development` y `.env.production` existen en `frontend/` con los valores correctos.

---

## Fase 1 -- Datos estaticos y capa de servicios

**Proposito:** Establecer la capa de datos que no depende de la red ni de la interaccion del usuario. Son las fundaciones sobre las que se construyen los componentes. Este plan sigue la convención: tipos y esquemas primero, luego JSX. Los tests van aqui porque estas son unidades puras y testables de forma independiente, sin necesidad de renderizar componentes.

**Archivos de produccion que se crean o modifican:**

### 1a -- `frontend/src/constants/departamentos.ts`

Este archivo contiene la unica fuente de verdad del frontend para los departamentos.

Contenido esperado:
- Un array de strings exportado como `const` (inmutable).
- Los 9 valores exactos, tal como los define claude.md: `Beni`, `Chuquisaca`, `Cochabamba`, `La Paz`, `Oruro`, `Pando`, `Potosí`, `Santa Cruz`, `Tarija`. El valor `Potosí` lleva tilde en la i -- este es el valor que debe ir al backend en el payload del POST, y es el valor que el backend valida. Cualquier discrepancia con el backend en este punto es un bug.
- Convención: nombre del export en camelCase.

### 1b -- Esquema Zod del formulario

Ubicacion: dentro de `FormAlumno.tsx` a nivel del modulo (fuera del componente). Se define aqui en el plan porque es una decision que afecta los tests de esta fase, pero la ubicacion fisica del codigo es en el componente que lo consume.

Campos del esquema y sus reglas:

| Campo | Tipo Zod | Reglas |
|---|---|---|
| `nombre_completo` | `z.string()` | `.min(1)` -- obligatorio, no vacio tras trim. Mensaje en español. |
| `genero` | `z.enum(['Masculino', 'Femenino', 'Otro'])` | Obligatorio. El enum garantiza que solo los 3 valores validos sean aceptados. |
| `fecha_nacimiento` | `z.string()` | `.min(1)` -- obligatorio. String no vacio (el input type=date retorna string ISO). La validacion de edad no se hace en el frontend segun R-03. |
| `departamento` | `z.enum([...departamentos])` | Obligatorio. El enum se construye con la lista del archivo de constantes, que incluye `Potosí` con tilde. |

El tipo TypeScript del formulario se obtiene con `z.infer`.

### 1c -- `frontend/src/services/apiAlumnos.ts`

Contiene la instancia centralizada de Axios y las funciones de servicio.

Contenido esperado en detalle:

- **Instancia Axios:** `axios.create` con `baseURL` desde `import.meta.env.VITE_API_URL`. En desarrollo este valor sera `http://localhost:8000/api` (leido de `.env.development`). En el build de produccion sera `/api` (leido de `.env.production`). El fallback al string literal `/api` puede mantenerse como red de seguridad: `import.meta.env.VITE_API_URL || '/api'`. `timeout: 10000`. Header `Content-Type: application/json`.
- **Interceptor de request:** Extrae el token JWT de `localStorage` y lo inyecta en `Authorization: Bearer <token>`. Si no hay token, la peticion sale sin header de auth.
- **Interceptor de response:** No implementa logica de redireccion global en esta fase. El manejo de errores especificos se hace dentro de cada funcion de servicio.
- **Funcion `registrarAlumno`:** Recibe un objeto tipado con los 4 campos. Hace POST a `/alumnos` (la instancia ya tiene la base URL configurada, así que la ruta es relativa a esa base). Retorna `response.data` en exito. En error, captura con `axios.isAxiosError`, extrae `error.response.data.detail` (convención FastAPI), y lanza un Error con ese mensaje. Si no hay `detail`, usa un mensaje generico.
- **Funcion `login`:** Recibe `{ usuario: string, contraseña: string }`. Hace POST a `/auth/login` (relativo a la baseURL de la instancia Axios). Retorna el token (string). Mismo patron de manejo de errores.
- **Tipos:** Una interface para el payload del POST de alumno. Una interface para el payload de login. Una interface para la respuesta exitosa del registro (minimo `{ id: number }`).

---

### Archivos de test de la Fase 1

#### `frontend/src/constants/departamentos.test.ts`

**Que testa:** La integridad del dato cerrado de departamentos.

**Por que existe:** Actua como documentacion ejecutable y como red de seguridad para el riesgo R-02. Si alguien modifica el array por error (agrega, elimina, o mal-escribe un departamento -- por ejemplo omite la tilde en Potosí), el test falla. Además, el enum del esquema Zod se construye a partir de este array: si el array cambia, la validacion del formulario cambia de forma silenciosa sin este test.

**Que se mockea:** Nada. Es una prueba de datos puros.

**Escenarios:**

| Escenario | Tipo | Que verifica |
|---|---|---|
| El array contiene exactamente 9 elementos | Happy path | `departamentos.length === 9`. Si alguien agrega o elimina un elemento, falla. |
| El array contiene los 9 departamentos exactos | Happy path | Cada uno de los 9 valores esta presente en el array. Se verifica valor por valor: `Beni`, `Chuquisaca`, `Cochabamba`, `La Paz`, `Oruro`, `Pando`, `Potosí` (con tilde), `Santa Cruz`, `Tarija`. |
| El array no contiene valores duplicados | Edge case | Un `Set` construido a partir del array tiene la misma cantidad que el array original. |
| El array no contiene strings vacios ni undefined | Edge case | Cada elemento del array es un string con longitud mayor a 0. |

#### `frontend/src/services/apiAlumnos.test.ts`

**Que testa:** Las funciones `registrarAlumno` y `login` de forma aislada, sin hacer peticiones HTTP reales.

**Que se mockea y por que:** Se usa `vi.mock('axios')` para reemplazar el modulo axios completo. El objeto bajo test es la funcion de servicio, no la red. Si el test hiciera una peticion real necesitaria un backend levantado, lo cual rompe el principio de tests unitarios aislados y rapidos. El mock permite controlar exactamente que retorna cada peticion y testear que la funcion maneja cada escenario correctamente. `axios.create` retorna un objeto mock cuyo `.post` es un `vi.fn()`. Cada test configura el comportamiento de ese mock antes de invocar la funcion bajo test.

**Escenarios para `registrarAlumno`:**

| Escenario | Tipo | Que verifica |
|---|---|---|
| Llamada exitosa (201) | Happy path | La funcion retorna `response.data` sin lanzar error. El mock de `.post` se invoca con la URL correcta (`/alumnos`) y el payload correcto (los 4 campos). |
| Error de validacion del backend (400) | Edge case / error | El mock rechaza con un AxiosError que tiene `response.status: 400` y `response.data.detail: "mensaje del backend"`. La funcion lanza un Error cuyo `.message` contiene ese texto. |
| Error de duplicado (409) | Edge case / error | Mismo patron que 400 pero con `status: 409` y un `detail` diferente (ej: "Ya existe un alumno con ese nombre y fecha de nacimiento"). La funcion lanza el Error con ese mensaje especifico. |
| Error de no autenticado (401) | Edge case / error | Mismo patron con `status: 401`. La funcion lanza el Error con el mensaje del backend. |
| Error de red (sin respuesta del servidor) | Edge case / error | El mock rechaza con un AxiosError que NO tiene `.response` (simula timeout o caida de red). La funcion lanza un Error con el mensaje generico, sin intentar leer `.response.data.detail`. |

**Escenarios para `login`:**

| Escenario | Tipo | Que verifica |
|---|---|---|
| Login exitoso | Happy path | El mock resuelve con `response.data` que contiene el token. La funcion retorna ese token como string. |
| Credenciales incorrectas (401) | Edge case / error | El mock rechaza con 401. La funcion lanza un Error con el mensaje del backend. |
| Error de red | Edge case / error | Mismo patron que en `registrarAlumno` para el caso sin respuesta. |

---

**Dependencias entre fases:** Fase 2 depende de 1a, 1b y 1c completos, incluyendo que sus tests pasen.

**Definition of Done:**
- El archivo de departamentos exporta exactamente los 9 valores correctos, incluyendo `Potosí` con tilde.
- El esquema Zod compila sin errores.
- El archivo de servicio compila. La instancia de Axios esta configurada con `VITE_API_URL`. Las funciones `registrarAlumno` y `login` estan definidas con los tipos correctos.
- `npm run test` ejecuta los tests de esta fase y todos pasan.
- No hay imports circulares entre estos archivos.

---

## Fase 2 -- Autenticacion (login y almacenamiento del token)

**Proposito:** Implementar el mecanismo que permite al usuario obtener un token JWT y que ese token viaje en cada peticion posterior. Sin esta fase, cualquier llamada al backend retorna 401.

**Nota critica:** La spec no define un endpoint de login en la tabla de API del frontend. Sin embargo, el roadmap arquitectonico Fase 2 backend menciona "un endpoint de login basico para obtener el token", y la Fase 3 frontend menciona "integrar el flujo de autenticacion". El plan asume que el backend provee un endpoint `POST /api/auth/login` que recibe credenciales y retorna un JWT.

**Archivos de produccion que se crean o modifican:**

### 2a -- `frontend/src/components/LoginForm.tsx`

Un formulario con dos campos: `usuario` y `contraseña`. Ambos obligatorios (strings no vacios). Esquema Zod definido dentro del mismo archivo. Al enviar exitosamente, almacena el token en `localStorage`. Si falla, muestra el error usando `AlertFeedback` (que en esta fase puede no existir aun). Si `AlertFeedback` no existe aun, se crea un placeholder simple que se reemplaza en Fase 3a.

### 2b -- Manejo del estado de autenticacion

- `localStorage` para persistir el token entre recargas.
- El interceptor de request (definido en Fase 1c) ya lee de localStorage.
- `LoginForm.tsx` escribe el token en localStorage tras login exitoso.
- `FormAlumno.tsx` (que existe aun como placeholder) verifica al montarse si hay token. Si no hay, la app renderiza LoginForm.

### 2c -- Modificacion de `main.tsx`

Se agrega la logica de renderizado condicional: si no hay token en localStorage, se renderiza `LoginForm`. Si hay token, se renderiza `FormAlumno` (aun placeholder). No se instala un router externo -- solo dos pantallas, el condicional es suficiente.

---

### Archivos de test de la Fase 2

#### `frontend/src/components/LoginForm.test.tsx`

**Que testa:** El comportamiento del componente de login desde la perspectiva del usuario.

**Que se mockea y por que:**
- Se mockea el modulo `services/apiAlumnos` (la funcion `login`). El motivo es identico al de la Fase 1: aislamiento de la red. El test controla el resultado de la llamada (exito con token, o error con mensaje).
- Se usa `vi.spyOn(localStorage, 'setItem')` para verificar que se guarda el token sin reemplazar localStorage entero. Se limpia con `localStorage.clear()` en el `afterEach` para evitar que el estado de un test contamine al siguiente.

**Escenarios:**

| Escenario | Tipo | Que verifica |
|---|---|---|
| El formulario renderiza los campos usuario y contraseña con labels | Happy path | `getByLabelText` encuentra ambos campos. Son inputs accesibles. |
| El boton de envio esta presente y tiene texto descriptivo | Happy path | `getByRole('button')` existe y tiene texto correcto. |
| Si el usuario deja campos vacios y hace submit, aparecen errores de validacion inline | Edge case | Se hace submit sin escribir en los campos. Se verifican los mensajes de error debajo de cada campo. |
| Login exitoso: se llama a la funcion de servicio con las credenciales correctas y el token se guarda en localStorage | Happy path | El mock de `login` resuelve con un token. Se verifica que `localStorage.setItem` fue llamado con ese token. Se verifica que la funcion `login` fue llamada con `{ usuario, contraseña }` correctos. |
| Login fallido: el mensaje de error del backend se muestra al usuario | Edge case / error | El mock de `login` rechaza con un Error que tiene un mensaje especifico. Se verifica que ese mensaje aparece en el DOM. |

---

**Dependencias:** Depende de Fase 1c (servicio y types). Fase 3 depende de que esta fase esté completa y sus tests pasen.

**Definition of Done:**
- El usuario puede entrar credenciales y hacer submit.
- Si el backend retorna un token (mock en tests), este se persiste en localStorage.
- Si no hay token, la app muestra LoginForm. Si hay token, muestra el placeholder de FormAlumno.
- El interceptor de request inyecta el token correctamente.
- `npm run test` ejecuta los tests de LoginForm y todos pasan.

---

## Fase 3 -- Componentes del formulario y feedback visual

**Proposito:** Construir la interfaz principal del producto. Esta es la fase mas extensa. Se divide en sub-fases con orden interno.

Dentro de la Fase 3, el orden interno es: 3a antes que 3c, 3b antes que 3c. 3a y 3b son independientes entre sí y pueden hacerse en paralelo.

---

### 3a -- `frontend/src/components/AlertFeedback.tsx` y `AlertFeedback.test.tsx`

**Props que recibe este componente:**

| Prop | Tipo | Descripcion |
|---|---|---|
| `tipo` | `'exito' \| 'error' \| 'carga'` | Determina el estilo visual y el comportamiento. |
| `mensaje` | `string \| null` | El texto a mostrar. En `carga` puede ser null (solo spinner). En `exito` y `error` es el texto descriptivo. |
| `visible` | `boolean` | Si es `false`, el componente no renderiza nada (retorna null). |

**Comportamiento visual por estado:**
- `carga`: Fondo neutro (gris claro). Spinner via `animate-spin` de Tailwind. Texto "Enviando..." si no se pasa mensaje.
- `exito`: Fondo verde claro. Texto verde oscuro. Mensaje descriptivo.
- `error`: Fondo rojo claro. Texto rojo oscuro. Mensaje del servidor.

**Accesibilidad:** `role="alert"` siempre presente cuando el componente es visible, para que screen readers lo anuncien automaticamente cuando aparezca.

#### `AlertFeedback.test.tsx`

**Que testa:** Renderizado condicional y estilos semanticos segun el tipo de mensaje.

**Que se mockea:** Nada. Es un componente presentacional puro sin efectos secundarios ni llamadas externas.

**Escenarios:**

| Escenario | Tipo | Que verifica |
|---|---|---|
| Cuando `visible` es false, el componente no renderiza nada en el DOM | Edge case | `render` con `visible={false}`. Se verifica que no hay elemento con `role="alert"` en el DOM. |
| Estado `carga`: se renderiza el elemento con role alert y contiene texto "Enviando..." | Happy path | `render` con `tipo="carga"` y `visible={true}`. `getByRole('alert')` existe. El texto "Enviando..." esta presente. |
| Estado `exito`: se renderiza con el mensaje de exito proporcionado | Happy path | `render` con `tipo="exito"`, `visible={true}`, `mensaje="Alumno registrado exitosamente"`. El elemento con `role="alert"` contiene ese texto exacto. |
| Estado `error`: se renderiza con el mensaje de error proporcionado | Happy path | `render` con `tipo="error"`, `visible={true}`, `mensaje="Alumno ya registrado"`. El elemento con `role="alert"` contiene ese mensaje. |
| Estado `error` con mensaje null: se renderiza un mensaje generico de error | Edge case | `render` con `tipo="error"`, `visible={true}`, `mensaje={null}`. El componente muestra un texto por defecto como "Un error inesperado ha ocurrido" en lugar de mostrar nada o crashear. |
| Estado `exito`: el elemento tiene la clase de fondo verde | Happy path | Se verifica que el elemento tiene la clase `bg-green-100` (o equivalente segun la implementacion). Este test documenta el contrato visual sin depender de un snapshot. |
| Estado `error`: el elemento tiene la clase de fondo rojo | Happy path | Mismo patron, verificando clase `bg-red-100` (o equivalente). |

---

### 3b -- `frontend/src/components/SelectDepartamento.tsx` y `SelectDepartamento.test.tsx`

**Props que recibe:**

| Prop | Tipo | Descripcion |
|---|---|---|
| `value` | `string` | Valor actualmente seleccionado (controlado desde el padre). |
| `onChange` | `(value: string) => void` | Callback al cambiar la seleccion. |
| `error` | `string \| undefined` | Mensaje de error de validacion. Si existe, se muestra debajo del select. |
| `id` | `string` | El id HTML del select para enlazar con el label via `htmlFor`. |

**Contenido interno:**
- Un `<option>` por defecto con valor vacio y texto instructivo (ej: "Selecciona un departamento").
- Los 9 departamentos importados desde `constants/departamentos.ts`, incluyendo `Potosí` con tilde.
- Un `<label>` asociado al select por id.

#### `SelectDepartamento.test.tsx`

**Que testa:** Renderizado correcto de opciones y comportamiento de seleccion.

**Que se mockea:** Nada. El componente importa la lista de departamentos, pero esa importacion es real y correcta. No se la mockea porque la integridad de esa lista ya es testeada en `departamentos.test.ts`. Testear aqui con la lista real valida la integracion entre el componente y la constante.

**Escenarios:**

| Escenario | Tipo | Que verifica |
|---|---|---|
| El select renderiza exactamente 10 opciones (1 por defecto + 9 departamentos) | Happy path | Se cuenta la cantidad de elementos `<option>` dentro del select. |
| La primera opcion tiene valor vacio y texto instructivo | Happy path | El primer `<option>` tiene `value=""` y su texto es el instructivo esperado. |
| Cada departamento aparece como una opcion con valor y texto identicos | Happy path | Se itera sobre los 9 departamentos y verifica que cada uno existe como opcion en el DOM. Esto incluye verificar que `Potosí` (con tilde) esta presente. |
| Al seleccionar un departamento, el callback `onChange` se invoca con el valor correcto | Happy path | Se usa `userEvent.selectOptions` para seleccionar "Cochabamba". Se verifica que el mock de `onChange` fue llamado con `"Cochabamba"`. |
| Cuando `error` es un string, el mensaje de error aparece debajo del select | Edge case | `render` con `error="Este campo es obligatorio"`. Se verifica que ese texto esta en el DOM. |
| Cuando `error` es undefined, no aparece ningun mensaje de error | Happy path | `render` sin prop `error`. Se verifica que no hay texto de error. |
| El label esta asociado correctamente al select mediante htmlFor/id | Happy path | `getByLabelText` con el texto del label encuentra el select. Si no esta asociado correctamente, esta query falla. |

---

### 3c -- `frontend/src/components/FormAlumno.tsx` y `FormAlumno.test.tsx`

Este es el componente principal y el mas complejo. Se describe en detalle.

**Estructura interna del componente (orden en el codigo):**

1. **Imports y esquema Zod** (fuera del componente, a nivel del modulo).
2. **Props:** Ninguno. Es una pantalla completa.
3. **Estado local (hooks):**
   - `useForm` de react-hook-form, conectado al esquema Zod via `zodResolver`. Modo: `onBlur`.
   - `useState` para el estado de feedback: objeto con `tipo` (`'exito' | 'error' | 'carga' | null`) y `mensaje` (`string | null`). Cuando `tipo` es `null`, `AlertFeedback` no se renderiza.
4. **Handlers:**
   - `onSubmit`: Funcion asincrona que recibe los datos validados.
     - Paso 1: Setear feedback a `{ tipo: 'carga', mensaje: null }`.
     - Paso 2: Llamar a `registrarAlumno` del servicio.
     - Paso 3 (exito): Setear feedback a `{ tipo: 'exito', mensaje: 'Alumno registrado exitosamente' }`. Llamar a `reset()`.
     - Paso 4 (error): Setear feedback a `{ tipo: 'error', mensaje: error.message }`.
5. **Render:**
   - `<h1>` con titulo "Registro de Alumno".
   - `AlertFeedback` renderizado arriba del formulario.
   - `<form>` con `onSubmit` conectado a `handleSubmit(onSubmit)`.
   - Campo `nombre_completo`: `<label>` + `<input type="text">` con `register`. Error inline debajo.
   - Campo `genero`: `<label>` + `<select>` con `register`. Option por defecto vacio. Tres opciones. Error inline.
   - Campo `fecha_nacimiento`: `<label>` + `<input type="date">` con `register`. Error inline.
   - Campo `departamento`: `<label>` + `SelectDepartamento` integrado con `Controller` de react-hook-form (patron estándar para componentes custom).
   - Boton de envio: deshabilitado cuando `isSubmitting` es true o cuando el feedback esta en estado `carga`. Texto cambia a "Enviando..." cuando esta deshabilitado por envio.

**Estilo responsive (Tailwind, mobile-first):**
- Mobile: campos en una columna, ancho completo.
- `md:` y superiores: posible layout de dos columnas para campos cortos. La decision exacta es de implementacion.
- Inputs: borde consistente, padding, font size uniforme. En error: borde rojo.
- Errores inline: rojo, font size menor que el label.

**Accesibilidad:**
- Labels asociados por `htmlFor`/`id`.
- IDs generados con `useId` de React 18.
- Errores inline asociados mediante `aria-describedby`.
- Boton con texto descriptivo.
- Navegable con teclado (garantizado por elementos nativos).

#### `FormAlumno.test.tsx`

Este es el archivo de test mas extenso del proyecto. Testa el comportamiento completo del formulario desde la perspectiva del usuario, incluyendo los escenarios de feedback visual que antes eran solo verificacion manual.

**Que se mockea y por que:**
- Se mockea el modulo `services/apiAlumnos` (la funcion `registrarAlumno`). El componente no sabe ni le importa que la funcion haga una llamada HTTP. Solo sabe que llama a `registrarAlumno` y espera una promesa que se resuelve o rechaza.
- No se mockea `SelectDepartamento` ni `AlertFeedback`. Se usan los componentes reales. El motivo es que estos tests son tests de integracion del componente con sus hijos. Testear que FormAlumno conecta correctamente con AlertFeedback (que muestra el mensaje de exito o error) y con SelectDepartamento (que reporta el departamento seleccionado) es parte del valor de estos tests. Si se mockearan los hijos, los escenarios de feedback visual no tendrian cobertura automatizada.

**Escenarios -- divididos en tres bloques logicos:**

**Bloque A: Renderizado y estructura**

| Escenario | Tipo | Que verifica |
|---|---|---|
| El formulario renderiza los 4 campos con sus labels | Happy path | `getByLabelText` encuentra los 4 campos: nombre completo, genero, fecha de nacimiento, departamento. |
| El boton de envio esta presente y habilitado al inicio | Happy path | `getByRole('button', { name: /registrar/i })` existe y no tiene atributo `disabled`. |
| AlertFeedback no es visible al inicio | Happy path | No hay elemento con `role="alert"` en el DOM al momento del renderizado inicial. |

**Bloque B: Validacion client-side (onBlur)**

| Escenario | Tipo | Que verifica |
|---|---|---|
| Si el campo nombre_completo se deja vacio y el usuario sale del campo (blur), aparece el error de validacion | Edge case | `userEvent.tab` sale del campo sin escribir. El mensaje de error obligatorio aparece en el DOM. |
| Si el campo genero no se selecciona y se hace submit, aparece su error | Edge case | Submit directo sin tocar genero. Aparece el error de campo obligatorio para genero. |
| Si el campo fecha_nacimiento no se llena y se hace submit, aparece su error | Edge case | Submit directo. Aparece el error correspondiente. |
| Si el campo departamento no se selecciona y se hace submit, aparece su error | Edge case | Submit directo. Aparece el error correspondiente. |
| Si todos los campos estan vacios y se hace submit, aparecen los 4 errores de validacion | Edge case | Verifica que todos los 4 mensajes de error estan presentes simultaneamente. |
| Si el usuario llena todos los campos correctamente, no hay errores de validacion | Happy path | Se llena cada campo con datos validos. Ningún mensaje de error esta en el DOM. |

**Bloque C: Envio del formulario y feedback visual**

Estos escenarios reemplazan la verificacion manual que estaba en la version anterior del plan. Son los tests mas importantes del proyecto desde la perspectiva de las reglas de negocio del frontend.

| Escenario | Tipo | Que verifica |
|---|---|---|
| **Envio exitoso (201):** Al enviar datos validos, aparece el mensaje de exito y el formulario se limpia | Happy path | El mock de `registrarAlumno` resuelve exitosamente. Se verifica que el elemento con `role="alert"` contiene el texto "Alumno registrado exitosamente". Se verifica que los campos del formulario estan vacios despues del envio (reset fue llamado). |
| **Estado de carga:** Durante el envio, el boton se deshabilita y aparece el indicador de carga | Happy path | El mock de `registrarAlumno` retorna una promesa que no se resuelve inmediatamente (se usa una promesa que el test controla manualmente con un resolve externo). Antes de resolver la promesa, se verifica que el boton esta deshabilitado y que el elemento de carga esta en el DOM. Luego se resuelve la promesa para que el test termine limpio. |
| **Error 400 (validacion del backend):** Al enviar datos que el backend rechaza por validacion, se muestra el mensaje del backend | Edge case / error | El mock de `registrarAlumno` rechaza con `Error("La fecha de nacimiento no es valida")`. Se verifica que `role="alert"` contiene ese texto exacto. El formulario NO se limpia (los campos retienen sus valores para que el usuario pueda corregir). |
| **Error 409 (duplicado):** Al enviar un alumno que ya existe, se muestra el mensaje de duplicado | Edge case / error | El mock rechaza con `Error("Ya existe un alumno con ese nombre y fecha de nacimiento")`. Se verifica que `role="alert"` contiene ese mensaje. |
| **Error 401 (no autenticado):** Si la llamada retorna 401, se muestra el mensaje correspondiente | Edge case / error | El mock rechaza con `Error("No autenticado")`. Se verifica que `role="alert"` muestra ese mensaje. |
| **Despues de un error, el boton vuelve a estar habilitado** | Edge case | Se verifica que tras mostrar el error, el boton no queda permanentemente deshabilitado. El usuario puede reintentar sin recargar la pagina. |
| **La funcion `registrarAlumno` se invoca con el payload correcto** | Happy path | Se verifica que el mock fue llamado con un objeto que contiene exactamente los 4 campos con los valores que el usuario ingreso. Esto confirma que react-hook-form conecta los campos al payload de forma correcta. |

---

**Dependencias:** Depende de 3a (AlertFeedback), 3b (SelectDepartamento), 1a (departamentos), 1c (registrarAlumno), 2 (autenticacion completa).

**Definition of Done de la Fase 3:**
- `AlertFeedback` renderiza correctamente los tres estados.
- `SelectDepartamento` muestra los 9 departamentos (incluyendo `Potosí` con tilde) y el option por defecto.
- `FormAlumno` renderiza los 4 campos con labels, conectados a react-hook-form.
- La validacion client-side funciona: al hacer blur en un campo vacio, aparece el error inline.
- El boton se deshabilita durante el envio.
- En exito, el formulario se limpia y aparece el mensaje de confirmacion.
- En error (400, 409, 401), aparece el mensaje del servidor en AlertFeedback.
- El layout es responsive y todos los campos son accesibles.
- `npm run test` ejecuta todos los tests de esta fase y todos pasan.

---

## Fase 4 -- Integracion end-to-end y verificacion

**Proposito:** Validar que todas las piezas funcionan juntas con el backend real, y que el build de produccion esta listo para ser servido por Nginx en el entorno containerizado. Esta fase tiene tres bloques de actividades.

---

### 4a -- Ejecucion de la suite de tests y build

1. **Ejecutar la suite completa de tests:** `npm run test` debe pasar al cien por ciento. Si algún test falla, se resuelve antes de avanzar a cualquier otra actividad de esta fase.

2. **Ejecutar el build de produccion:** `npm run build` debe terminar sin errores de TypeScript ni de compilacion. El output va a `frontend/dist/`.

---

### 4b -- Estrategia de build para produccion

Esta subseccion documenta como el output del frontend llega al contenedor de Nginx. Es una decision que cruza la frontera entre frontend e infraestructura, por lo que se documenta aqui desde el lado del frontend.

**Como funciona el build:**
- El script `npm run build` (definido en `package.json` desde la Fase 0) ejecuta `vite build`.
- Vite compila, minifica y genera los archivos estáticos en `frontend/dist/`. El contenido de esa carpeta es: un `index.html`, uno o varios archivos `.js` (el bundle de la aplicacion React), uno o varios archivos `.css` (los estilos de Tailwind, purgados automaticamente por Vite), y eventuales assets estaticos que estén en `public/`.
- Durante el build, Vite lee `.env.production` y embeds `VITE_API_URL=/api` en el JavaScript compilado. Las peticiones del frontend en produccion van a `/api`, que es una ruta relativa al mismo origen.

**Como esa carpeta llega a Nginx:**
- La carpeta `frontend/dist/` se monta como volumen en el contenedor de Nginx. Esto se configura en `docker-compose.yml`, que es responsabilidad del plan de infraestructura (backend).
- El frontend NO necesita su propio Dockerfile. No necesita un servidor de Node en produccion. Es una aplicacion estática una vez compilada. Nginx la sirve directamente como archivos estáticos.

**Desarrollo local vs produccion -- resumen:**

| Entorno | Como se ejecuta | Quien sirve el frontend | Como llegan las peticiones API |
|---|---|---|---|
| Desarrollo local | `npm run dev` | Vite dev server (puerto 5173 por defecto) | `VITE_API_URL=http://localhost:8000/api` (desde `.env.development`). Las peticiones van directamente al backend en otro puerto. |
| Produccion (Docker) | `npm run build` + Nginx | Nginx (puerto 443) | `VITE_API_URL=/api` (desde `.env.production`). Las peticiones van al mismo origen, Nginx las proxea al backend en la red Docker interna. |

---

### 4c -- Verificacion del deployment containerizado

Esta subseccion detalla los pasos de verificacion desde el lado del frontend una vez que el sistema Docker esta levantado con `docker-compose up`.

**Paso 1: Verificar que el build produjo output limpio.**
- La carpeta `frontend/dist/` debe existir y contener al menos: `index.html`, al menos un archivo `.js`, al menos un archivo `.css`.
- No debe haber archivos de desarrollo en `dist/` (no debe haber `.env`, ni archivos `.test.tsx`, ni archivos fuente `.tsx` sin compilar).

**Paso 2: Verificar que los archivos generados son estaticos.**
- No debe haber un `package.json` ni un `node_modules` dentro de `dist/`. El output es puro HTML + CSS + JS. No necesita Node runtime ni npm en el contenedor de Nginx.

**Paso 3: Verificar que el frontend carga desde Nginx.**
- Desde un navegador, acceder a la URL del sistema Docker (Nginx en puerto 443, con HTTPS). El frontend debe cargarse: la pagina de login debe aparecer.
- Si la pagina no carga, verificar que el volumen de `dist/` esta correctamente montado en el contenedor de Nginx y que la configuracion de Nginx apunta a esa carpeta para la ruta `/`.

**Paso 4: Verificar que las peticiones API van por el proxy de Nginx.**
- Abrir la pestaña Network del DevTools del navegador.
- Hacer login y luego enviar un registro de alumno.
- Verificar que las peticiones a `/api/alumnos` y al endpoint de login NO van a `localhost:8000`. Deben ir al mismo origen del navegador (ej: `https://localhost/api/alumnos` o la URL que tenga configurado el sistema). Esto confirma que `VITE_API_URL=/api` fue embeddido correctamente en el build y que Nginx esta proxeando correctamente al backend.

**Paso 5: Verificar los escenarios de negocio con el backend real.**
- 201: Enviar un alumno nuevo con datos validos. Se muestra el mensaje de exito. El formulario se limpia.
- 400: Enviar datos que el backend rechaza (ej: fecha de nacimiento de un niño menor a 4 años). Se muestra el mensaje del backend.
- 409: Enviar el mismo alumno dos veces. La segunda vez se muestra el mensaje de duplicado.
- 401: Hacer una peticion sin token (ej: eliminar el token de localStorage y reintentar). Se muestra el mensaje de no autenticado.

**Paso 6: Verificar responsive desde el entorno containerizado.**
- Redimensionar el navegador o usar DevTools para simular mobile, tablet, escritorio. Verificar que no hay overflow horizontal, que los elementos no se superponen, que los botones son tapeables (tamaño mínimo 44x44px segun WCAG).

---

**Definition of Done de la Fase 4:**
- `npm run test` pasa al cien por ciento.
- `npm run build` produce output limpio en `frontend/dist/` sin errores.
- El sistema Docker se levanta con `docker-compose up` y el frontend carga correctamente desde Nginx.
- Las peticiones API van por el proxy de Nginx (verificable en Network tab: mismo origen, no localhost:8000).
- Todos los escenarios de negocio pasan con el backend real (201, 400, 409, 401).
- La app es responsive y accesible en el entorno containerizado.

---

## Resumen de dependencias entre fases

```
Fase 0 (scaffold + dependencias de testing + archivos .env)
    |
    v
Fase 1 (datos estaticos + servicios + sus tests)
    |
    v
Fase 2 (autenticacion + login + sus tests)
    |
    v
Fase 3 (componentes: AlertFeedback + SelectDepartamento --> FormAlumno, cada uno con sus tests)
    |
    v
Fase 4 (suite completa de tests + build + integracion end-to-end + verificacion containerizada)
```

Dentro de la Fase 3, el orden interno es: 3a y 3b pueden ejecutarse en paralelo. 3c depende de que ambas estén completas.

---

## Consideraciones transversales (aplican a todas las fases)

**Convenciones del proyecto (obligatorias segun claude.md):**
- PascalCase para archivos `.tsx` de componentes. Los archivos de test correspondientes siguen el mismo nombre con sufijo `.test.tsx`.
- camelCase para archivos `.ts` de servicios y constantes. Sus tests siguen con sufijo `.test.ts`.
- Nombres de variables, campos del formulario, mensajes al usuario: todos en español.
- La unica variable de entorno del frontend es `VITE_API_URL`. Sus valores por entorno estan en `.env.development` y `.env.production`.

**Accesibilidad (obligatoria):**
- Cada input tiene label asociado. Los tests validan esto con `getByLabelText`.
- Errores inline tienen `aria-describedby`.
- AlertFeedback tiene `role="alert"`. Los tests validan esto con `getByRole('alert')`.
- El formulario es completamente navegable con teclado.
- Botones tapeables con tamaño mínimo adecuado en mobile.

**Responsive (obligatorio):**
- Mobile-first en todas las decisiones de Tailwind.
- Una columna en mobile, posible expansion en breakpoints superiores.
- No se usa ningún valor arbitrario de Tailwind a menos que sea estrictamente necesario.

**Manejo de errores (obligatorio):**
- Nunca se hace una llamada HTTP directa desde un componente. Siempre va por el servicio en `apiAlumnos.ts`.
- Todos los errores de Axios se capturan y se convierten en mensajes descriptivos.
- El estado de carga deshabilita el boton de envio para evitar doble submit.

**Lo que NO está en el alcance de este plan (v1):**
- Endpoint GET de alumnos.
- Calculo de edad en el frontend.
- Obtencion dinamica de la lista de departamentos desde el backend.
- Roles de usuario o permisos granulares.
- Dark mode.
- Tests de integracion con el backend real (eso es responsabilidad de Fase 4, que es verificacion manual dentro del entorno Docker). Los tests automatizados en este plan son todos unitarios o de integracion a nivel de componente, con mocks en la frontera de la red.
- Dockerfile propio del frontend. El frontend es una aplicacion estática una vez compilada. No necesita contenedor propio ni runtime de Node en produccion.
