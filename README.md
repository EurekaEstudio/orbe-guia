# Orbe: asistente de voz para manejar el Mac

Orbe es una bola flotante de partículas que vive en la pantalla. Le hablas, te entiende, trabaja por ti en el computador y te responde con voz. Oye y habla dentro del Mac; el razonamiento lo hace Claude Code.

Este repositorio no trae el código: trae **la guía para reconstruirla**. Está escrita para que se la pegues a tu agente de programación (por ejemplo, Claude Code) y él la arme en tu Mac, paso a paso y probando cada parte.

## Cómo usar esta guía

1. Revisa los requisitos y las cuentas de abajo.
2. Abre Claude Code en una carpeta vacía (por ejemplo `~/orbe`).
3. Pégale el contenido de [`PARA-TU-AGENTE.md`](PARA-TU-AGENTE.md) y dile: «Constrúyeme esto, una parte a la vez, y pruébala antes de pasar a la siguiente».
4. Cuando te pida claves o permisos de macOS, dáselos tú. Las claves nunca van dentro de la carpeta del proyecto.

## Cómo funciona

```
 Tú hablas
    │
    ▼
 Ventana (Electron) ── graba mientras hablas y corta sola cuando te callas
    │  audio WAV
    ▼
 Servidor local (Python, solo 127.0.0.1)
    ├─ Oído: whisper.cpp (whisper-server) ─── texto
    ├─ Vía rápida: Jev de TypeSafe ────────── ¿es una orden simple? → la ejecuta un script
    ├─ Cerebro: Claude Code siempre abierto ─ todo lo demás (trabajo, preguntas, avisos)
    ├─ Manos: Cua Driver + navegador aparte ─ clics comprobados en apps y páginas
    └─ Voz: Qwen3-TTS con MLX ─────────────── cada frase se dice apenas Claude la escribe
    │  audio por eventos (SSE)
    ▼
 Ventana: suena, la esfera se mueve con la voz y el texto aparece palabra por palabra
```

## Piezas

| Pieza | Qué hace | Dónde corre | Con qué funciona aquí |
|---|---|---|---|
| Ventana | Esfera transparente, siempre encima, que deja pasar los clics salvo en la esfera | Mac | Electron 45.6.1 |
| Oído | Pasa tu voz a texto, en español | Mac | whisper.cpp 1.9.6, modelo `ggml-large-v3-turbo-q5_0` |
| Voz | Dice las respuestas con una voz clonada de una muestra tuya | Mac (chip Apple) | Python 3.12, mlx 0.32.2, mlx-audio 0.5.0, modelo `mlx-community/Qwen3-TTS-12Hz-1.7B-Base-8bit` |
| Cerebro | Entiende, decide y trabaja | Claude Code en el Mac, modelo Sonnet | Claude Code 2.1.353 |
| Vía rápida | Resuelve en décimas de segundo las órdenes simples: abrir proyectos o apps, ordenar ventanas, deshacer y señalar | Nube | Jev de TypeSafe |
| Manos | Lee los botones de una ventana, hace el clic y comprueba que pasó algo; maneja páginas web en un Chrome aparte | Mac + nube | cua-driver 0.34.0; browser-harness con un modelo de Groq |

Enlaces de cada pieza:
- whisper.cpp: https://github.com/ggml-org/whisper.cpp (modelo: https://huggingface.co/ggerganov/whisper.cpp)
- mlx-audio: https://github.com/Blaizzy/mlx-audio
- Qwen3-TTS para MLX: https://huggingface.co/mlx-community/Qwen3-TTS-12Hz-1.7B-Base-8bit
- Claude Code: https://code.claude.com/docs/en/overview
- Electron: https://www.electronjs.org
- TypeSafe (Jev): https://docs.typesafe.ai
- Cua Driver: https://cua.ai/docs/cua-driver
- browser-harness: https://github.com/browser-use/browser-harness y Jev Ultrafast: https://github.com/browser-use/jev-ultrafast
- Groq: https://console.groq.com

## Requisitos del computador

**Solo funciona en un Mac con chip Apple (M1 o posterior).** La voz corre con MLX, que es exclusivo de esos chips. No sirve en Windows ni en Mac con Intel.

Lo único probado es **un Mac con Apple M5 Pro, 24 GB de memoria y macOS 27.2.1**. Con eso la conversación y el trabajo son fluidos. No hay un mínimo comprobado: en un equipo con menos memoria puede andar, pero nadie lo ha medido.

Espacio en disco medido en ese Mac:

| Qué | Tamaño |
|---|---|
| Modelo de voz (Qwen3-TTS 1.7B, 8 bits) | 2,9 GB |
| Entorno de Python de la voz | 1,1 GB |
| Modelo de Whisper (large-v3-turbo q5_0) | 547 MB |
| App de la ventana (Electron) | 252 MB |
| **Total aproximado** | **4,8 GB** |

Memoria: el código asume unos 4 GB para la voz cargada y la suelta tras 10 minutos sin uso. Esa cifra no se midió por separado.

## Cuentas y claves que pone cada persona

| Cuenta | Para qué | ¿Obligatoria? |
|---|---|---|
| Claude (suscripción con Claude Code, o API) | El cerebro | Sí |
| TypeSafe (`TYPESAFE_API_KEY`) | La vía rápida | No: sin ella todo pasa por Claude y responde más lento |
| Groq (`GROQ_API_KEY`) | Las manos en páginas web | No: solo si quieres que maneje páginas |
| Una muestra de voz en WAV con su transcripción (la que se usa aquí dura 11 segundos: mono, 24 kHz) | La voz con la que responde | Sí. Usa tu propia voz o una que tengas permiso de usar |

El oído y la voz no cuestan nada: corren en tu Mac.

Las claves van en archivos fuera del proyecto, por ejemplo `~/.config/typesafe/.env`, nunca dentro de la carpeta ni en el repositorio.

## Permisos de macOS que te va a pedir

- **Micrófono**, para la ventana.
- **Accesibilidad**, para Cua Driver (leer botones y hacer clics).
- **Grabación de pantalla**, para que Cua Driver compruebe lo que cambió.
- **Automatización**, si ordena ventanas con AppleScript.
