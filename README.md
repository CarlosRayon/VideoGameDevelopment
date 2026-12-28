# Desarrollo de videojuegos 2D --- índice del proyecto

**Proyecto:** El bosque olvidado\
**Equipo:** HP ProBook 450 G8\
**Sistema:** Kubuntu 26.04 LTS · KDE Plasma 6.6.6 · Wayland\
**Hardware:** Intel Core i7-1165G7 · 16 GiB RAM · Intel Iris Xe
integrada\
**Herramientas elegidas:** GB Studio + Pixelorama

> Estado actual: herramientas instaladas. La siguiente fase es aprender
> pixel art con Pixelorama.

------------------------------------------------------------------------

## 1. Objetivo

Aprender desarrollo de videojuegos 2D de forma gradual, empezando con
una aventura de estética Game Boy. Primero construiremos recursos
gráficos y un juego pequeño con GB Studio; después trasladaremos los
conocimientos a Godot y GDScript para aprender programación.

El objetivo no es crear exclusivamente juegos para Game Boy, sino
utilizar sus limitaciones visuales como una buena escuela de diseño.

## 2. Herramientas del proyecto

  -------------------------------------------------------------------------------------------------
  Herramienta                                       Uso                     Estado
  ------------------------------------------------- ----------------------- -----------------------
  [GB Studio](https://www.gbstudio.dev/)            Motor visual para crear Instalado
                                                    el primer juego         

  [Pixelorama](https://pixelorama.org/)             Pixel art, animación y  Instalado · v1.2.5
                                                    tilesets                

  [Git](https://git-scm.com/)                       Historial de cambios y  Instalado
                                                    control de versiones    

  [Godot](https://godotengine.org/)                 Segunda etapa:          Pendiente
                                                    desarrollo 2D mediante  
                                                    código                  

  [Furnace                                          Música chiptune y       Opcional, más adelante
  Tracker](https://github.com/tildearrow/furnace)   sonido retro            
  -------------------------------------------------------------------------------------------------

No se utilizará LibreSprite en esta ruta: el editor gráfico principal
será Pixelorama.

## 3. Estructura del proyecto

``` text
~/VideoGameDevelopment/
├── README.md
├── docs/
│   └── pixel_art/
├── GBStudio/
│   └── ElBosqueOlvidado/
├── PixelArt/
│   ├── Fundamentos/
│   ├── Personajes/
│   ├── Tilesets/
│   ├── Escenarios/
│   ├── Objetos/
│   └── Exportados/
├── Music/
├── Godot/
└── Resource/
```

Las subcarpetas de `GBStudio/` y `PixelArt/` se crean a medida que
avances en las lecciones.

Guarda los proyectos editables de Pixelorama (`.pxo`) y exporta los PNG
a `PixelArt/Exportados/` o directamente a la carpeta de recursos
correspondiente de GB Studio. Conserva siempre los originales `.pxo`.

## 4. Ruta de aprendizaje

  -----------------------------------------------------------------------
  Fase                    Contenido               Resultado
  ----------------------- ----------------------- -----------------------
  1                       Fundamentos de pixel    Comprender píxel,
                          art en Pixelorama       resolución, paletas y
                                                  siluetas

  2                       Personajes              Diseñar el protagonista
                                                  de 16 × 16 px

  3                       Animación               Crear las direcciones y
                                                  el ciclo de caminar

  4                       Tilesets y escenarios   Construir el bosque y
                                                  sus elementos

  5                       Exportación e           Importar los gráficos
                          integración             en GB Studio

  6                       Mecánicas y juego       Movimiento, colisiones,
                                                  diálogos, llave y
                                                  puerta

  7                       Audio y acabado         Música, efectos,
                                                  pruebas y exportación

  8                       Godot + GDScript        Rehacer mecánicas
                                                  mediante programación
  -----------------------------------------------------------------------

### Progreso

-   [ ] Instalar GB Studio.
-   [ ] Instalar Pixelorama.
-   [ ] Preparar Kubuntu y las carpetas de trabajo.
-   [ ] Completar fundamentos de pixel art.
-   [ ] Diseñar el protagonista.
-   [ ] Animar el protagonista.
-   [ ] Crear tileset del bosque.
-   [ ] Crear escenarios.
-   [ ] Integrar los recursos en GB Studio.
-   [ ] Terminar El bosque olvidado.
-   [ ] Empezar la etapa de Godot.

## 5. Documentación del curso

### Pixel art con Pixelorama

1.  [Fundamentos de pixel art](docs/pixel_art/01_fundamentos_pixel_art.md)
2.  [Diseño del protagonista](docs/pixel_art/02_personaje_protagonista.md)
3.  [Animación del protagonista](docs/pixel_art/03_animacion_personaje.md)
4.  [Tilesets y escenarios](docs/pixel_art/04_tilesets_escenarios.md)
5.  [Exportación e integración en GB
    Studio](docs/pixel_art/05_exportar_a_gbstudio.md)

Completa los documentos en orden. Cada uno contiene objetivos,
ejercicios y una lista de comprobación.

## 6. Proyecto práctico: El bosque olvidado

Aventura de exploración con vista cenital (*top-down*) y estética
inspirada en Game Boy.

**Historia:** un explorador llega a un bosque abandonado. Debe encontrar
una llave, hablar con un anciano y abrir una puerta que conduce a una
cueva.

Alcance inicial:

-   Un protagonista controlable.
-   Un pequeño bosque y una cueva.
-   Un personaje no jugador con diálogo.
-   Una llave y una puerta.
-   Música breve y algunos efectos.
-   Duración objetivo: 5--10 minutos.

No añadas combate, grandes inventarios ni decenas de habitaciones hasta
terminar este alcance.

## 7. Referencias oficiales

-   [Documentación de GB Studio](https://www.gbstudio.dev/docs/)
-   [Sprites en GB
    Studio](https://www.gbstudio.dev/docs/assets/sprites/)
-   [Fondos en GB
    Studio](https://www.gbstudio.dev/docs/assets/backgrounds/)
-   [Manual de Pixelorama](https://pixelorama.org/user_manual/)
-   [Línea de tiempo de
    Pixelorama](https://pixelorama.org/user_manual/user_interface/timeline/)
-   [Guardar y exportar en
    Pixelorama](https://pixelorama.org/user_manual/save_and_export/)
-   [Tilemaps en
    Pixelorama](https://pixelorama.org/user_manual/tilemaps/)

## 8. Método de trabajo

Para cada lección:

1.  Lee el documento y revisa el objetivo.
2.  Reproduce el ejercicio en Pixelorama.
3.  Intenta repetirlo sin mirar todos los pasos.
4.  Cambia algún detalle por tu cuenta.
5.  Guarda el archivo fuente `.pxo`.
6.  Exporta una copia PNG cuando corresponda.
7.  Marca las tareas completadas en este índice.

**Regla principal:** prioriza terminar recursos pequeños y utilizables
en el juego. Es mejor un personaje sencillo bien terminado que muchos
dibujos sin integrar.
