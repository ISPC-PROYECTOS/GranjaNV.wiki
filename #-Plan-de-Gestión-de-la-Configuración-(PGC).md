
# Plan de Gestión de la Configuración (PGC)

**Proyecto:** Plataforma Web Granja Avícola NV  
**Equipo de Desarrollo:** SharkCode  
**Espacio Curricular:** Ingeniería de Software / Full Stack II  

---

### 1. Concepto de Versión y Criterio de Numeración
El equipo adopta la convención de **Versionado Semántico (SemVer)** bajo la estructura `MAYOR.MENOR.PARCHE`, complementada con sufijos de prelanzamiento para las entregas académicas e incrementales de cada sprint:

* **MAYOR (X):** Modificaciones estructurales profundas o cambios incompatibles con versiones previas (breaking changes).
* **MENOR (Y):** Incorporación de nuevas funcionalidades o módulos completos compatibles hacia atrás (ej. Módulo de Finanzas/Compras, Autenticación y Registro).
* **PARCHE (Z):** Correcciones de errores (bugfixes) y refactorizaciones menores que no alteran la interfaz pública ni agregan características nuevas.
* **Versión Actual:** **`v0.2.0-alpha.2`**, marcando la integración funcional de Autenticación JWT, Módulo de Compras, Registro de Usuarios e Infraestructura en Contenedores.

---

### 2. Identificación y Organización de Componentes
El producto de software se estructura bajo una arquitectura desacoplada organizada dentro del repositorio en componentes y artefactos modulares:

* **Componente Backend (`/backend`):** API REST desarrollada con Django 6.0 y Django REST Framework. Aloja la lógica de negocio, autenticación JWT (`users`), gestión de gastos operativos (`compras`) y soporte para consultas por rangos de fechas (`core.mixins`). Gestiona sus dependencias mediante `requirements.txt`.
* **Componente Frontend (`/frontend/granjanv`):** Aplicación de página única (SPA) desarrollada en Angular 21 (Signals y Standalone Components). Estructurada modularmente en:
  - `core`: Guards (`adminGuard`, `authGuard`), interceptores HTTP (`authInterceptor`), servicios y modelos.
  - `shared`: Componentes reutilizables (`Navbar` con integración climática de Open-Meteo, `Footer`, `SelectorFecha`).
  - `features`: Vistas de autenticación/OTP (`auth`), compras/gastos (`compras`), métricas (`panel-de-control`), registro de usuarios (`registro-usuario`) y página 404 (`not-found`).
  - Gestiona sus dependencias mediante `package.json`.
* **Componente de Base de Datos:** Persistencia relacional transaccional mediante el motor PostgreSQL (alojado en la nube con Aiven.io) para las entidades de usuarios y compras/gastos.
* **Componente de Infraestructura y Despliegue:** Orquestación y ejecución contenerizada mediante Docker y Docker Compose:
  - Contenedor backend en Python 3.12-slim servido con servidor WSGI Gunicorn.
  - Contenedor frontend multi-stage servido mediante servidor web Nginx.
* **Componente de Configuración y Documentación:** Gestión de entornos y trazabilidad mediante variables desacopladas en `settings.py`, control de cambios en `CHANGELOG.md` y estructura de trabajo documentada en `README.md`.

---

### 3. Criterio de Establecimiento de Línea Base (Baseline)
Una **Línea Base (Baseline)** se define como un punto de referencia formalmente revisado y congelado en el ciclo de vida del software, a partir del cual cualquier modificación debe gestionarse bajo un flujo estricto de control de versiones.

* **Criterio de Aprobación:** El equipo establece una baseline al cierre de cada Sprint de desarrollo.
* **Condiciones de Congelamiento:**
  1. El incremento de software cumple con el 100% de la *Definition of Done (DoD)* acordada.
  2. Pasa satisfactoriamente las revisiones cruzadas de código (Code Review) y las pruebas locales/contenerizadas de navegación y persistencia.
  3. Es validado por el equipo y presentado formalmente como entregable evaluativo.
* **Implementación:** La baseline queda registrada en la rama principal `main` mediante la creación de una etiqueta formal de Git (**Git Tag**), correspondiendo la versión actual congelada a **`v0.2.0-alpha.2`** (Línea Base Funcional: Autenticación, Gestión de Compras/Gastos y Despliegue Docker).