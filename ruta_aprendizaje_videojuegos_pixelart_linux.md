# Ruta de aprendizaje: desarrollo de videojuegos 2D pixel art

**Equipo:** HP ProBook 450 G8\
**Sistema:** Kubuntu 26.04 LTS, KDE Plasma 6.6.6, Wayland\
**Hardware:** Intel Core i7-1165G7 (4 núcleos / 8 hilos), 16 GiB de RAM,
Intel Iris Xe integrada\
**Objetivo:** aprender desarrollo de videojuegos en general, empezando
por juegos con estética Game Boy y avanzando gradualmente hacia la
programación.

------------------------------------------------------------------------

## 1. Objetivo y estrategia

La ruta propuesta es:

1.  **GB Studio:** empezar creando un juego sin tener que programar todo
    desde el primer día.
2.  **Pixel art:** aprender a dibujar personajes, escenarios, objetos y
    animaciones.
3.  **Audio retro:** crear música y efectos de sonido.
4.  **Primer videojuego completo:** terminar una aventura pequeña y
    jugable.
5.  **Godot + GDScript:** recrear mecánicas conocidas mediante
    programación y ampliar las posibilidades.
6.  **Git:** guardar versiones del proyecto y aprender a trabajar de
    forma ordenada.

La idea no es quedarse limitado a Game Boy. La estética Game Boy será
una buena escuela de diseño, pero el objetivo a medio plazo es aprender
desarrollo 2D general.

### ¿Es suficiente el ordenador?

Sí. Para GB Studio, pixel art, trackers de música y proyectos 2D de
Godot, el equipo es adecuado. La Intel Iris Xe es una gráfica integrada
que comparte memoria con el sistema, pero no supone un obstáculo
importante para este tipo de proyectos.

Godot 3D puede funcionar en proyectos modestos, aunque no será el foco
de esta ruta. En Godot 4 se recomienda empezar con el renderizador
**Compatibility** para priorizar la compatibilidad con gráficas
integradas.

------------------------------------------------------------------------

## 2. Herramientas

  ------------------------------------------------------------------------------------------------------------
  Herramienta                                                  Uso                     Cuándo
  ------------------------------------------------------------ ----------------------- -----------------------
  [GB Studio](https://www.gbstudio.dev/)                       Motor visual para crear Desde el principio
                                                               juegos con estética y   
                                                               limitaciones de Game    
                                                               Boy                     

  [LibreSprite](https://libresprite.github.io/)                Dibujar pixel art y     Desde el principio
                                                               animaciones por         
                                                               fotogramas              

  [Pixelorama](https://orama-interactive.itch.io/pixelorama)   Alternativa de código   Opcional
                                                               abierto para pixel art  
                                                               y animación             

  [Furnace Tracker](https://github.com/tildearrow/furnace)     Composición de música   Más adelante
                                                               chiptune y sonido retro 

  [Godot](https://godotengine.org/)                            Motor general para      Segunda etapa
                                                               desarrollar videojuegos 
                                                               2D mediante código      

  [Git](https://git-scm.com/)                                  Control de versiones y  Desde el principio
                                                               copias del historial    
                                                               del proyecto            

  [Visual Studio Code](https://code.visualstudio.com/)         Editor de código para   Segunda etapa
                                                               la etapa de             
                                                               programación            
  ------------------------------------------------------------------------------------------------------------

**No es necesario instalar todas las herramientas ahora.** Para comenzar
bastan GB Studio, LibreSprite y Git. GB Studio incluye herramientas para
trabajar con música, por lo que Furnace puede esperar.

------------------------------------------------------------------------

## 3. Preparar Kubuntu

Abre **Konsole** y actualiza el sistema:

``` bash
sudo apt update
sudo apt upgrade
```

Instala herramientas básicas:

``` bash
sudo apt install git build-essential unzip
```

Comprueba Git:

``` bash
git --version
```

`build-essential` instala herramientas habituales de compilación. No
hace falta aprender C ni compilar juegos todavía; simplemente queda
disponible para futuros ejercicios.

### Crear las carpetas de trabajo

``` bash
mkdir -p ~/DesarrolloVideojuegos/{GBStudio,PixelArt,Musica,Godot,Recursos}
```

La estructura quedará así:

``` text
~/DesarrolloVideojuegos/
├── GBStudio/
├── PixelArt/
├── Musica/
├── Godot/
└── Recursos/
```

Si quieres ver el árbol de carpetas:

``` bash
sudo apt install tree
tree ~/DesarrolloVideojuegos
```

------------------------------------------------------------------------

## 4. Instalar GB Studio

Web oficial: <https://www.gbstudio.dev/>

Documentación: <https://www.gbstudio.dev/docs/>

1.  Entra en la página oficial de GB Studio.
2.  Abre la sección de descargas.
3.  Descarga la versión para Linux que corresponda a tu sistema (Kubuntu
    es una distribución basada en Ubuntu).
4.  Si hay un paquete `.deb`, descárgalo. Si la página ofrece AppImage,
    también es una opción válida.
5.  Instala según el formato descargado.

### Si has descargado un paquete `.deb`

Abre Konsole en la carpeta de descargas:

``` bash
cd ~/Descargas
ls
```

Identifica el nombre exacto del archivo y ejecuta el comando
sustituyendo el ejemplo:

``` bash
sudo apt install ./nombre-del-paquete.deb
```

No copies literalmente `nombre-del-paquete.deb`: utiliza el nombre real
descargado.

### Si has descargado un AppImage

``` bash
cd ~/Descargas
chmod +x nombre-del-archivo.AppImage
./nombre-del-archivo.AppImage
```

También puedes abrir las propiedades del archivo desde Dolphin y
marcarlo como ejecutable. Si AppImage no arranca, copia el mensaje de
error antes de instalar dependencias al azar.

**Importante:** los nombres y formatos de los archivos pueden cambiar
entre versiones. Utiliza siempre la descarga oficial y el nombre real
del archivo; no presupongas que existe un `.deb` con un nombre concreto.

Al terminar, busca **GB Studio** en el lanzador de aplicaciones de KDE y
comprueba que se abre.

------------------------------------------------------------------------

## 5. Instalar LibreSprite

Descargas y versiones:
<https://github.com/LibreSprite/LibreSprite/releases>

1.  Descarga una versión compatible con Linux.
2.  Si el archivo es AppImage, abre Konsole en `~/Descargas`.
3.  Dale permiso de ejecución y arráncalo:

``` bash
cd ~/Descargas
chmod +x nombre-del-archivo.AppImage
./nombre-del-archivo.AppImage
```

Alternativa: [Pixelorama](https://orama-interactive.itch.io/pixelorama),
otro editor de pixel art con herramientas de animación.

### Qué aprender en el editor

-   Lienzo y tamaño en píxeles.
-   Lápiz, borrador, selección y relleno.
-   Capas.
-   Paletas de color limitadas.
-   Fotogramas y línea de tiempo.
-   Exportación de imágenes y spritesheets.

------------------------------------------------------------------------

## 6. Instalar Godot más adelante

Web oficial: <https://godotengine.org/download/>

Documentación en español: <https://docs.godotengine.org/es/stable/>

Cuando llegue la segunda etapa:

1.  Descarga la versión estable de Godot para Linux x86_64.
2.  Extrae el archivo comprimido.
3.  Ejecuta el binario de Godot.
4.  Al crear el primer proyecto 2D, empieza con el renderizador
    **Compatibility** si está disponible en las opciones del proyecto.

No hace falta instalar Godot todavía. Primero conviene completar el
pequeño proyecto de GB Studio.

------------------------------------------------------------------------

## 7. Organización y control de versiones con Git

Mantén los proyectos dentro de `~/DesarrolloVideojuegos/`. No mezcles
los archivos originales de pixel art con las exportaciones finales.

Cuando crees un proyecto de GB Studio, puedes inicializar Git desde su
carpeta:

``` bash
cd ~/DesarrolloVideojuegos/GBStudio/ElBosqueOlvidado
git init
git add .
git commit -m "Inicio del proyecto"
```

Después de completar una mejora:

``` bash
git add .
git commit -m "Añadir movimiento del personaje"
```

Los mensajes deben describir el cambio. Git no sustituye a una copia de
seguridad: conserva también una copia del proyecto en otro disco o
ubicación.

------------------------------------------------------------------------

# 8. Primer proyecto: El bosque olvidado

## Concepto

Una pequeña aventura de exploración con vista cenital (*top-down*) y
estética inspirada en los juegos de Game Boy.

**Historia:** un explorador llega a un bosque abandonado. Debe encontrar
una llave, hablar con un anciano y abrir una puerta que conduce a una
antigua cueva.

### Alcance del proyecto

  Elemento        Objetivo
  --------------- --------------------------------------------------------
  Resolución      160 × 144 píxeles, como referencia visual de Game Boy
  Perspectiva     Cenital / top-down
  Estética        Paleta monocroma o limitada
  Duración        Aproximadamente 5--10 minutos
  Escenarios      Un pequeño bosque, una zona con el anciano y una cueva
  Personaje       Un protagonista con movimiento en cuatro direcciones
  Interacciones   Hablar, recoger una llave y abrir una puerta
  Audio           Una melodía corta y varios efectos

La resolución de 160 × 144 es una referencia para el estilo Game Boy.
Comprueba en GB Studio las dimensiones y restricciones concretas de cada
recurso o escena antes de diseñar todos los gráficos.

### Qué aprenderás

-   Crear sprites y animaciones.
-   Diseñar tiles y escenarios.
-   Configurar movimiento y colisiones.
-   Cambiar de habitación.
-   Crear diálogos e interacciones.
-   Recoger y utilizar objetos.
-   Añadir música y efectos.
-   Probar y exportar el juego.

**Regla de alcance:** no añadas combate, decenas de habitaciones,
inventarios complejos ni sistemas de guardado hasta que la aventura
básica esté terminada.

------------------------------------------------------------------------

# 9. Plan de lecciones

El calendario es orientativo. Se propone una dedicación de unas 4--6
horas semanales, pero puedes avanzar a tu ritmo.

## Semana 1 --- Conocer GB Studio

**Aprender:** - Crear un proyecto. - Reconocer la interfaz. - Entender
escenas y habitaciones. - Añadir un personaje. - Ejecutar el juego.

**Ejercicio:** crear una habitación vacía y comprobar que el proyecto se
ejecuta.

**Resultado:** primer proyecto funcional.

## Semana 2 --- Primeros pasos con pixel art

**Aprender:** - Dibujar con una cuadrícula. - Trabajar con lienzos
pequeños. - Usar paletas limitadas. - Crear un personaje de referencia
de 16 × 16 píxeles. - Entender qué es un spritesheet.

**Ejercicio:** dibujar un personaje propio y preparar sus primeros
fotogramas.

**Resultado:** protagonista original.

## Semana 3 --- Animación y escenarios

**Aprender:** - Animación fotograma a fotograma. - Movimiento en cuatro
direcciones. - Tiles y tilesets. - Crear un suelo de hierba y elementos
del bosque. - Importar los gráficos en GB Studio.

**Ejercicio:** crear una habitación con suelo, árboles y personaje
animado.

**Resultado:** primera escena reconocible del juego.

## Semana 4 --- Mecánicas e interacciones

**Aprender:** - Movimiento y colisiones. - Eventos. - Cambios de
habitación. - Diálogos. - Interacción con objetos.

**Ejercicio:** hablar con el anciano y recoger una llave.

**Resultado:** primera misión jugable.

## Semana 5 --- Música, efectos y acabado

**Aprender:** - Crear una melodía corta. - Efectos de recoger objetos y
abrir puertas. - Ajustar tiempos y animaciones. - Revisar errores y
probar el juego.

**Ejercicio:** añadir música y efectos a la aventura.

**Resultado:** juego con audio y mecánicas completas.

## Semana 6 --- Terminar y exportar

**Aprender:** - Revisar el recorrido completo. - Corregir errores. -
Probar en el emulador. - Exportar el juego en los formatos que ofrezca
GB Studio. - Documentar el proyecto.

**Resultado:** primera aventura terminada y compartible.

------------------------------------------------------------------------

# 10. Segunda etapa: aprender programación con Godot

Cuando termines el juego de GB Studio, empezarás a reproducir algunas de
sus mecánicas en Godot.

El lenguaje inicial será **GDScript**, que tiene una sintaxis sencilla y
está integrado en Godot.

Ejemplo simplificado de movimiento:

``` gdscript
extends CharacterBody2D

@export var speed = 80.0

func _physics_process(_delta):
    var direction = Input.get_vector(
        "ui_left",
        "ui_right",
        "ui_up",
        "ui_down"
    )

    velocity = direction * speed
    move_and_slide()
```

No es necesario memorizar este código ahora. Lo estudiaremos cuando
toque.

### Orden de aprendizaje

1.  Variables y tipos de datos.
2.  Condiciones (`if`, `else`).
3.  Funciones.
4.  Bucles.
5.  Nodos y escenas de Godot.
6.  Señales y eventos.
7.  Movimiento y colisiones.
8.  Estados del personaje y enemigos.
9.  Inventario.
10. Guardado de partidas.

### Ejercicios de transición

  Mecánica conocida en GB Studio   Reimplementación en Godot
  -------------------------------- -------------------------------
  Movimiento                       `CharacterBody2D`
  Habitaciones                     Escenas
  Colisiones                       `CollisionShape2D`
  Diálogos                         Interfaz y señales
  Objetos                          Variables y nodos
  Inventario                       Arrays y estructuras de datos
  Enemigos                         Estados y lógica
  Guardado                         Archivos y persistencia

El objetivo es que comprendas cómo construir cada sistema, no limitarte
a copiar código.

------------------------------------------------------------------------

# 11. Recursos de aprendizaje

## GB Studio

-   [Web oficial](https://www.gbstudio.dev/)
-   [Documentación](https://www.gbstudio.dev/docs/)
-   [Tutoriales en
    español](https://www.youtube.com/results?search_query=GB+Studio+tutorial+espa%C3%B1ol)

## Pixel art

-   [Lospec](https://lospec.com/) --- paletas, recursos y referencias.
-   [LibreSprite](https://libresprite.github.io/) --- editor de pixel
    art.
-   [Pixelorama](https://orama-interactive.itch.io/pixelorama) ---
    alternativa de código abierto.
-   [Tutoriales de pixel art en
    español](https://www.youtube.com/results?search_query=pixel+art+tutorial+espa%C3%B1ol)

## Música

-   [Furnace Tracker](https://github.com/tildearrow/furnace) --- tracker
    para música retro.
-   Puedes comenzar con las herramientas de audio de GB Studio antes de
    añadir otro programa.

## Godot

-   [Web oficial](https://godotengine.org/)
-   [Documentación en español](https://docs.godotengine.org/es/stable/)
-   [Tutoriales
    oficiales](https://docs.godotengine.org/es/stable/getting_started/first_2d_game/index.html)

------------------------------------------------------------------------

# 12. Lista de progreso

Marca cada tarea cuando la hayas completado.

## Preparación

-   [ ] Actualizar Kubuntu.
-   [ ] Instalar Git y herramientas básicas.
-   [ ] Crear la carpeta `DesarrolloVideojuegos`.
-   [ ] Descargar e instalar GB Studio.
-   [ ] Abrir GB Studio correctamente.
-   [ ] Descargar e instalar LibreSprite.
-   [ ] Crear un proyecto inicial.

## Pixel art

-   [ ] Crear un lienzo pequeño.
-   [ ] Dibujar un personaje.
-   [ ] Crear una paleta limitada.
-   [ ] Preparar una animación.
-   [ ] Diseñar un tileset de bosque.

## GB Studio

-   [ ] Crear la primera habitación.
-   [ ] Importar el personaje.
-   [ ] Configurar el movimiento.
-   [ ] Añadir colisiones.
-   [ ] Crear una segunda habitación.
-   [ ] Añadir un personaje con diálogo.
-   [ ] Crear una llave recogible.
-   [ ] Permitir abrir una puerta con la llave.
-   [ ] Añadir música y efectos.
-   [ ] Probar y exportar el juego.

## Segunda etapa

-   [ ] Instalar Godot.
-   [ ] Crear un proyecto 2D.
-   [ ] Configurar el renderizador Compatibility.
-   [ ] Reproducir el movimiento del personaje.
-   [ ] Crear colisiones.
-   [ ] Crear interacciones.
-   [ ] Implementar un inventario sencillo.

------------------------------------------------------------------------

## 13. Método de trabajo recomendado

Para cada lección:

1.  Lee la explicación.
2.  Reproduce el ejemplo.
3.  Haz el ejercicio sin copiar todos los pasos.
4.  Cambia algo por tu cuenta.
5.  Anota los problemas y cómo los resolviste.
6.  Guarda una versión con Git.
7.  No avances hasta comprender el objetivo principal de la lección.

**Prioridad:** terminar un juego pequeño. Es mejor una aventura de cinco
minutos terminada que un RPG enorme abandonado a mitad.

**Primer hito:** GB Studio instalado, abierto y con una habitación en la
que puedas mover un personaje.
