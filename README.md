# Tier list de lecturas

Herramienta web gratuita para convertir tus lecturas del año en una *tier list*: trae tu lista de Goodreads, ordena arrastrando las portadas y descarga la imagen.

**Abrir la herramienta:** https://eliecerpa.github.io/tier-list-lecturas/

## Cómo se usa

1. **Trae tu lista.** Hay dos caminos, los dos desde un computador:
   - **Copiar y pegar (un solo paso).** En Goodreads, abre *My Books* → *Read*; al final de la página elige 100 en *per page* y ordena por *Date read*, de lo último leído a lo más antiguo. Selecciona todo (Ctrl+A), copia (Ctrl+C) y pega (Ctrl+V) en la herramienta. Sirve para dos cosas: trae tus libros con sus estrellas y también las portadas de Goodreads, que suelen ser más exactas que las que se encuentran buscando en la web. Si leíste más de 100 libros en el año, repite con la página siguiente.
   - **Archivo de exportación.** En https://www.goodreads.com/review/import → *Export Library*, descarga `goodreads_library_export.csv` y súbelo. Trae toda la biblioteca de una vez, pero las portadas se buscan automáticamente en la web y a veces falta alguna o aparece una equivocada; para tener las de Goodreads, copia y pega después: solo se agregan las portadas.
2. **Ordena.** Cada libro parte en la fila de sus estrellas. Arrastra las portadas entre filas; la fila FAVORITOS parte vacía. El selector de año permite ver un año o «Todos los años».
3. **Descarga la imagen** en PNG o en JPG (más liviana) y compártela.

Si a un libro le falta la portada, su tarjeta muestra «Traer portada», que lleva a las instrucciones para traerlas desde Goodreads. La ficha de cada libro (clic en la portada) dice de dónde salió su portada y permite cambiarla, subir otra o quitarla. «Limpiar todo» borra la lista guardada en el navegador para empezar de nuevo.

Si no tienes tu lista a mano, el botón «Probar con un ejemplo» carga libros conocidos con estrellas inventadas.

## Privacidad

- La lista se guarda solo en el navegador de cada persona (`localStorage`). No hay servidor propio, registro ni analítica.
- Del archivo de Goodreads se leen título, autor, ISBN, estrellas, fechas y estantes. Las reseñas y las notas privadas no se leen ni se guardan.
- Para buscar portadas se consultan títulos, autores e ISBN en Open Library, Amazon y Google Books. Al armar la imagen, algunas portadas pasan por el servicio de imágenes wsrv.nl.

## Limitaciones

- Goodreads solo permite exportar desde su sitio web, no desde la aplicación del teléfono. En el teléfono hay que abrir el sitio en el navegador y pedir la versión de escritorio.
- Goodreads no tiene una interfaz pública: sus portadas exactas solo llegan cuando cada persona copia y pega su estante.
- Las portadas dependen de servicios de terceros que pueden cambiar sin aviso. Las que se buscan automáticamente (Open Library, Amazon y Google Books) a veces son de otra edición y, rara vez, de otro libro: la herramienta descarta las que Open Library asocia a otro título, pero no puede detectarlas todas. Si una portada falta o no corresponde, se puede cambiar, subir o quitar desde la ficha del libro.
- El navegador interno de algunas aplicaciones (Instagram, LinkedIn) puede bloquear la descarga de la imagen. La página lo avisa y sugiere abrirla en Chrome o Safari.

## Desarrollo

- Todo el código está en `index.html`: sin compilación ni dependencias externas, salvo las fuentes de portadas. SortableJS 1.15.6 va incrustado.
- `og.png` es la imagen que muestran LinkedIn y WhatsApp al compartir el enlace.
- `copiar-y-pegar.mp4` (22 segundos, sin sonido, 1,3 MB) muestra los pasos de la opción 1; `copiar-y-pegar.jpg` es su imagen inicial. El video se descarga solo cuando alguien abre «Ver cómo se hace».
- `.nojekyll` hace que GitHub Pages publique los archivos tal cual.
- Si cambia la dirección del sitio, hay que actualizarla en `index.html`: las etiquetas `canonical`, `og:url` y `og:image`, y la constante `SITE`.

## Créditos

- Hecho por Eliecer Peña con *vibe coding* (programación asistida por IA), junto a Claude, para su club de lectura.
- SortableJS: licencia MIT.
- Las portadas pertenecen a sus editoriales y se muestran solo para identificar los libros.
- De libre uso: licencia MIT (archivo `LICENSE`). La licencia cubre el código, no las portadas.
