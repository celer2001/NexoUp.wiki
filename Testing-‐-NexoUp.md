# Testing — NexoUp

## Objetivo
Documentar el proceso de aseguramiento de la calidad (QA) de la aplicacion **NexoUp**, centralizando el plan de pruebas,el diseño y ejecuion de casos de prueba (manuales y automatizadas), las evidencias y el seguimiento de los defectos encontrados.

## Alcance
**Módulos funcionales evaluados:** Gestion de clientes,Productos y Stock, Registro de ventas.

**Niveles y tipos de prueba:** pruebas funcionales manuales, pruebas de API REST( Postman), pruebas unitarias/integración backend (JUnit/Mockito), pruebas E2E (Playwright) y auditoría de accesibilidad (Lighthouse).

## Documentación y Evidencias 
- **Plan de Pruebas:** [Ver documento en DRIVE] https://drive.google.com/file/d/12Qr0OlSOU0Z41AGNNPXDgpjFDXSEI3VM/view?usp=drive_link

- **Planilla de Casos de Prueba y Evidencias:** 
https://docs.google.com/spreadsheets/d/1xtWoXlKwjqDoKcIS3ZAxj3ErPozxQZWDgSeRy5netzU/edit?usp=drive_link

- **Videos de prueba** 
https://drive.google.com/drive/folders/1Lhmm69wdhqOZ8BcRxMDhR4H6zspTzDVU?usp=sharing

- **pruebas manuales** 
- [Producto y Stock_Evidencia]
https://drive.google.com/drive/folders/1t0LMK7kwoVMPLpux9JjJhRrgw2fQIRNx?usp=drive_link

-[Venta_Evidencia] 
https://drive.google.com/drive/folders/1_qycL71QLKcMPOdr2Nwp-fw4hWKI68Pu?usp=drive_link

-[Cliente_Evidencia]
https://drive.google.com/drive/folders/1QANjtvZELCWVXLY8eiP3RpXuydD3FmS2?usp=drive_link



- **Reporte de Bugs e Issuess:** 
cada defecto registrado en GitHub en Issues indica su identidicador, severidad,pasos de reproduccion y el caso de prueba asociado:
- [BUG-001]- El sistema permite registrar un cliente sin teléfono]
https://github.com/celer2001/NexoUp/issues/10
 - [BUG-002] - La anulación de una venta no se guarda]
https://github.com/celer2001/NexoUp/issues/11
- [BUG-003] - El estado del cliente desaparece al editarlo]
https://github.com/celer2001/NexoUp/issues/12

## Trazabilidad
* Cada reporte de bug en GitHub Issues debe indicar el identificador del caso de prueba (TC) relacionado para mantener la trazabilidad entre el defecto detectado, la prueba ejecutada y su corrección. 
* El detalle de la Matriz de Trazabilidad (casos manuales, pruebas automatizadas, resultados y bugs asociados) se encuentra en la planilla y en la página [Pruebas Automatizadas y QA].

https://github.com/celer2001/NexoUp/wiki/Pruebas-Automatizadas-y-QA



