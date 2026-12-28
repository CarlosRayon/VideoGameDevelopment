# 05 --- Exportar recursos de Pixelorama e integrarlos en GB Studio

**Herramientas:** Pixelorama 1.2.5 y GB Studio\
**Proyecto:** El bosque olvidado\
**Nivel:** principiante\
**Objetivo:** preparar PNG limpios y comprobar que los recursos cumplen
las restricciones de GB Studio.

------------------------------------------------------------------------

## 1. Mantener separados los archivos fuente y los exportados

Pixelorama guarda los proyectos editables en su formato nativo `.pxo`.
GB Studio utiliza imágenes PNG para sprites y fondos.

Mantén ambas versiones:

-   `.pxo`: archivo fuente que puedes seguir editando.
-   `.png`: recurso exportado que se importa al juego.

No edites únicamente el PNG final y olvides conservar el proyecto
original.

## 2. Exportar un sprite de actor

Para un actor animado con movimiento en cuatro direcciones, GB Studio
documenta una imagen PNG de **96 × 16 píxeles** con seis fotogramas
horizontales:

1.  Abajo A.
2.  Abajo B.
3.  Arriba A.
4.  Arriba B.
5.  Derecha A.
6.  Derecha B.

GB Studio genera la dirección izquierda reflejando la derecha.

Antes de importar, verifica:

-   PNG.
-   96 × 16 px.
-   Seis celdas de 16 × 16 px.
-   Sin márgenes entre celdas.
-   Fondo transparente.
-   Colores válidos para sprites.

Documentación: [Sprites --- GB
Studio](https://www.gbstudio.dev/docs/assets/sprites/).

## 3. Paleta de sprites frente a paleta de fondos

Es importante no mezclar los requisitos.

### Sprites

La documentación de GB Studio indica estos cuatro colores para sprites:

  Uso             Hexadecimal
  --------------- -------------
  Tono oscuro     `#071821`
  Tono medio      `#86C06C`
  Tono claro      `#E0F8CF`
  Transparencia   `#65FF00`

El color `#65FF00` representa la transparencia del sprite en el juego.

### Fondos

La paleta documentada para fondos es:

  Uso            Hexadecimal
  -------------- -------------
  Tono oscuro    `#071821`
  Verde oscuro   `#306850`
  Verde medio    `#86C06C`
  Tono claro     `#E0F8CF`

El color `#306850` se utiliza en fondos, pero no en sprites. Comprueba
siempre los requisitos de la versión de GB Studio que estés utilizando.

## 4. Exportar un fondo

Los fondos se exportan como PNG. Para el estilo Game Boy:

-   Ancho y alto múltiplos de 8 px.
-   Pantalla mínima de referencia: 160 × 144 px.
-   Tiles de 8 × 8 px.
-   Paleta de fondo correcta.
-   Reutilización de tiles para no exceder los límites del motor.

La documentación de fondos de GB Studio contiene los límites y
requisitos actualizados:
[Backgrounds](https://www.gbstudio.dev/docs/assets/backgrounds/).

## 5. Importar en GB Studio

Los sprites se añaden al proyecto en `assets/sprites` y los fondos en
`assets/backgrounds`. La documentación oficial describe estos
directorios.

Flujo recomendado:

1.  Exporta el PNG desde Pixelorama.
2.  Abre la carpeta del proyecto de GB Studio.
3.  Copia el PNG a la carpeta de recursos correspondiente.
4.  Vuelve a GB Studio.
5.  Selecciona el sprite o fondo desde el editor.
6.  Ejecuta una prueba en el juego.
7.  Si el recurso aparece incorrectamente, revisa dimensiones, orden de
    fotogramas, transparencia y colores.

No sobrescribas los archivos fuente `.pxo`.

## 6. Comprobación del personaje

En GB Studio:

-   Comprueba que mira hacia abajo al iniciar.
-   Comprueba que puede mirar arriba y a la derecha.
-   Comprueba que la dirección izquierda se refleja correctamente.
-   Comprueba que la animación no cambia de tamaño ni salta.
-   Ajusta la velocidad de animación en el motor si es necesario.

## 7. Comprobación del fondo

-   Comprueba que el fondo cubre la escena.
-   Comprueba que los tiles no presentan huecos.
-   Comprueba que el protagonista se distingue.
-   Comprueba que los colores se muestran correctamente.
-   Revisa los límites de tiles únicos de la escena si GB Studio muestra
    advertencias.

## 8. Lista de comprobación

-   [ ] He conservado los proyectos `.pxo`.
-   [ ] He exportado el actor como PNG de 96 × 16 px.
-   [ ] He comprobado las seis celdas.
-   [ ] He utilizado la paleta de sprites.
-   [ ] He exportado el fondo como PNG.
-   [ ] He utilizado la paleta de fondos.
-   [ ] He respetado la cuadrícula de 8 × 8 px.
-   [ ] He importado los recursos en GB Studio.
-   [ ] He probado el personaje y el escenario.

**Resultado:** primer conjunto de recursos gráficos integrado en GB
Studio.

------------------------------------------------------------------------

## Referencias oficiales

-   [Sprites --- GB
    Studio](https://www.gbstudio.dev/docs/assets/sprites/)
-   [Backgrounds --- GB
    Studio](https://www.gbstudio.dev/docs/assets/backgrounds/)
-   [Save and Export ---
    Pixelorama](https://pixelorama.org/user_manual/save_and_export/)
