# FALANGE ACTUALIDAD

Aplicación Android independiente para consultar publicaciones públicas de dos sitios web y abrir cada artículo en su fuente original.

## Funciones
- Noticias recientes de las dos fuentes configuradas.
- Filtro por fuente y sección de publicaciones guardadas.
- Búsqueda por palabras en títulos, extractos y fuente.
- Ordenación de más recientes a más antiguas.
- Actualización manual y conservación local de la última carga disponible.
- Imágenes destacadas cuando la fuente las facilita.
- Apertura del artículo original en el navegador.
- Interfaz adaptable, modo oscuro y emblema aportado para el proyecto.
- Sin cuentas, comentarios, seguimiento ni recopilación de datos personales.

## Fuentes
- https://falange.es/
- https://lafalange.org/

La aplicación consulta sus endpoints públicos de WordPress. La disponibilidad depende de cada sitio y de la conexión del dispositivo. No se inventan titulares: si una fuente falla, se informa al usuario y se conserva la última copia cargada cuando exista.

## Privacidad
Los favoritos y la última carga se guardan localmente en el almacenamiento del WebView. No se envían a un servidor de la aplicación.

## Compilar
En GitHub abre **Actions**, ejecuta **Build Android APK** y descarga el artefacto `FALANGE-ACTUALIDAD-debug` cuando finalice correctamente.

## Aviso
Proyecto independiente y no oficial, sin afiliación ni respaldo institucional. Los titulares, extractos, imágenes y marcas pertenecen a sus respectivos titulares. La inclusión de una publicación no implica verificación independiente. Consulta la publicación original para comprobar su autoría, fecha y contexto.
