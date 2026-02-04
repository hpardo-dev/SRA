# Especificaciones Funcionales: Sistema de Registro de Alumnos (SRA)

## 1. Objetivo del Proyecto
Implementar una solución digital que permita centralizar y estandarizar el registro de nuevos alumnos, asegurando que la información recolectada sea veraz, completa y esté disponible para su consumo posterior a través de servicios integrados.

## 2. Alcance del Sistema
El sistema debe cubrir desde la interfaz de captura de datos hasta la persistencia final en el repositorio central de información.

### 2.1 Componente de Interfaz (Usuario)
El usuario debe disponer de una interfaz intuitiva para la entrada de datos, que cumpla con:
* **Validación en tiempo real:** Impedir el envío de formularios incompletos.
* **Feedback visual:** Confirmación clara cuando un registro ha sido exitoso o descripción del error en caso de falla.
* **Facilidad de uso:** Uso de selectores para datos cerrados para evitar errores de transcripción.

### 2.2 Componente de Procesamiento y Registro
Un servicio encargado de recibir los datos del formulario, procesarlos bajo reglas de negocio y asegurar su almacenamiento definitivo.

## 3. Requerimientos de Información (Datos)
Para cada alumno, el sistema debe capturar obligatoriamente:

1.  **Nombre Completo:** Identificación oficial del estudiante.
2.  **Género:** Categorización biográfica.
3.  **Fecha de Nacimiento:** Dato crítico para determinar edad escolar y elegibilidad.
4.  **Departamento de Procedencia:** Ubicación geográfica de origen (basada en la división política de Bolivia).

## 4. Reglas de Negocio
* **Integridad Geográfica:** El sistema solo debe permitir el registro de alumnos provenientes de los 9 departamentos oficiales del país.
* **Restricción de Edad:** El sistema debe validar que la fecha de nacimiento corresponda a una persona en edad académica (ej. mayor a 4 años).
* **Unicidad:** El sistema debe prever mecanismos para evitar el doble registro de un mismo alumno (validación por nombre y fecha de nacimiento).
* **Disponibilidad:** El proceso de registro debe ser capaz de funcionar de manera independiente a otros módulos del sistema educativo.



## 5. Requerimientos No Funcionales (Desde la perspectiva de negocio)
* **Portabilidad:** El sistema debe poder ejecutarse en entornos aislados (contenedores) para facilitar su despliegue en diferentes servidores.
* **Escalabilidad:** El diseño debe permitir que, en el futuro, se agreguen más campos (ej. dirección, tutor, contactos) sin reconstruir el sistema.
* **Seguridad de Datos:** La información debe estar protegida contra accesos no autorizados durante el tránsito y el almacenamiento.

## 6. Flujo del Usuario
1.  El usuario ingresa a la plataforma de registro.
2.  Completa los campos requeridos.
3.  El sistema valida que los datos cumplen con las reglas de negocio.
4.  El sistema confirma al usuario que el alumno ha sido registrado correctamente.