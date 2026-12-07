# Shadow Net Terminal (Open Source — MIT License)

**Shadow Net Terminal** es un proyecto web experimental open source que combina simulación en 3D (**Three.js**), un entorno de escritorio ficticio (**ShadowOS**) y modos de juego local y multijugador **P2P** (**PeerJS / WebRTC**). Está diseñado bajo un enfoque **stream-safe** con sitios, códigos y redes totalmente simulados para transmisiones en directo y grabaciones.

---

## Servidores disponibles (Elige el que prefieras)

Puedes jugar directamente desde el navegador sin instalación eligiendo cualquiera de estos dos despliegues:

* **Servidor Vercel (Principal / Rápido):** [https://shadownet-terminal.vercel.app](https://shadownet-terminal.vercel.app)
* **Servidor GitHub Pages (Mirror / Alternativo):** [https://anyelo888ra-ux.github.io/shadow-net-terminal/](https://anyelo888ra-ux.github.io/shadow-net-terminal/)

> **Nota sobre servidores:** Ambos servidores publican el mismo código desde el repositorio `anyelo888ra-ux/shadow-net-terminal`. Si un servidor tarda en actualizarse tras un *commit* o presenta lentitud momentánea, puedes cambiar al otro enlace sin perder tu partida guardada en `localStorage` (en el mismo navegador y origen).

---

## Estructura del repositorio

* `index.html`: Menú principal con emblema SVG, campo de nombre de usuario con filtro *stream-safe*, acceso a modo P2P o *Singleplayer*, ajustes (sensibilidad y modo `about:blank`), logros, créditos y borrado de datos manteniendo `D`.
* `local-session.html`: Pantalla de preparación de sesión local con selección de noche (`NIGHT ONE` a `NIGHT SEVEN`), idioma, personalización de color SVG y animación de transición hacia `game.html`.
* `p2p.html`: Sala de espera multijugador P2P con selector inicial de color de personaje SVG, configuración de privacidad, cantidad máxima de jugadores, gestión de *bots*, selector de 7 noches, código de sala y chat con `[TAB]`.
* `game.html`: Sesión principal de juego en entorno 3D y escritorio **ShadowOS**.
* `game-p2p.html`: Sesión multijugador 3D de 7 noches con estaciones y PCs coloreadas por cada jugador/bot, **ShadowOS** integrado, overlay `[Shift + Tab]`, menú contextual con clic derecho y sincronización P2P.
* `LICENSE`: Licencia open source **MIT License**.
* `README.md`: Documentación, instrucciones de juego y guías de despliegue.

---

## Cómo jugar — Instrucciones paso a paso

### 1. Inicio y perfil (`index.html`)
1. Escribe tu **Username** en el menú principal. El sistema aplica un filtro *stream-safe* para evitar nombres no aptos en streams.
2. Revisa los ajustes en **SETTINGS** si deseas modificar la sensibilidad de cámara o abrir el juego en una pestaña `about:blank` con título personalizado.
3. Elige cómo deseas jugar:
   * **PLAY SINGLEPLAYER:** Abre `local-session.html` para configurar la noche y el color de tu avatar SVG antes de entrar con animación a `game.html`.
   * **CONTINUE SOLO:** Continúa directamente desde el último guardado local en `game.html`.
   * **PLAY ONLINE (P2P):** Crea una sala nueva o introduce un código de sala para ir a `p2p.html`.

### 2. Sala multijugador P2P (`p2p.html`)
1. Selecciona el color de tu personaje **SVG** (mediante las muestras rápidas o el selector de color) y confirma para entrar a la sala.
2. Si eres el **Host**, puedes ajustar:
   * Nombre de la sala, privacidad (`Public Lobby` / `Private Lobby`) y límite de jugadores.
   * Noche objetivo (`NIGHT ONE` hasta `NIGHT SEVEN`).
   * Añadir o quitar **Bots** para completar la sesión.
3. Comparte el **Room Code** (usa el botón del ojo para mostrarlo y **COPY CODE** para copiarlo) con otros jugadores.
4. Usa **OPEN CHAT** o pulsa `[TAB]` para comunicarte antes de iniciar, y pulsa **START NIGHT >** cuando todos estén listos.

### 3. Dentro de la partida 3D y ShadowOS
* **Movimiento y cámara:** Usa `W`, `A`, `S`, `D` para desplazarte y haz clic en la vista 3D para bloquear el cursor y mirar alrededor (también es compatible con mando mediante la Gamepad API).
* **Interactuar con tu estación / PC:** Acércate a tu escritorio/PC y pulsa `[E]` para abrir **ShadowOS**. Pulsa `[ESC]` para salir de la pantalla del PC.
* **Explorar y conseguir códigos:** Dentro del navegador simulado de **ShadowOS**, revisa las páginas, busca enlaces ocultos y haz clic en **Código Fuente** para encontrar pistas y códigos necesarios antes de las **6:00 AM**.
* **Otras herramientas y utilidades:**
  * **VirtuVM:** Pestaña dedicada a pruebas y enlaces de máquina virtual / red.
  * **Chat & Tutorial / Equipo:** Comunicación en sala, consejos y lista de jugadores o *bots*.
  * **Minar / Casino:** Gestión de **D-Coins** para mejoras o apuestas dentro de la simulación.
  * **Overlay tipo Steam:** Pulsa `[Shift + Tab]` para abrir el overlay con información de jugadores, mandos y logros.
  * **Menú contextual:** Haz **clic derecho** para acceder a acciones rápidas.

---

## Controles rápidos

| Acción | Control |
| :--- | :--- |
| Caminar | `W` `A` `S` `D` |
| Mirar en 3D | Ratón (clic para *Pointer Lock*) / Stick derecho (mando) |
| Abrir / interactuar con PC | `E` |
| Cerrar PC / modal | `ESC` |
| Chat en Lobby | `TAB` |
| Overlay estilo Steam | `Shift` + `Tab` |
| Menú contextual rápido | Clic derecho |
| Borrar datos guardados (en menú) | Mantener pulsada `D` |

---

## Cómo desplegar o actualizar en GitHub Pages y Vercel

### Opción A: GitHub Pages
1. Ve al repositorio `anyelo888ra-ux/shadow-net-terminal` en GitHub.
2. Entra en **Settings > Pages**.
3. En **Build and deployment**, selecciona **Branch: `main`** y carpeta **`/(root)`**, luego guarda.
4. Espera a que termine el despliegue y verifica la URL: `https://anyelo888ra-ux.github.io/shadow-net-terminal/`.

### Opción B: Vercel
1. Inicia sesión en **Vercel** y selecciona **Add New... > Project**.
2. Importa el repositorio `anyelo888ra-ux/shadow-net-terminal`.
3. Despliega el proyecto (no requiere *build step* especial al ser archivos web estáticos) y comprueba el dominio `https://shadownet-terminal.vercel.app`.
4. Cada vez que hagas *push* a `main` en GitHub, Vercel actualizará el sitio automáticamente.

---

## Aviso Stream-Safe y Privacidad

* **Entorno ficticio:** Este proyecto es una simulación/parodia experimental en navegador. **No realiza conexiones a la deep web real** ni accede a redes externas peligrosas; todos los portales y nodos mostrados son simulados y *stream-safe*.
* **Conexiones P2P:** Las partidas multijugador utilizan WebRTC a través de PeerJS entre navegadores.
* **Almacenamiento local:** El progreso, los ajustes y los logros se guardan localmente en el navegador (`localStorage` / `sessionStorage`).

---

## Licencia (MIT License)

Este proyecto se distribuye bajo la **Licencia MIT** (`LICENSE`). Eres libre de usar, copiar, modificar, fusionar, publicar, distribuir y sublicenciar el código, siempre que incluyas el aviso de copyright y el texto de la licencia MIT original.
