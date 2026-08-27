
**Proyecto:** Plataforma Web Granja Avícola NV  
**Equipo de Desarrollo:** SharkCode  
**Espacio Curricular:** Ingeniería de Software / Full Stack II  

---

### 1. Concepto de Versión y Criterio de Numeración
El equipo adopta la convención de **Versionado Semántico (SemVer)** bajo la estructura `MAYOR.MENOR.PARCHE`, complementada con sufijos de prelanzamiento para entregas académicas e incrementales:

* **MAYOR (X):** Modificaciones estructurales profundas o cambios incompatibles con versiones previas (breaking changes).
* **MENOR (Y):** Incorporación de nuevas funcionalidades o módulos completos compatibles hacia atrás (ej. Módulo de Finanzas, Módulo de Producción).
* **PARCHE (Z):** Correcciones de errores (bugfixes) y refactorizaciones menores que no alteran la interfaz pública ni agregan características nuevas.
* **Versión Actual:** **`v1.0.0-alpha`**, marcando la primera entrega formal de código fuente funcional del proyecto.

---

### 2. Identificación y Organización de Componentes
El producto de software se estructura bajo una arquitectura desacoplada organizada dentro del repositorio en componentes y artefactos modulares:

* **Componente Backend (`/backend`):** API REST desarrollada con el framework Django y Django REST Framework. Aloja la lógica de negocio, los esquemas de autenticación JWT y los modelos de datos transaccionales (`autenticacion`, `compras`). Gestiona sus dependencias mediante el archivo `requirements.txt`.
* **Componente Frontend (`/frontend`):** Aplicación de página única (SPA) desarrollada en Angular. Estructurada modularmente en `core` (guards de autenticación, interceptores), `shared` (componentes reutilizables como Navbar y Footer) y `features` (vistas de login y compras). Gestiona sus dependencias mediante `package.json`.
* **Componente de Base de Datos:** Persistencia relacional estructurada mediante el motor PostgreSQL para el manejo transaccional de usuarios y finanzas/compras.
* **Componente de Configuración y Documentación:** Gestión de entornos mediante variables locales (`.env`), archivos de seguimiento de cambios (`CHANGELOG.md`) y especificaciones del proyecto (`README.md`). *(Nota: La contenedorización mediante Docker se implementará formalmente en la etapa de predespliegue en la nube).*

---

### 3. Criterio de Establecimiento de Línea Base (Baseline)
Una **Línea Base (Baseline)** se define como un punto de referencia formalmente revisado y congelado en el ciclo de vida del software, a partir del cual cualquier modificación debe gestionarse bajo un flujo estricto de control de versiones.

* **Criterio de Aprobación:** El equipo establece una baseline al cierre de cada Sprint de desarrollo.
* **Condiciones de Congelamiento:**
  1. El incremento de software cumple con el 100% de la *Definition of Done (DoD)* definida.
  2. Pasa satisfactoriamente las revisiones cruzadas de código (Code Review) y las pruebas locales de navegación y persistencia.
  3. Es validado por el equipo y presentado formalmente como entregable evaluativo.
* **Implementación:** La baseline queda registrada en la rama principal `main` mediante la creación de una etiqueta formal de Git (**Git Tag**), correspondiendo la primera a `v1.0.0-alpha` (Línea Base Funcional: Autenticación y Módulo de Compras).