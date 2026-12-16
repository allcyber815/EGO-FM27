# Extended Graphics Options (EGO) — FM27

[English](README.md) · [한국어](README.ko.md) · [简体中文](README.zh-CN.md) · [Español](README.es.md)

**Más control sobre el aspecto y el ritmo de Football Manager 27.**

EGO añade opciones avanzadas de gráficos, rendimiento, cámara y reproducción directamente a las preferencias originales de FM27. Ajusta la imagen del partido a tu gusto, compara configuraciones gráficas sin perder de vista el terreno de juego y amplía los controles de cámara y velocidad del juego.

[**Descargar v0.9.7 (ZIP)**](https://github.com/allcyber815/EGO-FM27/releases/download/v0.9.7/EGO-FM27-v0.9.7.zip) · [Última versión](https://github.com/allcyber815/EGO-FM27/releases/latest) · [Historial de versiones](https://github.com/allcyber815/EGO-FM27/releases)

Windows x64 · FM27 27.2.1 · Steam y PC Game Pass · Requiere BepInEx IL2CPP

![Vista previa en directo de EGO con los ajustes gráficos al lado del partido en 3D](assets/screenshots/live-preview.webp)

*Vista previa en directo: ajusta los gráficos sin perder de vista el partido.*

## Gráficos y rendimiento

La ventana de EGO agrupa los ajustes relacionados, ofrece ayuda para las opciones avanzadas y muestra sus valores o estados efectivos cuando están disponibles.

- **Frecuencia de imagen y renderizado:** límites de FPS independientes dentro y fuera del partido, entrada directa de 1–1000 FPS, sincronización vertical, escala de renderizado, FSR 1, antialiasing, filtrado de texturas y LOD.
- **Iluminación y sombras:** luces adicionales, resolución de mapas de sombras, distancia y cascadas de sombras, sombras suaves, Umbra e iluminación global (GI).
- **Estadio y césped:** densidad, detalle y sombras del público, césped 3D detallado y distancia de visibilidad, texturas del campo, ciudad circundante, objetos del entorno, vallas de vídeo y efectos meteorológicos.
- **Posprocesado y color:** exposición, contraste, saturación, temperatura de color, nitidez, resplandor, profundidad de campo y más.

![Ventana ampliada de EGO con las opciones del estadio y sus valores actuales](assets/screenshots/graphics-options.webp)

*Vista ampliada: explora las categorías y consulta los valores del juego junto con los ajustes del mod.*

**Dos modos de ventana:** usa la vista ampliada para explorar los ajustes o la vista previa en directo para mantener visible el terreno de juego. Recuerda tus ajustes gráficos ampliados y alterna entre la configuración anterior y la modificada para realizar una comparación A/B. Restablece una categoría o todos los ajustes gráficos ampliados sin restablecer las preferencias gráficas nativas. El juego base, el estadio y los ajustes del mod se excluyen de la comparación A/B.

**Nota sobre rendimiento:** un límite de FPS no garantiza alcanzar esa frecuencia. Los resultados dependen del hardware, la escena y los ajustes. Los cambios del estadio requieren los recursos nativos correspondientes.

### Informes de errores y caídas puntuales de FPS

En **Opciones gráficas EGO → Opciones del juego base → Informes de errores**, selecciona **Desactivado (reiniciar)** y reinicia FM. Así, el juego omite el inicio del sistema de informes automáticos de Backtrace y el registro de sus eventos de diagnóstico. Si la gestión de informes repetidos u otras tareas de Backtrace contribuyen a los tirones, desactivarlo puede aliviar las caídas puntuales de FPS al reanudarse el partido tras una falta o un balón fuera, o al cambiar de pantalla. No garantiza un aumento de los FPS medios ni resuelve tirones debidos a otras causas.

Si no hay una elección guardada, EGO desactiva esta opción de forma predeterminada. Se conservan los registros habituales de EGO y BepInEx y los archivos de informes existentes. No afecta a otros datos de telemetría ni a los volcados del sistema operativo. Para volver a usar Backtrace al diagnosticar un problema, selecciona **Valor del juego** y reinicia FM.

## Cámara y reproducción del partido

![Preferencias nativas del partido con cámara libre, altura y zoom ampliados, velocidad de 300x entre jugadas destacadas y deslizador de repeticiones](assets/screenshots/match-preferences.webp)

*Preferencias nativas del partido: EGO amplía los controles originales sin sustituir todo el menú.*

- **Límites de cámara ampliados:** altura hasta 45 y zoom hasta 60 en los modos de cámara originales compatibles.
- **Cámara libre:** explora el estadio con movimiento libre, rotación y zoom.
- **Velocidad entre jugadas destacadas:** amplía el deslizador nativo hasta 300×, conservando los niveles originales.
- **Control de repeticiones:** velocidad de las repeticiones normales de 0,5× a 10× respecto a la original, más controles individuales de repeticiones de goles, tecnología de línea de gol y goles anulados.

Activa las opciones de límites de cámara, cámara libre y velocidad entre jugadas destacadas en **EGO → Match camera and playback** y reinicia FM. A continuación, usa la lista de cámaras y los deslizadores del propio juego. La cámara libre está pensada para partidos en directo de un jugador con la ventana del juego activa. Antes de desactivar las ampliaciones, selecciona una cámara original, devuelve la altura y el zoom al rango original de 0–10 y elige una velocidad entre jugadas destacadas de 40× o inferior, según corresponda.

## Instalación

1. Cierra Football Manager 27 por completo.
2. Si aún no lo tienes, instala por separado un cargador **BepInEx IL2CPP** compatible. EGO no incluye BepInEx.
3. Descarga el ZIP de la [última versión](https://github.com/allcyber815/EGO-FM27/releases/latest) y extráelo en la carpeta de instalación del juego que contiene `fm.exe`. Combina los directorios `BepInEx` existentes; no copies el propio ZIP en `plugins`.
4. Inicia FM normalmente. Abre EGO junto a **Calidad gráfica** en los **ajustes rápidos**, desde las preferencias gráficas o en **Otros ajustes** de las preferencias durante el partido.

El ZIP contiene el plugin principal y su actualizador:

```text
BepInEx/
  plugins/EGO/EGO.dll
  patchers/EGO.Updater.dll
```

Selecciona la calidad gráfica **Custom (personalizada)** del juego para editar los ajustes gráficos nativos de forma individual. La mayoría de las opciones gráficas ampliadas respetan los valores del juego hasta que se modifican. Los ajustes que requieren reiniciar se indican en la interfaz.

Los usuarios de EGO normalmente pueden actualizar automáticamente. Si un actualizador antiguo rechaza tu compilación del juego o las actualizaciones están desactivadas, cierra FM y sustituye ambas DLL con el ZIP más reciente, conservando tu configuración. Consulta `INSTALL.txt` para ver cómo migrar desde el antiguo mod FM27 In-Match Graphics y las instrucciones detalladas de restauración.

## Compatibilidad

- **Plataformas:** Windows x64, Steam y PC Game Pass.
- **Alcance de la verificación de v0.9.7:** FM27 27.2.1+2536568 con BepInEx IL2CPP 6.0.0-be.793. Las comprobaciones de compatibilidad sin ejecutar el juego se superaron con los archivos instalados de ambas plataformas, incluidos los controles generales de repetición, la vía rápida de AO de las gradas y la residencia de texturas locales. En esta versión no se midió cómo funcionan esas opciones durante un partido ni los cambios de FPS.
- **Otras versiones:** EGO localiza los métodos que necesita cada función en el juego instalado. Si no se puede comprobar un requisito en otra versión, solo la función afectada vuelve al comportamiento original del juego.
- **Idiomas de la interfaz de EGO:** inglés, coreano, chino simplificado y español, incluido el de Latinoamérica.

EGO no sustituye los recursos originales del juego. La disponibilidad de las funciones depende de la compilación, el cargador y el contexto del partido.

## Actualizaciones, restauración y ayuda

EGO busca actualizaciones una vez al iniciarse BepInEx, antes de cargar el plugin principal. Verifica la firma ECDSA P-256 del manifiesto, el tamaño de la DLL y su SHA-256, así como la compatibilidad del juego y del cargador. Si una comprobación falla o no hay conexión, la DLL instalada permanece sin cambios. No se realizan solicitudes periódicas de actualización durante la partida.

En **EGO → Mod settings**, elige Automatic (automático), Notify (avisar) u Off (desactivado), solicita instalar una actualización al reiniciar, consulta las notas de la versión instalada o restaura la versión compatible anterior. La restauración desactiva las actualizaciones automáticas. Si no puedes abrir EGO, cierra FM, establece `RollbackNextLaunch = true` en `[ModSettings]` del archivo `BepInEx/config/fm27.ego.cfg` y vuelve a iniciar el juego.

Para desinstalar manualmente, cierra FM y elimina solo la carpeta `BepInEx/plugins/EGO` y el archivo `BepInEx/patchers/EGO.Updater.dll`. Se conservan la configuración y los archivos de restauración salvo que los elimines expresamente.

Si una función no está disponible, consulta primero la ayuda del mod y las entradas de EGO pertinentes en `BepInEx/LogOutput.log`. Al comunicar un problema, incluye la compilación del juego, la tienda y la versión de BepInEx.

[Descargar versiones](https://github.com/allcyber815/EGO-FM27/releases) · [Manifiesto de actualización firmado](https://github.com/allcyber815/EGO-FM27/releases/latest/download/update.json)

---

EGO es un mod no oficial y no está afiliado a Sports Interactive ni a SEGA. Este repositorio distribuye versiones binarias y documentación, no código fuente, archivos del juego ni el cargador BepInEx.
