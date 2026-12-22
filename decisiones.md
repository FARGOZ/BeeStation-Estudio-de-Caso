# Decisiones técnicas

[Inicio del caso](README.md) · [Arquitectura](arquitectura/README.md)

## Capturar primero e importar después

La microSD desacopla la visita de campo de la disponibilidad de red. El firmware escribe un lote en formato JSON y el aplicativo admite recuperarlo desde un navegador compatible con Web Serial o desde un lector de tarjetas.

## Conservar la identidad de cada evento

El importador identifica una lectura por el identificador incluido en el contenido. Al reintentar o cambiar el nombre del archivo, el servidor compara ese identificador con lo que ya está registrado. Un valor distinto para un evento existente se trata como un conflicto.

## Confirmar el guardado antes de avanzar la cola

En la ruta USB, el navegador espera el resultado del guardado en base de datos antes de enviar la confirmación al ESP32. La confirmación permite al firmware avanzar la secuencia pendiente de exportación.

## Distinguir la fecha de captura de la fecha de importación

Cuando el nodo no dispone de una hora válida, el aplicativo puede conservar la muestra con una marca de revisión. En el historial puede aparecer el momento en que se importó. Para el análisis temporal se requiere una fecha de captura utilizable o una fecha explícitamente simulada en una prueba.

## Respetar la unidad de cada magnitud

Las gráficas usan los intervalos temporales de las propias lecturas. En acústica, una medición de amplitud en Vpp conserva su unidad. El estudio presenta esa amplitud y deja la medición de frecuencias y el diagnóstico biológico para otra validación.

[Pruebas e investigación](validacion.md)
