# Pantallazos de BeeStation V2

Capturas de las vistas originales del aplicativo en una demostración local. La colmena, el apiario y las lecturas pertenecen al escenario de prueba.

[Inicio del caso](../README.md) · [Arquitectura](../arquitectura/README.md)

## Resumen de la colmena

El panel reúne las mediciones recientes y permite seleccionar el período de consulta. La interfaz identifica las fechas simuladas.

![Panel de monitoreo de BeeStation con la colmena de prueba.](resumen.png)

## Dispositivos y nodos

Esta vista reúne la conexión USB del nodo y la importación de archivos. En el escenario mostrado, el ESP32 figura desconectado.

![Vista de dispositivos de BeeStation V2 en un escenario sin ESP32 conectado.](dispositivos.png)

## Revisión de la microSD

Se seleccionó un archivo JSON sintético con tres lecturas sin hora de captura. La aplicación muestra la colmena destino y pide una confirmación explícita. La respuesta de revisión se simuló y el lote quedó en vista previa.

![Vista previa de una importación de la microSD que espera la confirmación de la colmena.](importacion.png)

## Microclima

La vista permite examinar las series de temperatura y humedad de una colmena. El escenario usa lecturas sintéticas con marcas de tiempo identificadas como simuladas.

![Gráficas de temperatura y humedad de la colmena de prueba.](microclima.png)

## Peso

La gráfica conserva los intervalos entre mediciones. El eje temporal muestra cuándo se tomó cada lectura del escenario.

![Curva de peso de BeeStation V2 con lecturas de prueba en kilogramos.](peso.png)

## Acústica

El panel muestra amplitud del sonido en voltios pico a pico (Vpp), la unidad guardada en las lecturas de prueba.

![Pantalla acústica de BeeStation con una gráfica de amplitud en Vpp.](acustica.png)

## Sensores

El inventario muestra los sensores asociados a la colmena y sus últimas lecturas registradas.

![Inventario de sensores de la colmena de prueba en BeeStation V2.](sensores.png)

[Inicio del caso](../README.md) · [Pruebas e investigación](../validacion.md)
