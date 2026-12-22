<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/portada-oscuro.png">
  <img src="assets/portada-claro.png" width="100%" alt="BeeStation · Monitoreo apícola con IoT. Ilustración de una colmena con un nodo de captura.">
</picture>

<h1 align="center">¿Cómo consultar una colmena si el apiario está fuera de cobertura?</h1>

<p align="center">BeeStation V2 registra mediciones de una colmena con un nodo ESP32. El dispositivo conserva las muestras en una microSD para que el equipo las importe al aplicativo y las consulte por colmena y período.</p>

<p align="center"><a href="galeria/README.md">7 pantallazos</a> &nbsp; · &nbsp; <a href="arquitectura/README.md">7 diagramas</a> &nbsp; · &nbsp; <a href="decisiones.md">Decisiones técnicas</a> &nbsp; · &nbsp; <a href="validacion.md">Pruebas e investigación</a></p>

## Equipo del proyecto

| Integrante | Rol |
| --- | --- |
| Andres Jeronimo Parra Bastidas | Desarrollador |
| Samuel Montoya Suarez | Desarrollador |
| Diego Noriega Vega | Desarrollador |
| Santiago Villegas Escobar | Desarrollador |
| Edwin Segundo Camacho Navarro | Investigador |
| Adolfo Jose Aguas Guerra | Asesor técnico |
| [Farley Giovanni González Londoño](https://github.com/FARGOZ) | Desarrollador |

## Una visita al apiario

El nodo reúne temperatura, humedad, presión, peso, iluminación y amplitud acústica según los sensores disponibles. Cada muestra queda en la memoria local con un identificador que se conserva durante la importación.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/boceto-oscuro.png">
  <img src="assets/boceto-claro.png" width="100%" alt="Flujo de campo de BeeStation. Captura en la colmena, almacenamiento en microSD y consulta por colmena.">
</picture>

Al regresar, el equipo puede conectar el ESP32 por USB o cargar los archivos JSON desde un lector de microSD. Para importar archivos, BeeStation solicita revisar el lote y confirmar la colmena destino.

![Revisión de un archivo de prueba de la microSD en el aplicativo BeeStation.](galeria/importacion.png)

## Del lote a las gráficas

El backend conserva el valor, la unidad y la procedencia de cada lectura. Los identificadores permiten reconocer un evento que ya se importó. Si la fecha de captura está sin verificar, la lectura puede quedar en el historial para revisión sin ocupar un lugar en la serie temporal.

![Panel original de BeeStation V2 con la colmena y las lecturas sintéticas del estudio.](galeria/resumen.png)

*La demostración utiliza datos de prueba. La revisión de archivos reproduce la interfaz original con una respuesta local simulada.*

## Implementación

El nodo usa **ESP32 y firmware Arduino**. El aplicativo emplea **PHP, JavaScript, Chart.js y MySQL o MariaDB**. La ruta por USB utiliza **Web Serial** y la importación desde microSD utiliza los archivos JSON que escribe el firmware.

![Arquitectura general de BeeStation V2, desde la colmena hasta el panel web.](arquitectura/contexto.svg)

[Recorrer los pantallazos](galeria/README.md) · [Explorar la arquitectura](arquitectura/README.md) · [Consultar la validación](validacion.md)

---

<p align="center">
  <a href="https://github.com/FARGOZ"><img src="assets/fargoz.jpg" width="72" height="72" alt="Firma de FARGOZ"></a>
</p>
<p align="center">
  <strong>Farley Giovanni González Londoño</strong><br>
  Portafolio profesional · Ingeniería de sistemas y diseño gráfico · Colombia<br>
  <a href="https://github.com/FARGOZ">GitHub</a> &nbsp; · &nbsp; <a href="https://www.linkedin.com/in/fargoz/">LinkedIn</a> &nbsp; · &nbsp; <a href="https://www.behance.net/FARGOZ">Behance</a>
</p>
