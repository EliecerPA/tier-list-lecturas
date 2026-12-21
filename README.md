# Tier list de lecturas

[Abre la herramienta](https://eliecerpa.github.io/tier-list-lecturas/) para ordenar tus lecturas y compartirlas en una imagen. Es gratis y funciona sin registro.

Genovencio, la calavera que lee el libro amarillo, te recibe en la portada. Cuando cargas tus libros, pasa a la cabecera para dejar espacio a las portadas. Si quieres explorar la herramienta, pulsa **Probar un ejemplo**. Los 30 libros de muestra tienen estrellas inventadas y se reemplazan al cargar tu lista.

## Cómo empezar

Elige una de las tres opciones para ver sus instrucciones. En la portada, **Traer mi lista** abre directamente la primera y **Ver tutorial** muestra un video de 22 segundos.

- **Copiar y pegar.** En el computador, abre *My Books* → *Read* en Goodreads. Al final de la página, elige 100 en *per page* y ordena por *Date read* de más reciente a más antiguo (*desc.*). Selecciona todo con Ctrl+A, copia con Ctrl+C y pega aquí con Ctrl+V. En Mac usa ⌘. Así llegan tus libros, estrellas y portadas. Si necesitas más páginas, repite el proceso con cada una. Funciona en Chrome, Edge, Firefox y Safari. Entran solo los libros marcados como leídos, aunque copies el estante *All* o *Want to Read*.
- **Subir un CSV.** En [Import and export de Goodreads](https://www.goodreads.com/review/import), pulsa *Export Library*. Descarga `goodreads_library_export.csv` y súbelo o arrástralo a la página. Las portadas se buscan en la web. Si falta alguna o es incorrecta, puedes pegar el estante después para traer las de Goodreads sin duplicar libros. Si ya tienes una lista y subes otro CSV, eliges entre **Actualizar y agregar libros**, que conserva tu lista, actualiza las notas y suma los libros nuevos, y **Reemplazar mi biblioteca**, que deja solo los libros del CSV y pide confirmación.
- **Agregar a mano.** Escribe un título, añade el autor si quieres, elige las estrellas y pulsa **Agregar**.

## Cómo elegir el año

El selector amarillo **Año** indica cuántos libros hay en cada vista. La herramienta conserva la selección si contiene libros. Si queda vacía, elige el año con más lecturas y, en caso de empate, el más reciente.

Si ningún libro tiene fecha de lectura, verás **Todos los años** con la lista completa. Para encontrar las lecturas de un año concreto, revisa el orden de *Date read* en Goodreads y vuelve a copiar las páginas que tengan fechas. Pegar la misma página dos veces conserva una sola copia de cada libro.

Cuando Goodreads indica cuándo agregaste los libros, puedes elegir **Filtrar por año de agregado** para incluir los que no tienen fecha de lectura. Ese año puede ser distinto del año en que los leíste. **Usar solo fechas de lectura** desactiva la opción.

## Ordenar, guardar y compartir

Cada libro parte en la fila de sus estrellas. Si en Goodreads usas medias estrellas o cuartos, va a la fila de la estrella más cercana (3,5 sube a 4 ⭐) y, dentro de la fila, quedan de mayor a menor nota. La nota exacta llega con el CSV o al pegar directamente desde Goodreads, y se ve al seleccionar el libro. Si cambias una nota en Goodreads y vuelves a cargar tu lista, el libro pasa a su fila nueva, salvo que ya lo hayas movido tú a otra.

Arrastra las portadas entre filas. Los libros sin estrellas quedan en **Fuera de la imagen** y puedes moverlos al tablero. Si falta una portada, pulsa **Traer portada**. Al seleccionar un libro puedes ver de dónde salió la imagen, cambiarla, subir otra o quitarla. **Ver en Goodreads** abre la página del libro, y las flechas ← y → pasan a los demás libros de la misma fila.

En **Todos los años**, los libros de una misma saga parten juntos y en orden dentro de su fila. **Ordenar por saga** hace lo mismo en cualquier vista sin cambiar ningún libro de fila, y se puede deshacer. No es lo mismo que **Juntar sagas**, que deja una sola portada por saga.

Pulsa **Crear imagen** y descarga un PNG o un JPG. **Descargar HTML** baja la tier list como una página web que se abre con doble clic: al hacer clic en un libro, su portada se ve en grande con el título, el autor, las estrellas, la fecha de lectura y su enlace a Goodreads, y las flechas recorren los libros de esa fila. En esa página las portadas van enlazadas, no incrustadas, así que necesita conexión a internet. Para seguir editando en otro navegador, usa **Guardar respaldo** y luego **Abrir respaldo**. **Limpiar todo** borra la lista guardada en ese navegador tras pedir confirmación.

## Privacidad

- La lista se guarda solo en el navegador de cada persona (`localStorage`). No hay servidor propio, registro ni analítica.
- De Goodreads se leen título, autor, ISBN, estrellas, fechas, estantes y el número del libro, que sirve para enlazar su página. Las reseñas y las notas privadas no se leen ni se guardan.
- Para buscar portadas se consultan títulos, autores e ISBN en Open Library, Amazon y Google Books. Al armar la imagen, algunas portadas pasan por el servicio de imágenes wsrv.nl.
- La página que baja **Descargar HTML** contiene lo que se ve en el tablero: títulos, autores, estrellas, fechas de lectura, los enlaces de las portadas y el enlace de cada libro en Goodreads.

## Limitaciones

- Goodreads solo permite exportar desde su sitio web, no desde la aplicación del teléfono. En el teléfono hay que abrir el sitio en el navegador y pedir la versión de escritorio.
- Goodreads no tiene una interfaz pública: sus portadas exactas solo llegan cuando cada persona copia y pega su estante.
- Las portadas dependen de servicios de terceros que pueden cambiar sin aviso. Las que se buscan automáticamente (Open Library, Amazon y Google Books) a veces son de otra edición y, rara vez, de otro libro: la herramienta descarta las que Open Library asocia a otro título, pero no puede detectarlas todas. Si una portada falta o no corresponde, se puede cambiar, subir o quitar desde la ficha del libro.
- En la página descargada con **Descargar HTML**, cada portada es un enlace a Goodreads, Open Library u otro sitio. Si un enlace deja de responder, ese libro aparece con su título.
- El navegador interno de algunas aplicaciones (Instagram, LinkedIn) puede bloquear la descarga de la imagen. La página lo avisa y sugiere abrirla en Chrome o Safari.

## Desarrollo

- El código, SortableJS 1.15.6 y la ilustración de Genovencio en WebP están dentro de `index.html`. No hace falta compilar.
- `og.png` es la imagen que muestran LinkedIn y WhatsApp al compartir el enlace.
- `copiar-y-pegar.mp4` muestra cómo copiar y pegar desde Goodreads. Dura 22 segundos, pesa 1,3 MB y se reproduce sin sonido al abrir el tutorial. `copiar-y-pegar.jpg` es su vista previa. Ambos archivos van junto a `index.html`.
- `.nojekyll` hace que GitHub Pages publique los archivos tal cual.
- Si cambia la dirección del sitio, hay que actualizarla en `index.html`: las etiquetas `canonical`, `og:url` y `og:image`, y la constante `SITE`.

## Créditos

- Hecho por Eliecer Peña con *vibe coding* (programación asistida por IA), junto a Claude, para su club de lectura.
- SortableJS: licencia MIT.
- Las portadas pertenecen a sus editoriales y se muestran solo para identificar los libros.
- De libre uso: licencia MIT (archivo `LICENSE`). La licencia cubre el código, no las portadas.
