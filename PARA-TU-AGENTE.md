# Encargo: construir Orbe, un asistente de voz para manejar el Mac

Pega todo este archivo en tu agente de programación (por ejemplo, Claude Code), abierto en una carpeta vacía.

---

Quiero que construyas en este Mac un asistente de voz llamado Orbe. Es una bola flotante de partículas: le hablo, me entiende, trabaja en el computador y me responde con voz. Constrúyelo **una parte a la vez y prueba cada parte antes de seguir**. Si algo de este encargo no calza con mi Mac, detente y dime qué pasa en vez de adivinar.

## Reglas para ti

- Requisito duro: Mac con chip Apple. Verifícalo primero (`uname -m` debe decir `arm64`). Si no lo es, detente: la voz usa MLX y no corre en otro equipo.
- Las claves van en `~/.config/<servicio>/.env`, fuera del proyecto. Nunca en el código, en el repositorio ni en el chat.
- El servidor escucha solo en `127.0.0.1` y rechaza pedidos con otro `Host` u `Origin`.
- Los botones que envían, publican, borran, pagan o aceptan algo nunca se tocan sin preguntarme.
- Pídeme los permisos de macOS cuando hagan falta (micrófono, accesibilidad, grabación de pantalla) y explícame para qué es cada uno.
- Al terminar cada parte, dime qué probaste y qué no.

## Cómo está hecho (la arquitectura que debes respetar)

1. **Ventana (Electron).** Una ventana transparente, sin marco, siempre encima y visible en todos los escritorios. Muestra una esfera de unas 1.500 partículas en un `canvas`, que cambia según el estado: cargando, en reposo, escuchando, pensando y hablando. Deja pasar los clics a las apps de atrás, salvo en la esfera y en las cajas que necesiten el puntero (`setIgnoreMouseEvents` con `forward: true`). Se arrastra para moverla y recuerda dónde quedó. Con el clic derecho se abre un menú: Hablar, Detener lo que está haciendo, Empezar conversación nueva y Cerrar. Tiene un atajo de teclado global para hablarle. La app solo carga un archivo de código externo, para poder editarlo sin volver a firmarla.
2. **Servidor local (Python).** Entrega la página de la bola y un canal de eventos (Server-Sent Events) por donde llegan las frases, el audio y el estado. Recibe las acciones de la página por `POST /trabajar/<acción>`: `escucha`, `turno` (con el audio), `callar`, `silenciar`, `detener`, `permitir`, `negar` y `reiniciar`.
3. **Oído.** `whisper-server` de whisper.cpp (`brew install whisper-cpp`) con el modelo `ggml-large-v3-turbo-q5_0.bin`, idioma español, en un puerto local. Se enciende al primer toque. La página graba con `MediaRecorder`, pasa el audio a WAV mono de 16 kHz y lo manda.
4. **Vía rápida (opcional, TypeSafe).** Antes de molestar al cerebro, se le pregunta a Jev (`https://api.typesafe.ai/v1/systemone`, modelo `jev-latest`) si lo que dije es una orden simple: abrir un proyecto o una app, ordenar ventanas, deshacer o señalar algo en la pantalla. Si la confianza es de 0,6 o más y no hay nada más en el pedido, la ejecuta un script. Si duda, pasa a Claude. Jev recibe solo el texto de la orden. Documentación: https://docs.typesafe.ai
5. **Cerebro (Claude Code).** Un solo proceso que no se cierra: `claude -p --input-format stream-json --output-format stream-json --verbose --include-partial-messages --permission-prompt-tool stdio`, corriendo en su propia carpeta (`cerebro/`) con modelo Sonnet. En `cerebro/CLAUDE.md` va lo que la bola sabe y puede hacer. Agrégale con `--append-system-prompt` esta regla: su texto se lee en voz alta, así que usa máximo tres frases cortas por respuesta y nada de markdown, listas, rutas ni nombres técnicos.
   - Lee los eventos `stream_event` → `content_block_delta` → `text_delta` y corta el texto en frases apenas se completa cada una (en `.`, `!`, `?`, `…` o un salto de línea).
   - Los pedidos de permiso llegan como `control_request` con `subtype: can_use_tool`. Muéstralos en una caja con Autorizar y No, di en voz alta «Necesito tu permiso para esto. ¿Lo autorizas?» y responde con `control_response`.
   - Para detener el trabajo, manda un `control_request` con `subtype: interrupt`.
   - Si trabaja más de 20 segundos sin hablar, la bola dice un aviso corto («Sigo en eso, ya te aviso»), y después uno cada 45 segundos.
6. **Voz (Qwen3-TTS con MLX).** Un entorno de Python 3.12 con `mlx-audio`. Modelo `mlx-community/Qwen3-TTS-12Hz-1.7B-Base-8bit`, que clona la voz de una muestra WAV con su transcripción (la que se usa aquí dura 11 segundos, mono, 24 kHz). Genera en streaming (`stream=True`, `streaming_interval=0.5`) y manda el audio a la página como PCM de 16 bits a 24 kHz, en base64. Un solo hilo de voz, porque el motor no admite dos a la vez. La voz se carga al primer uso con una frase de calentamiento y se suelta tras 10 minutos sin uso. Pide `lang_code="spanish"`.
7. **Manos (opcional).**
   - En apps del Mac, Cua Driver (https://cua.ai/docs/cua-driver) lee el árbol de accesibilidad de la ventana, Jev elige qué tocar y Cua Driver hace el clic. Después se comprueba que algo cambió, y solo entonces cuenta como logrado. Un clic a la vez: dos en paralelo pierden uno.
   - En páginas web, browser-harness / Jev Ultrafast (https://github.com/browser-use/jev-ultrafast) maneja un Chrome aparte con su propio perfil, nunca el del usuario, con un modelo de Groq.
   - Para señalar algo en la pantalla, una ventana transparente dibuja un recuadro con una nota.
8. **Arranque.** Un LaunchAgent abre la bola al iniciar sesión, con reintentos por si el disco tarda en aparecer. Agrega un ícono en Aplicaciones que la abra con `open -n`. Si la bola ya estaba encendida, la app atiende `second-instance` y la trae de vuelta al centro de la pantalla, recargando la página si se cayó.

## Lo que la hace sentir fluida (no lo saltes)

- La voz empieza con la primera frase, sin esperar la respuesta completa.
- Cada turno lleva un número. Cuando hablo encima, el número sube y se corta todo lo que estaba en la cola de la voz. El trabajo sigue.
- Deja de escuchar sola tras 1,3 segundos de silencio después de que hablé, y se vuelve a dormir si no digo nada en 7 segundos. El micrófono solo está abierto mientras escucha.
- Mientras habla, un toque sobre la esfera o la tecla Escape la callan sin abrir el micrófono, y se calla el resto de ese mensaje. Escape se toma solo mientras hay voz, para no quitárselo a las demás apps.
- El texto aparece debajo de la esfera, palabra por palabra, al ritmo de la voz. Con dos dedos sobre el texto o la esfera se recorre lo que dijo antes.
- Mientras trabaja se ve qué está haciendo y hace cuánto (por ejemplo, «Revisando el registro · 12 s»).
- Las frases que llegan mientras hablo se guardan y se dicen después, no encima de mí.
- Claude puede marcar cada frase con una emoción entre corchetes (`[alegria]`, `[curiosidad]`…). No se lee en voz alta: cambia el color y el movimiento de la esfera.

## Orden de construcción y prueba de cada parte

1. **Requisitos.** Chip Apple, Homebrew, Python 3.12 (por ejemplo con `uv`), Node y Claude Code con sesión iniciada. Mide el espacio libre: hacen falta unos 5 GB.
2. **Oído.** Instala whisper.cpp, descarga el modelo y levanta `whisper-server` en local. Prueba: transcribe una grabación mía en español.
3. **Voz.** Crea el entorno, carga el modelo y pídeme la muestra de voz. Prueba: di una frase y mide cuánto tarda el primer audio.
4. **Servidor + página en un navegador.** Prueba: grabo, sale el texto y responde con voz, sin la ventana todavía.
5. **Cerebro.** Conecta Claude Code. Prueba: le pido algo que necesite un permiso; debe preguntarme, y el No debe funcionar.
6. **Ventana.** Prueba: clic, arrastre, atajo, que deje pasar los clics fuera de la esfera, que se calle con un toque y con Escape, y el scroll del texto.
7. **Vía rápida y manos** (si tengo las claves). Prueba: «abre la app Notas» debe resolverse sin Claude.
8. **Arranque e ícono.** Prueba: reinicio la sesión y aparece sola; la escondo, toco el ícono y vuelve.

Al final, dame una lista con cada prueba, si pasó o no, y lo que quedó sin probar.
