# Plugin GCE IPX800 V5

Este plugin permite controlar un **IPX800 V5** de GCE Electronics y sus extensiones desde Jeedom: control de las salidas y lectura del estado de las entradas, salidas y valores analógicos.

# Requisitos

- Un IPX800 V5 accesible desde Jeedom en la red local
- Una clave API creada en la interfaz del IPX800 V5
- Jeedom V4, en Debian 11 o Debian 12 (versión 1.2.0 o superior del plugin)

# Configuración del plugin

Tras instalar el plugin desde el Market, actívelo.

- **Frecuencia de consulta en segundos**: intervalo entre dos consultas del IPX800 V5 por el demonio (1 segundo por defecto). Aumente este valor para reducir la carga del IPX800 V5.

> **Importante**
>
> Tras modificar la frecuencia, reinicie el demonio para que se tenga en cuenta.

La página de configuración muestra también el estado del demonio que consulta periódicamente los IPX800 V5.

# Añadir un equipo

Los equipos están disponibles en **Plugins > Protocolo domótico > GCE IPX800V5**. Haga clic en **Añadir** y complete:

- **Nombre del equipo IPX800**: nombre del equipo en Jeedom
- **Objeto padre**: objeto al que pertenece el equipo
- **Activar**: activa el equipo
- **Visible**: muestra el equipo en el dashboard
- **Categoría**: categorías del equipo
- **IP**: dirección IP del IPX800 V5. Si el IPX800 V5 no utiliza el puerto 80, añada el puerto a continuación (ejemplo: `192.168.1.1:3552`)
- **Clave API**: «API Key» creada en la interfaz del IPX800 V5

Cree un equipo por cada IPX800 V5.

# Creación automática de los comandos

La pestaña **Equipo** ofrece cuatro grupos de casillas:

- **Comandos IPX por defecto**: relés, entradas digitales, entradas analógicas, colectores abiertos del IPX800 V5
- **Comandos IPX800 V4 por defecto**: IPX800 V4 conectados al IPX800 V5
- **Comandos de objetos por defecto**: Ping Watchdog, Termostato, Contador
- **Comandos de extensiones por defecto**: X-8R, X-8D, X-24D, X-4VR, X-4FP, X-Dimmer, X-PWM, X-THL, X-010V, X-200, X-400. Para cada extensión, marque la instancia y luego los canales deseados (o **Canal All**).

Al guardar el equipo, el plugin consulta el IPX800 V5 y crea los comandos correspondientes, con los nombres definidos en el IPX800 V5. Los comandos de acción de las salidas se crean en modo **Toggle**.

> **Nota**
>
> La creación automática solo funciona si el IPX800 V5 responde, si la IP y la clave API son válidas y si el elemento existe en el IPX800 V5. Ejemplo: si marca X4VR, X4VR 0 y el canal 1, los comandos solo se crearán si la extensión X-4VR n.º 0 está declarada en el IPX800 V5.

> **Importante**
>
> Desde la versión 1.2.1, los comandos existentes ya no se modifican al guardar el equipo o al actualizar el plugin: puede renombrarlos y cambiar su tipo de acción (Toggle, Set On, Set Off) sin perder sus ajustes.

> **Importante**
>
> Desmarcar una casilla elimina los comandos correspondientes. Los escenarios y virtuales que los utilicen deberán actualizarse.

# Comandos manuales

En la pestaña **Comandos**, también puede crear los comandos manualmente.

## Info

- **IO**: estado de una entrada/salida digital, con su **IO id**
- **Analog**: valor de una entrada analógica, con su **Analog ID**

## Acción

- **IO**: control de una salida, con su **IO id** y el tipo de acción:
  - **Toggle**: invierte el estado de la salida
  - **Set On**: pone la salida a 1
  - **Set Off**: pone la salida a 0
- **Analog**: asigna un **Valor** a una variable analógica, con su **Analog id**

Los identificadores (`_id`) de las IO y de las variables analógicas son los de la API del IPX800 V5 (`/api/core/io` y `/api/core/ana`).

# Soporte

Para cualquier pregunta, visite el [foro de GCE Electronics](https://forum.gce-electronics.com), categoría Tarjetas Ethernet IPX800.
