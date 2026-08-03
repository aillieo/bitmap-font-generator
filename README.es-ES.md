

# Forma rápida y fácil de generar BMFont con imágenes

## Uso

1. Crea un directorio y usa el nombre de la fuente que estás generando
2. Prepara las imágenes de los caracteres para el BMFont; debes nombrar las imágenes con el carácter correspondiente, como `1.png, 好.png, a.png` en la siguiente figura, o alternativamente puedes nombrar el archivo de imagen con dos guiones bajos seguidos del código Unicode del carácter (base decimal), como `__35.png, __37.png, __46.png`.
3. Si es necesario, modifica algunas configuraciones en `gen_fnt.py`; los parámetros se encuentran en la clase `FntConfig`
4. Coloca las imágenes de los caracteres para generar la fuente y el script `gen_fnt.py` en el directorio creado en el paso 1, y luego ejecuta el script; obtendrás el BMFont, que incluye un archivo de descripción `fnt` y una o más imágenes como textura

![source_images.png](source_images.png)


## Requisitos

Python 3.x
Pillow

---

# Forma rápida y práctica de generar archivos de fuente BMFont con imágenes

## Instrucciones de uso

1. Crea un nuevo directorio, cuyo nombre sea el de la fuente que vas a generar
2. Prepara los archivos de imagen de los caracteres para generar la fuente. Asegúrate de nombrar las imágenes con el carácter correspondiente, como `1.png, 好.png, a.png` en la figura siguiente, o nombra la imagen con dos guiones bajos seguidos del valor de código Unicode del carácter (en decimal), como `__35.png, __37.png, __46.png` en la figura
3. Según sea necesario, modifica los parámetros de configuración en `gen_fnt.py`, los cuales se encuentran en la clase `FntConfig`
4. Coloca los archivos de imagen de los caracteres y `gen_fnt.py` en el directorio creado en el paso 1. Ejecuta el script para generar el archivo de fuente, que incluirá un archivo de descripción de fuente `fnt` y una o varias imágenes de textura

![source_images.png](source_images.png)


## Requisitos de ejecución

Python 3.x
Pillow
