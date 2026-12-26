# ZenyNet Optimizer

Aplicación para Windows que analiza tu equipo y tu red, recomienda ajustes, los aplica con respaldo y permite revertirlos.

**[Descargar la última versión](https://github.com/zenydest/zenynet-optimizer-releases/releases/latest)**

- **`setup.exe`**: se instala y puede actualizarse desde la app.
- **`portable.exe`**: no se instala. Para actualizarla, descargá el archivo nuevo.

## Qué hace

- **Automático**: muestra sólo lo recomendado para tu equipo, con el valor actual y el nuevo.
- **Manual**: ves todos los ajustes, con el motivo de cada uno, y elegís cuáles aplicar.
- **Respaldo previo**: antes de tocar algo guarda cómo estaba. Si la conexión no vuelve, los cambios de Windows se deshacen solos.
- **Routers**: lee y ajusta el Wi-Fi en modelos compatibles. En el resto muestra una guía para hacerlo a mano.

## Antes de instalar

- Los archivos todavía no están firmados, así que Windows SmartScreen puede mostrar un aviso. Descargalos sólo desde esta página. GitHub muestra la suma SHA-256 de cada archivo en la versión.
- Aplicar cambios en Windows pide permiso de administrador. Analizar, no.
- Es una versión inicial. El control de routers Huawei HG8145X6-10 (panel ARTLF2) y OpenWrt se probó con equipos simulados: tomalo como experimental.

## Requisitos

Windows 10 u 11 de 64 bits.

## Privacidad

Los datos, respaldos y perfiles quedan en tu PC. La contraseña del router no se guarda. La app se conecta a internet para medir latencia y DNS, y a GitHub para buscar versiones nuevas; esto último se puede apagar.

---

© 2026 ZenyDest. Todos los derechos reservados. El código fuente no es público.
