# Registro de cambios IPX 800 V5

>**IMPORTANTE**
>
>Como recordatorio si no hay información sobre la actualización, significa que solo se refiere a la actualización de documentación, traducción o texto

# Versión 1.2.1 – diciembre de 2026

- Los comandos existentes ya no se modifican al actualizar el plugin o al guardar un equipo: se conservan el nombre, el tipo y el tipo de acción (Toggle, Set On, Set Off) personalizados
- Solo los comandos nuevos reciben el nombre definido en el IPX800 V5 y el tipo de acción Toggle por defecto

# Versión 1.2.0 – 19/09/2025

- Compatibilidad con Debian 12 / PHP 8: corrección de la parada del demonio (error "Non-static method GCE_IPX800V5::get() cannot be called statically")
- Eliminación de una cabecera HTTP no válida en los comandos enviados al IPX800 V5

# 27/12/2023

- Corrección del arranque del demonio

# 22/12/2023

- Corrección de un error en el centro de mensajes debido a una errata (slef → self)

# 12/12/2023

- Optimización de la actualización del valor de los comandos (evita una espera de unos 2 minutos en cada actualización)
- Añadido el campo Estado

# 19/04/2022 – Primera versión estable

- Corrección de la lectura de los valores analógicos

# 22/12/2021 – Beta

- Compatibilidad con los IPX800 V4 conectados al IPX800 V5

# 17/12/2021 – Beta

- Añadidos los comandos On/Off en las entradas/salidas
- Añadido el estado On/Off del X-Dimmer
- Separación entre comandos de estado y comandos de acción

# 26/11/2021 – Primera versión beta

- Control de las IO
- Control de los valores analógicos
- Creación de los presets
