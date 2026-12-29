# Levram1 · PS5 Payloads Feed

Catálogo comunitario de payloads para PS5 Payload Manager, mantenido por **Levram1** y centrado en firmwares 14.xx.

## Añadir la fuente

Copia esta URL en la opción de añadir una nueva fuente de Payload Manager:

```text
https://raw.githubusercontent.com/Levram1/ps5-Payloads-feed/main/payloads.json
```

No necesitas una cuenta de GitHub ni un token para leer esta fuente pública.

## Cómo funciona

- GitHub Actions consulta cada hora (minuto 17) las releases de los autores y el [JSON original publicado por itsPLK](https://itsplk.github.io/ps5-payloads-mirror/payloads_v2.json). También se puede ejecutar manualmente.
- El feed publica `payloads.json`, `icons.json` y [COMPATIBILITY.md](COMPATIBILITY.md). Mantiene los enlaces de los autores o de itsPLK, las versiones, los iconos y las sumas SHA-256 cuando están disponibles.
- No se ejecutan payloads en la consola ni se compilan archivos ELF con la automatización. Este repositorio no vuelve a alojar los ELF.
- Se sincroniza una selección revisada de las 42 entradas. El JSON original no contiene una clasificación estructurada de firmware que permita seleccionar automáticamente futuros proyectos con garantías.
- Si aparece una nueva versión de una entrada seleccionada, se añade un aviso de versión sin revisar. Las releases experimentales concretas seleccionadas aparte se consultan por etiqueta; si ya no están disponibles o no hay un archivo inequívoco, se omiten, sin interrumpir la sincronización principal.
- Las actualizaciones del propio Payload Manager se realizan exclusivamente desde su fuente oficial, según su [documentación](https://github.com/itsPLK/ps5-payload-manager/blob/main/DEVELOPMENT.md).
- El informe automático incluye el estado de **todas** las entradas actuales de la fuente y el motivo de no inclusión cuando corresponda.

## Compatibilidad: revisión de las 42 entradas

**Revisión documental: 29 de diciembre de 2026.** La siguiente tabla utiliza las versiones que devolvía exactamente el JSON de GitHub Pages indicado arriba. Puede existir una release más reciente en el repositorio del autor. Cuando se elige una versión o variante diferente se indica expresamente.

**Leyenda:** ✅ incluido (soporte declarado, SDK compatible o evidencia comunitaria relevante); 🧪 incluido o variante seleccionada con soporte parcial/experimental; ⚠️ incluido a petición, sin confirmar 14.xx; ❌ no incluido; 🔗 actualizar desde la fuente oficial. No son certificaciones de funcionamiento real ni de seguridad.

En 14.xx hay siete firmwares relevantes: **14.00, 14.10, 14.20, 14.22, 14.23, 14.40 y 14.42**. No todos los payloads funcionan en todos los firmwares o modelos de consola.

| # | Payload de la fuente | Versión del JSON | Decisión y compatibilidad |
| --- | --- | --- | --- |
| 1 | [ps5upload](https://github.com/phantomptr/ps5upload/releases) | `v14.0.14` | ✅ PS5Upload: 14.xx; transferencias observadas en 14.42 con helper anterior. Las funciones de la v14.0.14 no están todas probadas y existen limitaciones. [Release](https://github.com/phantomptr/ps5upload/releases/tag/v14.0.14) · [Informe en consola](https://github.com/phantomptr/ps5upload/issues/1337). |
| 2 | [garlic-savemgr](https://github.com/earthonion/garlic-savemgr/releases) | `v2.0.12` | ✅ v2.0.12 se recompiló con SDK ca939c8, posterior al soporte de 14.42; no significa que todas las funciones estén probadas. [Release](https://github.com/earthonion/garlic-savemgr/releases/tag/v2.0.12) · [Cambio SDK 14.42](https://github.com/ps5-payload-dev/sdk/commit/dfcd88c5b30c6afd60a8ee771e46fef23e6a6aa0). |
| 3 | [ps5-linux-loader](https://github.com/ps5-linux/ps5-linux-loader/releases) | `v2.6` | ❌ El autor excluye firmwares 14.00 o superiores. |
| 4 | [CheatRunner](https://github.com/notmaj0r/CheatRunner/releases) | `v0.18.2` | ✅ v0.18.2 declara hasta 14.42; solo juegos locales y offline. |
| 5 | [ps5debug-NG](https://github.com/Pharaoh2k/ps5debug-NG/releases) | `1.3.5` | ✅ 14.00–14.42; hay restricciones de depuración en consolas retail. |
| 6 | [ps5-dump-forge](https://github.com/quer3q/ps5-dump-forge/releases) | `v0.7.3` | ✅ Soporte hasta 14.42 añadido en v0.7.2; el mirror ofrece v0.7.3. |
| 7 | [NeoEnabler](https://github.com/gasb07/NeoEnabler/releases) | `v0.8.1` | ✅ v0.8.1 añade 14.42; requiere una variante de PS Patch System compatible, indicada más abajo. [Release](https://github.com/gasb07/NeoEnabler/releases/tag/v0.8.1). |
| 8 | [PSWloader](https://github.com/mr-Native/PSWloader/releases) | `v1.4.22` | ❌ El autor documenta pruebas y mantenimiento en una PS5 Fat 13.60, no 14.xx. |
| 9 | [zftpd](https://github.com/seregonwar/zftpd/releases) | `v1.8.1` | ✅ Hasta 14.42 según el autor; se consulta directamente la release estable. |
| 10 | [PrefBar](https://github.com/X1NONs/PrefBar/releases) | `v0.4.2` | 🧪 v0.4.2 declara **14.00–14.40 experimental**; no 14.42. [Release](https://github.com/X1NONs/PrefBar/releases/tag/v0.4.2). |
| 11 | [WelcomeHubActivator](https://github.com/ghost1372/WelcomeHubActivator/releases) | `v1.4.0` | 🧪 14.xx experimental; v1.4.0 añade 14.40/14.42. Se informó de reconstrucción de base de datos tras una prueba; causa no confirmada. |
| 12 | [BFpilot](https://github.com/ItsBlurf/BFpilot/releases) | `v0.5.2` | 🧪 Hasta 14.42 desde v0.5.2; el autor indica que 14.23, 14.40 y 14.42 no se han confirmado en consola real. [Release](https://github.com/ItsBlurf/BFpilot/releases/tag/v0.5.2). |
| 13 | [kstuff-ng](https://github.com/EchoStretch/kstuff-ng/releases) | `v1.06` | ✅ Se reemplaza el ELF del mirror, destinado a 13.60 o inferior, por el **kstuff-14xx.elf** oficial de v1.06, para 14.00–14.42. [Release](https://github.com/EchoStretch/kstuff-ng/releases/tag/v1.06). |
| 14 | [nanoDNS](https://github.com/drakmor/nanoDNS/releases) | `0.4a` | ✅ 1.00–14.42 declarado en 0.4a. |
| 15 | [ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus/releases) | `1.17beta13b` | 🧪 Beta; el código añadió soporte ShellCore retail 14.00–14.42 el 22/12; pruebas comunitarias limitadas. No combinar con Kraken Mount. |
| 16 | [ps5-web-file-manager](https://github.com/owendswang/ps5-web-file-manager/releases) | `v1.18` | ✅ v1.18 recompilada con SDK compatible hasta 14.42 según el autor; funciones no verificadas en todos los modelos. |
| 17 | [ftpsrv-drakmor](https://github.com/drakmor/ftpsrv/releases) | `1.16.1-ng` | 🧪 1.16.1-ng declara **14.00–14.23**. Se añade aparte la pre-release 1.16.2-ng con 14.00–14.42 si se encuentra su ELF PS5. [Releases](https://github.com/drakmor/ftpsrv/releases). |
| 18 | [onionHEN](https://github.com/aydencharles/onionHEN/releases) | `v1.0.0-beta10` | ❌ beta10 declara expresamente 4.03–13.60. [Release](https://github.com/aydencharles/onionHEN/releases/tag/v1.0.0-beta10). |
| 19 | [ftpsrv](https://github.com/ps5-payload-dev/ftpsrv/releases) | `v0.23` | 🧪 v0.23 menciona soporte de una función para **14.23**, no certifica el arranque en todos los 14.xx; hay un informe de fallo en 14.42. [Release](https://github.com/ps5-payload-dev/ftpsrv/releases/tag/v0.23) · [Incidencia](https://github.com/BreadJS/elnino/issues/76). |
| 20 | [ps5-exporter](https://github.com/Marice/ps5-exporter/releases) | `v0.3.2` | ❌ El autor solo confirma pruebas en PS5 Pro 13.60; otras versiones no verificadas. |
| 21 | [ps-patch-system](https://github.com/illusionyy/ps-patch-system/releases) | `48007192576` | 🧪 El original documenta 3.00–12.70; se consulta aparte el fork experimental 14.42v2 recomendado por NeoEnabler, si hay un ELF inequívoco. [Fork](https://github.com/TheaCriminal/ps-patch-system/releases/tag/14.42v2). |
| 22 | [WebKit-Autoloader-Installer](https://github.com/itsPLK/ps5-webkit-autoloader/releases) | `v0.9.0` | ❌ El autoloader original documenta 3.00–13.60; no confundir con ElNino de eymenhuda. |
| 23 | [pldmgr](https://github.com/itsPLK/pldmgr/releases) | `v0.6.6` | 🔗 v0.6.7 añade soporte SDK hasta 14.42. La **autoactualización está restringida a la fuente oficial**, por lo que no se duplica como payload instalable. [Release](https://github.com/itsPLK/ps5-payload-manager/releases/tag/v0.6.7) · [Documentación](https://github.com/itsPLK/ps5-payload-manager/blob/main/DEVELOPMENT.md). |
| 24 | [Disk Space Analyzer](https://github.com/igorwojda/ps5-disk-space-analyzer/releases) | `v1.6.2` | ❌ El soporte de la interfaz web no demuestra el soporte del ELF; no se ha verificado 14.xx y se comunicó fallo de v1.6.2 en 14.42. |
| 25 | [PS5Save](https://github.com/heni0xyz/PS5Save/releases) | `v4` | 🧪 v4 usa SDK v0.50, con offsets para **14.00, 14.10, 14.20 y 14.22**; ese SDK no incluye 14.23/14.40/14.42. Sin pruebas completas de la aplicación. [Release](https://github.com/heni0xyz/PS5Save/releases/tag/v4) · [SDK v0.50](https://github.com/ps5-payload-dev/sdk/releases/tag/v0.50). |
| 26 | [elfldr](https://github.com/ps5-payload-dev/elfldr/releases) | `v0.28` | 🧪 Referencias a soporte parcial 14.xx desde 14.00; BFpilot indica que v0.28 no incluye **14.23, 14.40 y 14.42**. No sustituir el cargador activo. [Notas de BFpilot](https://github.com/ItsBlurf/BFpilot/releases/tag/v0.5.2). |
| 27 | [orbit-play-ps5](https://github.com/saawant12/orbit-play-ps5/releases) | `v0.8.1` | ❌ El autor solo confirma pruebas en 13.60. |
| 28 | [ps4mount](https://github.com/gasb07/ps4mount/releases) | `v0.8.0` | ❌ El autor indica que depende de un entorno compatible; no encontré comprobación específica de 14.xx para el ELF v0.8.0. La documentación menciona pruebas en 13.20. |
| 29 | [LiveShell](https://github.com/ZiZc3/LiveShell/releases) | `v1.7.0` | ❌ Sin soporte 14.xx documentado en las notas de v1.7.0. |
| 30 | [ps5-web-browser-fullscreen](https://github.com/owendswang/ps5-web-browser-fullscreen/releases) | `v0.1b` | 🧪 Se selecciona por separado la pre-release v0.2 del mismo autor si está disponible: ajustes experimentales de **13.20 y 14.10**, con referencia a offsets corregidos para 14.42; no es una garantía de funcionamiento. [Release](https://github.com/owendswang/ps5-web-browser-fullscreen/releases/tag/v0.2). |
| 31 | [ps5-smbd](https://github.com/Marice/ps5-smbd/releases) | `v0.3.0` | ❌ No encontré soporte 14.xx publicado por el autor para v0.3.0. |
| 32 | [ps5-homeassistant](https://github.com/Marice/ps5-homeassistant/releases) | `v0.3.0` | ❌ El autor confirma pruebas en PS5 Pro 13.60; otras versiones no verificadas. |
| 33 | [PKG-Manager](https://github.com/itsPLK/ps5-pkg-manager/releases) | `v1.5.1` | ✅ Se obtiene directamente v1.5.2 (o la última estable), cuya release declara SDK 14.42. La versión v1.5.1 de la fuente publicada no lo declara. [Release](https://github.com/itsPLK/ps5-pkg-manager/releases/tag/v1.5.2). |
| 34 | [ps5-app-dumper](https://github.com/EchoStretch/ps5-app-dumper/releases) | `v2.10` | ⚠️ **14.xx sin confirmar** en v2.10 beta. Se conserva por petición expresa anterior, no como compatible verificado. Solo contenido propio o autorizado. |
| 35 | [kstuff-lite](https://github.com/EchoStretch/kstuff-lite/releases) | `v1.11` | ❌ v1.11 beta declara 1.00–13.60. [Release](https://github.com/EchoStretch/kstuff-lite/releases/tag/v1.11). |
| 36 | [ps5-date-time-sync](https://github.com/kerrdec97/ps5-date-time-sync/releases) | `v1.0.0` | ❌ El ELF publicado usa SDK con definiciones hasta 13.60. |
| 37 | [websrv](https://github.com/ps5-payload-dev/websrv/releases) | `v0.34` | ❌ Release de agosto, anterior al soporte 14.xx del SDK; informe de fallo en 14.42. |
| 38 | [shsrv](https://github.com/ps5-payload-dev/shsrv/releases) | `v0.20` | ❌ Release de agosto, anterior al soporte 14.xx del SDK; no verificado. |
| 39 | [klogsrv](https://github.com/ps5-payload-dev/klogsrv/releases) | `v0.9` | ❌ Release de agosto, anterior al soporte 14.xx del SDK; no verificado. |
| 40 | [Lapy-JB-Daemon](https://github.com/itsPLK/PS5-Lapy-JB-Daemon/releases) | `v1.2` | ❌ El autor declara 3.00–12.00. |
| 41 | [BackPork](https://github.com/BestPig/BackPork/releases) | `0.1` | ❌ Parches documentados para 7.61; no encontré soporte 14.xx en la publicación 0.1. |
| 42 | [etaHEN](https://github.com/etaHEN/etaHEN/releases) | `2.5B` | ❌ El ELF/BIN oficial 2.5B no declara soporte 14.xx. Existe un [fork comunitario separado](https://github.com/GronedWaffel/etahen-11.00-13.60/releases/tag/v2.5B-14x-experimental.1) que solo acepta **14.00 y 14.10**, experimental y no probado independientemente por su mantenedor. No se importa como el original. |

## Payloads adicionales conservados

Estos proyectos no estaban entre las 42 entradas del JSON original; se mantienen en el feed porque ya formaban parte de la selección solicitada.

| Payload | Versión revisada | Compatibilidad |
| --- | --- | --- |
| [Kstuff-ng-p2k](https://github.com/Pharaoh2k/kstuff-ng-p2k/releases) | v1.06-p2k.2 | 1.00–14.42 declarado; más pruebas en 14.00 y 14.10. |
| [ElKerninoStuff](https://github.com/Fenix46/kstuff-ng-14.xx/releases) | v0.1.7 | 14.00–14.42, experimental. |
| [ElNino Autoloader de eymenhuda](https://github.com/eymenhuda/elnino-autoloader/releases) | v1.0.7 | 14.00–14.42 declarado; leer el aviso de kernel panic. |
| [nexHEN](https://github.com/ItsJokerZz/nexHEN/releases/tag/v1.50) | v1.50 | 14.00–14.42 declarado para PS5. |
| [Kraken Mount](https://github.com/quer3q/kraken-mount/releases) | v0.6.4 | Hasta 14.42 declarado desde v0.6.2. |
| [PS5 Cooling & System Center Pro](https://github.com/strongt1me/ps5-cooling-system-center-pro/releases) | v2.17.6 | Hasta 14.42 declarado; no combinar controladores de ventilador. |

La selección inicial prevé **26 entradas principales y hasta 3 variantes experimentales**, 29 en total si sus archivos pueden resolverse. Se comprobaron los nombres de los ELF de las tres variantes: `web-browser-fullscreen-test13.elf`, `patch-bundle-loader-prospero.elf` y `ftpsrv-ps5.elf`, en sus respectivas publicaciones oficiales. El número real publicado puede variar; [COMPATIBILITY.md](COMPATIBILITY.md) se genera en cada sincronización. Una variante experimental no disponible se omite; no se sustituye por otro ELF sin verificar.

## ⚠️ Advertencia sobre estabilidad

**En mi caso (Levram1), al ejecutar el fork de ElNino de eymenhuda en mi PS5 sufrí un kernel panic.** Es una experiencia personal; no he confirmado la causa exacta ni significa que vaya a ocurrir en todas las consolas. Los payloads de 14.xx aún pueden producir bloqueos, errores o reinicios.

Comprueba siempre el firmware exacto, el modelo de consola y las notas del autor. Guarda una copia de seguridad de tus datos. No añadas todos los payloads juntos al autoloader. Las variantes de Kstuff son alternativas, igual que los HEN o los gestores de montaje. No combines controladores de ventilador, loaders ni servidores redundantes. No expongas servicios FTP, web o de depuración a Internet.

La presencia de un firmware en el SDK no asegura que todas las funciones del payload trabajen correctamente. Usa solo dispositivos, aplicaciones y archivos propios o para los que tengas autorización. Este catálogo no incluye juegos ni contenido protegido de terceros.

## Créditos

Gracias a [itsPLK](https://github.com/itsPLK) por Payload Manager y su catálogo público, y a todos los desarrolladores y colaboradores de los proyectos enlazados en la tabla.

Los payloads y sus marcas pertenecen a los respectivos autores y conservan sus licencias originales. Los iconos del mirror proceden de dicho catálogo; los iconos adicionales son identificadores gráficos propios del feed, no necesariamente logotipos oficiales. Para consultar licencias, documentación, cambios o comunicar problemas, visita el repositorio del autor.

**Levram1 mantiene únicamente la selección y sincronización de este catálogo.** No es el desarrollador ni el responsable de los payloads externos.
