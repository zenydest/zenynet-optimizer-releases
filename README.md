# ZenyNet Optimizer

Aplicación para Windows que analiza tu equipo y tu red, recomienda ajustes, los aplica con respaldo y permite revertirlos.

**[Descargar la última versión](https://github.com/zenydest/zenynet-optimizer-releases/releases/latest)**

- **`setup.exe`**: se instala y puede actualizarse desde la app.
- **`portable.exe`**: no se instala. Para actualizarla, descargá el archivo nuevo.

## Qué hace

- **Automático**: muestra sólo lo recomendado para tu equipo, con el valor actual y el nuevo.
- **Manual**: ves todos los ajustes, con el motivo de cada uno, y elegís cuáles aplicar.
- **Respaldo previo**: antes de tocar algo guarda cómo estaba. Si la conexión no vuelve, los cambios de Windows se deshacen solos.
- **Resultado medido**: después de optimizar te dice si la conexión quedó mejor, igual o peor. Si quedó peor, ofrece revertir en el momento.
- **Historial**: guarda cómo midió la conexión antes y después de cada cambio. Si usás el detector, también compara los cortes de los días de alrededor.
- **Diagnóstico**: un botón revisa la PC, el router, la salida a internet, el DNS y las páginas, y te dice dónde está el problema y qué hacer. No cambia nada y se puede guardar como informe.
- **Detector de cortes**: mide cada segundo mientras está encendido y anota cuándo se corta internet, cuánto dura y si falló tu red o el proveedor. Podés guardar un informe para adjuntar a un reclamo.
- **Latencia por horario**: con lo que mide el detector, muestra a qué hora del día anda peor la conexión. Necesita al menos 3 días de mediciones para comparar.
- **Segundo plano**: si lo activás, el detector sigue junto al reloj al cerrar la ventana y puede abrirse con Windows. Avisa cuando un corte dura más de 10 segundos y cuando vuelve internet.
- **Prueba de carga**: muestra cuánto se demora internet mientras se descarga o se sube, dónde se forma la espera y qué hacer. Usa servidores de Cloudflare y puede gastar hasta 750 MB: no la uses con datos móviles.
- **Prueba para juegos**: mide demora, variación y pérdida hasta siete regiones, y dice si el problema es tu red, la salida a internet o la distancia. Usa servidores de Amazon: tu juego puede usar otros.
- **Equipos conectados**: lista lo que hay en tu red, con nombre, marca y dirección, y puede avisarte si aparece un equipo nuevo. Algunos no responden y pueden faltar. No muestra cuánto internet usa cada uno.
- **Uso por programa**: muestra qué programas de esta PC están ocupando la red en el momento. Lee el nombre y la cantidad de datos, nunca el contenido, y no guarda nada.
- **Canales Wi-Fi**: dibuja las redes vecinas por canal y marca el tuyo y el menos cargado. Necesita una PC con Wi-Fi; Windows 11 puede pedir que actives Ubicación.
- **Descargas de Windows**: un ajuste opcional limita cuánto de tu conexión usan las actualizaciones en segundo plano. Se puede revertir. Windows Home podría no respetarlo.
- **Routers**: lee y ajusta el Wi-Fi en modelos compatibles. En el resto muestra una guía para hacerlo a mano.

## Antes de instalar

- Los archivos todavía no están firmados, así que Windows SmartScreen puede mostrar un aviso. Descargalos sólo desde esta página. GitHub muestra la suma SHA-256 de cada archivo en la versión.
- Aplicar cambios en Windows y ver el uso por programa piden permiso de administrador. El resto, no.
- Es una versión inicial. El control de routers Huawei HG8145X6-10 (panel ARTLF2) y OpenWrt se probó con equipos simulados: tomalo como experimental.

## Requisitos

Windows 10 u 11 de 64 bits.

## Privacidad

Los datos, respaldos, perfiles y la lista de equipos de tu red quedan en tu PC. La contraseña del router no se guarda. La app se conecta a internet para medir latencia, DNS y las pruebas que vos inicies (el diagnóstico abre la página de prueba de conexión de Microsoft), y a GitHub para buscar versiones nuevas; esto último se puede apagar.

---

© 2026 ZenyDest. Todos los derechos reservados. El código fuente no es público.
