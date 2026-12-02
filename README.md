# Manos Libres: control del ordenador mediante gestos

![Estado](https://img.shields.io/badge/estado-terminado-8250df) ![Plataforma](https://img.shields.io/badge/Linux-Wayland%20%2F%20X11-informational) ![Código](https://img.shields.io/badge/código-privado-lightgrey)

Interfaz de control por gestos con ambas manos y una webcam estándar. La mano derecha mueve el puntero y la izquierda ejecuta clic, clic derecho, desplazamiento y gestión de ventanas.

## Problema

Hay casos en los que conviene usar el ordenador sin ratón ni teclado: presentaciones a distancia, trabajo con las manos ocupadas o interfaces de accesibilidad.

Las soluciones existentes requieren hardware específico o no funcionan en **Linux con Wayland**. Allí, por diseño de seguridad, las aplicaciones no pueden controlar el puntero libremente.

## Gestos

Cada mano tiene una **función fija**, de modo que el movimiento del puntero nunca se confunde con una acción:

| Mano | Postura | Acción |
|---|---|---|
| Derecha | Índice extendido, resto de dedos flexionados | Mover el puntero |
| Izquierda | Pulgar e índice en contacto, resto extendidos | Clic (doble clic por temporización) |
| Izquierda | Pulgar e índice en contacto, resto flexionados | Desplazamiento |
| Izquierda | Pulgar y corazón en contacto, resto extendidos | Clic derecho |
| Izquierda | Palma abierta con barrido vertical | Minimizar o maximizar ventana |

## Arquitectura

```mermaid
flowchart LR
    CAM["Webcam"] --> MP["MediaPipe Hand Landmarker<br/>21 puntos por mano"]
    MP --> G["gestures.py<br/>clasificación de postura por fotograma<br/>(sin estado, invariante a escala)"]
    G --> DB["Filtro antirrebote de posturas"]
    DB --> SM["state_machine.py<br/>doble clic · desplazamiento · barridos ·<br/>suavizado del puntero"]
    SM --> AC["actions.py"]
    AC -->|Wayland| UI["Dispositivo uinput propio<br/>(python-evdev)"]
    AC -->|Wayland, atajos| YD["ydotool"]
    AC -->|X11| PA["pyautogui"]
```

## Stack

Python, MediaPipe (Hand Landmarker), OpenCV, python-evdev (uinput), ydotool y pyautogui.

## Resultados

- Unas **1.800 líneas** de Python en 5 módulos, más un banco de pruebas de gestos.
- **5 gestos** distintos con dos manos, validados en uso real en Ubuntu con Wayland (KDE).
- Analizando los eventos crudos del dispositivo de entrada, identifiqué **dos defectos en ydotool 0.1.8**:
  1. `mousemove` inyectaba un desplazamiento de −2.147.483.647 antes de cada movimiento, lo que desplazaba el cursor a una esquina de la pantalla.
  2. La sintaxis `código:estado` para teclas no se interpretaba correctamente y podía provocar **clics no deseados**.

  Para resolverlo, implementé un **dispositivo `uinput` propio** en Python para el ratón, que da un movimiento del cursor limpio y continuo.

## Conclusiones técnicas

- **Las posturas estáticas son más fiables que los umbrales de movimiento.** Distinguir clic y desplazamiento por el deslizamiento del dedo fallaba con el temblor natural de la mano; asignar posturas distintas a cada acción lo resolvió.
- **Asignar una función fija a cada mano** elimina una clase completa de falsos positivos.
- Cuando una herramienta devuelve éxito pero no funciona, hay que **analizar el nivel inferior**, en este caso los eventos crudos de `/dev/input`.
- Wayland exige entender la cadena completa de entrada del sistema: kernel, uinput y compositor.

## Estado

**Terminado.** Funciona de extremo a extremo en Linux. El proyecto tenía un objetivo exploratorio y está cerrado.

## ¿Por qué no está el código?

El código fuente de este proyecto es privado. Este repositorio documenta su funcionamiento, su arquitectura y los resultados obtenidos.

Bajo petición, puedo hacer una demostración técnica o estudiar colaboraciones y licencias.

## Contacto

- Correo: [frjadimu06@gmail.com](mailto:frjadimu06@gmail.com)
- LinkedIn: [Francisco Javier Díaz Muñoz](https://www.linkedin.com/in/francisco-javier-d%C3%ADaz-mu%C3%B1oz-183b7a363/)

---

<sub>Portfolio: [github.com/javidimu](https://github.com/javidimu)</sub>
