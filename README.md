# 2627-SI-Castillo-Jaime

## Proyecto académico

Repositorio destinado a documentar y desarrollar la **Guía de Prácticas #01** de la asignatura **Seguridad Informática** (código **UEA-L-UFPTI-015**), correspondiente a la Unidad N.º 4: Seguridad en Redes LAN e Inalámbricas.

**Estado actual:** análisis de los requerimientos realizado. La práctica todavía no ha sido ejecutada y la organización real o ficticia sobre la cual se trabajará aún no ha sido definida.

## Documentación analizada

La fuente principal revisada es la guía institucional:

- **Título:** _Guía de Prácticas #01: Diseño, análisis y evaluación de un esquema integral de seguridad informática para sistemas web, bases de datos y redes LAN e inalámbricas en un entorno organizacional controlado._
- **Tipo:** Prácticas experimentales de escritorio.
- **Duración:** 32 horas.
- **Periodo de desarrollo:** semanas 1 a 15.
- **Entrega final:** semana 16, mediante informe y video/exposición en Moodle.

## Objetivo de la práctica

Diseñar y evaluar una propuesta integral de seguridad informática para una organización, integrando:

- Seguridad de sistemas web.
- Seguridad de bases de datos.
- Seguridad de redes LAN e inalámbricas.
- Gestión de activos y riesgos.
- Monitoreo, trazabilidad y respuesta ante incidentes.
- Uso de herramientas técnicas en entornos propios, simulados o autorizados.

## Organización pendiente

Antes de comenzar la ejecución deben definirse los datos básicos del entorno seleccionado. Puede utilizarse una empresa ficticia o realista, por ejemplo una institución educativa, clínica, entidad pública, cooperativa, tienda, oficina administrativa o pequeña empresa tecnológica.

La definición deberá incluir:

- Nombre de la organización.
- Actividad principal.
- Aproximadamente cuántos usuarios atiende o emplea.
- Áreas o departamentos.
- Servicios, sistemas y aplicaciones principales.
- Conectividad interna y externa.
- Necesidades de confidencialidad, integridad y disponibilidad.
- Límites del entorno académico y controles disponibles.

No se realizará ninguna intervención sobre sistemas reales no autorizados.

## Actividades que contempla la guía

### 1. Caracterización y activos

Describir el entorno organizacional e identificar activos como equipos, servidores, bases de datos, aplicaciones web, sistemas de autenticación, información sensible, redes, dispositivos móviles y servicios de nube. Los activos deberán clasificarse según confidencialidad, integridad y disponibilidad, y representarse en un diagrama general.

### 2. Fundamentos, modelos y estándares

Aplicar conceptos fundamentales de seguridad y relacionarlos con marcos como ISO/IEC 27001, ISO/IEC 27002 y el Marco de Ciberseguridad del NIST. También se deben considerar políticas internas, buenas prácticas de gestión de riesgos y controles físicos y lógicos.

### 3. Amenazas y gestión del riesgo

Identificar amenazas internas y externas y perfiles de atacantes. Elaborar una matriz con activo, amenaza, vulnerabilidad, probabilidad, impacto, nivel de riesgo y tratamiento recomendado. Los riesgos deben priorizarse y justificarse como preventivos, correctivos o de monitoreo.

### 4. Seguridad web

Definir una aplicación representativa del escenario, describir su arquitectura y analizar su superficie de ataque. El análisis debe considerar autenticación, sesiones, roles, API, formularios, archivos, cookies y base de datos, con referencias a buenas prácticas de OWASP.

Las pruebas técnicas deben realizarse únicamente en laboratorios propios o autorizados, como OWASP Juice Shop, DVWA o entornos equivalentes. Las revisiones podrán apoyarse en OWASP ZAP, Burp Suite Community, herramientas del navegador o listas de verificación manuales.

Controles esperados:

- Validación de entradas.
- Consultas preparadas.
- Autenticación y autorización robustas.
- Gestión segura de sesiones y cookies.
- HTTPS.
- Control de roles y permisos.
- Manejo seguro de errores.
- Registro y monitoreo.
- Protección de API.

### 5. Seguridad en bases de datos

Definir una base de datos acorde con la organización y clasificar sus activos, amenazas y riesgos. Diseñar roles con el principio de mínimo privilegio y describir usuarios administradores, operativos y de consulta.

Controles esperados:

- Contraseñas seguras.
- Privilegios mínimos y revocación.
- Auditoría y registro de accesos.
- Prevención de inyección SQL.
- Copias de seguridad y restauración.
- Cifrado de datos sensibles.
- Integridad de registros.
- Recuperación ante fallos.
- Hardening y separación de ambientes.

### 6. Seguridad LAN e inalámbrica

Diseñar o simular una red que incluya, según el alcance, router, switch, equipos finales, servidor, punto de acceso, VLAN, firewall y conexión a Internet simulada.

Los controles deben abordar segmentación, listas de acceso, seguridad de puertos, contraseñas robustas, desactivación de servicios innecesarios, registro de eventos, monitoreo y hardening. Para la red inalámbrica se deben considerar SSID, autenticación, WPA2 o WPA3, red de invitados, cobertura, firmware y desactivación de opciones inseguras como WPS.

Herramientas sugeridas: Cisco Packet Tracer, GNS3, EVE-NG, Draw.io o equivalentes.

### 7. Análisis de tráfico y evidencias

Observar tráfico propio, simulado o autorizado con Wireshark u herramientas equivalentes. Como mínimo, analizar ARP, ICMP, DNS, HTTP, HTTPS/TLS, DHCP y tráfico generado por pruebas internas.

Cada evidencia debe explicar origen, destino, protocolo, puerto, posible riesgo y recomendación de seguridad. También pueden utilizarse Wazuh, registros del servidor web, sistemas operativos o auditoría de bases de datos.

### 8. Propuesta integral

Integrar los resultados en una propuesta final que incluya:

- Inventario básico de activos.
- Matriz de riesgos.
- Controles físicos y lógicos.
- Seguridad web y de base de datos.
- Seguridad LAN e inalámbrica.
- Políticas básicas.
- Monitoreo y registro de eventos.
- Respaldos y recuperación.
- Respuesta ante incidentes.
- Diagrama final de la arquitectura segura.

La justificación deberá demostrar cómo los controles favorecen confidencialidad, integridad, disponibilidad, trazabilidad y continuidad.

### 9. Presentación final

Preparar una exposición o video de 10 a 15 minutos y un informe con el formato de la UEA. Ambos productos deben presentar el escenario, activos, riesgos, análisis web y de bases de datos, diseño LAN e inalámbrico, evidencias técnicas, propuesta integral y conclusiones.

## Entregables esperados

- Informe de práctica en el formato institucional.
- Diagrama inicial del entorno.
- Inventario y clasificación de activos.
- Matriz activo–amenaza–vulnerabilidad–impacto–control.
- Matriz básica de riesgos priorizada.
- Arquitectura web y análisis OWASP.
- Esquema de control de acceso y protección de base de datos.
- Topología LAN e inalámbrica segura.
- Capturas y análisis de tráfico.
- Diagrama final de controles.
- Políticas básicas y plan de respuesta ante incidentes.
- Video o exposición de 10 a 15 minutos.
- Anexos con diagramas, matrices, capturas y enlaces.

## Estructura prevista

La ubicación final de los documentos y evidencias aún no ha sido creada. Como preparación futura, se considera organizar el contenido en una carpeta principal del proyecto con subcarpetas para guía, informe, diagramas, matrices, evidencias, configuraciones y video.

Ejemplo:

```text
docs/
  guia/
  informe/
  diagramas/
  matrices/
  evidencias/
  simulaciones/
  video/
```

La creación de estas carpetas y la organización de los archivos se realizará posteriormente, cuando se comience la ejecución.

## Criterios de trabajo

- Bibliografía con fuentes de publicación no mayores a cinco años, salvo excepciones justificadas.
- Referencias en formato APA 7.ª edición.
- Trabajo individual o grupal de máximo 3 personas.
- Procedimientos claramente explicados y resultados reproducibles.
- Capturas legibles y técnicas.
- Principios éticos, académicos y legales.
- Todas las pruebas limitadas a entornos controlados y autorizados.

## Plan de entregas

El proyecto se organizará mediante cuatro entregas parciales e incrementales. Los resultados de una etapa servirán como base para las siguientes:

1. [Entrega 1: fundamentos y riesgos](entrega-01-fundamentos-y-riesgos/README.md)
2. [Entrega 2: gestión del riesgo y seguridad web](entrega-02-seguridad-web/README.md)
3. [Entrega 3: seguridad de bases de datos y redes](entrega-03-bases-datos-redes/README.md)
4. [Entrega 4: redes y propuesta final](entrega-04-redes-y-propuesta-final/README.md)

Cada entrega contiene carpetas para el documento, las evidencias, el guion del video y la presentación.