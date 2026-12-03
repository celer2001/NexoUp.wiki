NexoUp es una aplicacion integral con un backend desarrollado en Spring Boot/java/intelliJ,conectado a una base de datos PostgreSQL y un frontend interactivo en React + TypeScript.

## Entegables y Evidencias

**Backend (JUnit / Mockito + Cobertura):**
https://drive.google.com/drive/folders/1GjtJQkGczlh5kGDIRCqRzRJrKmh8fwAm?usp=sharing

**API (Postman / Newman + Reportes HTML):** https://drive.google.com/drive/folders/16X9rv43IaY4z71mwwPqgxkgLLKdXGOYh?usp=drive_link

**E2E (Playwright):**
https://drive.google.com/drive/folders/1_1AgR1gUY3tz4sZ5YbJI3QXO3ALYot8S?usp=drive_link

**Accesibilidad ( Lighthouse):** https://drive.google.com/drive/folders/1owVqvuWSolhTuM4ax-cpMsKiXaMeQ__u?usp=drive_link

**Planilla de Casos de Prueba y Trazabilidad:**
https://drive.google.com/drive/folders/1myF2Lv_J0U4l2EnD8oOaQe98fCY5-5T6?usp=drive_link

## Guia de la Ejecucion de Pruebas

### Requisitos Previos y Variables de Entorno

* **Base de datos:** PostgreSQL en ejecución con la base de datos de prueba configurada.

* **Backend:** Servidor Spring Boot activo en `http://localhost:8080` (`SERVER_PORT=8080`, `SPRING_DATASOURCE_URL` configurada en `application.properties`).

* **Frontend:** Aplicación React levantada localmente en `http://localhost:5173` (o puerto configurado) con `VITE_API_URL=http://localhost:8080.
* **Entorno Postman/Newman:** Variable `baseUrl` configurada en `http://localhost:8080` dentro del archivo `.postman_environment.json` ubicado en `API_Evidencia.
### Comandos por Capa
* **Pruebas de Backend (JUnit / Mockito):** Ejecutar desde la carpeta raíz del proyecto backend:
  ```bash
  mvn test
  ```
* **Pruebas de API (Postman / Newman):** Importar la colección y su entorno desde `API_Evidencia` o ejecutar por consola con Newman para generar el reporte HTML:
  ```bash
  npx newman run "NexoUp - Pruebas Automatizadas.postman_collection.json" -e "NexoUp_Local.postman_environment.json" -r htmlextra
  ```
* **Pruebas E2E (Playwright):** Ejecutar desde la carpeta del frontend en modo headless o mediante el panel visual interactivo:
  ```bash
  npx playwright test
  # Modo visual utilizado durante las ejecuciones:
  npx playwright test --ui
  ```

## Estrategia de Automatización (Pirámide de Pruebas)
La estrategia respeta la pirámide de automatización priorizando pruebas rápidas y aisladas en la base, y reservando las pruebas de interfaz para los flujos críticos.

* **Capa Unitaria / Integración Backend — 6 tests (`AUT-BE-01` a `AUT-BE-06`):** Pruebas con **JUnit 5 / Mockito** sobre modelos, servicios y controladores contra base de datos de prueba[cite: 1, 33]. *Justificación:* alta velocidad de ejecución, aislamiento y bajo costo de mantenimiento.

* **Capa API / Caja Negra — 16 tests (`AUT-API-01` a `AUT-API-16`):** Pruebas con **Postman / Newman** sobre endpoints HTTP (CRUD de clientes, productos y ventas, más validaciones negativas).
 *Justificación:* ejecución repetitiva y determinista para validar contratos REST antes de la integración con UI.

* **Capa UI / E2E — 7 tests (`AUT-E2E-01` a `AUT-E2E-07`):** Pruebas end-to-end con **Playwright** (TypeScript y Page Object Model) sobre el navegador real. 
*Justificación:* se limita estrictamente a los flujos críticos de negocio en React para evitar suites lentas y frágiles.

## Accesibilidad
* **Informe de auditoría:** Se realizó el análisis de accesibilidad con **Chrome Lighthouse** sobre las pantallas principales (obteniendo un puntaje de **78/100**).
 Las evidencias se encuentran en la carpeta de Drive `Accesibilidad`.

* **Issues de Accesibilidad:** Los hallazgos y puntos de mejora se encuentran registrados como *Issues* en este repositorio bajo la etiqueta `accesibilidad`.
( https://github.com/celer2001/NexoUp/issues/13 )