# Organization

Orden de tareas facultativas.

Dos apps de una sola pantalla, sin instalación ni servidor:
[Prioridades](#prioridades) (raíz) y
[Código Secreto](#código-secreto) (`codigo-secreto/`).

## Prioridades

App de una sola pantalla para ordenar lo que tenés que estudiar. Tarjetas de
colores, una arriba de otra: la de arriba es lo primero que hacés hoy.

- **Nombre y tarea**: cada tarjeta tiene un campo para la materia (ej. Historia)
  y otro para lo que hay que hacer (ej. "1 hora de estudio", "TP práctico").
- **Reordenar**: arrastrá desde el ⠿, con el mouse o con el dedo. Si la lista es
  larga, al llegar al borde la pantalla acompaña sola.
- **Grupos**: inspirados en los bloques en C de Scratch. Un grupo es una tarjeta
  con un hueco adentro: le ponés "Fin de semana" y arrastrás ahí todo lo que
  entra en ese rato. Se mueve entero, con lo que tenga adentro, y si lo borrás
  las tarjetas de adentro no se pierden: suben al nivel principal.
- **Fecha límite**: el botón de calendario abre un selector de fecha. Cuando
  falta, la tarjeta muestra "Due Sat, Aug 22" o "Due today"; si la fecha ya
  pasó, la tarjeta se pinta de rojo y avisa "⚠ Expired · Tue, Aug 18". Se
  revisa sola al volver a la app y al pasar la medianoche.
- **Al eliminar**: la tarea se tacha, aparece un sello verde **DONE** con un
  tilde y recién ahí la tarjeta se pliega y desaparece.
- **Colores**: el botón ● abre la paleta. Dos tarjetas con el mismo título
  pueden compartir color; si los títulos son distintos, los colores se
  intercambian para que no se confundan.
- **Agregar / quitar**: "+ Tarjeta" y "+ Grupo" al pie, ✕ para borrar.
  "Vaciar" vuelve a las 5 tarjetas iniciales.
- Todo se guarda automáticamente en el navegador del dispositivo.

### Instalarla como app (y que no se borre)

Los datos viven en el navegador que abre la app, así que hay que abrirla
siempre desde la misma dirección. Un visor de archivos o una vista embebida
no sirven: ahí no hay dónde guardar.

1. Publicá el repo con **GitHub Pages**: en GitHub, Settings → Pages → Source:
   *Deploy from a branch* → rama `main`, carpeta `/ (root)` → Save. En un
   minuto queda en `https://nicorissola-oss.github.io/Organization/`.
2. Abrí esa dirección en el celular con Chrome o Safari.
3. Instalala:
   - **Android (Chrome)**: menú ⋮ → *Instalar app* / *Añadir a pantalla principal*.
   - **iPhone (Safari)**: botón Compartir → *Añadir a pantalla de inicio*.

Queda con ícono propio, se abre a pantalla completa, anda sin internet (un
service worker guarda los archivos) y lo que escribís se conserva entre
sesiones.

### Copia de seguridad

"Guardar copia" baja un `prioridades-AAAA-MM-DD.json` con todo; "Abrir copia"
lo restaura. Sirve para pasar los datos a otro teléfono o para no depender
solo del navegador.

### Cómo usarla

Abrí `index.html` en cualquier navegador (celular o computadora). No necesita
instalación, servidor ni conexión a internet.

En el celular conviene agregarla a la pantalla de inicio ("Añadir a pantalla
principal" en el menú del navegador) para abrirla como una app.

## Código Secreto

Juego de palabras para dos equipos, en `codigo-secreto/`. Una grilla de 25
palabras: cada equipo tiene las suyas, hay neutrales y una carta que hace
perder en el acto.

- **Roles**: cada equipo elige un **jefe de espías**. Solo los jefes ven de qué
  color es cada palabra.
- **Dos dispositivos, dos pantallas**: en uno se toca **Pantalla del equipo** y
  quedan las 25 palabras **sin colores**, para los que adivinan. Ahí aparece un
  código (ej. `AB4-K7M`); escrito en el otro dispositivo, en **Pantalla de los
  jefes**, salen las mismas palabras con la clave **siempre a la vista**. No
  hace falta internet ni cuenta: las palabras y los colores salen del código.
  Los dos jefes pueden compartir un dispositivo o usar uno cada uno con el
  mismo código.
- **Un solo teléfono**: si no hay dos, está el modo de siempre, con el botón
  **Ver clave** que pinta los colores y una cinta roja de aviso; se apaga sola
  al dar la pista y al cambiar de turno.
- **Pista**: **una palabra y un número** (o ∞ para intentos libres). El equipo
  tiene ese número **más uno** de intentos. En la pantalla del equipo se anota
  lo que dijo el jefe, así queda el contador a la vista.
- **Adivinar**: se toca una carta y se vuelve a tocar para confirmar, así no se
  destapa nada de un roce. Si es del color propio siguen; si es neutral o del
  rival, cambia el turno; si es la del asesino, pierden.
- **En la pantalla de los jefes** se va marcando con un toque lo que el equipo
  destapa, para seguir el tablero sin perder el hilo. Si se marca de más, está
  **Deshacer marca**, y **Cambiar turno** por si el equipo cortó antes.
- **Ganar**: el primero que destapa todas sus palabras. El equipo que arranca
  tiene una carta de más.
- **Marcador**: cuántas cartas le faltan a cada equipo y cuántas partidas ganó
  cada uno. La partida en curso se guarda: si se cierra la app, sigue donde
  estaba.

Se abre igual que Prioridades: `codigo-secreto/index.html` en cualquier
navegador, o `https://nicorissola-oss.github.io/Organization/codigo-secreto/`
si está publicado con GitHub Pages. También se instala en la pantalla de
inicio, con su propio ícono, y anda sin internet.
