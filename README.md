# Catálogo de muebles de oficina · CEDIS · BLEN

Sitio estático para GitHub Pages. Muestra el inventario de muebles de oficina del CEDIS con cifras por categoría, estado y tarima, y una tarjeta con foto por mueble. Las personas autorizadas editan el catálogo desde la misma página y lo publican con un clic.

## Archivos del repositorio

| Archivo | Contenido | Quién lo modifica |
|---|---|---|
| `index.html` | La página (diseño, gráficas, modo edición, publicación). | Se reemplaza a mano solo cuando cambia el diseño o una función. |
| `catalogo.json` | Los datos: fecha del conteo, muebles y fotos. | La página lo reescribe cada vez que alguien da clic en **Publicar cambios**. |
| `README.md` | Este instructivo. | Se actualiza cuando cambia el procedimiento. |

Los tres archivos se colocan en la raíz del repositorio, sin carpetas.

## Cómo funciona

- El inventario no se guarda en el navegador de nadie. En cada visita la página lee `catalogo.json` del repositorio; lo publicado ahí es lo que ven todas las personas con el enlace.
- Quien edita abre la página con `?editar` al final de la dirección, hace los cambios y da clic en **Publicar cambios**. La página escribe el nuevo `catalogo.json` en el repositorio usando la llave de acceso de GitHub de esa persona.
- GitHub Pages tarda de uno a dos minutos en mostrar a los visitantes la versión recién publicada.
- Cada publicación queda registrada en el historial del repositorio con fecha, hora y la cuenta que la hizo.

## Publicación inicial (una sola vez)

1. Crear un repositorio en GitHub. Con una cuenta gratuita, GitHub Pages requiere que el repositorio sea público.
2. Entrar a **Add file → Upload files**, arrastrar `index.html`, `catalogo.json` y `README.md`, y confirmar con **Commit changes**.
3. Entrar a **Settings → Pages**. En **Source** elegir **Deploy from a branch**, rama principal (`main`), carpeta `/ (root)`, y guardar.
4. Esperar de uno a dos minutos. La dirección del sitio aparece en esa misma pantalla, con la forma `https://USUARIO.github.io/REPOSITORIO/`.

La página identifica el repositorio a partir de esa dirección. Solo si el sitio usa un dominio propio, o publica desde una rama distinta a la principal, se deben llenar los datos de la línea `const GITHUB = {usuario: '', repositorio: '', rama: ''};` dentro de `index.html`.

## Alta de una persona editora

Cada persona que vaya a publicar necesita dos cosas: permiso de escritura en el repositorio y una llave de acceso propia.

### 1. Permiso en el repositorio

- **Dueña o dueño del repositorio:** ya tiene permiso.
- **Otra persona:** debe tener cuenta de GitHub. En el repositorio, entrar a **Settings → Collaborators → Add people**, buscar su usuario e invitarla. La persona debe aceptar la invitación que recibe por correo.

### 2. Llave de acceso (personal access token)

La llave se genera en la cuenta de GitHub de cada persona, en **Settings → Developer settings → Personal access tokens**. El tipo de llave depende del caso:

| Caso | Tipo de llave | Configuración |
|---|---|---|
| Dueña o dueño del repositorio | **Fine-grained token** | *Repository access*: **Only select repositories** → el repositorio del catálogo. *Permissions → Repository permissions → Contents*: **Read and write**. |
| Persona invitada como colaboradora en un repositorio de cuenta personal | **Token (classic)** | Marcar únicamente el alcance **public_repo**. |

Consideraciones sobre las llaves:

- Las llaves *fine-grained* solo dan acceso a repositorios de la propia cuenta o de una organización a la que se pertenece; por eso las personas invitadas a un repositorio personal requieren una llave clásica.
- Una llave clásica con `public_repo` permite escribir en todos los repositorios públicos a los que esa cuenta tiene acceso, no solo en el del catálogo. Si se requiere limitar el acceso al catálogo únicamente, el repositorio debe pertenecer a una organización de GitHub y las personas editoras deben ser miembros de ella, para que usen llaves *fine-grained*.
- Se recomienda asignar fecha de vencimiento a la llave. Al vencer, la página lo indica y pide una nueva.
- GitHub muestra la llave una sola vez al generarla; debe copiarse en ese momento.
- La llave equivale a una contraseña: no se comparte ni se envía por correo o mensajería.

## Actualización del inventario

1. Abrir el sitio agregando `?editar` al final de la dirección: `https://USUARIO.github.io/REPOSITORIO/?editar`.
2. Dar clic en **Editar catálogo** y realizar los cambios:
   - **Editar** en cada tarjeta, para modificar descripción, código, tarima, categoría, cantidad, estado o fotos, o para eliminar el mueble.
   - **+ Agregar mueble**, para dar de alta un renglón.
   - **Importar Excel**, para reemplazar todo el catálogo con un conteo nuevo (`.xlsx` con las columnas Código, Descripción, Categoría y Cantidad; Tarima, Estado y Estatus son opcionales).
   - **Fecha del conteo**, para cambiar el mes que se muestra.
3. Dar clic en **Publicar cambios**.
4. La primera vez, la página pide la llave de acceso. Pegarla y dar clic en **Conectar**. Con la casilla **Recordar la llave en este equipo** marcada no se vuelve a pedir en ese navegador; en equipos compartidos la casilla debe desmarcarse.
5. Esperar el mensaje **Publicado**. Los visitantes ven la versión nueva en uno o dos minutos.

Mientras no se publique, los cambios existen únicamente en la pantalla donde se hicieron. Si la pestaña se cierra antes de publicar, se pierden; el navegador muestra un aviso antes de cerrar. **Descartar cambios** regresa a la versión publicada.

## Situaciones previstas

- **Dos personas editan al mismo tiempo.** Si alguien publica después de que otra persona abrió la página, a la segunda se le avisa antes de publicar. Puede descartar sus cambios y recargar para ver la versión nueva, o dar clic en **Publicar de todos modos**, en cuyo caso su versión reemplaza por completo a la anterior. Las versiones no se combinan.
- **Llave inválida, vencida o sin permiso.** La página lo indica y no publica; los cambios permanecen en pantalla para reintentar con una llave vigente.
- **Recuperación de una versión anterior.** En el repositorio, abrir `catalogo.json`, entrar a **History** y restaurar la versión requerida.
- **Respaldo.** En modo edición, **Descargar respaldo** guarda una copia de `catalogo.json` en la computadora.
- **Cambio o baja de llave.** En modo edición, **GitHub conectado · cambiar llave** permite capturar otra llave u **Olvidar llave** en ese equipo. Para dar de baja a una persona se retira su acceso en **Settings → Collaborators**.

## Consideraciones

- **Acceso al modo edición.** La dirección con `?editar` no es un candado: cualquier persona que la conozca puede entrar al modo edición, pero sin una llave con permiso sobre el repositorio no puede publicar.
- **Información pública.** Todo lo que esté en `catalogo.json`, incluidas las fotos, es visible para cualquier persona que tenga la dirección del sitio.
- **Dónde queda la llave.** La llave se guarda únicamente en el navegador de la persona editora y se envía únicamente a `api.github.com`. No se escribe en `catalogo.json` ni en el repositorio.
- **Apertura local.** Al abrir `index.html` con doble clic desde la computadora se muestra únicamente la copia de respaldo incluida en la página, que corresponde a la fecha en que se generó el archivo. La versión vigente, la edición y la publicación solo están disponibles desde la dirección web.
- **Datos iniciales.** El `catalogo.json` incluido se generó a partir del archivo `Catalogo_Muebles_Oficinas_Sept24_corregido.xlsx`: conteo de septiembre de 2024, 31 renglones, 66 piezas, 16 tarimas, una foto por renglón.
