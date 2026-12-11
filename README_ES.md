# Shounen Sunday y Shounen Magazine — White Comic | Traducción al inglés y al español

[English](README.md)

Una traducción de fans, gratuita y no oficial, al inglés y al español latinoamericano de **Shounen Sunday & Shounen Magazine — White Comic** para **Nintendo DS**, presentada por **Gyasuke**.

**Proyecto asistido por IA:** Este proyecto utiliza inteligencia artificial (IA) en la traducción, la revisión editorial y terminológica, el romhacking y el desarrollo de herramientas. El uso de IA se declara por transparencia. La traducción continúa en revisión, y las pruebas y los reportes de la comunidad ayudan a identificar y corregir errores.

La traducción se distribuye mediante un **parcheador HTML sin conexión**. El juego no está incluido: debes proporcionar tu propia copia del juego japonés original.

**Versión:** 0.7.1  
**Lanzamiento:** Actualización pública de mantenimiento  
**Edición compatible:** Versión japonesa original de Nintendo DS — **BM3J**  
**Idiomas de la traducción:** Inglés y español latinoamericano  
**Idiomas de la interfaz del parcheador:** Inglés y español, independientes del idioma seleccionado para el juego.

**Archivo requerido:** una ROM japonesa original sin modificar en formato NDS (128 MiB / 134,217,728 bytes), ya sea sin comprimir o dentro de un archivo ZIP que contenga exactamente un archivo NDS. No se admiten ROM previamente parcheadas, modificadas ni copias incompatibles.

## Contenido de la traducción

- Traducción al inglés y al español latinoamericano de la historia principal, eventos opcionales, conversaciones de personajes, escenas de reclutamiento y diálogos de combate.
- Traducción de menús, tutoriales, objetos, técnicas, descripciones, perfiles de personajes, sinopsis de manga y textos de mapa dentro del alcance identificado de la traducción.
- Traducción de gráficos de interfaz y elementos de la pantalla de título, con ajustes de ubicación y legibilidad del texto.
- Fuentes de mapa de bits con caracteres latinos, incluidos los acentos, signos de puntuación y demás caracteres necesarios para el español.
- Revisión editorial y terminológica a partir del guion japonés, prestando atención a la personalidad de los personajes, las referencias a sus series, las bromas y la consistencia entre ambos idiomas.
- Comprobaciones estructurales de 35,904 registros de texto y 785 bancos textuales por idioma, preservando los datos internos y los controles dinámicos de texto. Estas cifras incluyen registros conservados intencionalmente y no representan exclusivamente diálogos traducidos.
- Revisión de la maquetación de los diálogos de combate, incluyendo la compactación de líneas y la corrección de palabras divididas entre líneas.
- Implementación de botones físicos para la exploración, la interacción y el avance de diálogos, sin eliminar los controles táctiles originales.
- Traducción del nombre interno del juego en el banner de Nintendo DS, utilizado por emuladores y lanzadores compatibles. Se conservan el icono original y el código del juego.
- Parcheador HTML autónomo que incluye ambas traducciones, comprobación del archivo original y verificación de integridad del resultado.
- Procesamiento local: tu juego no se sube a ningún servidor.

## Controles físicos añadidos

El juego original fue diseñado para utilizar la pantalla táctil y el lápiz de Nintendo DS. Esta traducción añade compatibilidad con botones físicos durante la exploración, lo que facilita desplazarse por los mapas sin depender exclusivamente del lápiz táctil.

| Control | Función |
|---|---|
| Cruceta (D-pad) | Correr en la dirección seleccionada durante la exploración. |
| R + cruceta | Caminar en la dirección seleccionada durante la exploración. |
| A (exploración) | Interactuar con personajes cercanos u objetos interactivos cuando la interacción correspondiente esté disponible. |
| A (diálogos) | Avanzar el diálogo cuando el juego esté esperando una entrada. |
| Pantalla táctil / lápiz | Los controles táctiles originales siguen disponibles y tienen prioridad. |

El botón A simula un toque en el centro de la pantalla táctil. Su comportamiento depende de la pantalla y del estado de la interacción. No funciona como un botón universal de confirmación en todas las pantallas.

**Los combates y los menús siguen utilizando principalmente la pantalla táctil**, tal como en el juego original. Los botones añadidos no sustituyen la interfaz táctil original ni permiten controlar todos los menús mediante botones.

## Novedades de 0.7.1

- Se redibujaron los caracteres `0`, `8`, `H`, `F` y `7` en los modos de fuente de 8, 12 y 16 píxeles para mejorar la legibilidad, especialmente en pantallas pequeñas.
- La traducción, los controles físicos y el formato de las partidas no cambian.
- El ajuste de fuente superó las comprobaciones binarias; falta confirmar su apariencia en el emulador afectado.

## Instalación

1. Haz una copia de seguridad del juego original y de tus partidas guardadas.
2. Abre el parcheador HTML de White Comic incluido en un navegador actualizado y compatible, desde una computadora o dispositivo Android. Se recomienda Chrome o Edge en una computadora si el navegador móvil se queda sin memoria.
3. Selecciona tu ROM japonesa original de White Comic. El parcheador admite un archivo `.nds` sin modificar o un archivo `.zip` que contenga exactamente un archivo `.nds`.
4. Elige **Inglés** o **Español latinoamericano** en **Idioma de la traducción del juego**. **Idioma de interfaz** solo cambia el texto del parcheador. Puedes seleccionar **Comprobar juego original** para verificar el archivo antes de reconstruirlo.
5. Selecciona **Reconstruir juego traducido**. Mantén abierto el navegador y asegúrate de disponer de memoria y espacio de almacenamiento suficientes para el procesamiento y el archivo resultante de 128 MiB.
6. Una vez completada la verificación, descarga el archivo `.nds` resultante mediante **Descargar ROM parcheada**.
7. Abre la ROM traducida en un emulador compatible con Nintendo DS o utiliza un lanzador compatible en una consola real. El parche no incluye emuladores, firmware ni herramientas de carga.

**Importante:** utiliza siempre la ROM japonesa original, nunca una copia previamente parcheada. Esta versión es acumulativa y no requiere ningún parche anterior. Respalda tus partidas antes de reemplazar una copia existente. Si tu emulador asocia las partidas guardadas con el nombre del archivo ROM, asegúrate de asociar la ROM traducida con la partida correcta sin sobrescribir tu respaldo.

## Compatibilidad y pruebas

El juego compatible es la versión japonesa original de Nintendo DS, con el código **BM3J**. El parcheador verifica el hash SHA-256 completo de la ROM original, en lugar de depender únicamente de su nombre de archivo o código de juego.

SHA-256 de la ROM original:

```text
93568331a5a336d4c210a97fb5dc4233f51a181d405e95b9ef96080a65350380
```

Durante el desarrollo, se comprobaron ambas traducciones en **melonDS 1.1** y llegaron a la pantalla de título. La compilación anterior del parcheador también superó pruebas automatizadas de aplicación en ambos idiomas, incluyendo entradas ZIP y NDS, verificación de la ROM original, rechazo de archivos incompatibles y comparación byte por byte con ROM reconstruidas de manera independiente.

Estas comprobaciones no sustituyen una revisión completa de la jugabilidad. El banner traducido, todas las escenas y variantes de combate revisadas, y el funcionamiento completo del parcheador en navegadores reales de computadora y dispositivos móviles todavía requieren verificación durante el uso. No se garantiza la compatibilidad con todos los emuladores, flashcarts, lanzadores o configuraciones de consolas Nintendo DS reales.

## Limitaciones conocidas y reportes de errores

- Esta es una traducción de fans pública que continúa en revisión. Es posible encontrar errores de traducción, inconsistencias terminológicas, textos cortados, problemas de alineación o gráficos y textos sin traducir.
- Algunos registros japoneses se conservan porque contienen identificadores internos, referencias de eventos u otros datos del motor. Todavía no se ha confirmado si un pequeño número de rótulos de mapa aparece durante la jugabilidad normal.
- Algunos cambios de texto en tutoriales y combates superaron las comprobaciones estructurales, pero todavía requieren verificación en su contexto real dentro del juego.
- Los controles físicos están destinados a la exploración y los diálogos; no sustituyen los controles táctiles en los combates y menús.

Al reportar un problema, incluye la versión del parche, el idioma seleccionado, el emulador y su versión o la consola y el lanzador utilizados, la ubicación, evento, personaje, combate o pantalla afectados, y los pasos para reproducirlo. Una captura de pantalla o un video corto ayudan a identificar el problema. Una partida guardada poco antes del error también puede ayudar a reproducirlo. Respalda tu partida antes de intentar reproducir un problema.

**No incluyas archivos ROM ni BIOS en los reportes de errores.**

## Créditos

**Traducción de fans, romhacking, localización gráfica, implementación de controles físicos, desarrollo del parcheador y presentación del proyecto:** Gyasuke.

Gracias a todas las personas que ayudan a probar la traducción y reportar problemas.

## Distribución

Esta es una **traducción de fans no oficial y sin fines comerciales**. No está afiliada ni cuenta con el respaldo de Konami, las editoriales de las series de manga incluidas ni ningún otro titular de los derechos originales. El juego, los personajes, la música y las marcas comerciales pertenecen a sus respectivos propietarios.

**El parche es gratuito. No debe venderse ni ofrecerse mediante un sistema de pago. Si pagaste por él, fuiste víctima de una estafa; el proyecto no autoriza a nadie a cobrar por este parche.**

No se distribuyen copias del juego ni archivos BIOS. Debes proporcionar tu propia copia del juego original.

---

¡Gracias por jugar White Comic en inglés o español!
