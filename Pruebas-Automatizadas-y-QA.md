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
