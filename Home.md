
# RA 3.2 – Digital Twin: Ecosistema IoT para un Tanque Químico

**Actividad:** RA 3.2 – Digital Twin – IoT Ecosystem  
**Proyecto base:** RA 2.3 – Automatización del control de nivel de un tanque químico  
**Integrantes:** Santiago Martinez Rodriguez
**Fecha:** Noviembre de 2026  

---

## 1. Introducción

En esta actividad desarrollamos un gemelo digital basado en el proyecto que habíamos realizado anteriormente en la RA 2.3, donde diseñamos un sistema de automatización para identificar los niveles de un tanque químico por medio de tres sensores y cinco luces indicadoras.

El objetivo de la RA 3.2 fue conectar ese sistema físico con una representación virtual, de manera que lo que sucediera en el montaje también se pudiera observar en el computador y desde una plataforma en Internet.

Para hacerlo utilizamos un Arduino Uno, una protoboard, cinco LEDs, tres sensores simulados mediante cables, Python, CODESYS y Ubidots.

Durante el desarrollo logramos que al cambiar físicamente los sensores del Arduino, también cambiaran los indicadores de CODESYS y Ubidots. Además, implementamos un modo remoto que permite modificar el estado simulado del tanque directamente desde la plataforma IoT.

Aunque utilizamos un montaje sencillo, conseguimos conectar diferentes herramientas y hacer que funcionaran como un solo sistema.

---

## 2. Objetivos

### 2.1. Objetivo general

Desarrollar un gemelo digital del sistema de control de nivel de un tanque químico, utilizando Arduino Uno, CODESYS y Ubidots, para visualizar y modificar los estados del sistema tanto de manera local como remota.

### 2.2. Objetivos específicos

1. Recuperar y reconstruir el montaje físico desarrollado en la RA 2.3.
2. Programar el Arduino Uno para interpretar los estados de tres sensores de nivel.
3. Utilizar cinco LEDs para representar los diferentes estados del tanque.
4. Establecer comunicación entre Arduino, Python y CODESYS mediante Modbus.
5. Sincronizar los cambios del montaje físico con la visualización de CODESYS.
6. Publicar los datos del tanque en la plataforma Ubidots.
7. Implementar controles remotos para modificar el estado simulado del tanque.
8. Realizar pruebas para comprobar el funcionamiento del sistema completo.

---

## 3. Relación con la RA 2.3

Nuestro proyecto comenzó en la RA 2.3, donde trabajamos en la automatización de un tanque químico utilizando CODESYS.

En esa actividad desarrollamos una lógica Ladder que permitía identificar diferentes niveles del tanque dependiendo del estado de tres sensores.

Los sensores utilizados fueron:

- B1: Sensor de nivel mínimo.
- B2: Sensor de nivel intermedio.
- B3: Sensor de nivel alto.

También utilizamos cinco indicadores:

- H1: Nivel correcto.
- H2: Nivel bajo.
- H3: Nivel alto o rebose.
- H4: Tanque vacío.
- H5: Error de sensores.

En CODESYS habíamos diseñado una visualización con tres interruptores y cinco indicadores circulares, que cambiaban dependiendo de la combinación de los sensores.

Para la RA 3.2 decidimos conservar esa lógica y agregar la conexión con el Arduino físico, Python y Ubidots.

De esta manera, el proyecto dejó de funcionar solamente dentro de CODESYS y pasó a recibir información de un montaje físico.

### Evidencias

**Figura 1.** Lógica Ladder desarrollada en la RA 2.3.

<img width="1559" height="673" alt="image" src="https://github.com/user-attachments/assets/71b2d93d-1e21-4551-be05-325b0fc6d5cb" />

**Figura 2.** Visualización original del tanque en CODESYS.

<img width="844" height="555" alt="Captura de pantalla 2026-11-01 160926" src="https://github.com/user-attachments/assets/5d9baa10-c63d-4b4d-b376-457ebab4a121" />

---

## 4. Materiales y herramientas utilizadas

### 4.1. Materiales físicos

Para reconstruir el circuito utilizamos los siguientes componentes:

| Material | Cantidad | Función |
|---|---|---|
| Arduino Uno | 1 | Control principal del montaje |
| Protoboard | 1 | Realizar las conexiones |
| LEDs | 5 | Representar los estados del tanque |
| Resistencias de 470 Ω | 3 | Proteger los LEDs |
| Resistencias de 820 Ω | 2 | Proteger los LEDs restantes |
| Jumpers | 9 | Realizar las conexiones |
| Cable USB | 1 | Alimentar y comunicar el Arduino |

Al comenzar el montaje tuvimos un inconveniente porque no contábamos con cinco resistencias del mismo valor.

Después de revisar las que teníamos disponibles, utilizamos tres resistencias de 470 ohmios y dos de 820 ohmios.

Aunque las resistencias tienen valores diferentes, todas permiten limitar la corriente de los LEDs para este montaje.

### 4.2. Herramientas de software

Utilizamos los siguientes programas:

**Arduino IDE:** para escribir y cargar los programas en el Arduino Uno.

**Visual Studio Code:** para trabajar con los archivos de Python y ejecutar el programa de comunicación.

**Python:** para recibir los datos del Arduino y compartirlos con las demás plataformas.

**CODESYS V3.5:** para ejecutar la lógica Ladder y visualizar el funcionamiento del tanque.

**Ubidots STEM:** para observar los datos desde Internet y enviar órdenes de control remoto.

---

## 5. Construcción del montaje físico

Para esta actividad reconstruimos el circuito físico del tanque porque el montaje anterior había sido desarmado.

Decidimos utilizar el Arduino Uno como dispositivo principal, conectando tres entradas para simular los sensores y cinco salidas para los LEDs.

### 5.1. Conexión de los LEDs

Cada LED representa un estado del tanque.

Realizamos las siguientes conexiones:

| Indicador | Función | Pin Arduino | Resistencia |
|---|---|---|---|
| H1 | Nivel correcto | D7 | 470 Ω |
| H2 | Nivel bajo | D8 | 470 Ω |
| H3 | Rebose | D9 | 470 Ω |
| H4 | Tanque vacío | D10 | 820 Ω |
| H5 | Error de sensores | D11 | 820 Ω |

La pata larga de cada LED se conectó al pin digital correspondiente del Arduino.

La pata corta se conectó a una resistencia, y el otro extremo de esa resistencia se conectó al riel azul de la protoboard.

Finalmente, conectamos el riel azul al pin GND del Arduino.

De esta manera, todos los LEDs compartían la misma conexión a tierra, pero cada uno tenía su propia resistencia.

### 5.2. Conexión de los sensores

Como no contábamos con sensores físicos de nivel de agua, decidimos simularlos utilizando tres jumpers.

Los conectamos de esta forma:

| Sensor | Pin Arduino | Función |
|---|---|---|
| B1 | D2 | Nivel mínimo |
| B2 | D3 | Nivel intermedio |
| B3 | D4 | Nivel alto |

Los sensores se configuraron utilizando `INPUT_PULLUP`.

Esto significa que cuando un jumper se conecta a GND, el Arduino interpreta que el sensor está activado.

Cuando se desconecta de GND, el sensor se considera desactivado.

Con este método pudimos simular diferentes niveles sin utilizar agua ni sensores adicionales.

### 5.3. Primera prueba del montaje

Antes de implementar la comunicación con CODESYS, desarrollamos un pequeño programa en Arduino para encender los cinco LEDs uno por uno.

Con esta prueba comprobamos que:

1. Los cinco LEDs estaban funcionando.
2. Las resistencias permitían encenderlos correctamente.
3. Las conexiones de la protoboard estaban bien realizadas.
4. El Arduino podía controlar las cinco salidas.

Después cargamos otro programa para comprobar la lectura de los tres sensores.

Conseguimos que cada combinación encendiera el LED correspondiente.

### Evidencias

**Figura 3.** Montaje completo del Arduino Uno y la protoboard.

<img width="3779" height="2928" alt="Montaje fisico" src="https://github.com/user-attachments/assets/895039a1-1061-4e95-b4a8-de925876420a" />

## 6. Funcionamiento de los niveles del tanque

El sistema reconoce cuatro niveles normales y un estado de error.

La combinación de los tres sensores determina cuál de los cinco LEDs debe encenderse.

| B1 | B2 | B3 | Estado | Código | Indicador |
|---|---|---|---|---|---|
| 0 | 0 | 0 | Vacío | 0 | H4 |
| 1 | 0 | 0 | Bajo | 1 | H2 |
| 1 | 1 | 0 | Correcto | 2 | H1 |
| 1 | 1 | 1 | Alto / Rebose | 3 | H3 |
| 0 | 1 | 0 | Error | 4 | H5 |

Las combinaciones que no corresponden al orden normal de activación de los sensores se consideran errores.

### 6.1. Tanque vacío

Cuando los tres sensores están desactivados, el sistema interpreta que el tanque está vacío.

En este caso se enciende H4.

### 6.2. Nivel bajo

Cuando solamente B1 está activado, significa que el tanque ha alcanzado el nivel mínimo.

En este estado se enciende H2.

### 6.3. Nivel correcto

Cuando B1 y B2 están activados, pero B3 permanece desactivado, el nivel del tanque es correcto.

En este caso se enciende H1.

### 6.4. Nivel alto o rebose

Cuando los tres sensores están activados, el sistema interpreta que el tanque se encuentra en su nivel máximo.

Se enciende H3.

### 6.5. Error de sensores

Cuando los sensores presentan una combinación que no tiene sentido, como B2 activado sin B1, el sistema identifica un error.

En este caso se enciende H5.

---

## 7. Programación del Arduino Uno

Después de terminar las pruebas físicas, programamos el Arduino para que pudiera comunicarse con Python.

Utilizamos el archivo:

`RA32_Arduino_Modbus_RTU.ino`

Este programa permite:

1. Leer el estado de los sensores B1, B2 y B3.
2. Determinar el estado correspondiente del tanque.
3. Encender los LEDs H1, H2, H3, H4 y H5.
4. Compartir información mediante Modbus RTU.
5. Recibir órdenes para modificar el estado simulado del tanque en modo remoto.

La comunicación se realizó por el cable USB del Arduino.

En nuestro computador utilizamos el puerto `COM4` y una velocidad de `38400` baudios.

Durante la programación encontramos un error porque Arduino tenía reservado el nombre `B1`.

Para solucionarlo utilizamos nombres diferentes, como `SENSOR_B1`, `SENSOR_B2` y `SENSOR_B3`.

Después de corregirlo, logramos cargar el programa correctamente.

### Evidencia

**Figura 4.** Programa Arduino utilizado para controlar y comunicar el montaje.

<img width="381" height="157" alt="image" src="https://github.com/user-attachments/assets/098654cf-a281-46ac-8a8b-c5a98d9b2445" />

---

## 8. Comunicación mediante Python

Para conseguir que Arduino y CODESYS pudieran intercambiar información, utilizamos un programa desarrollado en Python.

El archivo utilizado fue:

`puente_ra32_modbus.py`

Este programa funciona como un intermediario entre el Arduino, CODESYS y Ubidots.

Lo ejecutamos desde Visual Studio Code utilizando el comando:

```powershell
py -3 puente_ra32_modbus.py COM4
```

Cuando el programa se ejecuta correctamente, abre el puerto USB del Arduino y comienza a recibir los datos.

Por ejemplo, la terminal puede mostrar:

```text
[USB] Abierto. Leyendo registros Arduino
[ARDUINO] Estado=VACIO | B1/B2/B3=0/0/0
[ARDUINO] Estado=BAJO | B1/B2/B3=1/0/0
[ARDUINO] Estado=ALTO/REBOSE | B1/B2/B3=1/1/1
```

Esto nos permitió comprobar que los cambios físicos de los sensores estaban llegando correctamente al computador.

### 8.1. Protocolo Modbus RTU

Utilizamos Modbus RTU para intercambiar información entre Arduino y Python por USB.

En palabras sencillas, este protocolo permite que un dispositivo comparta valores con otro mediante una comunicación organizada.

### 8.2. Protocolo Modbus TCP

Después de recibir los datos, Python los pone a disposición de CODESYS utilizando Modbus TCP.

Nuestro servidor quedó configurado con:

- Dirección IP: `127.0.0.1`
- Puerto: `1502`
- Unit ID: `1`

Esto permitió que CODESYS consultara los valores del tanque desde el mismo computador.

### Evidencia

**Figura 5.** Terminal de Python recibiendo los cambios del Arduino.

<img width="1266" height="572" alt="image" src="https://github.com/user-attachments/assets/58d65b83-dfcd-4414-b3cc-2bdc96706be8" />

---

## 9. Integración con CODESYS

Una vez que Python recibía correctamente la información física, continuamos con la integración en CODESYS.

Utilizamos el proyecto:

`RA3.2_Digital_Twin.project`

Decidimos conservar la lógica Ladder original de la RA 2.3, porque ya realizaba correctamente la identificación de los niveles del tanque.

Lo que necesitábamos era conectar esa lógica con los datos que estaban llegando desde Python.

### 9.1. Variables Modbus

Creamos una lista de variables globales llamada:

`GVL_Modbus`

Estas variables almacenan la información recibida mediante Modbus TCP.

| Registro | Variable | Función |
|---|---|---|
| 0 | MB_Estado | Estado del tanque |
| 1 | MB_B1 | Sensor B1 |
| 2 | MB_B2 | Sensor B2 |
| 3 | MB_B3 | Sensor B3 |
| 4 | MB_H1 | Indicador H1 |
| 5 | MB_H2 | Indicador H2 |
| 6 | MB_H3 | Indicador H3 |
| 7 | MB_H4 | Indicador H4 |
| 8 | MB_H5 | Indicador H5 |
| 9 | MB_Modo | Modo de operación |
| 10 | MB_Objetivo | Nivel seleccionado |
| 11 | MB_Origen | Origen de los datos |

### 9.2. Programa de sincronización

Creamos un programa adicional llamado:

`PRG_ModbusSync`

Su función es tomar los valores recibidos mediante Modbus y asignarlos a los sensores del programa Ladder.

El código principal utilizado fue:

```iecst
PLC_PRG.B1 := (GVL_Modbus.MB_B1 = 1);
PLC_PRG.B2 := (GVL_Modbus.MB_B2 = 1);
PLC_PRG.B3 := (GVL_Modbus.MB_B3 = 1);
```

Para que funcionara correctamente, declaramos B1, B2 y B3 como entradas del programa `PLC_PRG`.

### 9.3. Configuración de MainTask

Dentro de CODESYS configuramos los programas en este orden:

1. `PRG_ModbusSync`
2. `PLC_PRG`

Esto permite que primero se actualicen los valores de los sensores y después se ejecute la lógica Ladder.

Al finalizar esta configuración, compilamos el proyecto y corregimos los errores que aparecieron.

Finalmente conseguimos ejecutar la aplicación correctamente.

### Evidencias

**Figura 6.** Variables recibidas en `GVL_Modbus`.

<img width="1529" height="327" alt="image" src="https://github.com/user-attachments/assets/b55165c1-25cf-498d-9b05-7449dac104d6" />


**Figura 7.** Orden de ejecución de los programas en MainTask.

<img width="1556" height="452" alt="image" src="https://github.com/user-attachments/assets/bab14794-9010-40e9-9538-71279fd3124b" />


---

## 10. Sincronización del montaje físico con CODESYS

Esta fue una de las partes más importantes del proyecto.

Después de completar la configuración de Modbus, realizamos pruebas para comprobar si CODESYS podía recibir automáticamente los cambios físicos del Arduino.

Primero conectamos solamente B1 a GND.

El Arduino encendió H2, y en la visualización de CODESYS también se activó el indicador del nivel bajo.

Después conectamos B1 y B2 a GND.

El sistema pasó a nivel correcto y se activó H1.

Finalmente conectamos B1, B2 y B3 a GND.

El tanque pasó a nivel alto o rebose y se activó H3.

Lo importante fue que no tuvimos que utilizar los interruptores virtuales de CODESYS.

Los cambios se realizaron físicamente en la protoboard y se reflejaron automáticamente en la visualización.

Con esta prueba comprobamos que la parte física y la parte virtual estaban sincronizadas.

## 11. Integración con Ubidots

Después de comprobar la comunicación con CODESYS, continuamos con la integración de Ubidots.

Ubidots es una plataforma IoT que permite recibir datos de dispositivos, mostrarlos en gráficos y utilizar controles desde un navegador.

En nuestro proyecto utilizamos Ubidots STEM.

Configuramos el programa Python para publicar los valores del tanque mediante Internet.

El dispositivo apareció con el nombre:

`tanque_quimico_ra32`

### 11.1. Variables publicadas

En Ubidots encontramos variables como:

- `estado_tanque`
- `b1`
- `b2`
- `b3`
- `h1`
- `h2`
- `h3`
- `h4`
- `h5`
- `modo_actual`

Estas variables permiten consultar los sensores, los indicadores y el estado general del tanque.

Cuando modificábamos los jumpers físicos, observamos que las variables de Ubidots también se actualizaban.

Esto confirmó que la información llegaba correctamente desde el montaje hasta la plataforma IoT.

### Evidencia

**Figura 9.** Dispositivo `tanque_quimico_ra32` y sus variables.

<img width="1918" height="433" alt="image" src="https://github.com/user-attachments/assets/a0ca0005-9d95-4f89-a3a4-766f9d546e7b" />


---

## 12. Creación del dashboard IoT

Para presentar los datos de una forma más clara, creamos un dashboard en Ubidots.

El nombre utilizado fue:

**RA 3.2 - Digital Twin Tanque Quimico**

En este dashboard agregamos cuatro elementos principales.

### 12.1. Estado del tanque

Creamos un widget llamado:

`ESTADO DEL TANQUE`

Este indicador muestra un número entre 0 y 4, dependiendo del estado recibido.

Por ejemplo, cuando los tres sensores están activados, el widget muestra el número 3, que representa rebose.

### 12.2. Nivel del tanque

Agregamos un widget llamado:

`NIVEL DEL TANQUE`

Este elemento permite representar visualmente el valor actual del tanque.

Utilizamos la variable `estado_tanque`.

Es importante aclarar que este valor representa estados discretos y no una medición real en litros o centímetros.

### 12.3. Control de nivel remoto

Agregamos un Slider llamado:

`CONTROL DE NIVEL REMOTO`

Este control permite seleccionar un valor desde 0 hasta 3.

Los valores representan:

- 0: Vacío.
- 1: Bajo.
- 2: Correcto.
- 3: Alto o rebose.

La variable utilizada fue:

`nivel_objetivo`

### 12.4. Modo de operación

Agregamos un Switch llamado:

`MODO DE OPERACIÓN`

Este permite seleccionar entre:

- LOCAL (0)
- REMOTO (1)

La variable utilizada fue:

`modo_remoto`

Con estos cuatro widgets logramos crear un panel que permite monitorear el tanque y enviar órdenes de control.

### Evidencia

**Figura 10.** Dashboard completo de Ubidots.

<img width="1917" height="471" alt="image" src="https://github.com/user-attachments/assets/2ab03fad-867f-4b88-93fe-5d458d9f787b" />

---

## 13. Funcionamiento en modo local

En modo local, el sistema funciona utilizando directamente los tres sensores simulados del Arduino.

Cuando conectamos o desconectamos los jumpers del riel GND, se modifica el estado del tanque.

Por ejemplo:

1. Dejamos los tres jumpers desconectados.
2. El sistema interpreta tanque vacío.
3. Se enciende H4.
4. Python recibe el estado.
5. CODESYS actualiza su visualización.
6. Ubidots muestra el mismo valor.

Cuando conectamos los tres jumpers a GND, el sistema pasa a rebose y se activa H3.

De esta manera, conseguimos monitorear los cambios físicos desde diferentes plataformas.

---

## 14. Funcionamiento en modo remoto

El modo remoto permite modificar el estado simulado del tanque desde Ubidots, sin necesidad de mover los jumpers.

Para comprobarlo realizamos la siguiente prueba:

1. Dejamos B1, B2 y B3 conectados físicamente a GND.
2. El Arduino indicaba nivel alto o rebose.
3. En Ubidots seleccionamos el nivel objetivo 2.
4. Activamos el Switch de modo remoto.
5. Python recibió la orden enviada desde Ubidots.
6. El Arduino cambió sus indicadores al nivel correcto.
7. CODESYS también actualizó la visualización.

Lo interesante de esta prueba fue que los sensores físicos continuaban indicando rebose, pero el sistema respondía al nivel seleccionado desde Ubidots.

Después regresamos a modo local para que el sistema volviera a responder a los sensores físicos.

Con esto logramos demostrar que la comunicación funciona en dos direcciones.

### Evidencia

**Figura 11.** Slider de Ubidots configurado en nivel 2 y modo REMOTO.

<img width="422" height="333" alt="image" src="https://github.com/user-attachments/assets/bca66bbd-8731-40b6-bd53-e21d1faed048" />

## 15. Pruebas realizadas

Durante el desarrollo realizamos diferentes pruebas para comprobar que todas las partes del proyecto funcionaran correctamente.

| Prueba | Procedimiento | Resultado |
|---|---|---|
| 1 | Encender los cinco LEDs | Funcionaron correctamente |
| 2 | Dejar los sensores libres | Se activó H4 |
| 3 | Activar únicamente B1 | Se activó H2 |
| 4 | Activar B1 y B2 | Se activó H1 |
| 5 | Activar B1, B2 y B3 | Se activó H3 |
| 6 | Activar una combinación inválida | Se activó H5 |
| 7 | Cambiar sensores y revisar Python | Python detectó los cambios |
| 8 | Cambiar sensores y revisar CODESYS | La HMI se actualizó |
| 9 | Cambiar sensores y revisar Ubidots | Los valores se actualizaron |
| 10 | Modificar el nivel desde Ubidots | Arduino y CODESYS respondieron |

Las pruebas demostraron que el sistema cumplía con las funciones principales que necesitábamos.

---

## 16. Problemas encontrados y soluciones

Durante el desarrollo tuvimos varios inconvenientes que debimos solucionar.

### 16.1. Resistencias de diferentes valores

Al reconstruir el montaje nos dimos cuenta de que teníamos solamente tres resistencias de 470 ohmios.

Revisamos las resistencias restantes y encontramos dos de 820 ohmios.

Con estas completamos la conexión de los cinco LEDs.

### 16.2. Error de compilación en Arduino

El programa presentó un error porque utilizamos el nombre `B1`, que ya estaba definido internamente en Arduino.

Solucionamos el problema utilizando nombres como `SENSOR_B1`.

### 16.3. Problemas con la ubicación del archivo Python

Al descomprimir los archivos del proyecto, quedaron varias carpetas con nombres similares.

Por esta razón, Python inicialmente no encontraba el archivo `puente_ra32_modbus.py`.

Después de entrar en la carpeta correcta logramos ejecutarlo.

### 16.4. Problemas de conexión en CODESYS

En algunas pruebas CODESYS no encontraba el controlador o mostraba errores de comunicación.

Revisamos el funcionamiento de CODESYS Control Win y verificamos que Python tuviera activo el servidor Modbus TCP.

### 16.5. Errores en el programa PRG_ModbusSync

Inicialmente colocamos las instrucciones en la parte de declaraciones del programa.

Después las movimos a la sección de implementación.

También corregimos la declaración de las entradas B1, B2 y B3 de `PLC_PRG`.

Finalmente ordenamos correctamente los programas dentro de MainTask.

### 16.6. Implementación del control remoto

Al principio Ubidots solamente recibía información.

Para conseguir el control remoto agregamos las variables `nivel_objetivo` y `modo_remoto`, y configuramos los widgets correspondientes.

Después comprobamos que las órdenes llegaban al Arduino.

---

## 17. Resultados obtenidos

Al finalizar el proyecto conseguimos:

1. Recuperar el montaje físico basado en la RA 2.3.
2. Hacer funcionar cinco LEDs y tres sensores simulados.
3. Comunicar Arduino con Python mediante Modbus RTU.
4. Comunicar Python con CODESYS mediante Modbus TCP.
5. Sincronizar las entradas físicas con la visualización de CODESYS.
6. Publicar los valores del tanque en Ubidots.
7. Crear un dashboard IoT con indicadores y controles.
8. Cambiar el estado simulado desde Ubidots.
9. Regresar del modo remoto al modo local.
10. Validar el funcionamiento de los diferentes estados del tanque.

El resultado final fue un prototipo de gemelo digital que permite monitorear y controlar los estados simulados de un tanque químico.

---

## 18. Aprendizajes y limitaciones

### 18.1. ¿Qué aprendimos?

Esta actividad nos permitió entender mejor cómo se pueden conectar diferentes herramientas para desarrollar un sistema de automatización.

Aprendimos que Arduino puede recibir señales físicas y compartirlas con otros programas.

También entendimos que Python puede funcionar como un intermediario entre diferentes dispositivos y plataformas.

Con CODESYS logramos aprovechar la lógica Ladder que ya habíamos desarrollado, sin tener que crear todo nuevamente.

Finalmente, con Ubidots aprendimos que podemos visualizar y modificar los estados del proyecto desde un navegador.

Una de las partes que más nos llamó la atención fue ver que al mover un jumper en la protoboard, los indicadores también cambiaban en CODESYS y Ubidots.

### 18.2. Limitaciones

Nuestro proyecto tiene algunas limitaciones:

- Los sensores fueron simulados mediante jumpers.
- No utilizamos un tanque con agua real.
- El computador debe estar encendido para ejecutar Python.
- Ubidots necesita conexión a Internet.
- El control remoto modifica el estado simulado, pero no controla una bomba ni una válvula real.

### 18.3. Posibles mejoras

En el futuro podríamos:

1. Implementar sensores de nivel reales.
2. Agregar una bomba para llenar o vaciar un tanque.
3. Diseñar una visualización más realista en CODESYS.
4. Crear alarmas adicionales en Ubidots.
5. Almacenar datos históricos del nivel.
6. Utilizar un dispositivo con conexión directa a Internet.

---

## 19. Conclusiones

Con el desarrollo de esta actividad logramos transformar nuestro proyecto de automatización de la RA 2.3 en un gemelo digital conectado a una plataforma IoT.

Partimos de un montaje sencillo con Arduino Uno, tres entradas y cinco LEDs, y conseguimos integrarlo con Python, CODESYS y Ubidots.

La principal prueba fue comprobar que los cambios de los sensores físicos se reflejaban automáticamente en la visualización de CODESYS y en el dashboard de Ubidots.

Además, logramos implementar el control remoto, permitiendo seleccionar un nivel desde Internet y observar cómo respondían los indicadores físicos y virtuales.

Durante el proceso encontramos diferentes errores de programación, conexiones y configuración, pero pudimos solucionarlos mediante pruebas y ajustes.

Consideramos que cumplimos con el objetivo de la RA 3.2, ya que conseguimos conectar el sistema físico con su representación digital y demostrar comunicación en ambas direcciones.

Aunque el montaje es una simulación didáctica, nos permitió comprender cómo funcionan este tipo de sistemas y cómo se pueden integrar herramientas de automatización con plataformas IoT.
