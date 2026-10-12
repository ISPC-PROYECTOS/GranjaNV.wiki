# Estrategia de Automatización de Pruebas — Granja Avícola NV

## 1. Pirámide de Testing y Distribución de Capas

Nuestra estrategia de verificación y validación sigue el modelo de la **Pirámide de Automatización**, priorizando pruebas rápidas, aisladas y de bajo costo en la base (Backend), validando los contratos de comunicación en el centro (API) y reservando las pruebas sobre navegador para los flujos críticos de negocio (E2E).

```text
               / \
              /   \       Cúspide: UI / E2E (Playwright + POM) -> 3 Flujos Críticos
             /-----\
            /       \     Centro: API / Caja Negra (Postman + Newman) -> 1 Colección CRUD
           /---------\
          /           \   Base: Backend / Unitarias e Integración (Django APITestCase) -> 15 Tests
         /-------------\

```

### Detalle de la Pirámide por Capa

| Capa de la Pirámide | Qué se prueba en Granja NV | Herramienta | Cantidad / Cobertura |
| :--- | :--- | :--- | :--- |
| **Base: Backend (AUT-BE)** | Lógica interna de Django/DRF, reglas de negocio, serializers, permisos (401/403), métodos HTTP no permitidos (405) y persistencia en PostgreSQL de prueba. | Django `APITestCase` + `coverage.py` | **15 tests** (mínimo exigido: 12) |
| **Centro: API (AUT-API)** | Contrato HTTP de endpoints desde afuera (caja negra), códigos de estado, esquemas JSON, encadenamiento CRUD y escenarios negativos. | Postman (v2.1) + Newman CLI | **1 colección CRUD** (módulos Clientes/Pedidos y Producción) |
| **Cúspide: UI / E2E (AUT-E2E)** | Flujos críticos de usuario navegando en la SPA Angular (Login parametrizado, creación de pedidos y carga móvil de producción). | Playwright + Page Object Model (POM) | **3 flujos críticos** |
| **Transversal: Accesibilidad (ACC)** | Cumplimiento de WCAG 2.2 Nivel AA en las vistas principales (Login, Pedidos, Producción y Landing). | axe-core + Lighthouse + Lector NVDA | Auditoría en **todas las pantallas principales** |


---

## 2. Guía de Ejecución y Prerrequisitos (Entorno de Trabajo)

Para garantizar la reproducibilidad técnica de la suite de pruebas, cualquier colaborador o evaluador puede ejecutar las pruebas siguiendo estas instrucciones:

### Prerrequisitos
- **Python 3.10+** y entorno virtual configurado.
- **Node.js (v18+)** y npm para la ejecución de Newman y Angular.
- **PostgreSQL de prueba:** Base de datos aislada para testing (`test_granja_db`), nunca la base de desarrollo.
- Variables de entorno configuradas (`baseUrl = http://localhost:8000`, `DATABASE_URL`).

### Comandos de Consola por Capa

#### A. Backend (Django REST Framework + Cobertura)
```bash
# Activar entorno virtual y situarse en la carpeta backend/
cd backend

# Ejecutar la suite completa de tests de integración/unitarios
python manage.py test

# Medir cobertura de código con coverage.py
coverage run --source='.' manage.py test
coverage report
coverage html   # Genera reporte interactivo en htmlcov/index.html
```

#### B. API (Postman + Newman CLI)
```bash
# Instalación de Newman y reporter htmlextra (si no están instalados)
npm install -g newman newman-reporter-htmlextra

# Ejecución de la colección completa y generación de reportes HTML y JUnit
newman run tests/api/Granja_NV_API.json \
  -e tests/api/entorno.local.json \
  -r cli,htmlextra,junit \
  --reporter-htmlextra-export reportes/newman_report.html \
  --reporter-junit-export reportes/newman_junit.xml
```

#### C. End-to-End (Playwright + POM)
```bash
# Situarse en la raíz del proyecto
# Ejecutar tests E2E en segundo plano (headless)
pytest e2e/tests/

# Ejecutar visualizando el navegador (headed)
pytest e2e/tests/ --headed

# Ejecutar reteniendo traces y evidencias ante fallos
pytest e2e/tests/ --tracing=retain-on-failure
```

---

## 3. Matriz de Trazabilidad de Requisitos

Estructura de vinculación entre Historias de Usuario, Casos de Prueba, código automatizado y defectos:

| Historia de Usuario (HU) | Caso de Prueba (TC) | Test Automatizado (Archivo::Nombre) | Capa | Resultado | Bug Asociado |
| :--- | :--- | :--- | :--- | :---: | :---: |
| **US-01** (Autenticación) | `AS-01` | `e2e/tests/test_auth.py::test_login_valido_admin` | UI / E2E | *Pendiente* | - |
| **US-01** (Autenticación) | `AUT-BE-01` | `backend/autenticacion/tests/test_auth.py::test_jwt_login` | Backend | *Pendiente* | - |
| **US-03** (Producción) | `TC-01` | `backend/produccion/tests/test_stock.py::test_recoleccion_suma_stock` | Backend | *Pendiente* | - |
| **US-08** (Ventas/Pedidos) | `VP-02` | `tests/api/Granja_NV_API.json (POST /api/pedidos/)` | API | *Pendiente* | - |
| **US-10** (Landing Pública) | `LP-05` | `e2e/tests/test_accesibilidad.py::test_axe_landing` | UI / ACC | *Pendiente* | - |

*(La matriz se completará de forma progresiva conforme los integrantes fusionen sus Pull Requests en `dev`).*

---

## 4. Accesibilidad (WCAG 2.2 Nivel AA)

- **Estándar aplicado:** Criterios de conformidad WCAG 2.2 Nivel AA sobre las pantallas principales (Login, Pedidos, Producción y Landing Page).
- **Herramientas de evaluación:** `@axe-core/playwright` (meta: 0 violaciones `critical`/`serious`), Google Lighthouse (meta: $\ge 90$) y recorrido manual asistivo con lector de pantalla NVDA y teclado (Tab, Shift+Tab, Enter, Esc).
- **Informe de Accesibilidad:** *[Enlace al informe consolidado / En construcción]*
- **Bugs de Accesibilidad reportados:**
  - Issue `#` - *[Enlace al Issue con etiqueta 'accesibilidad']*
  - Issue `#` - *[Enlace al Issue con etiqueta 'accesibilidad']*
  - Issue `#` - *[Enlace al Issue con etiqueta 'accesibilidad']*

---

## 5. Artefactos y Documentación Viva

-  **Plan de Pruebas:** [https://docs.google.com/document/d/1pNEyOEWIyBMiVicOxsQ6gkUhYzyN84m9/edit?usp=drive_link&ouid=109176111895598095135&rtpof=true&sd=true]
-  **Planilla de Test Cases:** [[Enlace a la Planilla de Test Cases en Google Sheets](https://docs.google.com/spreadsheets/d/18pdXY55u_xG6MjSK50fvus4RVqLFw5mc/edit?usp=drive_link&ouid=109176111895598095135&rtpof=true&sd=true)]
-  **Gestión Ágil:** Tablero Kanban con Milestone **Sprint 4** configurado en el repositorio.

