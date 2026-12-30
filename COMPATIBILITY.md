# Compatibilidad y cobertura del catálogo

Revisión de referencia: 29/12/2026. Versiones del feed actualizadas automáticamente.
Los firmwares se indican según documentación de los autores e informes comunitarios; no se han probado todos los ELF.
Una versión nueva no implica que se hayan revisado de nuevo sus firmwares.

## Payloads incluidos

| Payload | Versión publicada | Compatibilidad y limitaciones |
| --- | --- | --- |
| [Kstuff-ng-p2k](https://github.com/Pharaoh2k/kstuff-ng-p2k/releases) | v1.06-p2k.3 | Release nueva o distinta sin revisión de firmware. Referencia anterior (v1.06-p2k.2): Firmware 1.00–14.42 declarado en la versión unificada v1.06-p2k.2; 14.00/14.10 tienen más pruebas. Experimental. No combinar variantes de Kstuff. |
| [ElNino Autoloader (eymenhuda)](https://github.com/eymenhuda/elnino-autoloader/releases) | elnino-v1.0.7 | Firmware 14.00–14.42 declarado en v1.0.7. Experimental: Levram1 sufrió un kernel panic al ejecutar el fork; causa no confirmada. |
| [BFpilot](https://github.com/ItsBlurf/BFpilot/releases) | v0.5.2 | Gestor de archivos y archivos comprimidos. Soporte de arranque hasta 14.42 desde v0.5.2; el autor indica que 14.23/14.40/14.42 aún no están confirmados en consola real. Experimental. Solo en redes de confianza. |
| [zftpd (FTP + Web)](https://github.com/seregonwar/zftpd/releases) | v1.8.1 | Servidor FTP y gestor de archivos web. El autor declara soporte PS5 hasta 14.42. Solo en redes de confianza. |
| [nanoDNS](https://github.com/drakmor/nanoDNS/releases) | 0.4a | Proxy DNS local para PS5. La publicación 0.4a declara compatibilidad 1.00–14.42. Consulta la documentación antes de cambiar la configuración de red. |
| [PS5 Cooling & System Center Pro](https://github.com/strongt1me/ps5-cooling-system-center-pro/releases) | v2.17.7 | Release nueva o distinta sin revisión de firmware. Referencia anterior (v2.17.6): Monitorización de temperatura y sistema. Firmware 1.00–14.42 declarado. No ejecutes varios controladores de ventiladores simultáneamente; consulta las limitaciones. |
| [Kstuff-NG original (14.xx)](https://github.com/EchoStretch/kstuff-ng/releases) | v1.06 | v1.06: ELF específico para 14.00/14.10/14.20/14.22/14.23/14.40/14.42. Algunas versiones tienen menos pruebas. No combinar con otros Kstuff. |
| [ElKerninoStuff (14.xx)](https://github.com/Fenix46/kstuff-ng-14.xx/releases) | v0.1.8 | Release nueva o distinta sin revisión de firmware. Referencia anterior (v0.1.7): 14.00–14.42 declarado en v0.1.7. Desarrollo experimental; se han comunicado problemas de reposo y estabilidad. No combinar con otros Kstuff. |
| [Kraken Mount](https://github.com/quer3q/kraken-mount/releases) | v0.6.4 | Gestor de biblioteca y montaje local. Soporte hasta 14.42 declarado desde v0.6.2; v0.6.4 es la versión revisada. No combinar con ShadowMountPlus. |
| [nexHEN (PS5)](https://github.com/ItsJokerZz/nexHEN/releases) | v1.50 | Entorno homebrew. v1.50 declara soporte PS5 14.00–14.42. Experimental; puede incorporar otros componentes y entrar en conflicto con ellos. No usar junto a otros HEN. |
| [PS5 PKG Manager](https://github.com/itsPLK/ps5-pkg-manager/releases) | v1.5.2 | v1.5.2 recompilada con SDK compatible con 14.42; la versión v1.5.1 del mirror de referencia no declara ese soporte. Solo contenido autorizado. |
| [PS5Upload](https://github.com/phantomptr/ps5upload/releases) | v14.0.18 | Versión nueva o distinta sin revisión de firmware. Referencia anterior (v14.0.14, v14.0.15): 14.xx: transferencias observadas en 14.42 con helper 14.0.2; las releases 14.0.14/15 tienen limitaciones y funciones sin verificar. Requiere cliente de la misma versión. |
| [PS5 App Dumper (14.xx sin confirmar)](https://github.com/EchoStretch/ps5-app-dumper/releases) | v2.10 | Beta solicitada; no consta soporte confirmado para 14.xx en esta publicación. Solo para archivos propios o autorizados. No ejecutar en automático. |
| [CheatRunner](https://github.com/notmaj0r/CheatRunner/releases) | v0.18.2 | v0.18.2 declara compatibilidad hasta 14.42. Solo en juegos locales y offline. |
| [PS5debug-NG](https://github.com/Pharaoh2k/ps5debug-NG/releases) | 1.3.5 | 14.00–14.42 con restricciones de depuración en consolas retail. No exponer el servicio a Internet. |
| [NeoEnabler](https://github.com/gasb07/NeoEnabler/releases) | v0.9.0 | Versión nueva o distinta sin revisión de firmware. Referencia anterior (v0.8.1): v0.8.1 añade soporte 14.42. Requiere PS Patch System compatible; el autor enlaza el fork 14.42v2, no el ELF original del mirror. Funciones sujetas a firmware y juego. |
| [WelcomeHubActivator (experimental)](https://github.com/ghost1372/WelcomeHubActivator/releases) | v1.4.0 | 14.40/14.42 experimentales. El autor informa de una base de datos reconstruida después de una prueba en 14.42; no se conoce la causa. Copia de seguridad recomendada. |
| [PrefBar (hasta 14.40)](https://github.com/X1NONs/PrefBar/releases) | v0.4.2 | Solo 14.00–14.40 experimental en la versión revisada. 14.42 no declarado; no usar en 14.42. |
| [ShadowMountPlus (beta)](https://github.com/drakmor/ShadowMountPlus/releases) | 1.17beta13b | Soporte ShellCore retail 14.00–14.42 añadido en el código el 22/12; esta beta tiene pruebas comunitarias limitadas. No combinar con Kraken Mount. |
| [PS5 Web File Manager](https://github.com/owendswang/ps5-web-file-manager/releases) | v1.18 | v1.18 recompilada con SDK hasta 14.42 según el autor; no equivale a todas las funciones probadas. Solo redes de confianza. |
| [PS5 Dump Forge](https://github.com/quer3q/ps5-dump-forge/releases) | v0.7.3 | Soporte de payload hasta 14.42 añadido en v0.7.2. Solo archivos propios o autorizados. |
| [ftpsrv (drakmor)](https://github.com/drakmor/ftpsrv/releases) | 1.16.1-ng | Esta versión del mirror declara 14.00–14.23. La beta 1.16.2-ng añade 14.40/14.42, pero no es la que ofrece el mirror actualmente. Solo redes de confianza. |
| [Garlic SaveMgr](https://github.com/earthonion/garlic-savemgr/releases) | v2.0.12 | v2.0.12 recompilada con SDK ca939c8, posterior al soporte de 14.42; no todas las operaciones están probadas. Haz copia de seguridad de las partidas. |
| [PS5Save (SDK hasta 14.22)](https://github.com/heni0xyz/PS5Save/releases) | v4 | v4 compilada con SDK v0.50: offsets para 14.00, 14.10, 14.20 y 14.22. 14.23/14.40/14.42 no incluidos en ese SDK. Funcionamiento en consola no verificado; haz copia de seguridad. |
| [ftpsrv original (14.23 parcial)](https://github.com/ps5-payload-dev/ftpsrv/releases) | v0.23 | Las notas de v0.23 mencionan soporte de una función en 14.23; arranque y todas las funciones no verificados. Informe comunitario de fallo en 14.42. Solo redes de confianza. |
| [elfldr (14.xx parcial)](https://github.com/ps5-payload-dev/elfldr/releases) | v0.28 | Compatibilidad parcial 14.xx: referencias a soporte desde 14.00; BFpilot advierte que v0.28 no incluye 14.23, 14.40 y 14.42. No sustituir el cargador activo. |
| [PS5 Web Browser Fullscreen (experimental)](https://github.com/owendswang/ps5-web-browser-fullscreen/releases) | v0.2 | Pre-release v0.2: correcciones experimentales para 13.20 y 14.10; menciona offsets corregidos para 14.42. No garantiza funcionamiento en los demás 14.xx. |
| [PS Patch System (fork 14.42)](https://github.com/TheaCriminal/ps-patch-system/releases) | 14.42v2 | Fork 14.42v2 recomendado en las notas de NeoEnabler v0.8.1. No es el ELF original de illusionyy; otros firmwares no verificados. Experimental. |
| [ftpsrv drakmor (14.42 beta)](https://github.com/drakmor/ftpsrv/releases) | 1.16.2-ng | Pre-release 1.16.2-ng declara soporte PS5 14.00–14.42. Alternativa experimental al ftpsrv estable. No ejecutar dos servidores FTP a la vez. Solo redes de confianza. |

## Revisión de todas las entradas de la fuente original

Fuente: [JSON público de itsPLK](https://itsplk.github.io/ps5-payloads-mirror/payloads_v2.json).
Entradas en la fuente: 42. Las no verificadas no se importan automáticamente.

| Payload original | Versión del mirror | Decisión / evidencia |
| --- | --- | --- |
| [ps5upload](https://github.com/phantomptr/ps5upload/releases) | v14.0.18 | Incluido: PS5Upload v14.0.18 (Versión nueva o distinta sin revisión de firmware. Referencia anterior (v14.0.14, v14.0.15): 14.xx: transferencias observadas en 14.42 con helper 14.0.2; las releases 14.0.14/15 tienen limitaciones y funciones sin verificar. Requiere cliente de la misma versión.) |
| [WebKit-Autoloader-Installer](https://github.com/itsPLK/ps5-webkit-autoloader/releases) | v0.9.1 | No incluido: 3.00–13.60 según su documentación; no se incluye en 14.xx. |
| [NeoEnabler](https://github.com/gasb07/NeoEnabler/releases) | v0.9.0 | Incluido: NeoEnabler v0.9.0 (Versión nueva o distinta sin revisión de firmware. Referencia anterior (v0.8.1): v0.8.1 añade soporte 14.42. Requiere PS Patch System compatible; el autor enlaza el fork 14.42v2, no el ELF original del mirror. Funciones sujetas a firmware y juego.) |
| [onionHEN](https://github.com/aydencharles/onionHEN/releases) | v1.1.0 | No incluido: v1.0.0-beta10 declara 4.03–13.60 explícitamente. |
| [ps4mount](https://github.com/gasb07/ps4mount/releases) | v0.8.1 | No incluido: El autor indica cualquier firmware con soporte de montaje compatible, pero su v0.8.0 se probó en 13.20 y no declara 14.xx concretamente; no se puede certificar el binario. |
| [ps5-date-time-sync](https://github.com/kerrdec97/ps5-date-time-sync/releases) | v1.1.0 | No incluido: v1.0.0 se compiló con SDK que incluye definiciones hasta 13.60. |
| [garlic-savemgr](https://github.com/earthonion/garlic-savemgr/releases) | v2.0.12 | Incluido: Garlic SaveMgr v2.0.12 (v2.0.12 recompilada con SDK ca939c8, posterior al soporte de 14.42; no todas las operaciones están probadas. Haz copia de seguridad de las partidas.) |
| [ps5-linux-loader](https://github.com/ps5-linux/ps5-linux-loader/releases) | v2.6 | No incluido: La documentación upstream excluye FW 14.00 o superior. |
| [pldmgr](https://github.com/itsPLK/pldmgr/releases) | v0.6.7 | No incluido: La fuente publicada ofrecía v0.6.6; v0.6.7 declara SDK 14.42. La documentación de Payload Manager limita las actualizaciones propias al repositorio oficial. No se duplica como payload instalable. |
| [PKG-Manager](https://github.com/itsPLK/ps5-pkg-manager/releases) | v1.5.2 | La fuente publicada puede ir por detrás: se consulta la release estable del autor, v1.5.2 declara soporte SDK hasta 14.42. Incluido: PS5 PKG Manager v1.5.2 (v1.5.2 recompilada con SDK compatible con 14.42; la versión v1.5.1 del mirror de referencia no declara ese soporte. Solo contenido autorizado.) |
| [CheatRunner](https://github.com/notmaj0r/CheatRunner/releases) | v0.18.2 | Incluido: CheatRunner v0.18.2 (v0.18.2 declara compatibilidad hasta 14.42. Solo en juegos locales y offline.) |
| [ps5debug-NG](https://github.com/Pharaoh2k/ps5debug-NG/releases) | 1.3.5 | Incluido: PS5debug-NG 1.3.5 (14.00–14.42 con restricciones de depuración en consolas retail. No exponer el servicio a Internet.) |
| [ps5-dump-forge](https://github.com/quer3q/ps5-dump-forge/releases) | v0.7.3 | Incluido: PS5 Dump Forge v0.7.3 (Soporte de payload hasta 14.42 añadido en v0.7.2. Solo archivos propios o autorizados.) |
| [PSWloader](https://github.com/mr-Native/PSWloader/releases) | v1.4.22 | No incluido: El autor mantiene y prueba PSWloader en PS5 Fat 13.60; no hay soporte 14.xx declarado. |
| [zftpd](https://github.com/seregonwar/zftpd/releases) | v1.8.1 | Incluido: zftpd (FTP + Web) v1.8.1 (Servidor FTP y gestor de archivos web. El autor declara soporte PS5 hasta 14.42. Solo en redes de confianza.) |
| [PrefBar](https://github.com/X1NONs/PrefBar/releases) | v0.4.2 | Incluido: PrefBar (hasta 14.40) v0.4.2 (Solo 14.00–14.40 experimental en la versión revisada. 14.42 no declarado; no usar en 14.42.) |
| [WelcomeHubActivator](https://github.com/ghost1372/WelcomeHubActivator/releases) | v1.4.0 | Incluido: WelcomeHubActivator (experimental) v1.4.0 (14.40/14.42 experimentales. El autor informa de una base de datos reconstruida después de una prueba en 14.42; no se conoce la causa. Copia de seguridad recomendada.) |
| [BFpilot](https://github.com/ItsBlurf/BFpilot/releases) | v0.5.2 | Incluido: BFpilot v0.5.2 (Gestor de archivos y archivos comprimidos. Soporte de arranque hasta 14.42 desde v0.5.2; el autor indica que 14.23/14.40/14.42 aún no están confirmados en consola real. Experimental. Solo en redes de confianza.) |
| [kstuff-ng](https://github.com/EchoStretch/kstuff-ng/releases) | v1.06 | El ELF v1.06 del mirror es para 13.60 o inferior; se selecciona el ELF oficial 14.xx. Incluido: Kstuff-NG original (14.xx) v1.06 (v1.06: ELF específico para 14.00/14.10/14.20/14.22/14.23/14.40/14.42. Algunas versiones tienen menos pruebas. No combinar con otros Kstuff.) |
| [nanoDNS](https://github.com/drakmor/nanoDNS/releases) | 0.4a | Incluido: nanoDNS 0.4a (Proxy DNS local para PS5. La publicación 0.4a declara compatibilidad 1.00–14.42. Consulta la documentación antes de cambiar la configuración de red.) |
| [ShadowMountPlus](https://github.com/drakmor/ShadowMountPlus/releases) | 1.17beta13b | Incluido: ShadowMountPlus (beta) 1.17beta13b (Soporte ShellCore retail 14.00–14.42 añadido en el código el 22/12; esta beta tiene pruebas comunitarias limitadas. No combinar con Kraken Mount.) |
| [ps5-web-file-manager](https://github.com/owendswang/ps5-web-file-manager/releases) | v1.18 | Incluido: PS5 Web File Manager v1.18 (v1.18 recompilada con SDK hasta 14.42 según el autor; no equivale a todas las funciones probadas. Solo redes de confianza.) |
| [ftpsrv-drakmor](https://github.com/drakmor/ftpsrv/releases) | 1.16.1-ng | La release del mirror llega a 14.23; como alternativa separada se consulta la beta 1.16.2-ng para 14.42. Incluido: ftpsrv (drakmor) 1.16.1-ng (Esta versión del mirror declara 14.00–14.23. La beta 1.16.2-ng añade 14.40/14.42, pero no es la que ofrece el mirror actualmente. Solo redes de confianza.); ftpsrv drakmor (14.42 beta) 1.16.2-ng (Pre-release 1.16.2-ng declara soporte PS5 14.00–14.42. Alternativa experimental al ftpsrv estable. No ejecutar dos servidores FTP a la vez. Solo redes de confianza.) |
| [ftpsrv](https://github.com/ps5-payload-dev/ftpsrv/releases) | v0.23 | Incluido: ftpsrv original (14.23 parcial) v0.23 (Las notas de v0.23 mencionan soporte de una función en 14.23; arranque y todas las funciones no verificados. Informe comunitario de fallo en 14.42. Solo redes de confianza.) |
| [ps5-exporter](https://github.com/Marice/ps5-exporter/releases) | v0.3.2 | No incluido: El autor documenta pruebas en PS5 Pro 13.60; otras versiones no verificadas. |
| [ps-patch-system](https://github.com/illusionyy/ps-patch-system/releases) | 48007192576 | El ELF original solo documenta 3.00–12.70; se utiliza, si está disponible, el fork 14.42v2 enlazado por NeoEnabler. Incluido: PS Patch System (fork 14.42) 14.42v2 (Fork 14.42v2 recomendado en las notas de NeoEnabler v0.8.1. No es el ELF original de illusionyy; otros firmwares no verificados. Experimental.) |
| [Disk Space Analyzer](https://github.com/igorwojda/ps5-disk-space-analyzer/releases) | v1.6.2 | No incluido: v1.6.2: soporte del navegador no demuestra soporte del ELF; se ha comunicado fallo de ejecución en 14.42. |
| [PS5Save](https://github.com/heni0xyz/PS5Save/releases) | v4 | Incluido: PS5Save (SDK hasta 14.22) v4 (v4 compilada con SDK v0.50: offsets para 14.00, 14.10, 14.20 y 14.22. 14.23/14.40/14.42 no incluidos en ese SDK. Funcionamiento en consola no verificado; haz copia de seguridad.) |
| [elfldr](https://github.com/ps5-payload-dev/elfldr/releases) | v0.28 | Incluido: elfldr (14.xx parcial) v0.28 (Compatibilidad parcial 14.xx: referencias a soporte desde 14.00; BFpilot advierte que v0.28 no incluye 14.23, 14.40 y 14.42. No sustituir el cargador activo.) |
| [orbit-play-ps5](https://github.com/saawant12/orbit-play-ps5/releases) | v0.8.1 | No incluido: v0.8.1: el autor solo confirma pruebas en 13.60. |
| [LiveShell](https://github.com/ZiZc3/LiveShell/releases) | v1.7.0 | No incluido: v1.7.0: no encontré soporte 14.xx en README o notas de release. |
| [ps5-web-browser-fullscreen](https://github.com/owendswang/ps5-web-browser-fullscreen/releases) | v0.1b | La v0.1b del mirror no declara 14.xx; se intenta elegir la pre-release v0.2 del mismo autor. Incluido: PS5 Web Browser Fullscreen (experimental) v0.2 (Pre-release v0.2: correcciones experimentales para 13.20 y 14.10; menciona offsets corregidos para 14.42. No garantiza funcionamiento en los demás 14.xx.) |
| [ps5-smbd](https://github.com/Marice/ps5-smbd/releases) | v0.3.0 | No incluido: v0.3.0: no encontré soporte 14.xx publicado por el autor. |
| [ps5-homeassistant](https://github.com/Marice/ps5-homeassistant/releases) | v0.3.0 | No incluido: v0.3.0: el autor documenta pruebas en una PS5 Pro 13.60; otras versiones no verificadas. |
| [ps5-app-dumper](https://github.com/EchoStretch/ps5-app-dumper/releases) | v2.10 | Incluido: PS5 App Dumper (14.xx sin confirmar) v2.10 (Beta solicitada; no consta soporte confirmado para 14.xx en esta publicación. Solo para archivos propios o autorizados. No ejecutar en automático.) |
| [kstuff-lite](https://github.com/EchoStretch/kstuff-lite/releases) | v1.11 | No incluido: v1.11 beta declara 1.00–13.60; no confundir con Kstuff-NG 14.xx. |
| [websrv](https://github.com/ps5-payload-dev/websrv/releases) | v0.34 | No incluido: v0.34 publicada en agosto, anterior a la incorporación de 14.xx al SDK; no se ha verificado 14.xx y se comunicó fallo de ejecución en 14.42. |
| [shsrv](https://github.com/ps5-payload-dev/shsrv/releases) | v0.20 | No incluido: v0.20 publicada en agosto, anterior a la incorporación de 14.xx al SDK; no se ha verificado 14.xx. |
| [klogsrv](https://github.com/ps5-payload-dev/klogsrv/releases) | v0.9 | No incluido: v0.9 publicada en agosto, anterior a la incorporación de 14.xx al SDK; no se ha verificado 14.xx. |
| [Lapy-JB-Daemon](https://github.com/itsPLK/PS5-Lapy-JB-Daemon/releases) | v1.2 | No incluido: El autor declara 3.00–12.00 para v1.2. |
| [BackPork](https://github.com/BestPig/BackPork/releases) | 0.1 | No incluido: 0.1: documentación describe parches para firmware 7.61, sin soporte 14.xx publicado. |
| [etaHEN](https://github.com/etaHEN/etaHEN/releases) | 2.5B | No incluido: El binario oficial del mirror no confirma 14.xx. Existe un fork distinto experimental que acepta exclusivamente 14.00 y 14.10; no se incluye como si fuera el original. |

## Publicaciones experimentales no resueltas en esta ejecución

Ninguna.

No se recomienda ejecutar ni acumular automáticamente todos estos payloads. Lee el README y las notas del autor.
