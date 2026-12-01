# Nodo de telemetría seguro — Integración de CoAP, API REST y AWS IoT Core

Proyecto académico de la materia de Internet de las Cosas de Ingeniería en Tecnologías de la Información y Comunicaciones del Instituto Tecnológico Superior del Occidente del Estado de Hidalgo (ITSOEH).

**Estado del repositorio:** estructura inicial. La redacción técnica definitiva y los códigos originales de las tres prácticas se incorporarán posteriormente por el equipo. Este documento no acredita todavía implementaciones ni pruebas verificadas.

La documentación final distinguirá las implementaciones realizadas, las variables simuladas, las pruebas verificadas y las propuestas de mejora. Las evidencias visuales se concentrarán exclusivamente en el reporte técnico complementario de Word.

## Índice

1. [Introducción](#introduccion)
2. [Objetivos generales y específicos](#objetivos-generales-y-especificos)
3. [Arquitectura general del sistema](#arquitectura-general-del-sistema)
4. [Estructura de archivos](#estructura-de-archivos)
5. [Materiales y herramientas](#materiales-y-herramientas)
6. [Marco teórico](#marco-teorico)
7. [Fase 1: Telemetría ligera con CoAP](#fase-1-coap)
8. [Fase 2: API REST en el ESP32](#fase-2-api-rest)
9. [Fase 3: Telemetría segura en AWS IoT Core con mTLS](#fase-3-aws-iot-core)
10. [Integración y comparación de las tres fases](#integracion-y-comparacion)
11. [Procedimiento de pruebas y análisis de resultados](#pruebas-y-resultados)
12. [Solución de problemas frecuentes](#solucion-de-problemas)
13. [Preguntas de análisis](#preguntas-de-analisis)
14. [Trabajos de mejora](#trabajos-de-mejora)
15. [Conclusiones](#conclusiones)
16. [Integrantes del equipo](#integrantes-del-equipo)
17. [Referencias bibliográficas](#referencias-bibliograficas)

<a id="introduccion"></a>

## 1. Introducción

<!-- Pendiente: incorporar la introducción redactada por el equipo a partir de las prácticas originales. -->

<a id="objetivos-generales-y-especificos"></a>

## 2. Objetivos generales y específicos

### Objetivo general

<!-- Pendiente de redacción por el equipo. -->

### Objetivos específicos

<!-- Pendiente de redacción por el equipo. -->

<a id="arquitectura-general-del-sistema"></a>

## 3. Arquitectura general del sistema

<!-- Pendiente: describir la arquitectura real y añadir los diagramas necesarios en bloques Mermaid. -->

<a id="estructura-de-archivos"></a>

## 4. Estructura de archivos

```text
Nodo-Telemetria-Seguro-ESP32/
├── README.md
├── .gitignore
├── 01-CoAP/
│   ├── firmware/
│   │   └── .gitkeep
│   └── cliente/
│       └── .gitkeep
├── 02-API-REST/
│   ├── firmware/
│   │   └── .gitkeep
│   ├── cliente/
│   │   └── .gitkeep
│   └── retos-integrados/
│       └── .gitkeep
├── 03-AWS-IoT-Core/
│   ├── firmware/
│   │   └── .gitkeep
│   ├── cliente/
│   │   └── .gitkeep
│   └── configuracion/
│       └── .gitkeep
└── documentacion/
    └── .gitkeep
```

Los archivos `.gitkeep` conservan las carpetas vacías hasta incorporar los archivos originales. Los directorios de firmware, clientes, retos y configuración están pendientes de contenido.

<a id="materiales-y-herramientas"></a>

## 5. Materiales y herramientas

<!-- Pendiente: registrar materiales, herramientas y versiones realmente utilizados; distinguir hardware físico y recursos simulados. -->

<a id="marco-teorico"></a>

## 6. Marco teórico

<!-- Pendiente: incorporar la redacción original del equipo con citas vinculadas a las referencias en formato IEEE. -->

<a id="fase-1-coap"></a>

## 7. Fase 1: Telemetría ligera con CoAP

### Descripción de la implementación

<!-- Pendiente: documentar lo implementado y distinguir las variables simuladas y las adaptaciones de hardware. -->

### Configuración del entorno

<!-- Pendiente: incluir versiones, dependencias y comandos de instalación verificados, sin credenciales. -->

### Esquema de funcionamiento

<!-- Pendiente: incorporar la explicación del equipo y, cuando corresponda, un diagrama Mermaid. -->

### Código explicado por secciones

<!-- Pendiente: enlazar los códigos originales e incluir fragmentos explicados, sin secretos. -->

### Procedimiento de pruebas

<!-- Pendiente: documentar pasos reproducibles, comandos, respuestas del protocolo y resultados verificables. Las capturas estarán en el reporte de Word. -->

### Desarrollo de los retos

<!-- Pendiente: describir los retos efectivamente realizados por el equipo. -->

### Problemas encontrados y soluciones

<!-- Pendiente: registrar los problemas observados y las soluciones comprobadas. -->

### Resultados obtenidos

<!-- Pendiente: incorporar únicamente resultados respaldados por pruebas y separar observaciones de conjeturas. -->

<a id="fase-2-api-rest"></a>

## 8. Fase 2: API REST en el ESP32

### Descripción de la implementación

<!-- Pendiente: documentar lo implementado y distinguir el nodo físico, los nodos virtuales y las variables simuladas. -->

### Configuración del entorno

<!-- Pendiente: incluir versiones, dependencias y comandos de instalación verificados, sin credenciales. -->

### Esquema de funcionamiento

<!-- Pendiente: incorporar la explicación del equipo y, cuando corresponda, un diagrama Mermaid. -->

### Código explicado por secciones

<!-- Pendiente: enlazar los códigos originales e incluir fragmentos explicados, sin secretos. -->

### Procedimiento de pruebas

<!-- Pendiente: documentar pasos reproducibles, comandos, respuestas HTTP y resultados verificables. Las capturas estarán en el reporte de Word. -->

### Desarrollo de los retos

<!-- Pendiente: documentar los retos integrados y su estado real de implementación y verificación. -->

### Problemas encontrados y soluciones

<!-- Pendiente: registrar los problemas observados y las soluciones comprobadas. -->

### Resultados obtenidos

<!-- Pendiente: incorporar únicamente resultados respaldados por pruebas y separar observaciones de conjeturas. -->

<a id="fase-3-aws-iot-core"></a>

## 9. Fase 3: Telemetría segura en AWS IoT Core con mTLS

### Descripción de la implementación

<!-- Pendiente: documentar lo implementado y distinguir el hardware utilizado y las variables simuladas. -->

### Configuración del entorno

<!-- Pendiente: describir la configuración real y sus comandos reproducibles sin publicar contraseñas, tokens, credenciales de AWS, claves privadas ni certificados particulares del dispositivo. -->

### Esquema de funcionamiento

<!-- Pendiente: incorporar la explicación del equipo y, cuando corresponda, un diagrama Mermaid. -->

### Código explicado por secciones

<!-- Pendiente: enlazar los códigos originales e incluir fragmentos explicados, sin secretos. -->

### Procedimiento de pruebas

<!-- Pendiente: documentar pasos reproducibles, comandos, mensajes MQTT y resultados verificables. Las capturas estarán en el reporte de Word. -->

### Desarrollo de los retos

<!-- Pendiente: describir los retos efectivamente realizados por el equipo. -->

### Problemas encontrados y soluciones

<!-- Pendiente: registrar los problemas observados y las soluciones comprobadas. -->

### Resultados obtenidos

<!-- Pendiente: incorporar únicamente resultados respaldados por pruebas y separar observaciones de conjeturas. -->

<a id="integracion-y-comparacion"></a>

## 10. Integración y comparación de las tres fases

<!-- Pendiente: incorporar el análisis del equipo y tablas comparativas sustentadas en las prácticas. -->

<a id="pruebas-y-resultados"></a>

## 11. Procedimiento de pruebas y análisis de resultados

<!-- Pendiente: reunir los procedimientos, comandos, respuestas de los protocolos y resultados verificables. Identificar las pruebas realizadas en hardware físico y las simulaciones. -->

**Reporte técnico complementario (Word):** pendiente de incorporar su enlace o referencia.

Las capturas de pantalla y las demás evidencias visuales se concentrarán exclusivamente en dicho reporte. Este repositorio no incluye carpetas de imágenes ni de capturas.

<a id="solucion-de-problemas"></a>

## 12. Solución de problemas frecuentes

<!-- Pendiente: incorporar problemas y soluciones basados en la experiencia real del equipo. -->

<a id="preguntas-de-analisis"></a>

## 13. Preguntas de análisis

<!-- Pendiente: incorporar las preguntas, explicaciones y conjeturas propias del equipo. -->

<a id="trabajos-de-mejora"></a>

## 14. Trabajos de mejora

<!-- Pendiente: proponer mejoras y distinguirlas expresamente de las implementaciones y pruebas ya realizadas. -->

<a id="conclusiones"></a>

## 15. Conclusiones

<!-- Pendiente: redactar las conclusiones del equipo a partir de los resultados comprobados. -->

<a id="integrantes-del-equipo"></a>

## 16. Integrantes del equipo

<!-- Pendiente: incorporar los nombres de los integrantes y sus contribuciones. -->

<a id="referencias-bibliograficas"></a>

## 17. Referencias bibliográficas

<!-- Pendiente: añadir únicamente fuentes consultadas, numeradas por orden de aparición en formato IEEE ([1], [2], ...), con sus datos bibliográficos y enlaces o DOI cuando corresponda. -->
