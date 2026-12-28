# 02 --- Diseñar el protagonista en Pixelorama

**Herramienta:** Pixelorama 1.2.5\
**Proyecto:** El bosque olvidado\
**Nivel:** principiante\
**Objetivo:** diseñar un personaje pequeño, reconocible y compatible con
el formato de sprites de GB Studio.

------------------------------------------------------------------------

## 1. Antes de dibujar: el formato de GB Studio

GB Studio utiliza sprites formados por fotogramas de **16 × 16 píxeles**
colocados horizontalmente en un PNG.

Para un actor animado de cuatro direcciones, el formato habitual
documentado por GB Studio es una tira de **96 × 16 píxeles**, con seis
fotogramas:

1.  Dos fotogramas mirando hacia abajo.
2.  Dos fotogramas mirando hacia arriba.
3.  Dos fotogramas mirando hacia la derecha.

GB Studio genera la dirección izquierda reflejando horizontalmente la
dirección derecha. Por eso, para este formato no es necesario dibujar
una cuarta pareja de fotogramas.

Consulta [Sprites --- documentación oficial de GB
Studio](https://www.gbstudio.dev/docs/assets/sprites/).

## 2. Diseñar el concepto

Nuestro protagonista será un explorador que llega al bosque.

Antes de dibujar, define:

-   Silueta sencilla.
-   Cabeza o sombrero reconocible.
-   Ropa con uno o dos colores principales.
-   Un detalle distintivo, por ejemplo una mochila.
-   Una forma que se pueda reconocer en 16 × 16 píxeles.

Evita detalles minúsculos que desaparezcan al ver el personaje en tamaño
real.

## 3. Crear el lienzo

1.  Abre Pixelorama.
2.  Crea un lienzo de **16 × 16 píxeles**.
3.  Activa una cuadrícula visual si te ayuda a contar píxeles.
4.  Utiliza la paleta de cuatro tonos del ejercicio anterior.
5.  Guarda el proyecto como `protagonista_boceto.pxo`.

El primer objetivo es crear una vista del personaje que mire hacia
abajo. No intentes resolver las cuatro direcciones a la vez.

## 4. Construir el personaje por etapas

### Etapa A --- Silueta

Dibuja la forma exterior del personaje con un único color. Comprueba que
se distingue del fondo.

### Etapa B --- Volumen

Añade los colores principales. Mantén las zonas grandes y evita
fragmentar demasiado la imagen.

### Etapa C --- Rasgos

Añade ojos, pelo, sombrero, mochila u otro rasgo distintivo. Usa pocos
píxeles.

### Etapa D --- Prueba de lectura

Mira el sprite al 100 % de zoom. Si no se entiende, simplifica. No
intentes arreglar una silueta confusa añadiendo más detalles.

## 5. Crear las otras direcciones

Cuando la vista frontal esté resuelta, duplica el diseño como referencia
y crea:

-   Vista hacia arriba.
-   Vista hacia la derecha.

Comprueba que el personaje conserva la misma altura, anchura aproximada,
paleta y proporciones en las tres vistas.

La vista izquierda se generará mediante reflejo horizontal en el formato
de actor de GB Studio descrito en su documentación.

## 6. Preparar una plantilla de seis fotogramas

Crea un lienzo de **96 × 16 píxeles**. Divide visualmente el ancho en
seis celdas de 16 × 16.

Orden de los fotogramas:

  Celda   Dirección   Estado
  ------- ----------- --------
  1       Abajo       Pie A
  2       Abajo       Pie B
  3       Arriba      Pie A
  4       Arriba      Pie B
  5       Derecha     Pie A
  6       Derecha     Pie B

En este documento solo prepararemos la estructura y los dibujos base. El
movimiento se completará en la siguiente lección.

**Consejo:** conserva una copia del personaje quieto antes de modificar
las piernas o los brazos para la animación.

## 7. Guardar y organizar

Guarda el archivo editable:

``` text
~/VideoGameDevelopment/PixelArt/Personajes/protagonista.pxo
```

Crea también la carpeta `PixelArt/Exportados/` para los PNG que se
importarán en GB Studio. No sobrescribas el `.pxo` con una exportación.

## 8. Lista de comprobación

-   [ ] He creado un lienzo de 16 × 16 px.
-   [ ] He diseñado una silueta reconocible.
-   [ ] He utilizado una paleta limitada.
-   [ ] He creado la vista hacia abajo.
-   [ ] He creado la vista hacia arriba.
-   [ ] He creado la vista hacia la derecha.
-   [ ] He preparado una plantilla de 96 × 16 px con seis celdas.
-   [ ] He guardado el archivo fuente `.pxo`.

**Resultado:** protagonista diseñado en tres direcciones y preparado
para animar.
