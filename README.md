## $\color{#0969DA}{\textsf{\textbf{Audiencia: Todo público (seguidores del canal y autodidactas)}}}$ $\color{#0969DA}{\textsf{\textbf{ e instructores programadores que busquen material didáctico de apoyo.}}}$
## Licencia Creative Commons Atribución-CompartirIgual 4.0 Internacional (CC BY-SA 4.0)
Copyright (c) 2026 CreaAvatar

- Este repositorio (incluyendo guías PDF, archivos editables de LibreOffice, modelos y avatares) se distribuye bajo la licencia Creative Commons Atribución-CompartirIgual 4.0 Internacional.

- Usted es libre de:

- Compartir: copiar y redistribuir el material en cualquier medio o formato.
- Adaptar: remezclar, transformar y construir a partir del material para cualquier propósito.
Bajo los siguientes términos:

- Atribución: Debe dar crédito de manera adecuada al proyecto CreaAvatar, brindar un enlace a la licencia e indicar si se han realizado cambios.
- CompartirIgual: Si remezcla, transforma o crea a partir del material, debe distribuir su contribución bajo la misma licencia del original.
Texto legal completo: https://creativecommons.org

## La pieza final, XR Animator

### (a) ¿Qué es XR Animator?
XR Animator es una aplicación gratuita y de código abierto (desarrollada por [ButzYung en GitHub](https://github.com)) diseñada para animar avatares 3D en tiempo real utilizando únicamente una cámara web estándar o videos pregrabados.

* **Qué hace:** Captura movimientos de cuerpo completo, manos/dedos y expresiones faciales del usuario para transferirlos al instante a modelos 3D (principalmente en formato `.vrm`).
* **Arquitectura:** Está construido sobre tecnologías web (**Three.js**, **TensorFlow.js** y **MediaPipe**) y empaquetado como aplicación de escritorio con **Electron**. Incluye iluminación 3D, físicas de cabello/ropa, fondos virtuales y salida de video lista para grabación o transmisión en programas como OBS.

---

### (b) ¿Qué son ARKit y ARCore en Realidad Virtual / Extendida (XR)?
ARKit (de Apple) y ARCore (de Google) son los dos *frameworks* o kits de desarrollo de software (SDK) nativos que permiten a los dispositivos móviles crear experiencias de **Realidad Aumentada (AR)** y **Realidad Extendida (XR)**.

* **Función espacial (SLAM y entorno):** Ambos utilizan la cámara y los sensores de movimiento (giroscopio y acelerómetro) del dispositivo para mapear el entorno físico en 3D, detectar superficies planas (pisos, mesas), estimar la iluminación ambiental y mantener objetos virtuales "anclados" en el mundo real sin que floten o se desplacen.
* **Impacto en la animación facial (el estándar ARKit):** Aunque ambos son plataformas de AR/XR, Apple introdujo en ARKit un diccionario estandarizado de **52 expresiones faciales** (*blend shapes* o *morph targets*, como `jawOpen`, `eyeBlinkLeft`, `mouthSmileRight`). Este catálogo de 52 nombres se convirtió en el **estándar universal de la industria 3D** (usado por Blender, Unreal Engine, VRM y MediaPipe), incluso cuando no se utiliza un iPhone.

---

### (c) ¿Qué es MediaPipe y cuál es su relación con ARKit?
MediaPipe es un *framework* multiplataforma de código abierto creado por Google que ofrece modelos de Inteligencia Artificial (visión artificial y aprendizaje automático) listos para ejecutarse en tiempo real en navegadores web, dispositivos móviles y computadoras de escritorio.

* **Capacidades:** Permite detectar manos, posturas corporales completas, objetos y mallas faciales densas (478 puntos 3D en el rostro) con muy baja latencia.
* **Relación con ARKit:** Originalmente, obtener los 52 pesos faciales de forma nativa requería un iPhone o iPad con sensores TrueDepth (ARKit). Google entrenó el modelo neuronal **MediaPipe Face Landmarker** para que, a partir de **cualquier cámara web RGB común** (sin sensores infrarrojos), calcule y entregue exactamente **los mismos 52 coeficientes de expresión de ARKit** (con los mismos nombres y rangos de `0.0` a `1.0`). Esto democratizó el seguimiento facial estilo ARKit en Windows, Linux, Android y la web.

---

### (d) ¿Qué papel cumple MediaPipe dentro de MindAR?
MindAR es una librería de Realidad Aumentada para navegadores web (integrable con Three.js y A-Frame). MindAR utiliza dos motores distintos según lo que se quiera rastrear:

1. **Para imágenes planas (*Image Tracking*):** Usa algoritmos clásicos de visión artificial propios (basados en detección de puntos característicos NFT/FREAK).
2. **Para rostros (*Face Tracking*):** MindAR **no tiene un algoritmo facial propio**, sino que integra internamente a **MediaPipe Face Landmarker** (ejecutado sobre TensorFlow.js / WebAssembly). MediaPipe le entrega a MindAR la malla de 478 puntos de la cara y los 52 *blend shapes* ARKit, y MindAR añade encima un filtro matemático de suavizado (*One Euro Filter*) para estabilizar la rotación 3D de objetos o máscaras en el navegador.

---

### (e) ¿Cuál es la relación entre MediaPipe y XR Animator?
**MediaPipe es el motor interno de percepción (los "ojos" de IA) de XR Animator.**

* **División de tareas:** XR Animator no entrena ni crea sus propios modelos de inteligencia artificial desde cero; en su lugar, ejecuta múltiples módulos de **MediaPipe** en paralelo (*MediaPipe Face Landmarker* para la cara, *MediaPipe Hands* para los dedos y *MediaPipe Pose* para el esqueleto).
* **Flujo completo:** MediaPipe analiza los fotogramas de tu cámara web, extrae las coordenadas 3D de tus articulaciones y los **52 valores faciales tipo ARKit**, y se los entrega al motor 3D de XR Animator (**Three.js + `@pixiv/three-vrm`**), el cual aplica esos valores sobre los huesos y *morph targets* de tu avatar `.vrm` en pantalla.
