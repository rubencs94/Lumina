<div align="center">
  <img src="icono.png" width="72" alt="">
  <h1>Lúmina</h1>
  <p>Juega en tu PC con la señal HDMI de tu consola. Ajusta la imagen, genera fotogramas y mide cómo responde la vista.</p>
  <p><strong>Windows x64 · Elgato HD60 S+ · NVIDIA RTX</strong></p>
  <p><a href="../../releases/latest"><strong>Descargar para Windows</strong></a></p>
</div>

![Interfaz de Lúmina con la vista de juego a la izquierda, los ajustes a la derecha y las métricas debajo](interfaz.png)

## Enciende la consola y empieza a jugar

1. Abre [Releases](../../releases) y descarga el archivo `Lumina-Setup-*.exe`.
2. Instala Lúmina y ábrela desde el menú Inicio de Windows.
3. Selecciona la **Game Capture HD60 S+**, elige su entrada de audio y pulsa **Iniciar captura**.
4. Pulsa **F11** para ver solo el juego. Vuelve a la ventana con **Esc** o **F11**.

Para activar los filtros de vídeo de NVIDIA, abre **Habilitar efectos NVIDIA de Lúmina** desde el menú Inicio y reinicia Lúmina al terminar. El complemento requiere una GPU compatible y varios GB de descarga.

## Qué puedes hacer

| Función | Cómo se usa |
| --- | --- |
| **Ver la consola en directo** | Captura DirectShow a **1080p59,94 NV12** en la HD60 S+ y monitorización de audio por la salida predeterminada de Windows. |
| **Aumentar la fluidez con NVIDIA VFG** | Elige **Juego de 30 FPS** o **Juego de 60 FPS** y selecciona **×2, ×4 o ×6**. El modo de 30 FPS detecta copias repetidas en la señal HDMI de 60 FPS antes de interpolar. |
| **Ajustar nitidez y resolución** | En Vista directa, **RTX Video** ofrece nitidez a 1080p y superresolución a 1440p. |
| **Probar el renderizado neuronal** | **DLSS NR experimental** permite procesar la imagen a 720p o 1080p, también con VFG. La vista directa con NR presenta la imagen mediante DirectX 12. Este efecto requiere la biblioteca original de una instalación local compatible de Veyra 2.2.0 para NVIDIA. |
| **Medir el rendimiento** | Consulta los FPS de entrada y salida, el retardo interno y los tiempos por etapa. En VFG, también puedes ver los fotogramas generados y los descartados. |
| **Jugar a pantalla completa** | La vista oculta controles, estadísticas y cursor. La intro de Miami puede saltarse al arrancar. |

Los multiplicadores son objetivos. El rendimiento real depende de la GPU, los filtros activos y la frecuencia del monitor. El retardo interno mide el procesamiento dentro de Lúmina. **Versión de prueba**, desarrollada con una PS5, una HD60 S+ y una RTX 5070.

## Actualizaciones

Lúmina comprueba GitHub Releases al arrancar. Cuando hay una versión estable más reciente con un instalador disponible, la app ofrece abrir la página para descargarla.

## Distribución

Lúmina se distribuye con código cerrado. El instalador se publica en Releases.

El instalador de prueba está sin firma digital. DLSS NR usa la biblioteca de Veyra que el usuario tenga instalada. Lúmina incluye la intro de Miami con un fragmento de «Come Down To Vice City (El Martillo)».

**Creado por Kraytor94.**



