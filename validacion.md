# Pruebas e investigación

[Inicio del caso](README.md) · [Pantallazos](galeria/README.md)

## Escenario de demostración

Las capturas se prepararon en una copia local de V2. El esquema de MariaDB se recreó en una instancia aislada y las vistas se renderizaron con tablas temporales y lecturas sintéticas. Durante las capturas se usó una colmena de prueba y las fechas aparecen como simuladas en las vistas que las identifican.

| Evidencia | Qué permite revisar |
| --- | --- |
| Panel y gráficas | Lecturas sintéticas, unidad, series temporales y selección de colmena. |
| Dispositivos y sensores | Estado del nodo desconectado e inventario de la colmena de prueba. |
| Revisión de la microSD | Selección de un JSON sintético, destino de la importación y aviso de muestras sin hora de captura. Esta vista usa una respuesta local simulada. |
| Importación en las pruebas de V2 | Cobertura de reintentos, duplicados y tratamiento de eventos sin reloj. |

En la copia local se ejecutaron las pruebas de importación con tablas temporales. Verificaron la detección de duplicados, la conservación de muestras sin reloj, el registro transaccional y la asociación a la colmena seleccionada. Las pruebas de microclima y acústica comprobaron filtros, unidades y registros en revisión.

## Pregunta de investigación aplicada

¿Cuántas muestras de una visita sin cobertura se pueden recuperar y analizar después? Una validación de campo puede comparar la cantidad capturada por el nodo, la cantidad importada sin duplicados y la proporción que conserva una fecha utilizable. Las capturas de este estudio corresponden al escenario sintético. La operación con un ESP32, una microSD física y un reloj instalado queda pendiente de comprobar en campo.
