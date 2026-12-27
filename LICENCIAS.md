# Licencias de terceros

Este firmware incluye software y recursos de terceros. Estos avisos deben acompañar al producto (manual, app o página web).

| Componente | Licencia | Notas |
|---|---|---|
| [Xiaozhi ESP32](https://github.com/78/xiaozhi-esp32) | MIT | Base del firmware. Incluir el aviso de copyright y el texto de `LICENSE`. |
| [ESP-IDF](https://github.com/espressif/esp-idf) | Apache 2.0 | Conservar los archivos NOTICE si existen. |
| [LVGL](https://lvgl.io) | MIT | Interfaz gráfica. |
| esp-sr (Espressif) | Licencia MIT de Espressif | Solo se permite usar en chips de Espressif (el robot usa ESP32-S3). |
| [FreeType](https://freetype.org) | FreeType License (FTL) | Pide mencionarlo: "Portions of this software are copyright © The FreeType Project (www.freetype.org). All rights reserved." |
| Opus | BSD | Códec de audio. |
| cJSON | MIT | |
| [Manrope](https://fonts.google.com/specimen/Manrope) | SIL Open Font License 1.1 | Se puede incluir en productos comerciales; no se puede vender la fuente por sí sola. |
| [Lucide](https://lucide.dev) | ISC | Íconos. |

**Marca:** la licencia MIT no da derecho a usar el nombre "Xiaozhi". El producto usa la marca configurada en `CONFIG_DEVICE_BRAND_NAME`.

**Voces:** los mensajes del sistema en español se generaron con Gemini (voz Leda); revisar los términos de uso de Google para audio generado antes de vender.

> Resumen preparado a partir de las licencias de cada proyecto; no es asesoría legal.
