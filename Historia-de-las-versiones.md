[English](Version history) | **Español** | [Tiếng Việt](Lịch sử phiên bản)

Unas notas sobre los números de las versiones:
* Hasta que la versión 20061001, el número de la versión indicó la fecha de lanzamiento de la extensión.
* De la serie 20080224._x_, el primer parte indicó la versión de avim.js que se basó la extensión, mientras que el resto indicó la versión de la extensión como un número de revisión de Subversion.
* Desde la versión 20080728.524, el segundo parte no todavía indica un número de revisión de Subversion, porque AVIM se ha traslado a un depósito Git.

### Versión 20080728.525 (en desarrollo)

* Reducir el uso de memoria mientras que varias ventanas están abiertas.
* Resolver las regresiones de teclear.
* Apoyar Silverlight en Firefox 32 y superior.
* AVIM ahora now reconoce los applets de Silverlight después de ocultar el [click-to-play](https://blog.mozilla.org/futurereleases/2013/09/24/plugin-activation-in-firefox/).
* En los editores de texto rico, así como en Komodo IDE y Komodo Edit, el cursor ahora se queda en el lugar correcto después de deshacer y rehacer.
* Una vez más, AVIM detectar que Mudim está activada cuando about:addons está abierto.

### Versión beta <a href="http://avim.1ec5.org/downloads/avim-20080728.525b.xpi" type="application/x-xpinstall" rel="bookmark">20080728.525b</a> (lunes, el 18 de agosto de 2014)

* Mejorar la compatibilidad con Firefox 34.
* Restablecer el apoyo de Google Docs y Google Slides. Cuando AVIM es activado, desactiva automáticamente la característica de herramientas de entrada de Google para evitar los conflictos entre los dos editores de método de entrada.
* Restablecer el apoyo de iCloud.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.524.xpi" type="application/x-xpinstall" rel="bookmark">20080728.524</a> (miércoles, el 26 de febrero de 2014)

* Añadir un menú Entrada en Vietnamita al menú Firefox (Windows y Linux).
* Consolidar los varios botones en la barra de herramientas a un botón único que se parece como un panel en la barra de estatus. Cuando actualiza a Firefox 29, este botón se añade automáticamente a la barra de herramientas.
* Pudes activar o desactivar AVIM por presionar Ctrl dos veces seguidas (⌃⌃ en el Mac), exactamente como en AVIM para Chrome. AVIM toca un sonido pequeño para alertarte que se ha activado o desactivado. Para ajustar el volumen, ir a la entrada de AVIM en about:addons y hacer clic en el botón Opciones o Preferencias.
* Firefox Sync ahora puede sincronizar las preferencias de AVIM sobre varios instalaciones de Firefox y Firefox Móvil.
* Resolver una problema en los controles de texto rico que seleccionar el texto y presionar Backspace borrar demasiados caracteres.
* Añadir una localización portugués por Mauro José da Silva.
* Añadir una localización chinés simplificado por Wang.H.K.
* Apoyar [iCloud](http://www.icloud.com/).
* Apoyar Komodo Edit 8._x_.
* Apoyar Silverlight 4 o superior.
* Apoyar [Ymacs](http://www.ymacs.org/), un editor de código del estilo de emacs.
* Apoyar las selecciones múltiples simultáneas en Ace.
* Borrar el apoyo de 280 Slides, que está cerrado.
* El monitor de scripts ahora puede desactivar las funciones Teclado Virtual en Google Tiếng Việt y Google Việt Nam.
* Resolver una problema en el editor Ace que en unas situaciones la línea actual se ejecutó como código no privilegiado de JavaScript.
* Adoptar la versión del logotipo de AVIM para Silvermel como el icono de la extensión.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.450.xpi" type="application/x-xpinstall" rel="bookmark">20080728.450</a> (sábado, el 5 de marzo de 2011)

* Restorar el apoyo de Firefox 2 después más de dos años. (¡Bienvenidos, los usuarios de Windows 98!) También se apoyan las versiones antiguas de las otras aplicaciones basada en Mozilla.
* Apoyar Firefox 4.
* Cambiar el nombre del método de entrada &ldquo;Automático&rdquo; a &ldquo;Mixto&rdquo;.
* Revisar el diálogo de preferencias. El diálogo reorganizado y reescrito es más fácil para entender y mucho más fiable. Incluye también las opciones del monitor de scripts que sólo eran accesible por about:config.
* Añadir la localización holandés por John Willemse.
* Borrar las localizaciones francés y chino que no se han mantenido. Si te interesa revivir estas localizaciones, por favor contacta a Minh.
* Mejorar la seguridad del monitor de scripts y el apoyo de Silverlight.
* Apoyar las cajas buscar, <acronym class="initialism">URL</acronym>, y dirreción de correo electrónico de <acronym title="HyperText Markup Language " class="initialism">HTML</acronym>5.
* `Shift`+`Backspace` (<span title="Mayúsculas">&#x21e7;</span><span title="Borrar">&#x232b;</span> en el Mac) ahora borra un diacrítico de la palabra previo como hace <a href="http://k-n.co.cc/gotv/" hreflang="en" rel="bookmark" title="Trần Kỳ Nam&rsquo;s homepage: Chương trình Gõ Tiếng Việt">GoTiengVietFx</a>.
* Apoyar la selección multilínea en Komodo <acronym class="intialism">IDE</acronym> y Komodo Edit.
* Apoyar <a href="http://ace.ajax.org/" hreflang="en" rel="boomkark"><acronym title="Ajax.org Code Editor">Ace</acronym></a>, el sucesor de Bespin.
* Apoyar <a href="http://280slides.com/" rel="bookmark">280 Slides</a>.
* Mover el aviso de compatibilidad con <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> del diálogo de preferencias de <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> a la ventana principal de la página Complementos. (El aviso de compatibilidad no es disponible en Firefox 4.)
* Añadir un botón ayuda al diálogo de preferencias para abrir la documentación de <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> en una ventana nueva.
* El monitor de scripts ahora puede desactivar <a href="http://www.google.com/webelements/virtualkeyboard/" hreflang="en" rel="bookmark" title="Google Web Elements: Virtual Keyboard Element">Teclado Virtual de Google</a> en las páginas web.
* Añadir un botón a la barra al derecho para activar y apagar <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>.
* Arreglar el menú del método de entrada en el panel de opciones en Fennec.
* Añadir una opción para reconocer las cajas de contraseña en el panel de opciones de Fennec.
* Resolver una regresión en SeaMonkey que los iconos no aparecían en los botones en la barra de herramientas, sólamente en el diálogo Personalizar.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.366.xpi" type="application/x-xpinstall" rel="bookmark">20080728.366</a> (domingo, el 7 de marzo de 2010)

* Apoyar Microsoft Silverlight 2 o superior. <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> ahora funciona en las cajas de texto estandar de Silverlight. Sin embargo, los applets escrito en código gestionado no se apoyan.
* Añadir la localización alemán por <span lang="de-de" xml:lang="de-de">Erwin D. Glockner</span>.
* Cuando entras `dd` (o `d9` para <acronym>VNI</acronym>) inmediatamente después de número, el `dd` ahora se transforma en símbolo dong.
* Mejorar la detección de los límites de las palabras. Aún cuando la opción &ldquo;Ortografía correcta&rdquo; se selecciona, puedes teclear las palabras vietnamitas inmediatamente después cualquier signo de puntuación, y también conjunto con texto en chino y otras idiomas que no usan espacios. Particularmente, la barra invertida ahora se trata como un límite de palabra.
* Añadir en panel de preferencias especial para los dedos en Fennec 1.0.
* Resolver una problema que la lista de <acronym title="identificadores" class="initialism">IDs</acronym> se vaciaba cuando abrías el panel de preferencias.
* Apoyar combina la tilde con la letra G en &ldquo;<span lang="vi" xml:lang="vi">Ng&#x0303;</span>&rdquo;, la abreviatura de &ldquo;<span lang="vi" xml:lang="vi">Nguyễn</span>&rdquo;.
* Ahora puedes escapar las teclas muertas de <acronym title="VIetnamese Quoted-Readable">VIQR</acronym> y <acronym title="VIetnamese Quoted-Readable">VIQR</acronym>* con una barra invertida cuando se selecciona el método de entrada Automática.
* El monitor de scripts ahora puede desactivar avim.js cuando tecleas en el editor &ldquo;<a href="http://usability.wikimedia.org/wiki/Releases/Babaco" hreflang="en" rel="bookmark" title="Wikipedia Usability Initiative: Releases/Babaco">Babaco</a>&rdquo; experimental de Wikipedia, como también <a href="http://www.codeproject.com/KB/scripting/VietUni2.aspx" hreflang="en" rel="bookmark" title="CodeProject: Fastest &amp; Smallest Vietnamese JavaScript Input Editor">VietUni 1.7</a>.
* Apoyar las versiones alfas de Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym> y Komodo Edit 6.0.
* Los temas <a href="http://www.silvermel.net/" hreflang="en" rel="bookmark" title="themes for firefox and thunderbird">Charamel y Silvermel</a> ahora usan una versión más cremosa del logotipo de <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> en la ventana Complementos y el panel de preferencias de <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>.
* El logotipo de <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> ahora se muestra en la ventana Complementos aún cuando la extensión es desactivada.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.334.xpi" type="application/x-xpinstall" rel="bookmark">20080728.334</a> (domingo, el 5 de julio de 2009)

* Apoyar <a href="https://bespin.mozilla.com/" rel="bookmark" title="Bespin, Code in the Cloud">Bespin</a> 0.2.1 (&ldquo;Cheeky Cirrus&rdquo;) y superior, incluyendo las instalaciones no de Mozilla.
* Apoyar Songbird 1.2.
* Ahorar se trata &ldquo;<span lang="vi" xml:lang="vi">đaư</span>&rdquo; como una palabra mal escrita.
* Resolver una problema que ```gin` ``` no se convertaban en &ldquo;<span lang="vi" xml:lang="vi">gìn</span>&rdquo;.
* Resolver una problema en Windows y Linux que las opciones en el panel de preferencias no estaban activadas o desactivadas correctamente.
* Resolver una problema que el botón &ldquo;Restaurar el valor por defecto&rdquo; siempre estaba activado, aún cuando la lista de <acronym title="identificadores">IDs</acronym> para ignorar ya tenga el valor por defecto.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.325.xpi" type="application/x-xpinstall" rel="bookmark">20080728.325</a> (viernes, el 17 de abril de 2009)

* Apoyar experimentalmente el editor <a href="https://bespin.mozilla.com/" hreflang="en-US" rel="bookmark" title="Bespin, Code in the Cloud">Bespin</a> de Mozilla Labs.
* Apoyar Songbird 1.1.
* Resolver una problema en Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym> y Komodo Edit que <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> no reconocía el cuadro que encapsula SciMoz, que muchas veces tiene la selección en lugar de SciMoz sí mismo.
* Resolver una problema que el cursor flotó cuando rehaga.
* Modificar las mensajes de la localización vietnamita para ser conherente con Firefox y Thunderbird.
* Los desarrolladores Web ahora pueden desactivar <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> dentro de una caja de texto especifica dando la propieded <a href="https://developer.mozilla.org/es/CSS/ime-mode" rel="bookmark" title="Mozilla Developer Center: ime-mode"><code>ime-mode</code></a> de <acronym title="Cascading Style Sheets" class="initialism">CSS</acronym> el valor <code>disabled</code>.
* Resolver una problema en SeaMonkey que los botones de <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> en la barra de herramientos no tenían los iconos.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.306.xpi" type="application/x-xpinstall" rel="bookmark">20080728.306</a> (sábado, el 14 de febrero de 2009)

* Eliminar el lag cuando añadir los signos diacríticos. Ya no hay ningún retraso cuando editar una caja que contiene mucho texto.
* Apoyar el plugin SciMoz (<a href="http://www.scintilla.org/" hreflang="en" rel="bookmark" title="Scintilla and SciTE">Scintilla</a>) en Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym> y Komodo Edit.
* Resolver una problema que todas las contenidas de la caja de texto se seleccionaba después de deshacer; ahora el cursor se queda en su sitio.
* Arreglar la avance automática de los signos diacríticos (por ejemplo, &ldquo;tóan&rdquo; se convierte en &ldquo;toán&rdquo;).
* Resolver una problema que las cajas de texto dentro de las páginas Web no actualizaban sus listas de autocompletación después de añadir los signos diacríticos.
* Resolver una problema en las cajas de texto enriquecido que se desaparecían los signos diacríticos después de deshacer y luego rehacer.
* Desactivar el script Mudim por defecto, porque Mudim es popular y no afecta la performancia cuando desactivarlo.
* Las <acronym title="identificadores" class="initialism">IDs</acronym> de las cajas de texto para ignorar ahora pueden contienen las carácteres de Unicode.
* Permitir que presione `Intro` en la caja de texto <acronym title="identificador" class="initialism">ID</acronym> para añadir la <acronym title="identificador" class="initialism">ID</acronym> en la lista.
* Permitir que presione `Suprimir` o `Borrar` en la lista &ldquo;Cajas de texto para ignorar&rdquo; para borrar las <acronym title="identificadores" class="initialism">IDs</acronym> seleccionados de la lista.
* <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> ahora verifica el nombre (<code>name</code>) de una caja de texto, además de su <acronym title="identificador" class="initialism">ID</acronym>, para decidir ignorar la caja de texto o no.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.290.xpi" type="application/x-xpinstall" rel="bookmark">20080728.290</a> (sábado, el 7 de febrero de 2009)

* <strong>Resolver una vulnerabilidad de seguridad que permite que las páginas Web maliciosas ejecuten el código JavaScript arbitrario con privilegios.</strong>
* Acelerar la edición de una caja de texto multilínea con mucho texto.
* Apoyar experimentalmente la extensión <a href="https://addons.mozilla.org/en-US/firefox/addon/4687" hreflang="ja" rel="bookmark" title="Complementos para Firefox: IME and DiMENSiON"><acronym title="Input Method Editor">IME</acronym> y DiMENSiON</a>.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.280.xpi" type="application/x-xpinstall" rel="bookmark">20080728.280</a> (sábado, el 17 de enero de 2009)

* Añadir una preferencia para admitir los signos diacríticos en las cajas de contraseña. Ten cuidado cuando entres un sitio Web usando una contraseña con diacríticos; es posible que el sitio no pueda procesar las contraseñas de Unicode correctamente.
* Corregir el texto de la preferencia para usar Telex cuando Automática está activada.
* Resolver una problema que las cajas de texto especializadas no actualizan después de editar una palabra comenzada por una letra con diacrítico. Las cajas de texto afectadas incluyen la barra Encontrar y la Barra de Dirección en Firefox, así como la barra Asunto en Thunderbird.
* Resolver una problema que no se guardan las propiedades de los marcadores cuando las editas dentro del Catálogo.
* Ajustar unas reglas de ortografía para impedir las secuencias de vocales inválidas.
* Actualizar el apoyo de los nightlies recientes de BlueGriffon.
* Arreglar la edición en el editor de texto enriquecido de BlueGriffon cuando <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> está activada.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.265.xpi" type="application/x-xpinstall" rel="bookmark">20080728.265</a> (lunes, el 8 de diciembre de 2008)

* Apoyar los nightlies de Firefox 3.2.
* Resolver una problema de las ventanas de preferencias que <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> impide que se cargue el panel incial, por <a href="https://bugzilla.mozilla.org/show_bug.cgi?id=330458" hreflang="en-US" rel="bookmark" title="Bugzilla@Mozilla: No puedes cargar dinamicamente un overlay usando document.loadOverlay hasta que se carga completamente un overlay anterior">Bug 330.458</a>.
* Resolver una problema que impide que los botones en la barra de herramientas aparezca.
* Los botones en la barra de herramientas ahora se parecen como botones desactivadas cuando <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> está desactivada.
* Ahora se reconoce y se desactiva la versión de <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> en <a href="http://xalo.vn/" hreflang="vi" rel="bookmark" lang="vi" xml:lang="vi">XaLộ</a>.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.250.xpi" type="application/x-xpinstall" rel="bookmark">20080728.250</a> (domingo, el 2 de noviembre de 2008)

* <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> ahora functiona en todas las ventanas y cajas de diálogo de las aplicaciones apoyadas, si incluido con la aplicación o con una extensión.
* Apoyar los lanzamientos <a href="http://www.mozilla.org/projects/calendar/sunbird/" hreflang="en" rel="bookmark" title="mozilla.org: Mozilla Sunbird&reg;">Sunbird</a> 1.0 y <a href="http://www.spicebird.com/" hreflang="en" rel="bookmark" title="Spicebird">Spicebird</a> 0.7 próximos.
* Añadir el menú Editar&nbsp;&#x25b8; Entrada en vietnamita en la mayoría de las vantanas de SeaMonkey.
* Reducir el tamaño del instalador más por comprimir los archivos JavaScript. Puedes encontrar los scripts originales no comprimidos en el <a href="http://version.1ec5.org/viewvc.cgi/avim/trunk/" hreflang="en" rel="bookmark" title="1ec5.org ViewVC: avim trunk">repositorio Subversion</a> de <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.237.xpi" type="application/x-xpinstall" rel="bookmark">20080728.237</a> (jueves, el 23 de octubre de 2008)

* Apoyar funcionalmente SeaMonkey 2.0; los menús pueden no aparecer en unos tipos de ventana.
* Apoyar Firefox 3.1 beta 1, Fennec, BlueGriffon, Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym> 5 alfa 3, y el lanzamiento Songbird 1.0 próximo.
* Reducir el tamaño del instalador al nivel de agosto de 2008.
* Corregir los errores de la localización francesa.
* Resolver una problema que entrar `dcd` y `dtd` resultaban de &ldquo;<span lang="vi" xml:lang="vi">đc</span>&rdquo; y &ldquo;<span lang="vi" xml:lang="vi">đt</span>&rdquo;, respectivamente.
* Resolver un error en la caja de diálogo Búsqueda avanzada de Zotero.
* Apoyar los gadgets de la barra Google 5.
* Apoyar las extensiones ErrorZilla Plus, WebChunks, y pyshell.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.217.xpi" type="application/x-xpinstall" rel="bookmark">20080728.217</a> (domingo, el 21 de septiembre de 2008)

* Resolver una problema que impedía que se ignoren algunas cajas de texto.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.210.xpi" type="application/x-xpinstall" rel="bookmark">20080728.210</a> (martes, el 26 de agosto de 2008)
* Empezar a apoyar las versiones alfas de <a href="http://www.activestate.com/Products/komodo_ide/" hreflang="en" rel="bookmark" title="ActiveState: Komodo IDE Overview">Komodo <acronym title="Integrated Development Environment" class="initialism">IDE</acronym></a> 5.0 y <a href="http://www.openkomodo.com/" hreflang="en" rel="bookmark" title="Open Komodo">Komodo Edit</a> 5.0.
* Apoyar las extensiones <a href="http://deepestsender.mozdev.org/" hreflang="en" rel="bookmark" title="mozdev.org: Deepest Sender">Deepest Sender</a>, <a href="https://addons.mozilla.org/es-ES/firefox/addon/3863" rel="bookmark" title="Complementos para Firefox: iMacros for Firefox">iMacros</a>, <a href="https://addons.mozilla.org/es-ES/firefox/addon/1191" rel="bookmark" title="Complementos para Firefox: ReminderFox">ReminderFox</a>, y <a href="http://www.zotero.org/" hreflang="en" rel="bookmark" title="Zotero">Zotero</a>.
* Arreglar la boración de los signos diacríticos por repitición, esta vez para <acronym class="initialism">VNI</acronym> y <acronym title="VIetnamese Quoted-Readable">VIQR</acronym>.
* Resolver una problema de <acronym title="VIetnamese Quoted-Readable">VIQR</acronym> y <acronym title="VIetnamese Quoted-Readable">VIQR</acronym>* que, cuando se entra <tt>o```</tt>, la marca tonal vuelva a la vocal.
* Ignorar los editores de texto enriquecido por los <acronym title="identificadores" class="initialism">IDs</acronym> de los marcos contenedores.
* Apoyar la barra de buscar de la Administrador de Complementos.
* Apoyar Firebug y ScribeFire como ventanas separadas.
* Apoyar las cajas de diálogo de buscar de Thunderbird.
* Apoyar los tipos poco conocidos de cajas de texto, como la etiqueta <code>&lt;isindex></code> de <acronym title="HyperText Markup Language" class="initialism">HTML</acronym>.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.195.xpi" type="application/x-xpinstall" rel="bookmark">20080728.195</a> (sábado, el 16 de agosto de 2008)

* Añadir las localizaciones de chino simplificado y tradicional por <a href="http://stanford.edu/~kmisra/journal/" hreflang="en-us" rel="bookmark" title="Journal();">Karan Misra</a>.
* Arreglar la boración de signos diacríticos por repitición (<abbr title="por ejemplo">p.ej.</abbr>, entrar `o^^` debe producir <samp>o^</samp>).
* Relajar las reglas ortografías más, aceptando `p` inicial. A petición, se acepta `y` donde típicamente se usa `i`.
* Resolver un problema que se acepta &ldquo;uu&rdquo; (<i lang="vi" xml:lang="vi">ưu</i>, <i lang="vi" xml:lang="vi">uư</i>, <abbr title="etcétera">etc.</abbr>) interior.
* Arreglar unos errores tipográficas en la localización en español.
* No incluir el registro de cambios en las versiones empequetadas de esta extensión, para reducir la tamaño de la descarga. Puedes ver una historia de cambios de <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> en esta página.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.185.xpi" type="application/x-xpinstall" rel="bookmark">20080728.185</a> (martes, el 12 de agosto de 2008)

* Resolver un problema que entrar una marca tonal después de una palabra convertía toda la palabra a las letras minúsculas.
* Relajar las reglas de ortografía, porque la funciona de ortografía tiene el propósito de rechazar sólo las palabras que no puedes pronunciar en vietnamita. Ya no rechaza `ka`, `ko`, y `ku`. Además, se acepta <i lang="vi" xml:lang="vi">gìn</i>.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.181.xpi" type="application/x-xpinstall" rel="bookmark">20080728.181</a> (domingo, el 10 de agosto de 2008)

* Apoyar Pencil como aplicación separada.
* Arreglar el botón Ignorar, que quedó desactivada, aún cuando la caja de texto contingua tenía texto.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080728.177.xpi" type="application/x-xpinstall" rel="bookmark">20080728.177</a> (domingo, el 10 de agosto de 2008)

* Apoyar <a href="http://getsongbird.com/" hreflang="en" rel="bookmark" title="Songbird Media Player">Songbird</a> e <a href="http://www.instantbird.com/" hreflang="en" rel="bookmark" title="Instantbird">Instantbird</a>.
* Apoyar las versiones alfas de Firefox 3.1.
* Apoyar las extensiones <a href="https://addons.mozilla.org/es-ES/firefox/addon/33" rel="bookmark" title="Complementos para Firefox: googlebar">googlebar</a>, <a href="https://addons.mozilla.org/es-ES/firefox/addon/138" rel="bookmark" title="Complementos para Firefox: StumbleUpon">StumbleUpon</a>, y <a href="https://addons.mozilla.org/es-ES/firefox/addon/216" rel="bookmark" title="Complementos para Firefox: JavaScript Debugger">Venkman</a>.
* Reescribir las funciones principales para mejorar el funcionamiento.
* No invertir la primera palabra entrada en una caja de texto enriquecido.
* Resolver un problema que las palabras comenzadas por `z` se aceptaban.
* Rechazar las palabras comenzadas por `q` pero no por `qu`, y también las que comienzan por `ka`, `ko`, o `ku`.
* Resolver un problema que las cajas de texto especiales de Firefox no podían estar ignoradas.
* Resolver un problema que unos scripts dentro de las páginas no podían estar desactivadas. Es posible que tengas que restaurar unas preferencias ocultas usando <samp>about:config</samp> para que estos scripts sean desactivados.
* Añadir un botón &ldquo;Restaurar el valor por defecto&rdquo; en la pestaña &ldquo;Cajas de texto para ignorar&rdquo; del panel de preferencias.
* Resolver los problemas que el panel de preferencias no funcionaban como una ventana ordinario en Mac <acronym title="Operating System" class="initialism">OS</acronym> <abbr title="Ten">X</abbr>. Ahora la barra de menús queda visible, las combinaciones de teclas estándares funcionan, y <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> reconoce la caja de texto &ldquo;ID de la caja de texto&rdquo; del panel.
* Ahora puedes automáticamente desactivar <a href="http://github.com/tiendung/vinova/tree/master" hreflang="en" rel="bookmark" title="GitHub: tiendung&rsquo;s vinova at master">Vinova</a> usando una preferencia oculta.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080224.139.xpi" type="application/x-xpinstall" rel="bookmark">20080224.139</a> (martes, el 29 de julio de 2008)

* Añadir una localización en francés.
* Apoyar las versiones beta de <a href="http://www.flock.com/" hreflang="en" rel="bookmark" title="Flock Browser">Flock</a> 2.
* Apoyar las aplicaciones construidas por <a href="http://labs.mozilla.com/projects/prism/" hreflang="en" rel="bookmark" title="Mozilla Labs: Prism">Mozilla Prism</a> (WebRunner).
* Apoyar las versiones alfas de <a href="http://www.mozillamessaging.com/en-US/thunderbird/" hreflang="en" rel="bookmark" title="Mozilla Messaging: Thunderbird">Mozilla Thunderbird</a> 3.
* Las cajas de texto de una sólo línea ya no saltan al comienzo siempre que añadas un signo diacrítico en una palabra.
* Resolver un problema que el monitor de scripts desactivaba la extensión cuando entrar texto en la barra filtro de la barra lateral Marcadores.
* Arreglar el funcionamiento respeto a las listas de menú modificables, usadas en la <a href="http://www.google.com/tools/firefox/toolbar/FT3/intl/es/index.html" rel="bookmark" title="Barra Google para Firefox">Barra Google</a> y la característica Títulos Dinámicos de Firefox.
* Apoyar los árboles modificables.
* Reducir la cantidad de niveles de deshacer y rehacer creadas cuando añadir los signos diacríticos, para acelerar la entrada en las cajas de texto que ya tienes mucho texto.
* El panel de preferencias ahora se muestra correctamente en el Mac, aún si <samp>general.useragent.locale</samp> se ha modificado.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080224.118.xpi" type="application/x-xpinstall" rel="bookmark">20080224.118</a> (martes, el 15 de julio de 2008)

* Añadir una opcion para aceptar las palabras comenzadas por `dz` o `f`, aún cuando la opcion de ortografía sea activada.
* Apoyar más editores de texto enriquecido, incluyendo <a href="http://dojotoolkit.org/book/dojo-book-0-9/part-2-dijit/advanced-editing-and-display/editor-rich-text" hreflang="en" rel="bookmark" title="The Dojo Toolkit: The Book of Dojo: Editor">Dijit.Editor</a> de Dojo.
* Apoyar desactivar unas versiones de <a href="http://www.dactai.com/download.html" hreflang="vi-vn" rel="bookmark" title="Đắc Tài: Download MViet">MViet</a>.
* Apoyar desactivar los scripts <a href="http://xvnkb.sourceforge.net/chim/" hreflang="en" rel="bookmark" title="CHIM"><acronym title="CHuoi&rsquo;s Input Method">CHIM</acronym></a> and <a href="http://code.google.com/p/mudim/" hreflang="vi" rel="bookmark" title="Google Code: mudim"><acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym></a> cuando entrar texto en una página Web. Por defecto, ninguno de los dos scripts se desactivan.
* Añadir las opciones de menú para seleccionar los métodos de entrada anterior y siguiente. Previamente, las etiquetas de atajos de teclas para cambiar el método movían mientras el método cambiaba, pero esta técnica causa problemas en Mac <acronym title="Operating System" class="initialism">OS</acronym> <abbr title="Ten">X</abbr>.
* Ya no puedes cambiar las opciones como el método de entrada cuando <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> está desactivada. Previamente, las opciones de menú de estas opciones estaban desactivadas, pero los atajos de teclas todavía estaban activadas.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080224.110.xpi" type="application/x-xpinstall" rel="bookmark">20080224.110</a> (domingo, el 13 de julio de 2008)

* Añadir un <dfn>monitor de scripts</dfn>, que aborda los problemas de compatibilidad con los scripts <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>/<acronym title="HAO Input Method">HIM</acronym>, VietTyping, y VietUni por desactivar cualesquiera instancias de esos cuando entrar texto en una página Web.
* Añadir una preferencia para desactivar el monitor de scripts, por si cause las problemas de funcionamiento.
* Automáticamente convertir los <acronym title="identificadores" class="initialism">IDs</acronym> de cajas de texto al minúsculo.
* La caja de texto de <acronym title="identificadores" class="initialism">IDs</acronym> ahora se quita después de que el <acronym title="identificador" class="initialism">ID</acronym> se ignore.
* Resolver los problemas de codificación que impiden que la localización en vietnamita cargue. (Gracias a <span lang="vi" xml:lang="vi">Trần Xuân Huy</span>.)

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080224.96.xpi" type="application/x-xpinstall" rel="bookmark">20080224.96</a> (sábado, el 5 de julio de 2008)

* Resolver un problema que <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> no se apagaba después de presionar el botón Apagar <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym>.
* Apoyar la extensión <a href="https://addons.mozilla.org/es-ES/firefox/addon/8487" rel="bookmark" title="Complementos para Add-ons: Pencil">Pencil</a>.
* Resolver un problema que el panel en la barra de estado no funciona dentro de <a href="https://addons.mozilla.org/es-ES/firefox/addon/16" rel="bookmark" title="Complementos de Firefox: ChatZilla">ChatZilla</a>.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080224.93.xpi" type="application/x-xpinstall" rel="bookmark">20080224.93</a> (viernes, el 4 de julio de 2008)

* Actualizar la página oficial del proyecto a 1ec5.org.
* No distingue las letras minúsculas de las mayúsculas en los <acronym title="identificadores" class="initialism">IDs</acronym> de las cajas de texto para ignorar.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080224.91.xpi" type="application/x-xpinstall" rel="bookmark">20080224.91</a> (jueves, el 3 de julio de 2008)

* Añadir un aviso que indicar cuando <a href="https://addons.mozilla.org/es-ES/firefox/addon/mudim/" rel="bookmark" title="Complementos de Firefox: Mudim"><acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym></a> está activada y prendido, junto con un botón de apagar <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> (pero no desactivarla). <acronym title="Mudzot&rsquo;s Input Method">Mudim</acronym> entremete con <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> con frecuencia, porque las dos extensiones tiene el mismo uso.
* Optimizar las imágenes de los botones de la barra de herramientas.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080224.87.xpi" type="application/x-xpinstall" rel="bookmark">20080224.87</a> (miércoles, el 2 de julio de 2008)

* Añadir una ventana de preferencias que actualmente incluye todas las opciones disponibles por <samp>about:config</samp>.
* Añadir los botones para activar y desactivar <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> y para seleccionar el método de entrada. Puedes añadir estos botones a la barra de herramientas usando la caja de diálogo Personalizar la Barra de Herramientas.
* Apoyar las aplicaciones <acronym title="Asynchronous JavaScript And XML">AJAX</acronym> como <a href="https://mail.google.com/?hl=es" rel="bookmark" title="Gmail de Google">Gmail</a> y los editores de texto enriquecido como <a href="http://www.fckeditor.net/" hreflang="en" rel="bookmark" title="FCKeditor">FCKeditor</a>. Necesita probarlo más, sin embargo.
* Resolver un problema que <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> ignoraba las palabras siguiendas unas caracteres de puntuación, como las comillas inteligentes y las elipsis.
* Cambiar el atajo de teclas para alternar <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> a `Ctrl`+`Alt`+`V` (<span title="Opción">⌥</span><span title="Comando">⌘</span>V en el Mac) para evitar una colisión con Adblock Plus.
* Añadir los atajos de teclas `Ctrl`+`:` (<span title="Comando">⌘</span>:) y `Ctrl`+`;` (<span title="Comando">⌘</span>;) para regresar y avanzar en la lista de métodos de entrada.
* Añadir el atajo de teclas `Ctrl`+`Alt`+`S` (<span title="Opción">⌥</span><span title="Comando">⌘</span>S) para alternar la opción &ldquo;Ortografía correcta&rdquo;.
* Añadir el atajo de teclas `Ctrl`+`Alt`+`;` (<span title="Opción">⌥</span><span title="Comando">⌘</span>;) para alternar la opción &ldquo;Acentos viejos&rdquo;.
* Borrar la opcion de menú para alternar el panel en la barra de estado, porque ahora es superflua con la ventana de preferencias.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080224.66.xpi" type="application/x-xpinstall" rel="bookmark">20080224.66</a> (jueves, el 19 de junio de 2008)

* Arreglar las opciones de verificación del menú, que completamente no funcionaban.
* Añadir una opcion para mostrar y ocultar el panel en la barra de estado.

### Versión <a href="http://avim.1ec5.org/downloads/avim-20080224.59.xpi" type="application/x-xpinstall" rel="bookmark">20080224.59</a> (lunes, el 16 de junio de 2008)

* El primer lanzamiento por <span lang="vi" xml:lang="vi">Minh Nguyễn</span>, basado en el código refactorizado por <span lang="vi" xml:lang="vi">Hiếu Đặng</span>.
* Apoyar Firefox 3 y terminar el apoyo de Firefox 2.
* Cambiar los botones de de radio en la barra de estado con un menú emergente discreto.
* Añadir un menú identical debajo del menú Editar, para los que ocultan su barra de estado.
* Apoyar las ventanas aparte de la ventana de navegación principal, incluyendo la caja de diálogo Propiedades de Marcador, la ventana Catálogo, las cajas de diálogo <code>prompt()</code> por JavaScript, y cualquier otro documento de <acronym title="XML User Interface Language">XUL</acronym> afectado por un overlay listado en <samp>chrome.manifest</samp>. No se apoyan la barra filtro de <samp>about:config</samp> y la barra código de la Console de Errores.
* Borrar los atajos de teclas que chocar con los atajos incorporados y de otras extensiones.
* Sustituir el &ldquo;método de entrada&rdquo; Apagada por una opción Activada separada.
* Añadir el atajo de teclas `Ctrl`+`Shift`+`V` (<span title="Mayúsculas">⇧</span><span title="Comando">⌘</span>V en el Mac) para alternar <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>; este atajo no choca con cualquier atajo de teclas incorporado, pero sí choca con <a href="https://addons.mozilla.org/es-ES/firefox/addon/1865" rel="bookmark" title="Complementos de Firefox: Adblock Plus">Adblock Plus</a>.
* Sustituir el archivo de texto plano de preferencias <samp>avim_prefs</samp> con las entradas en el servicio de preferencias incorporado en Firefox. Los usuarios de las versiones anteriores tienen que configurar sus opciones otra vez.
* Puedes configurar las opciones avanzadas usando <samp>about:config</samp>. Estas opciones son: los <acronym title="identificadores" class="initialism">IDs</acronym> de las cajas de texto que <acronym title="Advanced Vietnamese Input Method">AVIM</acronym> debe ignorar y los métodos verdaderos que contribuir a Automática.
* Asegurar que cualquier cambio de preferencias se refleja en todas las ventanas actuales, y también las ventanas que se abrirán en el futuro.
* Localizar en español, porque <span lang="vi" xml:lang="vi">Minh</span> habla español.
* Localizar en vietnamita, en caso de que habrá una traducción oficial en vietnamita para Firefox. Podemos esperar&hellip;

### Versión <a href="https://addons.mozilla.org/en-US/firefox/downloads/file/10359/avim-20061001-fx.xpi" type="application/x-xpinstall" rel="bookmark" title="Firefox Add-ons: AVIM 20061001">20061001</a> (domingo, el 1&ordm; de octubre de 2006)

* Integrar con la versión más reciente del script <acronym title="Advanced Vietnamese Input Method">AVIM</acronym>.

### Versión <a href="https://addons.mozilla.org/en-US/firefox/downloads/file/10357/avim-20060714-fx.xpi" type="application/x-xpinstall" rel="bookmark" title="Firefox Add-ons: AVIM 20060714">20060714</a> (viernes, el 14 de julio de 2006)

* El primero lanzamiento por <span lang="vi" xml:lang="vi">Hiếu Đặng</span>.
