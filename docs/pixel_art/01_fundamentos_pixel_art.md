# 01 --- Fundamentos de pixel art con Pixelorama

**Herramienta:** Pixelorama 1.2.5\
**Proyecto:** El bosque olvidado\
**Nivel:** principiante\
**Objetivo:** entender cómo construir imágenes con una cuadrícula de
píxeles y preparar un espacio de trabajo consistente.

------------------------------------------------------------------------

## 1. Qué es el pixel art

El pixel art es una forma de ilustración digital en la que cada píxel se
coloca deliberadamente. No se trata simplemente de dibujar una imagen
pequeña: la resolución limitada obliga a decidir qué detalles son
importantes.

En un juego de estética Game Boy debemos prestar especial atención a:

-   Siluetas reconocibles.
-   Pocos colores y buen contraste.
-   Formas simples.
-   Reutilización de elementos.
-   Animaciones claras con pocos fotogramas.

## 2. Conceptos básicos

-   **Lienzo:** superficie total de dibujo, medida en píxeles.
-   **Píxel:** unidad mínima de la imagen.
-   **Resolución:** anchura y altura del lienzo.
-   **Paleta:** conjunto limitado de colores elegido para el proyecto.
-   **Sprite:** imagen de un personaje, objeto o elemento independiente.
-   **Fotograma (frame):** una imagen dentro de una animación.
-   **Spritesheet:** imagen que contiene varios fotogramas ordenados.
-   **Tile:** pieza gráfica reutilizable, normalmente de 8 × 8 píxeles
    en el estilo Game Boy.
-   **Tileset:** colección de tiles que se combinan para construir
    escenarios.

## 3. Preparar Pixelorama

1.  Abre Pixelorama.
2.  Crea un proyecto nuevo.
3.  Familiarízate con el lienzo, las herramientas de dibujo, las capas,
    la paleta y la línea de tiempo.
4.  Guarda el proyecto como `pruebas_pixel_art.pxo` dentro de
    `~/VideoGameDevelopment/PixelArt/Fundamentos/`.

Los nombres o la disposición de algunos controles pueden variar entre
versiones. Consulta el [manual oficial de
Pixelorama](https://pixelorama.org/user_manual/) si una opción no
aparece donde esperas.

### Ajustes de trabajo

Para los primeros ejercicios:

-   Utiliza un lienzo pequeño.
-   Trabaja con zoom alto para colocar píxeles con precisión.
-   Mantén el lápiz en tamaño 1 píxel para los detalles.
-   Evita escalar dibujos con interpolación suavizada: el pixel art debe
    conservar bordes nítidos.
-   Usa capas separadas cuando te ayuden a distinguir boceto, contorno y
    color.

## 4. La paleta de Game Boy

Para aprender, empezaremos con una paleta monocroma de cuatro tonos. Una
paleta clásica de referencia es:

  Nombre         Hexadecimal   Uso orientativo
  -------------- ------------- -------------------------------
  Tinta oscura   `#071821`     Contornos y sombras profundas
  Verde oscuro   `#306850`     Sombras y zonas intermedias
  Verde claro    `#86C06C`     Superficies iluminadas
  Crema claro    `#E0F8CF`     Luces y zonas destacadas

Esta paleta es una referencia visual de Game Boy. GB Studio tiene
requisitos específicos para sprites y fondos; no uses automáticamente la
misma lista para ambos. Se explicará en el documento de exportación.

### Ejercicio: crear una paleta

1.  Crea un proyecto de prueba.
2.  Añade los cuatro colores anteriores a una paleta.
3.  Dibuja cuatro cuadrados, uno por color.
4.  Colócalos de más oscuro a más claro.
5.  Guarda el archivo como `paleta_gameboy.pxo`.

**Resultado esperado:** una paleta de cuatro tonos que puedas
reutilizar.

## 5. Leer la silueta

Antes de añadir detalles, dibuja la forma general de un objeto con un
solo color. Si no se reconoce en negro o en un tono uniforme,
probablemente la silueta necesita simplificarse.

### Ejercicio: tres siluetas

En un lienzo de 32 × 32 px, dibuja:

-   Una piedra.
-   Un árbol pequeño.
-   Un arbusto.

No añadas texturas todavía. Concéntrate en que las tres formas se
distingan entre sí.

## 6. Luz y volumen con pocos tonos

No añadas colores por añadir. Decide de dónde viene la luz y utiliza los
tonos de forma coherente.

Ejercicio:

1.  Dibuja una roca de 16 × 16 px.
2.  Usa el tono oscuro para el contorno o las zonas de sombra.
3.  Usa uno o dos tonos intermedios para el volumen.
4.  Reserva el tono más claro para una zona pequeña de luz.
5.  Comprueba que la roca se entiende al verla al 100 %.

No es obligatorio que todos los dibujos tengan contorno oscuro completo.
La legibilidad es más importante que aplicar una regla rígida.

## 7. Errores habituales

-   Usar demasiados colores sin una función clara.
-   Añadir ruido o puntos aislados sin intención.
-   Dibujar detalles antes de resolver la silueta.
-   Cambiar el tamaño del pincel sin darse cuenta.
-   Escalar con suavizado y perder los bordes definidos.
-   Trabajar siempre con zoom alto y no revisar el dibujo a tamaño real.

## 8. Ejercicios y entregables

Guarda estos archivos:

``` text
PixelArt/
└── Fundamentos/
    ├── pruebas_pixel_art.pxo
    ├── paleta_gameboy.pxo
    ├── siluetas.pxo
    └── roca_16x16.pxo
```

### Lista de comprobación

-   [ ] Sé crear y guardar un proyecto `.pxo`.
-   [ ] Sé cambiar el zoom y moverme por el lienzo.
-   [ ] Sé utilizar lápiz, borrador y relleno.
-   [ ] He creado una paleta de cuatro tonos.
-   [ ] He dibujado tres siluetas reconocibles.
-   [ ] He creado una roca de 16 × 16 px.
-   [ ] He revisado mis dibujos a tamaño real.

**Criterio para avanzar:** poder crear una forma sencilla y legible con
una paleta limitada, sin depender de muchos detalles.
