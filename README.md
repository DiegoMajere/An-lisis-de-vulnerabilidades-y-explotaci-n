# 🛡️ ANÁLISIS DE VULNERABILIDADES Y EXPLOTACIÓN
## Metodología y Caso Práctico: Stack-Based Buffer Overflow en VulnServer

Este repositorio presenta una propuesta técnica que aborda la **Metodología de Análisis de Vulnerabilidades** y el ciclo completo del desarrollo de un *exploit*. El enfoque es proactivo y sistemático, demostrando la capacidad de investigar, realizar *reversing* y controlar el flujo de ejecución del código.

El caso práctico se centra en la explotación del servidor de pruebas **VulnServer**, culminando en la **Ejecución Remota de Código (RCE)**.

---

## Contenido

1. [Introducción y propósito](#1-introducción-y-propósito)
2. [Metodología de Análisis de vulnerabilidades y explotación](#2-metodología-de-análisis-de-vulnerabilidades-y-explotación)
    2.1. [Fases Metodológicas del Análisis](#21-fases-metodológicas-del-análisis)
    2.2. [Fuzzing: Descubrimiento Automatizado de Fallos](#22-fuzzing-descubrimiento-automatizado-de-fallos)
    2.3. [Análisis estático con IDA Free](#23-análisis-estático-con-ida-free)
3. [Entorno y Configuración del Laboratorio](#3-entorno-y-configuración-del-laboratorio)
    3.1. [Instalación de Herramientas de Análisis y Objetivo](#31-instalación-de-herramientas-de-análisis-y-objetivo)
4. [Explotación práctica](#4-explotación-práctica)
    4.1. [Descubrimiento y fuzzing](#41-descubrimiento-y-fuzzing)
    4.2. [Descubrimiento del Offset a EIP](#42-descubrimiento-del-offset-a-eip)
    4.3. [Control y verificación del EIP](#43-control-y-verificación-del-eip)
    4.4. [Identificación de Bad Characters](#44-identificación-de-bad-characters)
    4.5. [Búsqueda del JMP ESP y generación del Shellcode](#45-búsqueda-del-jmp-esp-y-generación-del-shellcode)

---

## 1. Introducción y propósito

Vamos a abordar el análisis de vulnerabilidades desde una perspectiva **técnica y proactiva**. Este enfoque busca una comprensión **profunda, sistemática y reproducible** de la cadena de explotación.

---

## 2. Metodología de Análisis de vulnerabilidades y explotación

La metodología se estructura en fases interdependientes: **Reconocimiento**, **Fuzzing** (Descubrimiento Automatizado), **Triaje** (Análisis Estático y Dinámico), y **Desarrollo del Exploit** (PoC).

### 2.1. Fases Metodológicas del Análisis

| Fase | Objetivo Principal | Herramientas Clave (Ejemplos) |
| :--- | :--- | :--- |
| **A. Reconocimiento y Descubrimiento** | Entender la superficie de ataque y el objetivo. | Escáneres de red/puertos (**Nmap**), documentación del *software*. |
| **B. Fuzzing** | Encontrar fallos de forma automática e inteligente. | Scripts **Python** (fuzzing custom). |
| **C. Triaje y Análisis Estático** | Determinar la causa raíz del fallo y su explotabilidad. | **IDA Free** (para *reversing*). |
| **D. Análisis Dinámico y Debugging** | Observar el *software* en ejecución para controlar el flujo. | **Immunity Debugger**, **Mona**, scripts Python. |
| **E. Desarrollo del Exploit (PoC)** | Convertir el fallo en una ejecución de código controlada. | Immunity Debugger / Mona, Lenguaje de programación (**Python**). |

### 2.2. Fuzzing: Descubrimiento Automatizado de Fallos

El *fuzzing* es una técnica esencial que pertenece a la fase de Descubrimiento Automatizado. Consiste en la inyección de una gran cantidad de **datos semi-aleatorios, inesperados o inválidos** (*fuzz*) en una interfaz de entrada del *software* con el objetivo de provocar un comportamiento anómalo.

El objetivo es forzar al *software* a ejecutar código que el desarrollador no anticipó, lo que puede exponer fallos lógicos o errores de corrupción de memoria (como **Buffer Overflows**), causando que el programa se cuelgue o *crashee*.

### 2.3. Análisis estático con IDA Free

La **ingeniería inversa estática** es la técnica de analizar el código binario sin ejecutarlo. Es vital para el triaje de fallos y para la investigación *0-days*.

1.  **Carga del Binario:** Cargamos `vulnserver.exe` en IDA. Aceptamos la configuración por defecto.

![carga vulnserver](/assets/Screenshots/IDA_vulnserver.png)
2.  **Identificación de Funciones:** En la ventana **'Functions'** vemos todas las rutinas. En **'Imports'** vemos las funciones que VulnServer utiliza de librerías externas (DLLs).

![functions vulnserver](/assets/Screenshots/IDA_Imports.png)

#### Análisis del Comando 'TRUN'
* **Strings:** En IDA, vamos a **View > Open subviews > Strings**, y utilizamos `Ctrl + F` para buscar la cadena de texto **TRUN**.

![busqueda TRUN](/assets/Screenshots/IDA_search_TRUN.png)
* **Referencias Cruzadas:** Hacemos doble clic sobre la dirección donde se almacena la cadena 'TRUN', y presionamos `Ctrl + X` para ver las referencias cruzadas. Esta lista nos lleva directamente a la **función (subrutina)** de VulnServer que contiene la lógica para manejar el comando 'TRUN'. Hacemos doble clic para entrar en esa función.

![Función TRUN](/assets/Screenshots/IDA_TRUN_funcion.png)
* **Pseudocódigo:** Accedemos a **View > Open Subviews > Generate pseudocode** para entender la lógica de alto nivel de la función, lo que nos ayuda a identificar dónde podría ocurrir el desbordamiento. Con esto y con el ensamblador podemos ir conociendo como funciona el binario.

![generación pseudocódigo](/assets/Screenshots/IDA_pseudocode.png)


---

## 3. Entorno y Configuración del Laboratorio

Esta sección describe la configuración del entorno de pruebas **aislado** y **reproducible**.

El laboratorio se implementó utilizando dos máquinas virtuales (VMs): una con **Windows 11** (Target y Debugger) y otra con **Kali Linux** (Attacker).

### 3.1. Instalación de Herramientas de Análisis y Objetivo

| Herramienta | Función | Notas de Instalación |
| :--- | :--- | :--- |
| **Objetivo: VulnServer** | Servidor TCP multiproceso vulnerable a Buffer Overflow (Puerto 9999). | Descargado y ejecutado en Windows 11. |
| **Immunity Debugger** | Análisis dinámico, control de ejecución, inspección de pila y registros. | Instalado con Python 2. |
| **Mona (Plugin)** | Crítico para automatizar el cálculo de *offsets*, búsqueda de *bad characters* y localización de *gadgets*. | El archivo `.py` de Mona debe copiarse en la carpeta `PyCommands` de Immunity. |
| **IDA Free** | Ingeniería inversa y análisis estático. | Herramienta principal para el triaje de *crashes*. |

### ⚠️ Nota instalación Mona en Immunity Debugger

Al abrir **Mona**(comando `!mona`) en **Immunity Debugger** nos da un error.

![Error Mona](/assets/Screenshots/Mona_intento.png)

Para solucionarlo debemos ir a la carpeta de instalación de **Immunity Debugger** y buscar la carpeta **PyCommands**. Ahí pegamos el archivo `.py` de **Mona**. 

![Carpeta PyCommands](/assets/Screenshots/Mona_pycommands.png)

Una vez hecho esto abrimos como administrador **Immunity Debugger** y volvemos a abrir **Mona**, ahora si funcionará.

![Solución Mona](/assets/Screenshots/Mona_open.png)

---

## 4. Explotación práctica

El caso práctico se centra en la explotación del comando **TRUN** de VulnServer.

### 4.1. Descubrimiento y fuzzing

1.  **Ejecución:** Abrimos VulnServer en la PowerShell de Windows.

![Vulnserver powershell](/assets/Screenshots/vulnserver_open.png)

2.  **Conexión:** Desde Kali Linux, confirmamos la conexión al puerto 9999 con `netcat`.

![Conexión Kali a vulnserver](/assets/Screenshots/Kali_connection.png)
![Conexión windows vulnserver](/assets/Screenshots/Vulnserver_conexion.png)
Listamos con `HELP` todos los comandos disponibles
![Conexión windows vulnserver](/assets/Screenshots/Kali_help_vuln.png)
---
### ⚠️ Prueba fuzzing manual

Podemos probar a hacer fuzzing manual con los comandos que están disponibles, esta es una manera muy lenta pero nos sirve como inicio.

![fuzzing manual](/assets/Screenshots/M6T1_TRUN.png)

---
3.  **Debugger:** Abrimos **Immunity Debugger**, vamos a `File > Attach > vulnserver` y presionamos `Play` para que esté corriendo.

![Vulnserver en Immunity](/assets/Screenshots/Immunity_debbuger_vulnserver_running.png)

4.  **Fuzzing:** Aunque el *fuzzing* manual es lento, utilizamos un *script* de Python que envía paquetes más largos de forma incremental sobre el comando `TRUN`.

![exploit fuzzing](/assets/Screenshots/vsc_fuzzing_explicacion.png)

Este script prepara un payload de `Aes` sobre el comando `TRUN` para ver si al enviarlo provoca un comportamiento anómalo. Es la base de un *fuzzing* tipo *buffer overflow test*, se envían paquetes más largos cada vez y observas si el servidor se cae o responde mal.

5.  **Crash:** Lanzamos el script y observamos que el servidor *crashea* al alcanzar aproximadamente **2200 bytes**, confirmando el desbordamiento de *buffer*.

![run exploit fuzzing](/assets/Screenshots/exploit_fuzzing_run.png)

![crasheo fuzzing](/assets/Screenshots/fuzzing_crash.png)

![exploit fuzzing immunity](/assets/Screenshots/immunity_fuzzing_crash.png)

### 4.2. Descubrimiento del Offset a EIP

El registro **EIP** (Instruction Pointer) almacena la dirección de la siguiente instrucción que la **CPU** debe ejecutar. En un *Stack-based Buffer Overflow*, el desbordamiento de *buffer* en la pila sobrescribe la **dirección de retorno** de la función. Cuando la función intenta retornar, utiliza esta dirección modificada para cargar el nuevo **EIP**, permitiendo al atacante redirigir el flujo del programa.

Para obtener **RCE**, debemos sobrescribir el registro **EIP** (Instruction Pointer) con una dirección que controlemos.

1.  **Patrón Cíclico:** Abrimos Mona y generamos un patrón cíclico único de **3000 bytes**: `!mona pattern_create 3000`. Garantizando que el **EIP** sea sobrescrito por una secuencia que nos permita calcular el *offset* exacto.

![patrón cíclico](/assets/Screenshots/Pattern_create.png)

**Mona** genera el patrón y lo guarda en un directorio elegido por nosotros.

2.  **Inyección:** Utilizamos un *script* de Python para inyectar este patrón cíclico sobre el comando `TRUN`.

![exploit patrón cíclico](/assets/Screenshots/pattern_exploit.png)

3.  **Identificación:** Observamos el panel de registros de Immunity para identificar el valor que ha sobrescrito el EIP.

![valor EIP](/assets/Screenshots/EIP_valor.png)

4.  **Cálculo:** Ahora para encontrar el valor del *offset+ usamos Mona con el valor del EIP: `!mona pattern_offset <valor EIP>`.

![valor offset](/assets/Screenshots/offset_valor.png)

5.  **Resultado:** El *offset* exacto es **2006** bytes, que es la longitud de relleno hasta sobrescribir el EIP.



### 4.3. Control y verificación del EIP

Para validar el *offset*, lanzamos un *exploit* que envía 2006 bytes de relleno(`Aes`) seguidos de **4 bytes de control** (`BBBB`).

![exploit control EIP](/assets/Screenshots/controlEIP_exploit.png)

* **Verificación:** Reiniciamos VulnServer en Immunity. Tras ejecutar el script, confirmamos que el registro **EIP** está sobrescrito con el valor **`BBBB` que es `42424242`**.

![EIP sobrescrito](/assets/Screenshots/EIP_sobrescrito.png)

* **Pila:** Observamos la pila para ver la sobrescritura del registro EIP.

![EIP pila](/assets/Screenshots/EIP_pila.png)



### 4.4. Identificación de Bad Characters

El objetivo es identificar cualquier byte que corrompa el *shellcode* (**bad characters**) y excluirlo del *payload* final.

1.  **Inyección:** Inyectamos una secuencia completa de 256 bytes (de `\x00` a `\xff`) inmediatamente después de sobrescribir el EIP.

![exploit bad characters](/assets/Screenshots/badcharacters_exploit.png)

2.  **Análisis:** Al lanzar el script el servidor chashea y el **EIP** muestra `42424242`. Observamos el registro **ESP** (Stack Pointer) y examinamos la memoria, si hacemos clic derecho en este valor y le damos a `Follow in Dump` podemos ver la secuencia de bytes en la memoria.

![ESP secuencia](/assets/Screenshots/ESP_badchar.png)

El **Null Byte (`\x00`)** es el primer *bad character* identificado, ya que las funciones de cadena lo interpretan como el fin de la carga útil.

3.  **Comparación Formal:**  Para automatizar esta tarea utilizamos **Mona** para comparar la memoria actual con el *bytearray* ideal, ya que puede haber otros caracteres que no sean tan claros como el nulo. 
Generamos el *bytearray* original sin el `\x00`.

![Mona creación bytearray](/assets/Screenshots/byrearray_generate.png)

Ahora hacemos la comparación formal usando la dirección de memoria **ESP**.

![Mona comparación](/assets/Screenshots/compare_bytearray.png)

4.  **Resultado:** Solo el **Null Byte (`\x00`)** resultó ser problemático en este caso.


### 4.5. Búsqueda del JMP ESP y generación del Shellcode

Necesitamos una dirección que contenga la instrucción **`JMP ESP`** (salto al puntero de la pila); al sobrescribir el registro **EIP** con esta dirección, forzamos al programa a ejecutar la primera instrucción que encuentra en la parte superior de la pila, donde estará nuestro *shellcode*

1.  **ASLR:** Buscamos un listado de todos los módulos cargados que **no tengan activada la protección ASLR** (`!mona modules`).

![Mona módulos](/assets/Screenshots/mona_modules.png)

2.  **Gadget:** Seleccionamos un módulo (`essfunc.dll`) e identificamos la dirección del `JMP ESP` (`0x625011af`).

![Dirección JMP ESP](/assets/Screenshots/mona_search_filter.png)

3.  **Prueba del Salto:** Enviamos el *payload* con el *offset*, la dirección **`JMP ESP`** en EIP, 10 NOPs (`\x90`) y 3 *breakpoints* (`\xCC`). El programa se detiene en la instrucción `INT3` (`\xCC`).

![exploit JMP ESP](/assets/Screenshots/exploit_jmpesp.png)
![detención Mona JMP ESP](/assets/Screenshots/mona_exploitJMP.png)

* **Confirmación:** Esto valida que nuestro *buffer* está en la pila y que la ejecución se redirige correctamente.



#### Ejecución Final: RCE
1.  **Shellcode:** Generamos el *shellcode* de conexión inversa (`reverse_tcp`) en Kali con `msfvenom`, excluyendo el *bad character* (`\x00`).

![generación shellcode](/assets/Screenshots/Generate_shellcode.png)

2.  **Listener:** Nos ponemos a la escucha con `netcat` en Kali.

![netcat Kali](/assets/Screenshots/Kali_connection.png)

3.  **Lanzamiento:** Ejecutamos el *script* final con el *shellcode* generado.

![exploit shellcode](/assets/Screenshots/script_shellcode.png)

4.  **RCE:** Se establece la conexión remota a la máquina Windows.

![Conexión remota](/assets/Screenshots/shellcode_final.png)

---