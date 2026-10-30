NexoUp es una aplicacion integral con un backend desarrollado en Spring Boot/java/intelliJ,conectado a una base de datos PostgreSQL y un frontend interactivo en React junto con Visual Studio Code.

## Entegables y Evidencias

- Backend_Evidencia/: https://drive.google.com/drive/folders/1GjtJQkGczlh5kGDIRCqRzRJrKmh8fwAm?usp=sharing
- API_Evidencia: https://drive.google.com/drive/folders/16X9rv43IaY4z71mwwPqgxkgLLKdXGOYh?usp=drive_link
- E2E_Evidencia: https://drive.google.com/drive/folders/1_1AgR1gUY3tz4sZ5YbJI3QXO3ALYot8S?usp=drive_link
- Accesibilidad/: https://drive.google.com/drive/folders/1owVqvuWSolhTuM4ax-cpMsKiXaMeQ__u?usp=drive_link
- Planilla de casos de prueba/:
https://drive.google.com/drive/folders/1myF2Lv_J0U4l2EnD8oOaQe98fCY5-5T6?usp=drive_link

## Guia de la Ejecucion de Pruebas

- Pruebas de Backend(JUnit): ejecutado mediante MAVEN desde el entorno de desarrollo de mvn test.
- Pruebas de API(Postman): importar la coleccion ubicada en API_Evidencia, asegurandonos que el backend este corriendo en http://localhost:8080.
- Pruebas E2E(Playwright): con npx playwright test o mediante el panel visual con npx playwright test --ui que es el que utilizamos

## Estrategia de Automatización
* **Capa Unitaria / Integración (Backend):** Pruebas en JUnit/Mockito sobre modelos, servicios y controladores. Automatización justificada por su alta velocidad de ejecución y costo bajo de mantenimiento.
* **Capa API (Postman/Newman):** Pruebas sobre los endpoints HTTP (CRUD y respuestas de error). Automatización justificada para validar contratos de red antes de la integración con UI.
* **Capa UI / E2E (Playwright):** Pruebas end-to-end reservadas estrictamente a los flujos críticos de negocio en el frontend de React. Se limita la cantidad de tests en esta capa para mantener una suite rápida y evitar suites frágiles y lentas.

## Accesibilidad
* **Informe de auditoría:** Se realizó el análisis de accesibilidad con **Chrome Lighthouse** sobre las pantallas principales (obteniendo un puntaje de **78/100**). Las evidencias se encuentran en la carpeta de Drive `Accesibilidad`.
* **Issues de Accesibilidad:** Los hallazgos y puntos de mejora se encuentran registrados como *Issues* en este repositorio bajo la etiqueta `accesibilidad`.
