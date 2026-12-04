# Página web del SME Student Chapter UNA Puno

Sitio institucional del capítulo estudiantil de la Society for Mining, Metallurgy & Exploration (SME) en la Universidad Nacional del Altiplano, Puno. Lo mantiene Brandon Quispe (junta directiva del chapter).

- URL: https://smeunapuno.github.io
- Alojamiento: GitHub Pages, rama `main`, carpeta raíz. Cada push publica en 1 o 2 minutos; los navegadores guardan caché hasta unos 10 minutos (probar con Ctrl + Shift + R o incógnito).
- **Versión de caché:** las 5 páginas cargan `styles.css?v=…` y `main.js?v=…`. Al cambiar el CSS o el JS, subir ese número en las 5 páginas. Si se reemplaza una imagen manteniendo el nombre, agregarle también `?v=…` donde se usa.
- No hay proceso de compilación: son archivos HTML, CSS y JS estáticos. Se editan directamente.
- Idioma de todo el contenido y de los mensajes de commit: español.
- **Mensajes de commit:** solo el resumen del cambio. Sin líneas de coautoría (`Co-Authored-By`) ni enlaces de sesión al final, tampoco en pull requests.
- **Autor de los commits:** `Brandon Quispe <brandonquispetapia@gmail.com>` (su cuenta principal de GitHub). Usar `git -c user.name="Brandon Quispe" -c user.email="brandonquispetapia@gmail.com" commit ...` si la configuración del entorno tiene otro autor.

## Archivos

| Archivo | Contenido |
|---|---|
| `index.html` | Inicio: portada animada del Titicaca (`#intro`), diapositivas (`#hero`), franja con frase y 3 tarjetas, carrusel de próximas actividades, tarjetas grandes "Sobre nosotros" y "Únete", franja oscura "Lo que hicimos este año" |
| `nosotros.html` | Misión y visión (solo tarjetas, sin fotos, para no repetir imágenes de otras páginas), qué es SME (franja oscura `.band-sme`), alianzas (franja beige) |
| `actividades.html` | Próximas actividades (carrusel) y "Próximamente", lo que hicimos este año (tarjetas `.exp` sobre franja con curvas del Titicaca), ponencias y talleres |
| `beneficios.html` | Becas, prácticas y cursos del chapter; becas internacionales SME; membresías |
| `unete.html` | Pasos para formar parte, correo y redes |
| `styles.css` | Todo el estilo, incluida la portada animada (al final) |
| `main.js` | Tema claro/oscuro, menú de celular, diapositivas, carruseles, visor de imágenes y portada animada |
| `img/` | Imágenes en WebP (máximo unos 1200 píxeles de lado, calidad 80). Excepción: las fotos de la portada (`#hero`) van en HD, 1920 píxeles de ancho, calidad 82, con sufijo `-hd` |
| `originals/` | Fotos originales en JPG. La web usa las copias en WebP de `img/` |
| `favicon.ico`, `favicon-*.png`, `apple-touch-icon.png`, `icon-*.png` | Ícono con el logo del chapter |
| `.nojekyll` | Evita que GitHub Pages procese el sitio con Jekyll |

**Partes repetidas en las 5 páginas:** `<head>`, barra de navegación (`<header class="nav">`), pie de página (`<footer class="footer">`), el SVG oculto con las curvas del Titicaca (`<g id="lk">`) y el visor de imágenes (`#lb`). Si se cambia el menú o el pie, hay que cambiarlo en las 5 páginas. El pie incluye el crédito "Dirección y desarrollo por: Brandon Quispe Tapia" con un ícono pequeño que enlaza a su LinkedIn (`.footer .credit`); mantenerlo discreto.

## Estilo visual

- Inspirado en smenet.org (sin copiarlo): barra superior oscura semitransparente sobre la portada y los encabezados (se vuelve sólida al bajar, clase `.solid` desde `main.js`), con enlaces en verde lima, tarjetas blancas con borde superior azul o lima, títulos con serifa, pie de página negro con títulos en lima.
- Tipografías (Google Fonts): **Alegreya** para títulos y botones, **Roboto** para texto.
- Colores (variables en `:root` y `[data-theme=dark]` de `styles.css`): azul SME `#0089d0`, lima SME `#bed62f`.
- Identidad propia: **las curvas de nivel del lago Titicaca** (contorno real, datos de Natural Earth). Están definidas una vez por página en `<g id="lk">` y se reutilizan con `<svg viewBox="120 120 760 760"><use href="#lk"/></svg>`. Los colores se controlan con las variables CSS `--tc`, `--ti`, `--to`.
- Modo claro y oscuro: por defecto sigue la configuración del dispositivo; el botón de la barra guarda la elección en `localStorage` (`sme-theme`).
- La portada animada del Titicaca solo aparece en `index.html`, una vez por visita (`sessionStorage` `sme-intro`), y se salta si la URL trae un `#ancla`.
- **Portada (diapositivas de `#hero`): solo paisajes mineros en HD**, con sombras oscuras en los bordes. Nada de fotos pequeñas estiradas.
- Sin animaciones al hacer scroll ni efectos recargados: la web debe ser sobria e institucional.

## Componentes principales (clases)

- `.slide` (diapositiva de portada), `.tile` (tarjeta azul), `.band-sand` / `.band-dark` (franjas con curvas del Titicaca de fondo), `.ev` (tarjeta de actividad con flyer y fecha en `.date`), `.card.soon` (actividad sin fecha), `.feat` (tarjeta grande con foto), `.imgcard` (tarjeta con foto en franja oscura), `.banner` (encabezado de páginas interiores), `.section` / `.section.alt`, `.split`, `.figure` (imagen con pie), `.price` (membresía), `.cta` (franja azul "¿Quieres ser parte?"), `.exp` (tarjeta de "Lo que hicimos": foto de portada con `.badge`, texto y miniaturas `.thumbs` que abren el visor).
- Cualquier elemento con `data-full="img/…"` abre esa imagen en el visor.
- `.grid3.fill-center`: grilla de 3 columnas que centra la última fila cuando queda incompleta (se usa en las alianzas de Nosotros). Al agregar una alianza, añadir tarjeta y flyer al final de cada lista.
- **Espacios para foto:** `<div class="ph">…<span class="ph-label">…Espacio para foto: …</span></div>`. Para poner la foto real, reemplazar todo el `div.ph` por `<img src="img/nombre.webp" alt="descripción">` dentro del mismo contenedor (`.bg`, `.img`, `.tile .img`, `.feat .bg`). En `.ph-box` reemplazar el bloque completo por una `figure.figure`.

## Evento principal destacado (Inicio)

- Zona `.featured` (`#encuentro-egresados`) entre la franja "SME UNA Puno. Formando…" y "Próximas actividades": franja azul oscuro con curvas del Titicaca, flyer principal, los dos días del evento, ponentes y botones.
- **Agregar un ponente:** guardar su flyer en `img/` y copiar un `<button class="spk">` dentro de `.fe-spk`, en la fila propia `.fe-speakers` (nombre, título de la charla y día). Hoy hay cuatro ponentes en dos columnas (2 + 2). Con un número impar, el último quedaría solo: pasar a 3 columnas (`repeat(3,…)` en `.fe-speakers .fe-spk`) si son 3 o 6, o dejar 2 columnas si son pares. Si cambia el programa, respetar el orden del cronograma.
- La zona incluye el botón "Ver flyer del campeonato" dentro de la tarjeta de la Jornada Deportiva (`.fe-link`). El panel `.fe-course` (curso previo al simposio, con flyer y temario en `.fc-docs`) ya no está en el HTML porque el curso de Yovani Achata terminó; el CSS se conserva para reutilizarlo con otro curso o actividad previa.
- Las tarjetas de los días (`.fe-day`) son clicables: la del Simposio Minero abre el cronograma (`img/simposio-cronograma.webp`) y lleva los botones "Ver cronograma" y "Formulario de registro" (flyer `img/simposio-registro.webp`); la de la Jornada Deportiva abre el flyer del campeonato. La tarjeta del Simposio tiene el botón "Inscríbete" (`.fe-ins`) con el formulario de registro de Google; después del 4 de diciembre hay que quitarlo. `main.js` ignora los clics sobre enlaces (`a[href]`) dentro de elementos con `data-full`, para que los enlaces dentro de tarjetas clicables funcionen. Los ponentes van en el orden del cronograma (Mucho, Quispe, Sánchez, Navia) y el programa ya está cerrado, así que no hay texto de "más ponentes".
- Los teléfonos de informes que aparecen en los flyers del curso y del campeonato no se copian al texto de la web.
- En Actividades, la tarjeta del encuentro enlaza a `index.html#encuentro-egresados` ("Ver detalles") y el curso tiene su propia tarjeta en el carrusel.
- Mientras la zona exista, el Encuentro de Egresados no va en el carrusel de Inicio (para no repetirlo), pero sí en el de Actividades.
- **Después del 5 de diciembre de 2026:** quitar la zona `.featured` de `index.html` y pasar el encuentro a "Lo que hicimos este año" en Actividades. La misma zona se puede reutilizar para el siguiente evento principal.

## Registro de asistencia (Simposio Minero, 4 de diciembre de 2026)

- `asistencia.html`: página sin enlace en el menú y con `noindex`, a la que llevan los QR de control (`?c=inicio|medio|final|prueba&k=código`). Envía el nombre a una aplicación web de Google Apps Script (constante `SCRIPT_URL`), que valida contra la lista de inscritos en una hoja de Google privada y registra la hora.
- **Nunca subir al repositorio la lista de inscritos, los códigos de los QR ni el código de Apps Script con los códigos.** El repositorio es público.

## Tareas frecuentes

**Agregar una actividad:** guardar el flyer en `img/` como WebP; copiar un `<article class="ev">` existente en `index.html` y en `actividades.html` (en ambos, dentro de `.track`); cambiar fecha, etiqueta, título, texto e imagen. Las actividades sin flyer van como `.card.soon` en "Próximamente".

**Cuando una actividad ya pasó:** quitarla de "Próximas actividades" en ambas páginas y, si vale la pena, agregar su flyer a "Ponencias y talleres" en `actividades.html`.

**Antes de publicar:** revisar en 1920, 1440, 1024 y 390 píxeles de ancho (las fotos de fondo se recortan distinto en cada uno; ajustar con `object-position`), en modo claro y oscuro, abrir el menú de celular y confirmar que nada se sale horizontalmente de la pantalla.

## Pendientes (a noviembre de 2026)

- Portada: diapositiva 1 = mina a tajo abierto (HD); diapositiva 2 = maqueta de una operación minera (HD); diapositiva 3 = Puno (HD, no es minero). Falta un paisaje minero en HD para reemplazar la de Puno.
- Ya no quedan espacios para foto vacíos. El encabezado de Únete y la tarjeta "Únete al chapter" de Inicio usan `img/grupo-visita-mina.webp` (foto grupal recortada sin el marco ni el logo del original).
- Fechas por confirmar: día exacto de ASIMET Mining Titans (noviembre de 2026) y II Encuentro de SME en Cusco.
- Confirmado: la foto del auditorio del Colegio de Ingenieros (`img/cip.webp`) y la foto con el roll-up banner (`img/arequipa-banner.webp`) son del viaje a Arequipa.
- Hoy "Lo que hicimos este año" tiene 10 tarjetas en 3 columnas: las dos más recientes con `.exp.wide` (curso Descifrando la caja negra y taller del 9 de noviembre) ocupan 2 columnas, así que quedan 4 filas completas (2+1, 2+1, 3, 3). En 2 columnas o en celular `.wide` no se estira. Al sumar o quitar tarjetas, mantener que las filas cierren (con 3 columnas: la suma de columnas de todas las tarjetas debe ser múltiplo de 3).
- El webinar del 12 de noviembre (software minero, Ing. Yovani Achata Flores) y el conversatorio del 16 de noviembre (minería en Australia, Ing. José Fernando Cedeño) ya se realizaron: pasaron de "Próximas actividades" a "Ponencias y talleres" en `actividades.html`.
- Próximas actividades vigentes (2 de diciembre de 2026): I Encuentro de Egresados (4 y 5 de diciembre), que se promociona en la zona destacada de Inicio y en el carrusel de Actividades. El curso pre-Simposio, ASIMET Mining Titans, el taller del 9 de noviembre, el webinar de voladuras (21 de noviembre) y el conversatorio con Hellen Gamarra (23 de noviembre) ya pasaron.
- En Inicio, el carrusel de "Próximas actividades" solo tiene la tarjeta "Próximamente" mientras no haya otra actividad con fecha: lleva `.track.few` y las flechas se ocultan solas (`.carousel:has(.track.few) .car-btn`).
- `.track.few` centra las tarjetas cuando son pocas (solo en pantallas de más de 640 píxeles). Quitarla cuando el carrusel vuelva a tener 3 tarjetas o más.
- Después del 5 de diciembre de 2026: quitar la zona `.featured` de `index.html`, pasar el encuentro a "Lo que hicimos este año" y volver a revisar que las filas de la grilla cierren.

## Decisiones de contenido (respetarlas)

- Tono simple y directo, pensado para estudiantes. Nada de frases de marketing exageradas.
- Es una presentación institucional del chapter, no una página de inducción.
- Becas, prácticas y cursos del chapter se otorgan **solo a los 20 miembros más activos**, que van sumando puntos de forma constante al participar y colaborar, **sean o no de la junta directiva**.
- Contacto público: correo del chapter (smestudentchapterunap@gmail.com), redes y el WhatsApp del presidente, 958 381 899 (enlace `https://wa.me/51958381899`, en el pie de las 5 páginas y en Únete). No publicar otros teléfonos ni correos personales.
- No usar fotos de personas sacadas de internet. Fotos de paisajes o minería con licencia libre sí (Unsplash, dominio público), pero las de personas deben ser del chapter.
- **Presentación del CIMA:** al hacer clic en la tarjeta "Próximamente" (`.ev-teaser`, en Inicio y en Actividades) se abre un panel a pantalla completa (`#cima`) con el banner del congreso (`img/cima-banner.webp`; el texto va dentro de la imagen, por eso en pantallas de 900 píxeles o menos el título se repite como texto real debajo), la fecha y sede, el eje temático, qué incluirá, las líneas temáticas, a quién va dirigido y un resumen mínimo en texto corrido (qué es, eje temático, qué incluirá y líneas temáticas) y, al lado, un QR (`img/cima-qr-facebook.svg`, vectorial) a la página de Facebook del CIMA. El congreso NO tendrá feria de exposición: no mencionarla. También se abre con el enlace `…/index.html#cima`. El panel debe mantenerse breve y compacto: texto corrido, sin íconos, sin burbujas o etiquetas, sin cajas sueltas y sin mencionar el programa del congreso. Está repetido en `index.html` y `actividades.html`; si se cambia, cambiarlo en las dos. **Solo se publica información general.** Nunca publicar datos del plan de trabajo interno: presupuesto, tarifas de inscripción, metas de asistentes o de ponentes, instituciones y empresas "potenciales" (hasta que firmen un convenio), nombres de la junta o de asesores, logística, cronogramas internos ni los criterios del concurso. Los logos originales y los documentos internos no se suben al repositorio.
- No afirmar datos sin fuente: se quitaron cifras no verificadas (montos de becas, "descargas ilimitadas", "fundada en 1871").
- Cifras de "Qué es SME" (Nosotros) verificadas en smenet.org en noviembre de 2026: más de 15,000 miembros en más de 100 países (página de contacto de SME), sede en Englewood, Colorado (no Denver), organización sin fines de lucro 501(c)(3), y presencia en 7 países de Latinoamérica: Argentina, Brasil, Chile, Colombia, Ecuador, México y Perú (artículo "SME Latin America" de Mining Engineering).
- Si se agregan unidades o cifras en textos, escribirlas completas (por ejemplo, "dólares estadounidenses al año").
