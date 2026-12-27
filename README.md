# Lumen: versiones

Archivos para instalar y actualizar el robot Lumen. El robot revisa este lugar una vez al día y, si hay una versión nueva, la app ofrece instalarla en Ajustes → Actualizar.

En cada versión, dentro de [Releases](../../releases/latest):

- `lumen-app.bin`: la actualización. Es lo que descarga el robot. Por cable se graba en `0x20000` y no borra nada.
- `lumen-firmware.bin`: completo, para un robot nuevo. Por cable se graba en `0x0` y borra el wifi y los datos.
- `version.txt`: el número de la versión.

El firmware usa [xiaozhi-esp32](https://github.com/78/xiaozhi-esp32) (licencia MIT) y otros componentes de código abierto; sus avisos están en [LICENCIAS.md](LICENCIAS.md).
