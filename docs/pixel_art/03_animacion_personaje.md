# 03 --- Animar el protagonista en Pixelorama

**Herramienta:** Pixelorama 1.2.5\
**Proyecto:** El bosque olvidado\
**Nivel:** principiante\
**Objetivo:** crear un ciclo de caminar sencillo y exportarlo como
spritesheet horizontal para GB Studio.

------------------------------------------------------------------------

## 1. Conceptos de animación

-   **Fotograma:** una imagen individual de la secuencia.
-   **Línea de tiempo:** panel donde se organizan fotogramas y capas.
-   **Capa:** permite separar partes del dibujo.
-   **Onion skinning:** muestra fotogramas anteriores o posteriores como
    referencia translúcida.
-   **FPS:** fotogramas reproducidos por segundo.

En Pixelorama, la línea de tiempo organiza fotogramas y capas. La
documentación explica la previsualización, la velocidad y las etiquetas
de fotogramas: [The
Timeline](https://pixelorama.org/user_manual/user_interface/timeline/).

## 2. La animación mínima

Para empezar utilizaremos dos fotogramas por dirección. No buscamos una
animación compleja: queremos que el personaje parezca caminar alternando
los pies.

Una animación de dos fotogramas es suficiente para aprender:

-   En el primer fotograma, un pie queda adelantado.
-   En el segundo, se intercambia la posición de las piernas.
-   El cuerpo se mantiene estable o se desplaza uno o dos píxeles si
    mejora el movimiento.

Evita mover demasiadas partes a la vez. La consistencia entre fotogramas
es fundamental.

## 3. Organizar la línea de tiempo

1.  Abre `protagonista.pxo`.
2.  Localiza la línea de tiempo.
3.  Crea o duplica fotogramas para preparar dos estados de caminar.
4.  Utiliza capas si te ayuda a separar cuerpo, ropa y detalles.
5.  Activa la previsualización de animación para comprobar el resultado.

Los nombres de botones pueden variar. Consulta el manual de la línea de
tiempo si necesitas localizar una función.

## 4. Crear los ciclos

Prepara dos fotogramas para cada una de estas direcciones:

### Mirando hacia abajo

-   Fotograma A: pie izquierdo adelantado.
-   Fotograma B: pie derecho adelantado.

### Mirando hacia arriba

-   Fotograma A: un pie desplazado.
-   Fotograma B: intercambia la posición de los pies.

### Mirando hacia la derecha

-   Fotograma A: una pierna adelantada.
-   Fotograma B: intercambia la posición de las piernas.

Mantén cabeza, torso y accesorios consistentes. Si el personaje parece
saltar involuntariamente, revisa la posición vertical entre fotogramas.

## 5. Velocidad de reproducción

Empieza con una velocidad baja y ajusta visualmente. La línea de tiempo
de Pixelorama permite previsualizar la animación y cambiar los FPS. No
existe una velocidad universal: depende del diseño y de cómo se
reproduzca después en el juego.

Comprueba:

-   ¿Se entiende el movimiento?
-   ¿El personaje cambia de tamaño?
-   ¿La cabeza tiembla sin intención?
-   ¿Los pies alternan correctamente?
-   ¿El ciclo parece continuo?

## 6. Orden final para GB Studio

El PNG de actor animado debe contener seis fotogramas de 16 × 16 píxeles
en una única fila, es decir, **96 × 16 píxeles**:

``` text
+--------+--------+--------+--------+--------+--------+
| Abajo A| Abajo B| Arriba A|Arriba B|Derecha A|Derecha B|
| 16x16  | 16x16  | 16x16  | 16x16  | 16x16  | 16x16  |
+--------+--------+--------+--------+--------+--------+
                    Total: 96 × 16 px
```

No añadas separaciones entre celdas. Cada fotograma debe ocupar
exactamente su celda de 16 × 16 píxeles.

## 7. Exportación de prueba

Utiliza la función de exportación de spritesheet de Pixelorama. La
documentación oficial permite exportar una animación como una sola
imagen con los fotogramas distribuidos en filas y columnas: [Save and
Export](https://pixelorama.org/user_manual/save_and_export/).

Para este recurso:

-   Formato: PNG.
-   Distribución: una fila.
-   Columnas: 6.
-   Filas: 1.
-   Tamaño final esperado: 96 × 16 px.
-   Fondo: transparente.

Comprueba el tamaño del PNG exportado antes de importarlo a GB Studio.

## 8. Lista de comprobación

-   [ ] He creado dos fotogramas para caminar hacia abajo.
-   [ ] He creado dos fotogramas para caminar hacia arriba.
-   [ ] He creado dos fotogramas para caminar hacia la derecha.
-   [ ] He revisado el ciclo en la previsualización.
-   [ ] He mantenido la misma escala y posición general.
-   [ ] He exportado una tira PNG de 96 × 16 px.
-   [ ] El fondo del PNG es transparente.
-   [ ] He conservado el archivo editable `.pxo`.

**Resultado:** primera animación del protagonista lista para probar en
GB Studio.
