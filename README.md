# Manos Libres · controlar el ordenador con gestos de la mano

![Estado](https://img.shields.io/badge/estado-terminado-8250df) ![Plataforma](https://img.shields.io/badge/Linux-Wayland%20%2F%20X11-informational) ![Código](https://img.shields.io/badge/código-privado-lightgrey)

> Una webcam normal y tus dos manos: la derecha mueve el puntero y la izquierda hace clic, clic derecho, scroll y gestiona las ventanas.

## El problema

Quería usar el ordenador sin tocar ratón ni teclado: para presentar a distancia, para cuando tienes las manos ocupadas, o como base de una interfaz de accesibilidad.
Las soluciones que existen piden hardware especial o no funcionan en **Linux con Wayland**, donde las aplicaciones no pueden mover el ratón libremente por seguridad.

## Demo

> 🎥 *Pendiente*: GIF con la webcam mostrando los gestos. Este proyecto necesita cámara y manos reales, así que no se puede grabar automáticamente.

## Gestos

Cada mano tiene un **papel fijo**, para que apuntar nunca se confunda con una acción:

| Mano | Postura | Acción |
|---|---|---|
| Derecha | ☝️ índice extendido, resto doblado | **Mover el puntero** |
| Izquierda | 👌 pulgar + índice tocándose, resto extendido | **Clic** (doble clic por tiempo) |
| Izquierda | 🤏 pulgar + índice tocándose, resto doblado | **Scroll** |
| Izquierda | pulgar + corazón tocándose, resto extendido | **Clic derecho** |
| Izquierda | ✋ palma abierta + barrido vertical | **Minimizar / maximizar** ventana |

## Arquitectura

```mermaid
flowchart LR
    CAM["Webcam"] --> MP["MediaPipe Hand Landmarker<br/>21 puntos por mano"]
    MP --> G["gestures.py<br/>clasifica la postura de cada frame<br/>(sin estado, invariante a la escala)"]
    G --> DB["Antirrebote de posturas"]
    DB --> SM["state_machine.py<br/>doble clic · scroll · barridos ·<br/>suavizado del puntero"]
    SM --> AC["actions.py"]
    AC -->|Wayland| UI["Dispositivo uinput propio<br/>(python-evdev)"]
    AC -->|Wayland, atajos| YD["ydotool"]
    AC -->|X11| PA["pyautogui"]
```

## Stack

Python, MediaPipe (Hand Landmarker), OpenCV, python-evdev (uinput), ydotool, pyautogui.

## Resultados

- **~1.800 líneas** de Python en 5 módulos, más un banco de pruebas de gestos.
- **5 gestos** distintos con dos manos, probado en vivo en Ubuntu con Wayland (KDE).
- Encontré dos **bugs reales de ydotool 0.1.8** leyendo los bytes crudos del dispositivo de entrada:
  1. `mousemove` inyectaba un desplazamiento de −2.147.483.647 antes de cada movimiento, y por eso el cursor "se pegaba" a una esquina.
  2. La sintaxis `código:estado` para teclas no se interpretaba y podía disparar **clics no deseados**.

  Solución: un **dispositivo `uinput` propio** desde Python para el ratón. Con él el cursor va limpio, sin saltos.

## Qué aprendí

- **Las formas estáticas ganan a los umbrales de movimiento.** Distinguir clic y scroll por si el dedo se deslizaba fallaba con el temblor natural de la mano. Pasar a dos posturas distintas lo resolvió.
- **Separar papeles por mano** elimina toda una clase de falsos positivos.
- Cuando una herramienta "devuelve 0" pero no funciona, hay que **bajar un nivel** (eventos crudos de `/dev/input`) en vez de suponer.
- Wayland obliga a entender cómo llega de verdad la entrada al sistema: kernel, uinput y compositor.

## Estado actual

🟣 **Terminado.** Funciona de principio a fin en mi portátil con Linux. Fue un proyecto de exploración y está cerrado.

## ¿Por qué no está el código?

Es un proyecto propio, en desarrollo o con posibilidades comerciales, así que el repositorio de código es privado.
Este repo es solo un **escaparate**: qué hace, cómo está construido y qué resultados ha dado.

Estoy abierto a **colaborar, licenciarlo o hacer una demo en directo**.

## Contacto

Si te interesa este proyecto o algo parecido, escríbeme:

- ✉️ **frjadimu06@gmail.com**
- 💼 [LinkedIn · Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Parte de mi portfolio → [github.com/javidimu](https://github.com/javidimu)</sub>
