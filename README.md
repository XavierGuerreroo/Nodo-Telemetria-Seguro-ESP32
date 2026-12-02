# Nodo de telemetría seguro — Integración de CoAP, API REST y AWS IoT Core

**Instituto Tecnológico Superior del Occidente del Estado de Hidalgo (ITSOEH)**  
Ingeniería en Tecnologías de la Información y Comunicaciones · Internet de las Cosas · Unidad 4

Proyecto académico de integración de tres mecanismos de comunicación para un nodo ESP32-C6: telemetría ligera en red local, servicios web REST y comunicación segura con la nube mediante MQTT y autenticación mutua TLS.

**Repositorio:** [Nodo-Telemetria-Seguro-ESP32](https://github.com/XavierGuerreroo/Nodo-Telemetria-Seguro-ESP32)

> **Alcance:** las tres fases corresponden a implementaciones sucesivas del nodo, no a tres servicios necesariamente ejecutados al mismo tiempo. Ante la falta de sensores ambientales externos se utilizaron valores simulados, un pulsador y un LED físico, así como variables internas del ESP32. En esta documentación se distingue entre pruebas realizadas, adaptaciones funcionales y procedimientos de ampliación. Las evidencias visuales se concentran en el reporte técnico de Word entregado junto con la práctica; aquí se describen las pruebas, comandos y criterios de validación.

## Índice

1. [Introducción](#1-introducción)
2. [Objetivos](#2-objetivos)
3. [Arquitectura general](#3-arquitectura-general)
4. [Estructura de archivos](#4-estructura-de-archivos)
5. [Materiales y herramientas](#5-materiales-y-herramientas)
6. [Marco teórico](#6-marco-teórico)
7. [Fase 1: CoAP](#7-fase-1-telemetría-ligera-con-coap)
8. [Fase 2: API REST](#8-fase-2-api-rest-en-el-esp32)
9. [Fase 3: AWS IoT Core](#9-fase-3-telemetría-segura-en-aws-iot-core-con-mtls)
10. [Integración y comparación](#10-integración-y-comparación)
11. [Procedimiento de pruebas y análisis de resultados](#11-procedimiento-de-pruebas-y-análisis-de-resultados)
12. [Solución de problemas frecuentes](#12-solución-de-problemas-frecuentes)
13. [Preguntas de análisis](#13-preguntas-de-análisis)
14. [Trabajos de mejora](#14-trabajos-de-mejora)
15. [Conclusiones](#15-conclusiones)
16. [Integrantes](#16-integrantes-del-equipo)
17. [Referencias](#17-referencias-bibliográficas)

## 1. Introducción

Un nodo IoT necesita adquirir información de su entorno, compartirla con otras aplicaciones y ejecutar acciones a partir de instrucciones externas. Sin embargo, el mecanismo de comunicación más conveniente depende de los recursos del microcontrolador, las condiciones de la red y el nivel de seguridad requerido. No basta con que una lectura llegue a su destino: también importa quién puede consultar el dispositivo, quién está autorizado a modificar su estado y qué ocurre cuando se pierde la conexión.

En este proyecto utilizamos un ESP32-C6 como plataforma común para estudiar tres alternativas. Primero implementamos un servidor CoAP para intercambiar mensajes compactos dentro de una red Wi-Fi. Después desarrollamos una API REST alojada en el dispositivo, con respuestas JSON y control de un LED. Finalmente conectamos el microcontrolador a AWS IoT Core mediante MQTT sobre TLS, con certificados digitales y políticas de autorización.

El escenario de aplicación representa un módulo de supervisión y actuación remota. El LED funciona como indicador o actuador de prueba y el pulsador permite generar eventos físicos. Cuando no se dispone de sensores ambientales, la simulación permite mantener la estructura de la comunicación y comprobar la lógica sin atribuir al nodo mediciones que no realizó.

## 2. Objetivos

### Objetivo general

Integrar y comparar tres mecanismos de comunicación IoT utilizando un ESP32-C6, desde la telemetría local de bajo costo hasta una conexión autenticada y cifrada con un servicio en la nube.

### Objetivos específicos

- Implementar recursos CoAP y analizar sus peticiones y respuestas sobre UDP.
- Exponer la información del nodo mediante una API HTTP con datos JSON.
- Controlar una salida física y registrar eventos generados por un pulsador.
- Evaluar alarmas con histéresis, monitoreo de varios nodos y recuperación de registros pendientes.
- Configurar AWS IoT Core con certificados X.509 y permisos de mínimos privilegios.
- Comparar los protocolos y reconocer las limitaciones de seguridad de las primeras dos fases.

## 3. Arquitectura general

```mermaid
flowchart TD
    A[ESP32-C6] --> B[Capa de adquisición y actuación]
    B --> C[Variables simuladas o internas]
    B --> D[Botón y LED según fase]
    B --> E[Fase 1: CoAP]
    B --> F[Fase 2: API REST]
    B --> G[Fase 3: MQTT con mTLS]
    E <-->|UDP 5683| H[Cliente Python]
    F <-->|HTTP TCP 80| I[Navegador y cliente Python]
    I --> J[Tablero local y nodos virtuales]
    G <-->|TLS TCP 8883| K[AWS IoT Core]
    K <--> L[Cliente MQTT de prueba]
```

La adquisición, el estado del nodo y el control del actuador constituyen la capa común. En cada laboratorio cambia la interfaz de comunicación. CoAP y REST funcionan como servidores locales; en AWS, el ESP32 establece una conexión saliente con el broker y actúa como cliente MQTT. El tablero local de la fase 2 no depende de AWS.

## 4. Estructura de archivos

```text
Nodo-Telemetria-Seguro-ESP32/
├── README.md
├── .gitignore
├── 01-CoAP/
│   ├── firmware/
│   └── cliente/
├── 02-API-REST/
│   ├── firmware/
│   ├── cliente/
│   └── retos-integrados/
├── 03-AWS-IoT-Core/
│   ├── firmware/
│   ├── cliente/
│   └── configuracion/
└── documentacion/
```

| Ubicación | Contenido previsto de los archivos originales |
|---|---|
| [01-CoAP/firmware](01-CoAP/firmware/) | `Servidor_CoAP_ESP32.ino` |
| [01-CoAP/cliente](01-CoAP/cliente/) | `cliente_coap.py` |
| [02-API-REST/firmware](02-API-REST/firmware/) | `API_REST_Boton_ESP32C6.ino` y variantes originales |
| [02-API-REST/cliente](02-API-REST/cliente/) | `cliente_api.py` |
| [02-API-REST/retos-integrados](02-API-REST/retos-integrados/) | Proyecto `Retos_Integrados`, `INICIAR.bat`, configuración, tablero y lógica de nodos |
| [03-AWS-IoT-Core/firmware](03-AWS-IoT-Core/firmware/) | `ESP32_AWS_IoT.ino` |
| [03-AWS-IoT-Core/cliente](03-AWS-IoT-Core/cliente/) | Cliente Python y `panel_aws.py`, según archivos originales disponibles |
| [03-AWS-IoT-Core/configuracion](03-AWS-IoT-Core/configuracion/) | Política IoT anonimizada e instrucciones para crear credenciales locales |
| [documentacion](documentacion/) | Documentación complementaria sin capturas de pantalla |

Los nombres anteriores identifican los archivos de trabajo recuperados o sus ubicaciones previstas. La reproducción completa requiere incorporar los códigos originales a estas carpetas. Los fragmentos de este README son ejemplos de la lógica o de configuración, no una sustitución de esos programas.

## 5. Materiales y herramientas

| Elemento | Uso |
|---|---|
| ESP32-C6 | Nodo de comunicación, adquisición y actuación |
| LED y resistencia de 220–330 Ω | Actuador digital de prueba |
| Pulsador de cuatro patas | Entrada física en REST |
| Protoboard y cables | Montaje del circuito |
| Computadora con Windows | Configuración, clientes y monitoreo |
| Arduino IDE 1.8.19 y soporte Arduino-ESP32 | Programación del microcontrolador |
| Wi-Fi de 2.4 GHz | Comunicación local y acceso a internet |
| Python y aiocoap | Cliente CoAP |
| Python y cliente HTTP | Consumo de la API y tablero |
| ArduinoJson 7 | Manejo de datos JSON en la fase REST |
| Wireshark | Análisis de paquetes |
| AWS IoT Core | Registro, autenticación y broker MQTT |
| SQLite y CSV | Almacenamiento local de pruebas de recuperación |

Los sensores ambientales DHT11/DHT22 no se consideran componentes utilizados físicamente en las pruebas recuperadas. Para incorporarlos se requiere el sensor correspondiente, su biblioteca y un montaje compatible con 3.3 V.

### Configuración general del entorno

1. Instalar Arduino IDE y el paquete de placas ESP32 siguiendo la documentación de Espressif [9].
2. Seleccionar `ESP32C6 Dev Module` y el puerto COM correcto.
3. Instalar las bibliotecas exigidas por cada sketch. Revisar sus directivas `#include` antes de compilar.
4. Instalar Python y, desde PowerShell, crear un entorno virtual para cada cliente si es necesario.
5. Conectar el ESP32 y la computadora a una red Wi-Fi compatible. No publicar contraseñas ni archivos de credenciales.

Ejemplo de preparación de Python para los clientes locales:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -m pip install aiocoap requests
```

Los clientes AWS pueden requerir dependencias adicionales; deben instalarse las que indique el archivo original, no asumir que todos utilizan el mismo SDK.

## 6. Marco teórico

**CoAP (Constrained Application Protocol).** Protocolo orientado a recursos para dispositivos con restricciones de memoria, procesamiento o energía. En su transporte UDP utiliza una cabecera base de cuatro bytes y permite solicitudes confirmables y no confirmables [1]. La extensión Observe permite recibir notificaciones de un recurso sin realizar continuamente un GET nuevo [2].

**API REST y HTTP.** REST propone una interfaz basada en recursos identificados mediante URI. HTTP proporciona métodos y códigos de estado para expresar la operación y su resultado [3]. En nuestra implementación se utiliza JSON para facilitar la interpretación desde aplicaciones web y scripts.

**MQTT.** Protocolo de publicación y suscripción en el que un broker distribuye mensajes según topics. El productor no necesita conocer directamente a los consumidores. AWS IoT Core admite MQTT sobre TLS con autenticación mediante certificados [5], [6], [10].

**Criptografía y mTLS.** TLS cifra la comunicación y protege su integridad. En la autenticación mutua, además de verificar el certificado del servidor, este verifica el certificado del dispositivo y la prueba de posesión de su clave privada. La autorización se resuelve mediante una política asociada a la identidad [5], [6].

**Persistencia e histéresis.** La memoria no volátil conserva configuraciones después de un reinicio. En Arduino-ESP32 puede utilizarse Preferences, basada en NVS [4]. La histéresis utiliza límites de activación y desactivación distintos para evitar oscilaciones repetidas del actuador.

## 7. Fase 1: Telemetría ligera con CoAP

### 7.1. Configuración y procedimiento

1. Abrir el firmware `Servidor_CoAP_ESP32.ino` en Arduino IDE.
2. Instalar la biblioteca CoAP correspondiente al código original.
3. Configurar las credenciales Wi-Fi de forma local y cargar el firmware.
4. Consultar la IP en el monitor serial. En una sesión utilizamos `192.168.1.104`; esta dirección puede cambiar.
5. Ejecutar `cliente_coap.py` desde una computadora en la misma red, actualizando la IP en el archivo.

```powershell
cd 01-CoAP/cliente
py cliente_coap.py
```

Si aiocoap está instalado y disponible en el entorno, también se puede consultar el recurso con su cliente de línea de comandos:

```powershell
aiocoap-client coap://192.168.1.104:5683/sensor
```

### 7.2. Recursos y esquema de funcionamiento

| Recurso | Operación | Finalidad |
|---|---|---|
| `/sensor` | GET | Consultar la lectura de telemetría |
| `/led` | Escritura | Modificar el estado del actuador; revisar el método y payload exactos en el firmware original |
| Ruta inexistente | GET | Comprobar el tratamiento de recursos no encontrados |

```mermaid
sequenceDiagram
    participant C as Cliente CoAP
    participant E as ESP32-C6
    C->>E: GET /sensor (UDP 5683)
    E->>E: Obtener lectura
    E-->>C: 2.05 Content y payload
    C->>E: Solicitud de actuación /led
    E->>E: Validar y actualizar salida
    E-->>C: Respuesta CoAP
```

### 7.3. Código explicado por secciones

El firmware inicia Wi-Fi y UDP en `setup()`, registra los recursos disponibles y mantiene el procesamiento de datagramas en `loop()`. La función de `/sensor` prepara la lectura y genera la respuesta. La función de `/led` interpreta la orden antes de actualizar el estado del actuador.

Pseudocódigo de la organización:

```text
setup:
    conectar Wi-Fi
    registrar /sensor y /led
    iniciar servidor UDP en 5683
loop:
    procesar solicitudes CoAP
al consultar /sensor:
    adquirir o simular la lectura
    responder con el contenido
al escribir /led:
    validar el comando
    actualizar el actuador
    responder al cliente
```

### 7.4. Pruebas y análisis de paquetes

Seleccionamos la interfaz de red activa en Wireshark y utilizamos el filtro:

```text
ip.addr == 192.168.1.104 && udp.port == 5683
```

En una captura deben identificarse el tipo de mensaje (CON, NON o ACK), el código, el Message ID, el Token y el payload cuando exista. Una respuesta `2.05 Content` indica una consulta exitosa; `4.04 Not Found` identifica un recurso inexistente. Si el ACK incluye el contenido de la respuesta, se trata de una respuesta piggyback. El Token relaciona la respuesta con la solicitud y el Message ID permite identificar el intercambio de confirmación y detectar duplicados.

El método de observación utilizado para el análisis consistió en consultar el recurso y revisar los datagramas. Para implementar Observe formalmente [2], se registra un GET con la opción Observe=0 y se reciben notificaciones del servidor. No se conserva una confirmación de que esta extensión quedara habilitada en el firmware original.

### 7.5. Retos y adaptaciones

- **Actuación desde `/led`:** se contempló el recurso de control y el LED físico se validó en las siguientes fases. La actuación física específica por CoAP debe contrastarse con la evidencia disponible en el reporte.
- **Sensor real:** la adquisición ambiental se sustituyó por una temperatura simulada debido a la falta del sensor externo. El intercambio CoAP se mantiene funcional; la lectura ambiental física no queda acreditada con esta adaptación.

Nuestra conclusión de esta fase es que un protocolo ligero reduce la sobrecarga de comunicación, pero no proporciona por sí solo confidencialidad o autenticación en el montaje utilizado.

## 8. Fase 2: API REST en el ESP32

### 8.1. Montaje y configuración

| Componente | Conexión |
|---|---|
| LED | GPIO 2 → resistencia → LED → GND (montaje activo en alto) |
| Pulsador | GPIO 7 y GND, utilizando contactos eléctricamente independientes |
| Entrada del pulsador | `INPUT_PULLUP` |

Con `INPUT_PULLUP`, el GPIO permanece en HIGH cuando el pulsador no está presionado y pasa a LOW al cerrar el contacto hacia GND. No se requiere aplicar 5 V al GPIO. Desconectar la alimentación antes de modificar el circuito.

1. Abrir `API_REST_Boton_ESP32C6.ino` e instalar ArduinoJson 7 y las bibliotecas indicadas en el sketch.
2. Configurar Wi-Fi, cargar el código y consultar la IP del ESP32 en el monitor serial.
3. Probar el LED mediante el pulsador antes de realizar las consultas remotas.
4. Abrir la API en el navegador. En una sesión se utilizó `http://10.6.0.101/api`.
5. Actualizar la dirección del nodo en `cliente_api.py` y ejecutar las pruebas.

### 8.2. Endpoints

| Método | Ruta | Función |
|---|---|---|
| GET | `/api` | Información general |
| GET | `/api/estado` | Estado del dispositivo y del actuador |
| GET | `/api/sensores` | Telemetría JSON |
| GET | `/api/sensores/boton` | Información del pulsador en la versión inicial |
| GET | `/api/historial` | Historial de registros |
| POST | `/api/led` | Control de la salida digital |
| GET | `/api/eventos` | Eventos de la versión ampliada |
| GET / POST | `/api/umbrales` | Consulta o modificación de límites en los retos |

No todas las rutas pertenecen a la misma versión del firmware. Se debe utilizar el sketch correspondiente a la prueba. La versión ampliada contempla una clave de acceso `X-API-Key`; esta no reemplaza el cifrado HTTPS.

### 8.3. Código explicado por secciones

**Inicialización:** configura los GPIO, la conexión Wi-Fi y el servidor HTTP en el puerto 80.

**Adquisición:** lee el pulsador y actualiza los estados de telemetría; las magnitudes ambientales sin sensor se generan de forma simulada.

**Serialización:** construye las respuestas JSON, de forma que el cliente pueda interpretar campos de estado y lectura.

**Atención de solicitudes:** las funciones GET devuelven los datos y las funciones POST procesan los comandos. El ciclo principal debe atender las peticiones sin bloqueos prolongados.

Ejemplo de la lógica de actuación (pseudocódigo):

```text
POST /api/led:
    leer cuerpo JSON
    validar que led sea booleano
    actualizar GPIO 2
    devolver resultado HTTP
```

### 8.4. Pruebas desde PowerShell y Python

En Windows, `curl.exe` evita confusiones con el alias de PowerShell. Sustituir la IP por la que indique el monitor serial. Para enviar JSON sin problemas de escape, se puede guardar primero el cuerpo en un archivo temporal:

```powershell
$base = 'http://10.6.0.101'
curl.exe "$base/api/estado"
curl.exe "$base/api/sensores"
'{"led":true}' | Set-Content -Encoding ascii comando.json
curl.exe -X POST "$base/api/led" -H 'Content-Type: application/json' --data-binary '@comando.json'
'{"led":false}' | Set-Content -Encoding ascii comando.json
curl.exe -X POST "$base/api/led" -H 'Content-Type: application/json' --data-binary '@comando.json'
Remove-Item comando.json
```

En la variante protegida, agregar `-H "X-API-Key: $env:ESP_API_KEY"` a las peticiones que lo requieran, con una clave configurada localmente. No publicar su valor.

```powershell
cd 02-API-REST/cliente
py cliente_api.py
```

Durante las pruebas se obtuvo HTTP 200, se verificó el accionamiento local y remoto del LED y se observó el aumento del contador de 14 a 18 pulsaciones. El cliente Python realizó un encendido de dos segundos, un apagado y cinco consultas. Los códigos HTTP 400 y 404 corresponden a solicitudes inválidas y rutas inexistentes; su manejo debe verificarse en la versión de código publicada [3].

### 8.5. Reto 1: alarma con umbrales persistentes

Se implementó una alarma con histéresis para evitar cambios continuos de estado cuando la temperatura oscila cerca de un límite. La prueba utiliza temperatura simulada y el LED como indicador. Los umbrales se gestionan mediante una configuración persistente basada en Preferences/NVS [4].

| Temperatura de prueba | Comportamiento |
|---|---|
| 30 °C o más | Activar alarma |
| Entre 28 y 30 °C | Conservar estado anterior |
| 28 °C o menos | Desactivar alarma |

```text
si temperatura >= umbral_alto:
    alarma = verdadero
si temperatura <= umbral_bajo:
    alarma = falso
en otro caso:
    conservar estado previo
```

Los eventos `alarma_activada` y `alarma_desactivada` permiten reconocer las transiciones mediante `/api/eventos`. Para reproducir la prueba, modificar los límites, recorrer valores a ambos lados del umbral y reiniciar el dispositivo para verificar que la configuración se conserve. La escritura en NVS debe limitarse a cambios de configuración para evitar desgaste innecesario.

### 8.6. Reto 2: red de tres nodos con tablero

Por disponibilidad de hardware, utilizamos un ESP32-C6 físico y dos nodos virtuales. Cada nodo representa una fuente independiente de datos. El tablero consulta las fuentes, muestra sus estados y permite reconocer la falta de actualización sin confundir un dato antiguo con una lectura nueva.

```mermaid
flowchart LR
    A[Nodo 1: ESP32 físico] --> D[Tablero Python]
    B[Nodo 2: API virtual] --> D
    C[Nodo 3: API virtual] --> D
    D --> E[Visualización y alertas]
    D --> F[Exportación CSV]
```

Procedimiento de reproducción con los archivos originales de `Retos_Integrados`:

1. Abrir la carpeta del proyecto y editar `config.json`, asignando a `esp_url` la dirección HTTP del ESP32 físico.
2. Instalar las dependencias indicadas por el proyecto.
3. Ejecutar `INICIAR.bat` y abrir `http://127.0.0.1:8765`.
4. Comprobar que se muestran los tres nodos.
5. Interrumpir temporalmente la comunicación con un nodo virtual. Comprobar que su lectura anterior se marque como desactualizada.
6. Restablecer la comunicación y verificar que el estado se actualice. Consultar o exportar los registros CSV.

Resultado observado: el nodo 2 conservó la última lectura como `DESACTUALIZADA` durante la caída y se reincorporó al recuperar la comunicación. Esto valida la lógica de supervisión, no el alcance de una red de tres dispositivos físicos.

### 8.7. Reto 3: telemetría con búfer fuera de línea (store-and-forward)

Para evitar que una interrupción temporal provoque la pérdida inmediata de información, se incorporó un mecanismo de almacenamiento y reenvío. En el ensayo local se utilizaron muestras cada 30 segundos, un búfer circular de 64 registros y un destino de almacenamiento simulado con SQLite; los registros también se consultaron mediante `lecturas.csv`.

```mermaid
flowchart TD
    A[Generar muestra] --> B{Destino disponible?}
    B -->|Sí| C[Entregar al destino]
    B -->|No| D[Conservar en búfer]
    D --> E{Conexión recuperada?}
    E -->|No| D
    E -->|Sí| F[Reenviar pendientes]
    F --> G{Confirmación de aceptación?}
    G -->|Sí| H[Eliminar registros confirmados]
    G -->|No| D
```

La comprobación consiste en interrumpir el enlace hacia el destino, generar muestras, restablecer la comunicación y comprobar que el cliente Python recupere los pendientes antes de confirmar su borrado. La capacidad nominal de almacenamiento equivale a 64 × 30 s = 1 920 s, es decir, aproximadamente 32 minutos de generación de muestras antes de ocupar las 64 posiciones. No significa que el sistema haya sido probado durante 32 minutos ni que conserve indefinidamente todos los datos. Un búfer circular puede sobrescribir registros cuando se llena, según su implementación.

## 9. Fase 3: Telemetría segura en AWS IoT Core con mTLS

### 9.1. Registro del nodo y creación de certificados

El ESP32 pasa de actuar como servidor local a establecer una sesión MQTT saliente con AWS IoT Core. Para reproducir esta fase se necesita una cuenta AWS con permisos para gestionar recursos IoT. Los servicios utilizados pueden generar cargos según la cuenta, región y consumo.

1. Abrir la consola AWS IoT Core y seleccionar la región de trabajo (en la práctica se utilizó `us-east-1`).
2. Crear un Thing denominado `ESP32_Mesa_01`.
3. Generar un certificado X.509 de dispositivo, descargar su certificado y clave privada y conservarlos localmente.
4. Obtener la CA raíz adecuada para el endpoint de datos ATS, por ejemplo Amazon Root CA 1 cuando corresponda a la cadena utilizada.
5. Verificar que el certificado del dispositivo se encuentre activo y asociado al Thing.
6. Crear y asociar una política IoT que autorice las operaciones necesarias.
7. Copiar el endpoint de datos de la cuenta desde la configuración de AWS IoT Core [5], [6].

El nombre del Thing no es una contraseña ni sustituye el certificado. Cada identidad necesita sus propias credenciales. No se publican las claves ni certificados particulares del equipo.

### 9.2. Política de mínimos privilegios

| Acción | Recurso del ESP32 |
|---|---|
| `iot:Connect` | Client ID `ESP32_Mesa_01` |
| `iot:Publish` | `esp32/ESP32_Mesa_01/telemetria` |
| `iot:Subscribe` | Filtro `esp32/ESP32_Mesa_01/comandos` |
| `iot:Receive` | Topic `esp32/ESP32_Mesa_01/comandos` |

Plantilla de política, no copia de credenciales reales. Sustituir `REGION` y `ACCOUNT_ID` por los valores de la cuenta de laboratorio antes de crearla:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "iot:Connect",
      "Resource": "arn:aws:iot:REGION:ACCOUNT_ID:client/ESP32_Mesa_01"
    },
    {
      "Effect": "Allow",
      "Action": "iot:Publish",
      "Resource": "arn:aws:iot:REGION:ACCOUNT_ID:topic/esp32/ESP32_Mesa_01/telemetria"
    },
    {
      "Effect": "Allow",
      "Action": "iot:Subscribe",
      "Resource": "arn:aws:iot:REGION:ACCOUNT_ID:topicfilter/esp32/ESP32_Mesa_01/comandos"
    },
    {
      "Effect": "Allow",
      "Action": "iot:Receive",
      "Resource": "arn:aws:iot:REGION:ACCOUNT_ID:topic/esp32/ESP32_Mesa_01/comandos"
    }
  ]
}
```

`Subscribe` autoriza filtros y `Receive` autoriza la recepción efectiva de mensajes. La computadora debe emplear una identidad distinta (`PC_Mesa_01`) y su propia política, con permiso para publicar comandos y recibir telemetría, sin reutilizar el Client ID del microcontrolador. Para otros servicios, como Device Shadow, se necesitan permisos adicionales específicos [11].

### 9.3. Configuración del firmware y conexión mTLS

En `ESP32_AWS_IoT.ino` se configuran las credenciales Wi-Fi, el endpoint, los certificados y el puerto TCP 8883. Los archivos `credenciales.h` y `certificados.h` se crean localmente y permanecen excluidos por `.gitignore`.

El proceso de conexión comprende:

1. Conectar a Wi-Fi y sincronizar la hora mediante NTP para validar la vigencia de los certificados.
2. Configurar la CA raíz, el certificado del cliente y la clave privada en el cliente TLS.
3. Establecer la conexión MQTT con el endpoint AWS y el Client ID `ESP32_Mesa_01`.
4. Suscribirse al topic de comandos y procesar mensajes periódicamente.
5. Publicar la telemetría aproximadamente cada 10 segundos y recuperar la conexión si se interrumpe.

Fragmento representativo de configuración TLS con Arduino-ESP32. Los nombres de variables deben coincidir con el firmware original:

```cpp
WiFiClientSecure clienteSeguro;
clienteSeguro.setCACert(AWS_ROOT_CA);
clienteSeguro.setCertificate(DEVICE_CERT);
clienteSeguro.setPrivateKey(DEVICE_PRIVATE_KEY);
// Configurar el cliente MQTT con clienteSeguro, endpoint y puerto 8883.
```

No desactivar la validación TLS con `setInsecure()` para resolver errores. Verificar hora, CA, endpoint, certificado activo y correspondencia entre certificado y clave privada.

### 9.4. Publicación y recepción de comandos

| Parámetro | Configuración |
|---|---|
| Thing y Client ID del nodo | `ESP32_Mesa_01` |
| Transporte | MQTT sobre TLS/TCP |
| Puerto | 8883 |
| Topic de telemetría | `esp32/ESP32_Mesa_01/telemetria` |
| Topic de comandos | `esp32/ESP32_Mesa_01/comandos` |
| Intervalo de publicación | 10 segundos nominales |
| Actuador | LED en GPIO 2 |

```mermaid
sequenceDiagram
    participant E as ESP32-C6
    participant A as AWS IoT Core
    participant C as Cliente MQTT
    E->>A: Sesión TLS con certificados X.509
    E->>A: MQTT CONNECT y SUBSCRIBE
    C->>A: Suscripción a telemetría
    E->>A: PUBLISH JSON cada 10 s
    A-->>C: Entrega de telemetría
    C->>A: PUBLISH ON u OFF
    A-->>E: Entrega de comando
    E->>E: Actualizar GPIO 2
```

La telemetría contiene información interna del microcontrolador. Un ejemplo ilustrativo del contenido, usando valores recuperados de una prueba pero nombres de campos representativos (verificar el JSON original), es:

```json
{
  "temperature": 18.0,
  "rssi": -73,
  "heap": 280032
}
```

La temperatura interna no equivale a temperatura ambiental. RSSI se expresa en dBm y el heap libre en bytes.

Para comprobar la comunicación, abrir el cliente MQTT de prueba de AWS, suscribirse al topic de telemetría y observar las publicaciones. Después publicar el texto `ON` o `OFF` en el topic de comandos y verificar el cambio físico del LED y el registro del monitor serial. El funcionamiento observado incluye recepción de telemetría y actuación remota.

### 9.5. Seguridad y pruebas de autorización

La fase AWS corrige dos limitaciones de las integraciones locales: protege la comunicación mediante TLS y autentica al nodo mediante un certificado individual. La política determina qué acciones están autorizadas, independientemente de que la identidad ya haya sido autenticada. Esto relaciona la práctica con los subtemas 4.4.1 (criptografía) y 4.4.2 (autenticación de dispositivos).

Durante el desarrollo se identificó el problema de reutilizar un Client ID entre la PC y el ESP32 (colisión de sesiones), por lo que se definió la identidad independiente `PC_Mesa_01` y la política auxiliar `Politica_PC_Lab`. Las pruebas de autorización consisten en intentar una acción permitida y otra fuera de la política con una identidad de laboratorio; un rechazo puede manifestarse como un error de autorización o desconexión según el cliente y la versión MQTT. Los registros exactos deben contrastarse con el panel Python y el reporte técnico.

### 9.6. Retos solicitados y alcance de la implementación

**Reto 1 — Telemetría real con DHT22.** Debido a que no se contó con el sensor ambiental externo, utilizamos variables internas reales del microcontrolador, como RSSI, heap y temperatura del chip. Esto permitió validar la publicación JSON segura, aunque no equivale a medir humedad y temperatura ambiente con un DHT22. Para ampliar el firmware, incorporar el sensor, configurar un GPIO disponible, utilizar la biblioteca compatible, validar lecturas y publicar temperatura y humedad con unidades explícitas.

**Reto 2 — Regla IoT con alerta.** La alarma local de REST no equivale a una regla de AWS IoT. Como procedimiento de referencia, se puede crear una regla en AWS IoT Core que seleccione mensajes del topic de telemetría y ejecute una acción de Amazon SNS [7]. Ejemplo, condicionado a que el firmware publique un campo numérico `temperature`:

```sql
SELECT * FROM 'esp32/ESP32_Mesa_01/telemetria'
WHERE temperature >= 30
```

Crear un topic SNS, confirmar una suscripción de correo, asignar a la regla un rol IAM con permiso de publicar exclusivamente en ese topic y probar un valor que satisfaga la condición y otro que no. No se conserva evidencia suficiente para presentar el envío efectivo de una alerta SNS como resultado confirmado.

**Reto 3 — Device Shadow.** Este servicio mantiene una representación del estado del dispositivo en la nube [8]. El estado `desired` expresa el cambio solicitado y `reported` el estado que realmente comunica el nodo. La diferencia se notifica mediante `delta`.

Ejemplo de solicitud de encendido, publicado en `$aws/things/ESP32_Mesa_01/shadow/update`:

```json
{"state":{"desired":{"led":true}}}
```

El firmware debe suscribirse a `$aws/things/ESP32_Mesa_01/shadow/update/delta`, ejecutar la orden y publicar su estado real en `/shadow/update`, con un documento como:

```json
{"state":{"reported":{"led":true}}}
```

Para reproducir la sincronización se necesitan permisos MQTT específicos para los topics de Shadow, manejo de los mensajes aceptados/rechazados y recuperación del estado al reconectar. El control directo ON/OFF ya implementado no acredita por sí mismo Device Shadow; no se conserva evidencia suficiente del cierre de este reto. Se documenta como extensión reproducible de la solución.

### 9.7. Protección de secretos

Antes de cada commit, revisar `git status`, `git diff --cached` y el contenido de los archivos de firmware y configuración. No publicar contraseñas Wi-Fi, claves privadas, tokens o certificados particulares. Utilizar plantillas sin valores reales. Si una clave se publica accidentalmente, desactivar o revocar el certificado comprometido, crear nuevas credenciales y limpiar el historial cuando corresponda: borrar el archivo del último commit no elimina el secreto de versiones anteriores.

## 10. Integración y comparación

| Criterio | CoAP | API REST | MQTT con mTLS |
|---|---|---|---|
| Modelo | Petición/respuesta | Petición/respuesta | Publicación/suscripción |
| Transporte | UDP | TCP | TLS sobre TCP |
| Puerto utilizado | 5683 | 80 | 8883 |
| Datos | Mensaje binario con payload | JSON sobre HTTP | JSON como payload MQTT |
| Seguridad implementada | Sin cifrado ni autenticación | HTTP sin cifrado; clave de acceso en variante ampliada | Cifrado TLS, autenticación mutua y política IoT |
| Fiabilidad | CON/ACK, retransmisión; NON sin confirmación | Entrega ordenada TCP y respuesta HTTP | TCP y nivel QoS de MQTT según configuración |
| Consumo esperado | Bajo overhead de aplicación | Mayor overhead de cabeceras | Mayor costo al establecer TLS; sesión reutilizable |
| Aplicación | Consulta ligera en red local | Integración web y control local | Monitoreo remoto autenticado |

CoAP resulta apropiado para intercambios pequeños en dispositivos restringidos. REST facilita la integración con aplicaciones y navegadores. MQTT con mTLS es adecuado cuando el nodo necesita intercambiar información con una plataforma remota sin exponer directamente un servidor HTTP a internet. El consumo real depende de la frecuencia, el tamaño del payload, la calidad del enlace y la implementación; no se midió energía en los ensayos recuperados.

## 11. Procedimiento de pruebas y análisis de resultados

| Prueba | Resultado o criterio |
|---|---|
| CoAP `/sensor` | Intercambio de solicitud y respuesta; variable simulada |
| CoAP `/led` | Ruta de actuación; comprobación física específica por verificar con la evidencia |
| REST GET/POST | HTTP 200 y control del LED |
| Pulsador | Contador pasó de 14 a 18: cuatro eventos adicionales |
| Cliente REST Python | Cinco consultas y secuencia de encendido/apagado |
| Histéresis | Activación a 30 °C y desactivación a 28 °C en simulación |
| Tres nodos | Un nodo físico, dos virtuales; detección y recuperación del nodo 2 |
| Store-and-forward | Recuperación local de pendientes con confirmación; capacidad de 64 muestras |
| AWS MQTT/mTLS | Publicación JSON y recepción de comandos ON/OFF |
| AWS DHT22/SNS/Shadow | Adaptación de telemetría y procedimientos de ampliación; sin evidencia completa de los tres retos originales |

### Análisis cuantitativo

| Indicador | CoAP | REST | AWS IoT Core |
|---|---|---|---|
| Cabecera base de aplicación | 4 bytes CoAP, sin Token, opciones ni payload [1] | Variable, según línea de respuesta y cabeceras | Variable, según tipo de paquete y longitud restante |
| Latencia experimental | No recuperada | No recuperada | No recuperada |
| Tamaño total experimental | No recuperado | No recuperado | No recuperado |
| Datos cuantitativos disponibles | Puerto 5683 | Cuatro pulsaciones nuevas; cinco consultas; 64 posiciones de búfer | 10 s nominales entre publicaciones; −73 dBm; 280 032 B de heap libre en una lectura |

Con un intervalo de publicación de 10 segundos, el ESP32 generaría nominalmente seis publicaciones por minuto, siempre que se mantenga conectado. Esta cifra describe la frecuencia configurada y no una tasa de entrega medida. Tampoco se debe interpretar el encendido de dos segundos del LED como latencia HTTP.

Para completar una comparación experimental reproducible, realizar al menos 20 intercambios por mecanismo bajo condiciones similares y registrar:

- CoAP: diferencia de tiempo entre solicitud y respuesta asociadas por Token; longitud del mensaje en Wireshark.
- REST: tiempo total por solicitud y tamaño de respuesta; por ejemplo, `curl.exe -s -o NUL -w "Tiempo: %{time_total} s; cuerpo: %{size_download} B; cabeceras: %{size_header} B" http://IP_DEL_ESP/api/sensores`.
- MQTT: identificador y tiempo de cada publicación, registro de llegada y número de mensajes únicos recibidos. Para latencia unidireccional se necesitan relojes sincronizados; alternativamente medir ida y vuelta con confirmación de aplicación.

Comparar la misma capa al medir tamaños: payload, mensaje de aplicación o trama de red. La cabecera base de CoAP no equivale a todo el paquete UDP, y el tamaño de un JSON MQTT no incluye por sí solo la sobrecarga TLS/TCP.

Para calcular fiabilidad de aplicación, dividir los mensajes únicos recibidos entre los enviados y multiplicar por 100. No asignamos porcentajes de entrega ni latencias inventadas. Las pruebas disponibles permiten afirmar funcionamiento en las condiciones observadas, no garantizar ausencia de pérdidas.

**Evidencia documental:** las capturas originales de CoAP, API REST y AWS IoT Core se concentran en el reporte técnico «Nodo de telemetría seguro — integración de los laboratorios CoAP, API REST y AWS IoT Core», entregado por el equipo junto con este repositorio. El README documenta las operaciones, parámetros y resultados de forma textual.

## 12. Solución de problemas frecuentes

| Incidencia | Diagnóstico y solución |
|---|---|
| El cliente CoAP no recibe respuesta | Revisar IP, puerto UDP 5683, misma red, firewall y aislamiento de clientes Wi-Fi. Confirmar que el firmware procesa datagramas. |
| La IP cambia al usar otra red | Obtener la IP actual desde el monitor serial y modificar la configuración del cliente. |
| El pulsador genera cambios inestables | Se sustituyó el botón por uno de cuatro patas y se comprobó continuidad. Conectar contactos opuestos, usar `INPUT_PULLUP` y aplicar antirrebote por software si se requiere. |
| Error de compilación JSON | Instalar la versión de ArduinoJson compatible con el sketch (versión 7 en REST). |
| El cliente HTTP presenta timeout | Revisar la URL, la conexión local y la configuración de proxy. Evitar que las peticiones locales pasen por un proxy no necesario. |
| Un nodo virtual no responde | Conservar la última lectura con indicador de desactualización y restablecer el servicio. |
| No se entregan muestras durante una caída | Almacenar pendientes y confirmar aceptación antes de eliminar registros del búfer. |
| Fallo de TLS | Verificar endpoint, hora NTP, CA raíz, certificado activo y clave correspondiente. |
| MQTT se desconecta al iniciar la PC | Evitar Client ID duplicados y utilizar una identidad independiente para cada cliente. |
| Operación MQTT no autorizada | Revisar el recurso ARN, el topic exacto y las acciones Connect, Publish, Subscribe y Receive. No resolverlo concediendo permisos globales indiscriminadamente. |
| El LED no cambia desde AWS | Confirmar suscripción, coincidencia del topic y payload ON/OFF, callback y GPIO. |

## 13. Preguntas de análisis

**1. ¿Por qué CoAP puede utilizar UDP si no garantiza la entrega?**  
Porque las solicitudes confirmables cuentan con confirmación y retransmisión a nivel CoAP. En mensajes NON, una pérdida puede ser aceptable cuando habrá una nueva lectura pronto.

**2. ¿Cómo se identifica una respuesta piggyback?**  
El mensaje tiene tipo ACK y contiene un código de respuesta y su payload. Un ACK vacío confirma recepción, pero el contenido llegará por separado.

**3. ¿Qué diferencia existe entre el Token y el Message ID?**  
El Token permite asociar la respuesta con su solicitud. El Message ID identifica mensajes y permite manejar confirmaciones y duplicados.

**4. ¿Por qué REST resulta conveniente para una aplicación web?**  
Porque HTTP y JSON son ampliamente compatibles con navegadores, aplicaciones y herramientas de desarrollo, sin necesitar un cliente CoAP especializado.

**5. ¿Qué ventaja ofrece la histéresis?**  
Evita encendidos y apagados repetidos al utilizar límites diferentes para activar y desactivar una alarma.

**6. ¿Qué diferencia hay entre un nodo desconectado y uno con datos antiguos?**  
El tablero puede conservar la última lectura, pero debe indicar que ya no representa el estado actual. La fecha o antigüedad ayuda a distinguir ambos casos.

**7. ¿Por qué almacenar telemetría durante una interrupción?**  
Para recuperar muestras pendientes cuando vuelva la comunicación. La confirmación de aplicación evita borrar información que todavía no fue aceptada.

**8. ¿Qué diferencia existe entre autenticación y autorización?**  
La autenticación verifica la identidad del dispositivo; la autorización determina las operaciones que esa identidad puede realizar.

**9. ¿Por qué no se comparte el Client ID del ESP32 con la PC?**  
Porque el broker identifica las sesiones mediante ese valor. Reutilizarlo puede provocar que una conexión sustituya a la otra.

**10. ¿mTLS garantiza que una lectura sea correcta?**  
No. Protege el canal y verifica las identidades, pero no comprueba la precisión del sensor ni que la lógica de adquisición sea adecuada.

**11. ¿Qué aporta Device Shadow frente a un comando MQTT directo?**  
Conserva una representación del estado deseado y reportado que facilita la reconciliación cuando el dispositivo vuelve a conectarse.

**12. ¿Por qué no se deben publicar las claves privadas en GitHub?**  
Porque otra persona podría intentar suplantar al nodo. Una clave comprometida debe revocarse o desactivarse junto con su certificado y reemplazarse.

## 14. Trabajos de mejora

| Propuesta | Beneficio esperado |
|---|---|
| Incorporar un DHT22 real y validar sus mediciones | Sustituir simulaciones por datos ambientales reales |
| Implementar Observe en CoAP y evaluar DTLS u OSCORE | Reducir consultas repetitivas y mejorar seguridad en la red local |
| Añadir HTTPS o un gateway autenticado a REST | Evitar el tránsito de datos y claves en texto claro |
| Sustituir los nodos virtuales por ESP32 físicos | Evaluar condiciones reales de cobertura y desconexión |
| Incorporar almacenamiento persistente de pendientes con identificadores únicos | Recuperación tras reinicios y deduplicación |
| Implementar una regla AWS con SNS y comprobar entrega | Generar notificaciones reales de forma automatizada |
| Integrar Device Shadow y reconciliación al reconectar | Sincronizar estados local y remoto |
| Medir latencia, tamaño, pérdidas y consumo energético | Comparación experimental bajo condiciones controladas |
| Documentar versiones de bibliotecas y dependencias | Reproducción consistente del entorno |
| Revisar y rotar credenciales y automatizar análisis de secretos | Reducir riesgos operativos del repositorio público |

## 15. Conclusiones

La integración de las tres prácticas permitió comprender que la elección de un protocolo IoT no depende únicamente de la facilidad de programación. CoAP destaca por su estructura compacta, REST por la facilidad de consumo de sus recursos y MQTT por el desacoplamiento de productores y consumidores. La conexión con AWS añadió un mecanismo de autenticación y cifrado que no estaba presente en las implementaciones locales básicas.

También comprobamos que es posible evaluar una arquitectura utilizando recursos limitados. El botón y el LED proporcionaron interacción física, mientras que las variables simuladas y los nodos virtuales permitieron desarrollar funciones de monitoreo y recuperación. Estas adaptaciones no sustituyen completamente las pruebas con sensores y múltiples dispositivos reales, pero sí ayudan a validar la comunicación y los algoritmos antes de ampliar el hardware.

Desde el punto de vista de seguridad, una conexión exitosa no implica que un dispositivo deba tener acceso a todos los recursos. El uso de certificados individuales, identidades independientes y políticas restrictivas constituye una parte esencial del diseño. Como resultado, el proyecto ofrece una base para desarrollar un nodo IoT más completo, medible y seguro.

Las reflexiones individuales se incorporan al reporte técnico de acuerdo con la participación de cada integrante.

## 16. Integrantes del equipo

| Integrante | Participación |
|---|---|
| [XavierGuerreroo](https://github.com/XavierGuerreroo) | Desarrollo e integración del proyecto; propietario del repositorio |
| Por incorporar | Integrantes y contribuciones reales del equipo |

## 17. Referencias bibliográficas

Fuentes técnicas en inglés, en formato IEEE. Consultadas el 1 de diciembre de 2026.

[1] Z. Shelby, K. Hartke y C. Bormann, “The Constrained Application Protocol (CoAP),” RFC 7252, jun. 2014. [En línea]. Disponible: <https://www.rfc-editor.org/rfc/rfc7252.html>.

[2] K. Hartke, “Observing Resources in the Constrained Application Protocol (CoAP),” RFC 7641, sep. 2015. [En línea]. Disponible: <https://www.rfc-editor.org/rfc/rfc7641.html>.

[3] R. Fielding, M. Nottingham y J. Reschke, Eds., “HTTP Semantics,” RFC 9110, jun. 2022. [En línea]. Disponible: <https://www.rfc-editor.org/rfc/rfc9110.html>.

[4] Espressif Systems, “Preferences,” Arduino ESP32 Documentation. [En línea]. Disponible: <https://docs.espressif.com/projects/arduino-esp32/en/latest/api/preferences.html>.

[5] Amazon Web Services, “Create AWS IoT resources,” AWS IoT Core Developer Guide. [En línea]. Disponible: <https://docs.aws.amazon.com/iot/latest/developerguide/create-iot-resources.html>.

[6] Amazon Web Services, “X.509 client certificates,” AWS IoT Core Developer Guide. [En línea]. Disponible: <https://docs.aws.amazon.com/iot/latest/developerguide/x509-client-certs.html>.

[7] Amazon Web Services, “Tutorial: Sending an Amazon SNS notification,” AWS IoT Core Developer Guide. [En línea]. Disponible: <https://docs.aws.amazon.com/iot/latest/developerguide/iot-sns-rule.html>.

[8] Amazon Web Services, “AWS IoT Device Shadow service,” AWS IoT Core Developer Guide. [En línea]. Disponible: <https://docs.aws.amazon.com/iot/latest/developerguide/iot-device-shadows.html>.

[9] Espressif Systems, “Installing,” Arduino ESP32 Documentation. [En línea]. Disponible: <https://docs.espressif.com/projects/arduino-esp32/en/latest/installing.html>.

[10] Amazon Web Services, “Device communication protocols,” AWS IoT Core Developer Guide. [En línea]. Disponible: <https://docs.aws.amazon.com/iot/latest/developerguide/protocols.html>.

[11] Amazon Web Services, “Publish/Subscribe policy examples,” AWS IoT Core Developer Guide. [En línea]. Disponible: <https://docs.aws.amazon.com/iot/latest/developerguide/pub-sub-policy.html>.
