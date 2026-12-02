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

- Corrección del arranque del demonio y de la actualización manual de un equipo

# 26/01/2023

- Optimización de la actualización de los valores
- Selección del tipo de acción en las entradas/salidas: Toggle, Set On, Set Off

# 19/04/2022

- Corrección de la lectura de los valores analógicos

# 22/12/2021

- Compatibilidad con los IPX800 V4 conectados al IPX800 V5

# 17/12/2021

- Añadidos los comandos On/Off en las entradas/salidas
- Añadido el estado On/Off del X-Dimmer
- Separación entre comandos de estado y comandos de acción

# 26/11/2021

- Primera versión
