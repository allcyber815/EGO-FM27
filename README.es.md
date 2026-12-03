# Extended Graphics Options (EGO) — FM27

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md)

EGO amplía las preferencias gráficas nativas de Football Manager 27 con controles avanzados de gráficos y rendimiento. Este repositorio contiene **únicamente versiones binarias**, no código fuente ni archivos del juego.

## Instalación

1. Cierra Football Manager 27.
2. Instala un cargador BepInEx IL2CPP compatible si aún no lo tienes.
3. Descarga el ZIP de la [última versión publicada](https://github.com/allcyber815/EGO-FM27/releases/latest) y extráelo en el directorio del juego.
4. Inicia FM normalmente. Consulta INSTALL.txt dentro del ZIP para ver las instrucciones de migración y restauración de la versión anterior.

La primera versión se auditó para Windows x64, FM 27.1.1+2511875 (compilación de Steam 26797085) y BepInEx 6.0.0-be.793.

## Actualizaciones

El actualizador de EGO busca actualizaciones una vez al iniciarse BepInEx, antes de cargar el mod principal. Verifica la firma ECDSA P-256 de update.json, el tamaño exacto y SHA-256 de la DLL, así como las huellas compatibles del juego y del cargador. No realiza comprobaciones periódicas de red durante la partida. Si una comprobación falla, la DLL instalada permanece sin cambios. Las opciones de actualización y restauración de versiones anteriores están disponibles en los ajustes de EGO.

[Descargar versiones](https://github.com/allcyber815/EGO-FM27/releases) · [Último manifiesto firmado](https://github.com/allcyber815/EGO-FM27/releases/latest/download/update.json)

EGO es un mod no oficial y no está afiliado a Sports Interactive ni a SEGA.
