# 04 --- Tilesets y escenarios en Pixelorama

**Herramienta:** Pixelorama 1.2.5\
**Proyecto:** El bosque olvidado\
**Nivel:** principiante\
**Objetivo:** crear piezas reutilizables para construir el bosque y
preparar un primer fondo compatible con GB Studio.

------------------------------------------------------------------------

## 1. Qué es un tile

Un tile es una pequeña pieza gráfica que se reutiliza para construir un
escenario. En el estilo Game Boy, los fondos se organizan en unidades de
**8 × 8 píxeles**.

Un conjunto de tiles forma un tileset. Al reutilizar piezas se ahorra
memoria y se consigue coherencia visual.

Ejemplos:

-   Hierba.
-   Tierra.
-   Camino.
-   Agua.
-   Tronco.
-   Copa de árbol.
-   Rocas.
-   Bordes y esquinas.

## 2. Requisitos importantes de fondos en GB Studio

Según la documentación oficial de GB Studio, los fondos se dividen en
tiles de 8 × 8 píxeles. Para un juego con modo de color Monochrome o
Color + Monochrome, ten en cuenta:

-   El ancho y alto del fondo deben ser múltiplos de 8.
-   El tamaño mínimo es 160 × 144 px.
-   Los fondos se componen de tiles de 8 × 8 px.
-   Hay un límite de tiles únicos por escena; revisa la documentación de
    tu versión antes de crear fondos complejos.

Documentación: [Backgrounds --- GB
Studio](https://www.gbstudio.dev/docs/assets/backgrounds/).

Para la paleta clásica de fondos de GB Studio se documentan estos cuatro
colores:

  Color          Hexadecimal
  -------------- -------------
  Oscuro         `#071821`
  Verde oscuro   `#306850`
  Verde claro    `#86C06C`
  Claro          `#E0F8CF`

No confundas esta paleta de fondos con la de sprites: los requisitos de
sprites utilizan un color transparente específico. Se detalla en la
siguiente lección.

## 3. Crear un tileset de prueba

Empieza con tiles de 8 × 8 píxeles. Diseña un conjunto pequeño:

1.  Hierba lisa.
2.  Hierba con una variación.
3.  Tierra.
4.  Camino.
5.  Agua.
6.  Roca.
7.  Tronco.
8.  Copa de árbol.

No intentes dibujar un bosque completo todavía. Primero asegúrate de que
las piezas encajan entre sí sin dejar líneas o huecos inesperados.

## 4. Usar las herramientas de tiles de Pixelorama

Pixelorama dispone de capas de tilemap y tilesets. Un tileset contiene
piezas del mismo tamaño que pueden reutilizarse en el mapa. El manual
explica cómo crear capas de tilemap, importar tilesets y exportarlos:
[Tilemaps --- Pixelorama](https://pixelorama.org/user_manual/tilemaps/).

Ejercicio:

1.  Crea un proyecto de prueba.
2.  Prepara tiles de 8 × 8 px.
3.  Crea o importa un tileset.
4.  Coloca varias piezas en una cuadrícula.
5.  Comprueba que los bordes encajan.
6.  Guarda el proyecto fuente.

Si todavía no dominas el sistema de tilemaps, puedes empezar dibujando
las piezas en una hoja de sprites y practicar su repetición manual.

## 5. Construir una primera habitación

La pantalla de referencia de Game Boy mide 160 × 144 px. Eso equivale a
20 × 18 tiles de 8 × 8 px.

Crea una composición sencilla:

-   Suelo de hierba como base.
-   Un camino de tierra.
-   Dos o tres árboles.
-   Una roca.
-   Una zona libre donde colocar al protagonista.

No llenes todos los espacios. El personaje debe poder distinguirse del
escenario y tener espacio para moverse.

## 6. Reglas para que el escenario sea legible

-   Evita que el suelo tenga más contraste que el protagonista.
-   Reutiliza patrones.
-   Mantén la dirección de luz coherente.
-   No uses demasiadas variaciones de hierba.
-   Comprueba que los árboles y rocas se distinguen claramente.
-   Prueba el escenario a tamaño real, no solo ampliado.

## 7. Guardar y organizar

``` text
PixelArt/
├── Tilesets/
│   ├── bosque_tileset.pxo
│   └── pruebas_encaje.pxo
└── Exportados/
    └── bosque_tileset.png
```

Conserva el `.pxo` para editarlo y exporta PNG para utilizarlo en el
motor.

## 8. Lista de comprobación

-   [ ] He creado tiles de 8 × 8 px.
-   [ ] He diseñado suelo, camino, agua y roca.
-   [ ] He creado árboles con piezas reutilizables.
-   [ ] He comprobado que los tiles encajan.
-   [ ] He creado una composición de 20 × 18 tiles.
-   [ ] He utilizado la paleta de fondo adecuada.
-   [ ] He guardado el proyecto `.pxo`.
-   [ ] He exportado una imagen de prueba.

**Resultado:** primer tileset y una pantalla de bosque sencilla.
