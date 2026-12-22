# Arquitectura de BeeStation V2

Los diagramas siguen el firmware del ESP32, la importación disponible en V2 y la consulta de datos en el panel.

[Inicio del caso](../README.md) · [Pantallazos](../galeria/README.md)

## Contexto

Un nodo instalado en la colmena conserva muestras en campo. El aplicativo consulta los datos después de que un usuario importa las lecturas y las asocia a una colmena.

![Contexto de la captura en campo, importación y consulta en BeeStation.](contexto.svg)

## Nodo de captura

El firmware lee BME280, HX711, MAX4466 y BH1750 cuando están disponibles. Las muestras se guardan como archivos JSON en la microSD del ESP32.

![Sensores del nodo, ESP32 y almacenamiento local en la microSD.](nodo.svg)

## Rutas de importación

Por USB, el navegador solicita un lote al ESP32. Por archivos, el usuario selecciona los JSON de la tarjeta y revisa su contenido antes de guardar. Las dos rutas comparten la validación en PHP.

![Comparación de las rutas USB y microSD de BeeStation V2.](importacion.svg)

## Confirmación por USB

El navegador confirma al nodo el resultado del lote después de que el servidor guarda los eventos. El firmware usa esa confirmación para avanzar su cola local.

![Secuencia de entrega, guardado y confirmación de un lote USB.](secuencia-usb.svg)

## Modelo de datos

El apiario agrupa colmenas, cada colmena tiene sus sensores y cada sensor acumula lecturas. El registro de importación enlaza un evento con su lectura para identificar reintentos y conservar su procedencia.

![Relaciones entre el apiario, la colmena, el sensor, la lectura y la importación.](datos.svg)

## Calidad de la lectura

El historial puede conservar una muestra sin hora de captura verificada. Las gráficas temporales requieren una fecha utilizable y una lectura válida para la magnitud representada.

![Criterios que determinan si una lectura va a la serie temporal o queda para revisión.](calidad.svg)

## Entorno de prueba

La demostración combina vistas PHP de V2 con datos sintéticos en MariaDB. La pantalla de revisión de microSD usa un archivo de prueba y una respuesta simulada.

![Alcance de la demostración con interfaz, datos y respuesta de prueba.](validacion.svg)

[Decisiones técnicas](../decisiones.md) · [Pruebas e investigación](../validacion.md)
