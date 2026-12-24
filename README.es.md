<div align="center">

[English](README.md) · [العربية](README.ar.md) · **Español** · [简体中文](README.zh-CN.md)

# Raff · رفّ

**Tus libros de papel, en una estantería 3D que se parece a la tuya.**

[**Descargar para Windows**](../../releases/latest) · gratis · Windows 10 y 11, 64 bits

<img src="images/shelf.jpg" alt="Una estantería de madera en 3D con libros fotografiados a su tamaño real" width="860">

</div>

*Raff* (رفّ) significa «estante» en árabe.

## La idea

La mayoría de las aplicaciones de biblioteca convierten tus libros en una lista de miniaturas idénticas. Los libros de tu pared no son idénticos: uno es alto, otro es delgado y otro tiene un lomo agrietado que reconoces desde el otro lado de la habitación.

Raff conserva eso. Fotografías tu propio ejemplar, la portada, el lomo y la contraportada, y aparece en una estantería 3D a su tamaño real, con tu puntuación, tu reseña y tus notas dentro.

## Qué hace

| | |
| --- | --- |
| **Fotografiar un libro** | Haz las fotos con el móvil y llegan al ordenador. Raff detecta los bordes, endereza la portada y corrige la luz. Puedes ajustarlo todo a mano. |
| **Tamaño real** | Raff busca las medidas de tu edición, así que un libro de bolsillo queda más bajo que uno de tapa dura. Si no las encuentra, elige un formato común o escríbelas. |
| **Un libro que puedes girar** | Mira la portada, el lomo y la contraportada, y ábrelo: tu reseña está en la primera página. |
| **Reseñas y notas** | Puntúa, escribe a pantalla completa y sin distracciones, guarda citas con su número de página y exporta a Word, PDF o texto sin formato. |
| **Leer un PDF** | Adjunta un PDF a un libro y léelo en la aplicación pasando las páginas, de izquierda a derecha o de derecha a izquierda. |
| **Ordena a tu gusto** | Arrastra los libros por los estantes, muestra la portada o el lomo, pon nombre a tus estantes y elige entre ocho acabados con luz de día o de tarde. |
| **En el móvil** | Abre toda tu biblioteca en el navegador del móvil a través de tu propia red Wi-Fi. |
| **Buscar** | Por título, autor o tus propias notas. En la estantería solo quedan los libros que coinciden. |

<p align="center"><img src="images/crop.jpg" alt="Recorte de una foto de portada por sus cuatro esquinas" width="49%"> <img src="images/review.jpg" alt="Un libro abierto con la reseña en la primera página" width="49%"></p>
<p align="center"><img src="images/ring.jpg" alt="El anillo de opciones alrededor de un libro" width="49%"> <img src="images/reader.jpg" alt="Lectura de un PDF como un libro abierto" width="49%"></p>
<p align="center"><img src="images/finishes.jpg" alt="Los ocho acabados de la estantería" width="99%"></p>

## Instalación

1. Abre la [última versión](../../releases/latest) y descarga `Raff-Setup-….exe` (unos 115 MB).
2. Ejecútalo. Windows puede mostrar **«Windows protegió su PC»**, porque el instalador no está firmado con un certificado de pago. Si lo descargaste desde esta página, elige **Más información** y luego **Ejecutar de todas formas**.
3. Acepta el acuerdo (en inglés o árabe), elige una carpeta y abre Raff.

Para comprobar que tu descarga es la original, compara su huella con el valor SHA-256 que aparece en las notas de la versión:

```powershell
Get-FileHash .\Raff-Setup-0.5.0.exe
```

## Tu primer libro

Por ahora la aplicación está en inglés y árabe; estos son los nombres de los botones en inglés.

1. Elige **Add book** y después **Take photos with phone**.
2. Escanea el código con el móvil. Los dos dispositivos deben estar en la misma red Wi-Fi.
3. Fotografía la portada, el lomo y la contraportada. Revisa los bordes en el ordenador.
4. Escribe el título y elige **Look up** para completar el autor, las páginas y el tamaño.
5. Elige **Add to shelf**.

## Tu biblioteca en el móvil

<p align="center"><img src="images/phone.jpg" alt="La biblioteca en el navegador del móvil" width="720"></p>

En **Settings › Phone**, activa el acceso y escanea el código. No hay que instalar nada en el móvil. El enlace funciona mientras Raff esté abierto en el ordenador. Si el Firewall de Windows pregunta, permite las redes privadas.

## Privacidad y dónde se guardan tus libros

- Tu biblioteca es una carpeta normal de tu ordenador: `Documents\Raff Library`. Sigue ahí aunque actualices o desinstales Raff.
- Raff no tiene servidor, cuentas, anuncios ni rastreo.
- Cuando buscas los datos de un libro, su título, autor o ISBN se envía a catálogos públicos: Open Library, Internet Archive, Wikidata, Google Books y Apple Books. Puedes desactivar la búsqueda automática.
- La sincronización es opcional y al principio está desactivada. Usa una carpeta que ya compartas entre dispositivos (como OneDrive o Dropbox) o tu propio Google Drive.
- El acceso desde el móvil también es opcional. Tu biblioteca se ofrece entonces solo en tu red y solo a los dispositivos que tengan tu código.
- Raff guarda copias anteriores de la biblioteca y puede mantener una segunda copia en otra carpeta o unidad.

## Cómo se hizo

Raff es un programa de escritorio creado con [Electron](https://www.electronjs.org) y TypeScript, con ayuda de la inteligencia artificial.

- **La estantería** es una escena 3D real dibujada con [Three.js](https://threejs.org). Cada libro es un modelo construido a partir de su altura, anchura, grosor y fotos.
- **Las portadas** se enderezan localizando las cuatro esquinas en la foto y deshaciendo la perspectiva de la cámara, en tu propio ordenador.
- **La interfaz** usa [Preact](https://preactjs.com) y se diseñó a la vez para árabe e inglés, de modo que todo se refleja correctamente: barras, estantes y dirección de las páginas.
- **El lector** se basa en [PDF.js](https://mozilla.github.io/pdf.js/), de Mozilla.
- **La sincronización** combina los cambios libro a libro, así que puedes editar en dos dispositivos por separado y unirlos después.

La lista completa de componentes de código abierto y sus licencias está en [THIRD-PARTY.txt](THIRD-PARTY.txt).

## Preguntas

**¿Es gratis?** Sí, para uso personal, educativo y profesional.

**¿Es de código abierto?** No. Esta página contiene el programa y su documentación, no su código fuente. El programa instalado está bloqueado y una copia modificada no se inicia.

**¿Hay versión para Mac, Linux, Android o iPhone?** Por ahora no. El programa funciona en Windows, y los móviles abren la biblioteca en el navegador.

**¿En qué idiomas está la aplicación?** En esta versión, en árabe e inglés. El español y el chino simplificado llegarán en la próxima actualización, así que la aplicación hablará los cuatro idiomas de esta página.

**¿Algo falla o falta?** [Abre una incidencia](../../issues) e indica tu versión (**Settings › About**) y qué hiciste antes de que ocurriera. No adjuntes fotos ni archivos privados.

## Licencia

© 2026 kar1qan. Todos los derechos reservados. Uso gratuito según el [acuerdo de licencia de usuario final](LICENSE.txt) (en inglés; [en árabe](LICENSE.ar.txt)). Puedes compartir gratis el instalador sin modificar; no puedes modificar, vender ni aplicar ingeniería inversa a Raff, salvo cuando la ley te dé ese derecho.

Las portadas que aparecen en las imágenes pertenecen a sus editoriales y artistas.
