# Changelog

Todos los cambios notables de este proyecto se documentan aquí.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/)
y el proyecto se adhiere a [Versionado Semántico](https://semver.org/lang/es/).
La versión vigente vive en `package.json` (fuente de verdad); ver `VERSION.md`.

## [Sin publicar]

### Added
- Primer despliegue de la major FSE en `logos-et-spes.cenfiss.net`
  ([#84](https://github.com/refo44/demo-revistalogos/issues/84),
  [ADR 0024](docs/adr/0024-fse-en-subdominio-propio.md) §7), el
  2026-11-22: theme 0.3.8 y plugin 0.2.27 desde `feat/fse`, activados a
  mano en el wp-admin del subdominio. Las páginas públicas responden y
  siguen en `noindex`; producción no cambió. El runbook añade «Primer
  despliegue».
- FSE Sesión 2, bootstrap en Docker (ADR 0015 §7.2, rama `feat/fse`,
  [#76](https://github.com/refo44/demo-revistalogos/issues/76)): theme
  `revistalogos` **0.3.0** pasa a block theme con
  `templates/index.html` (cascarón: solo sirve donde antes caía
  `index.php`); `tokens.css` aliasa los `--color-*` de la paleta a
  `--wp--preset--color--*`; deja de quitar `global-styles` en el front
  (sigue fuera `wp-block-library`). Las vistas reales siguen en PHP.
  No llega a producción hasta el corte.
- FSE Sesión 3, cabecera y pie (ADR 0015 §7.5, rama `feat/fse`,
  [#77](https://github.com/refo44/demo-revistalogos/issues/77)): theme
  **0.3.1** con `parts/header.html` y `parts/footer.html`, cascarones de
  los bloques `revistalogos/site-header` y `revistalogos/site-footer`.
  Ambos renderizan `template-parts/header.php` y `footer.php`, la misma
  fuente que las vistas PHP: el walker sigue emitiendo `nav__*` y el pie
  conserva `footer-quick` / `footer-norms` con sus respaldos. El
  skip-link pasa a `template-parts/header.php` y se quita el de núcleo.
  `templates/index.html` compone cabecera, `main#main-content` y pie.
  No llega a producción hasta el corte.
- FSE Sesión 4, bloques de dominio (ADR 0015 §7, rama `feat/fse`,
  [#78](https://github.com/refo44/demo-revistalogos/issues/78)): plugin
  `revistalogos-core` **0.2.22** registra `revistalogos/current-issue`,
  `issue-card`, `issue-toc`, `article-card`, `article-metadata`,
  `article-citation` y `author-card`, con `block.json` y
  `render_callback`. El plugin resuelve los datos y el marcado sale de
  `template-parts/` del theme, la misma fuente que las vistas PHP. Sin
  datos, o sin la parte en el theme, devuelven cadena vacía. Solo cargan
  un script de editor, nunca en el front. Theme **0.3.2** extrae
  `template-parts/current-issue.php` y `citation-section.php` (Cómo
  Citar sin cambios) de `front-page.php` y `single-article.php`.
  Migas y paginación quedan fuera hasta que una plantilla las pida.
  No llega a producción hasta el corte.
- FSE Sesión 5, portada y páginas institucionales (ADR 0015 §7, rama
  `feat/fse`, [#79](https://github.com/refo44/demo-revistalogos/issues/79)):
  theme **0.3.3** añade `templates/front-page.html`, `page.html` y una
  plantilla HTML por cada `page-{slug}.php` (Acerca, Ética, Normas,
  Políticas, Contacto, Enlaces, Enviar colaboración, Comité editorial) y
  `privacy-policy.html`, para que la plantilla de bloques gane a la vista
  PHP. Bloques de theme `revistalogos/front-hero`, `front-sidebar`,
  `page-header`, `page-aside` y `contact-form`; plugin **0.2.23** añade
  `revistalogos/recent-articles`. Cada bloque imprime la misma parte de
  `template-parts/` que la vista PHP, que ahora también la usa: el texto
  de portada, las barras laterales y la región CF7 de Contacto no cambian.
  La descripción de cabecera de página pasa a
  `revistalogos_page_description()` (el extracto sigue mandando). El
  skip-link añade `tabindex="-1"` al destino cuando falta, porque el
  `<main>` de las plantillas de bloques no lo lleva. Las
  vistas PHP se conservan hasta la firma visual. `/buscar/` queda para la
  Sesión 6. No llega a producción hasta el corte.
- FSE Sesión 6, archivos, búsqueda, noticias y 404 (ADR 0015 §7, rama
  `feat/fse`, [#80](https://github.com/refo44/demo-revistalogos/issues/80)):
  theme **0.3.4** añade `templates/archive-issue.html`,
  `archive-article.html`, `taxonomy-section.html`,
  `taxonomy-article_type.html`, `taxonomy-keyword.html`,
  `archive-author.html`, `home.html`, `single.html`, `page-buscar.html`,
  `search.html` y `404.html`. Un solo bloque de theme, `revistalogos/view`,
  imprime `template-parts/view/{vista}` sobre la consulta principal; las
  vistas PHP imprimen la misma parte. Una vista desconocida o sin parte
  devuelve vacío. La redirección 301 de `?s=` a `/buscar/?q=` pasa de
  `search.php` a un gancho `template_redirect`, porque una plantilla de
  bloques no puede redirigir; el feed de búsqueda no se redirige. Las
  vistas PHP se conservan hasta la firma visual. `single-author` no entra
  en esta sesión. Core pasa cada plantilla de bloques y cada template
  part por `wptexturize()`, que en todas las páginas FSE desde la Sesión 2
  cambiaba el guion de «`<Stanislao Strba> - CENFISS`» por una raya corta,
  y en los metadatos editoriales «--», «...» y «3x4» por raya, puntos
  suspensivos y signo de multiplicar. Un filtro `render_block` pasa la
  salida de cada bloque `revistalogos/*` por
  `revistalogos_shield_from_texturize()`, que escribe como entidad cada
  carácter que `wptexturize()` cambiaría, solo en el texto y fuera de los
  elementos que `wptexturize()` no toca. El texto y las cadenas traducibles no
  cambian, y el navegador muestra lo mismo que la vista clásica.
  Con eso, el texto de las 20 URL revisadas coincide con la vista clásica
  y las capturas a 1280 y 320 px son idénticas píxel a píxel, salvo el
  orden de artículos con la misma fecha. Plugin **0.2.25** añade
  `Queries::article_years()`: los años del filtro del archivo de artículos
  salen del plugin y la parte de vista ya no consulta artículos; sin el
  plugin, el filtro queda sin años. `revistalogos/view` declara el
  contexto `postId` y `postType`, para que la vista previa del editor en
  `single.html` reciba la entrada. No llega a producción hasta el corte.
- FSE Sesión 7, ficha del número (ADR 0015 §7, rama `feat/fse`,
  [#81](https://github.com/refo44/demo-revistalogos/issues/81)): theme
  **0.3.5** añade `templates/single-issue.html`, que compone
  `revistalogos/view` con la vista `issue-single`. El cuerpo de
  `single-issue.php` (migas, cabecera con portada, metadatos y botones del
  PDF, tabla de contenidos, editorial en línea y estadísticas) pasa a
  `template-parts/view/issue-single.php`, que la vista PHP imprime dentro
  de su bucle. Fuera de la ficha de un número la vista devuelve vacío.
  El `<main>` de la plantilla de bloques coincide línea a línea con el de
  la vista clásica, y las capturas contra `static/single-issue.html` a
  1280 y 320 px no tienen desborde horizontal. `single-issue.php` se
  conserva hasta el corte. No llega a producción hasta el corte.
- FSE Sesión 8, ficha del artículo (ADR 0015 §7, rama `feat/fse`,
  [#82](https://github.com/refo44/demo-revistalogos/issues/82)): theme
  **0.3.6** añade `templates/single-article.html`, que compone
  `revistalogos/view` con la vista `article-single`. El cuerpo de
  `single-article.php` (migas, cabecera con autores y fechas, caja de
  metadatos, resúmenes, palabras clave, cuerpo, Cómo citar y botones del
  PDF) pasa a `template-parts/view/article-single.php`, que la vista PHP
  imprime dentro de su bucle. Fuera de la ficha de un artículo la vista
  devuelve vacío. Highwire, JSON-LD, Open Graph y `citation.js` no
  cambian. El `<main>` de la plantilla de bloques coincide con el de la
  vista clásica una vez decodificado, y las capturas contra
  `static/single-article.html` a 1280 y 320 px dan las mismas posiciones y
  anchos de sección. `single-article.php` se conserva hasta el corte. No
  llega a producción hasta el corte.
- Workflow manual `deploy-fse-subdomain.yml` para subir la major FSE
  (theme y plugin) por FTPS a `logos-et-spes.cenfiss.net`
  ([#75](https://github.com/refo44/demo-revistalogos/issues/75),
  [ADR 0024](docs/adr/0024-fse-en-subdominio-propio.md) §4). Solo corre
  desde `feat/fse` y usa su propio Environment, `wordpress-fse-subdomain`,
  con secretos `FSE_*`. La puerta `tools/require-fse-subdomain-target.sh`
  rechaza la cuenta FTP de producción y cualquier ruta fuera del theme y
  el plugin. Su contrato, `tools/qa-require-fse-subdomain-target.sh`,
  corre en CI junto al de producción (job `deploy-gates`). Un último job
  de solo lectura falla si el subdominio dejó de estar en noindex. Runbook:
  `docs/operations/fse-subdomain-deployment.md`. Primer run el 2026-11-22
  (#84).

### Changed
- Color de los botones en la paleta FSE (rama `feat/fse`,
  [#144](https://github.com/refo44/demo-revistalogos/issues/144)): theme
  **0.3.9** añade a `theme.json` el slug `button` («Botón principal»,
  `#037d85`), con alias `--color-button` en `tokens.css`. `.btn--primary`
  y `.btn--pdf` pintan fondo y borde con él en todos sus estados, hover
  incluido, como el CSS adicional de producción. Estilos → Colores los
  mueve sin CSS adicional. Contraste del texto blanco: 4.91:1 (AA). El
  propietario confirmó el 2026-11-22 que la paleta admite este slug nuevo
  (ADR 0015 §6). Producción no cambia: su CSS adicional sigue igual
  ([#38](https://github.com/refo44/demo-revistalogos/issues/38)).
- `deploy-fse-subdomain.yml` ya no sube archivos `.gitkeep`
  ([#141](https://github.com/refo44/demo-revistalogos/pull/141)): el FTPS
  del subdominio cortaba la conexión en el único archivo vacío del build,
  un `.gitkeep` de `vendor/` que nada carga.
- El subdominio FSE tiene una copia del contenido de producción desde el
  2026-11-22 ([#74](https://github.com/refo44/demo-revistalogos/issues/74),
  ADR 0024 §6): base y `uploads/`, con el host reescrito solo en la copia y
  Lectura en `noindex`. El runbook del subdominio añade «Copia de
  contenido»: los pasos en phpMyAdmin y cPanel, el orden que evita servir
  una página indexable y los plugins de producción que llegan con sus
  ajustes.
- El Environment `wordpress-fse-subdomain` existe en GitHub desde el
  2026-11-21 ([#74](https://github.com/refo44/demo-revistalogos/issues/74)):
  solo la rama `feat/fse` puede desplegar y tiene los cinco secretos
  `FSE_*`. El runbook del subdominio explica por qué `FSE_FTP_SERVER` es el
  nombre del certificado FTPS y no el que muestra cPanel. Faltan la copia
  de contenido y el primer run (#84).
- El subdominio FSE `logos-et-spes.cenfiss.net` existe desde el 2026-11-20
  ([#74](https://github.com/refo44/demo-revistalogos/issues/74)): PHP 8.3
  solo para ese dominio, cuenta FTP `deploy_fse@…` enjaulada, WordPress
  vacío con Softaculous, `noindex` con `robots.txt` físico y HTTPS forzado.
  ADR 0016, ADR 0024, `CLAUDE.md`, el backlog, el estado de Fase 3 y los
  runbooks dejan de decir que no existe. El runbook del subdominio añade
  «Estado del alta»: la carpeta que cPanel pone a la cuenta FTP, los
  plugins de Softaculous que imponen `index`, por qué `robots.txt` es un
  archivo físico y que la copia de producción desmarca Lectura. Faltan el
  Environment, la copia de contenido y el primer run (#84).
- ADR 0024 recoge la nota del propietario del 2026-11-19: el sitio
  clásico se retirará o se redirigirá pronto, así que `feat/fse` sigue
  aparte hasta entonces y después se fusiona en `main` con un solo theme.
  Se descarta tener dos themes en `main`. El runbook del subdominio lista
  los tres sitios atados a `feat/fse` que deben cambiar juntos al
  fusionar.
- El FSE completo ya no sustituye la producción: se despliega en un
  subdominio propio, `logos-et-spes.cenfiss.net`
  ([ADR 0024](docs/adr/0024-fse-en-subdominio-propio.md)).
  `logo-et-spes.cenfiss.net` sigue en la línea live y no tiene switch. El
  subdominio sustituye al host desechable de la beta, #84 pasa a ser su
  primer despliegue y #103 sigue bloqueando la fusión de `feat/fse` en
  `main`. Se actualizan las notas de ADR 0015, 0016, 0020 y 0023,
  `docs/adr/BACKLOG.md`, `docs/fase3-execution-state.md`,
  `docs/fse-implementation-prompt.md`,
  `docs/operations/produccion-wordpress.md`, `docs/01-platform-plan.md` y
  `CLAUDE.md`. El subdominio aún no existe en cPanel; nada se despliega.
- FSE sesión 7 (ficha del número) registrada como hecha en `feat/fse`
  ([#122](https://github.com/refo44/demo-revistalogos/pull/122),
  [#81](https://github.com/refo44/demo-revistalogos/issues/81)) en
  `docs/fase3-execution-state.md` y en el ítem 7 de `docs/adr/BACKLOG.md`;
  la siguiente acción pasa a la sesión 8
  ([#82](https://github.com/refo44/demo-revistalogos/issues/82)). El
  estado de ejecución registra también la release 0.3.20 live. La paridad
  visual queda a revisión del propietario.
- FSE sesión 8 (ficha del artículo) registrada como hecha en `feat/fse`
  ([#125](https://github.com/refo44/demo-revistalogos/pull/125),
  [#82](https://github.com/refo44/demo-revistalogos/issues/82)) en
  `docs/fase3-execution-state.md` y en el ítem 7 de `docs/adr/BACKLOG.md`,
  junto con el arreglo de la vista previa del Site Editor
  ([#127](https://github.com/refo44/demo-revistalogos/pull/127)) y la
  fusión de `main` en `feat/fse`
  ([#128](https://github.com/refo44/demo-revistalogos/pull/128)). El
  propietario dio la firma visual de las sesiones 5 a 8 en Docker, contra
  `static/`, a escritorio y 320 px: `docs/fase3-validation-matrix.md` las
  marca `Pass (local)`. La siguiente acción pasa a la sesión 9
  ([#83](https://github.com/refo44/demo-revistalogos/issues/83)).
- FSE sesión 9, puerta visual
  ([#83](https://github.com/refo44/demo-revistalogos/issues/83)):
  ejecutada en Docker contra `static/` con Chrome sin interfaz. Cubre 20
  pantallas a 1280 y 320 px, más 768 px, teclado y zoom al 200 %. No hay
  regresiones de las plantillas de bloques. Quedan anotados hallazgos
  heredados de antes de FSE, ajenos a la conversión.
  `docs/fase3-validation-matrix.md` y `docs/fase3-execution-state.md` lo
  registran. La pasada en el subdominio espera a que exista
  `logos-et-spes.cenfiss.net`.

### Fixed
- Theme **0.3.11** (rama `feat/fse`), FSE sesión 9 contra producción
  ([#83](https://github.com/refo44/demo-revistalogos/issues/83)): a 200 %
  o en móvil, con el menú plegado, los cuatro enlaces del submenú
  «Revista» recibían el foco del teclado sin verse. La regla móvil del
  submenú pasa de `visibility: visible` a `inherit` y hereda el `hidden`
  del contenedor. Y una URL escrita como texto en `/politicas/` ensanchaba
  la página a 320 px: `.content-main` lleva `overflow-wrap: break-word`.
  Los dos fallos están también en producción (theme 0.2.17).
- Theme **0.3.11** (rama `feat/fse`): los colores del subdominio vuelven a
  coincidir con producción, que es la referencia de la sesión 9 (#150).
  «Botón principal» pinta solo los enlaces con forma de botón, como el CSS
  adicional de producción. Los `<button>` (Buscar, Exportar todas las
  citas) vuelven al azul primario, con su tono oscuro al pasar el ratón
  (#144 los había pasado al verde azulado). El ítem actual del menú y del
  submenú conserva `aria-current="page"`, pero sin color, negrita ni
  subrayado propios (theme 0.3.8): se ve como en producción. El test WP de
  #144 pasa a exigir este contrato.
- Theme **0.3.10** (rama `feat/fse`): `REVISTALOGOS_THEME_VERSION` en
  `functions.php` se había quedado en 0.3.8 cuando `style.css` pasó a 0.3.9
  ([#146](https://github.com/refo44/demo-revistalogos/pull/146)). `main.css`
  y `main.js` salían con el `?ver=` viejo y un navegador podía conservar el
  CSS anterior. Las dos versiones pasan a 0.3.10, y un test unitario exige
  que coincidan.
- FSE, vista previa del Site Editor (rama `feat/fse`): en Estilos e
  Identidad el lienzo mostraba solo el título «Inicio» en negro sobre
  blanco. Había dos causas. El theme no declaraba estilos de editor, así
  que `main.css` no llegaba al iframe. Y las páginas se abrían en modo
  «solo contenido», sin la plantilla alrededor. Theme **0.3.7** declara
  como estilos de editor, uno a uno y en su orden, los archivos que
  importa `main.css`, que sigue siendo la única lista. Si se cargara
  `main.css` entero, sus `@import` relativos se resolverían contra
  `/wp-admin/` y darían 404. Las páginas se abren ahora con la plantilla
  (`default-mode` `template-locked`), y cada editor puede volver al
  contenido solo. El chrome de wp-admin no recibe los estilos del front.
  No llega a producción hasta el corte.
- FSE sesión 9, navegación principal (rama `feat/fse`,
  [#83](https://github.com/refo44/demo-revistalogos/issues/83)): el enlace
  de la pantalla actual no llevaba `aria-current="page"`. Faltaba el
  realce que `layout.css` ya define, y los lectores de pantalla no
  anunciaban dónde se está. Theme **0.3.8** lo emite en el walker, a partir
  del `current` de núcleo, y en el menú de reserva, por pantalla. El
  marcador `#les-current-issue` del menú migrado recalcula `current` al
  resolverse, porque núcleo lo decide antes contra el marcador. Como en
  `static/`, solo se marca el número actual, no los anteriores, y nunca el
  disparador «Revista» del submenú. Las 19 pantallas con equivalente en
  `static/` coinciden en Docker. No llega a producción hasta el corte.
- Ficha del artículo a 320 px: «Cómo citar» ya no se sale de su recuadro
  (theme **0.2.18**). La cuadrícula de formatos pedía columnas de al
  menos 280 px en un hueco de 246, y la URL y el BibTeX no tenían por
  dónde partirse. Las columnas bajan ahora hasta el ancho disponible y el
  texto de la sección parte las palabras que no caben. En escritorio la
  sección no cambia. La misma regla pasa a `static/`; se actualiza el
  `?v=` de `pages/article.css`.

## [0.3.20] — 2026-11-10

Release etiquetado para FTPS de producción (ADR 0020). Theme `revistalogos`
**0.2.17**; el plugin `revistalogos-core` sigue en **0.2.26**, sin cambios desde
`v0.3.18`. Línea live (ADR 0015, nota 2026-11-02); no incluye la major FSE de
`feat/fse`. La vista previa en redes muestra el sello entero
([#120](https://github.com/refo44/demo-revistalogos/pull/120)).

### Changed
- `docs/02-corporate-identity.md` (1.6): **Frank Ruhl Libre Black** (peso
  900, SIL OFL 1.1), la letra de los textos del sello, pasa a ser la
  tipografía institucional de la marca para el sello y las piezas de marca.
  La tipografía del sitio web no cambia (Georgia y System UI). `docs/15` (1.2)
  y `docs/README.md` remiten a esa sección.
- `docs/fase3-execution-state.md`: `v0.3.19` ya está live desde el
  2026-11-09 (theme 0.2.16, plugin 0.2.26) con el sello LOGOS ET SPES; no
  despachar desde una etiqueta anterior.
- `docs/15-assets-strategy.md`, `docs/02-corporate-identity.md` y
  `docs/fase3-execution-state.md`: producción usa un Icono del sitio de
  WordPress con el sello (desde `favicon-512.png`), que sustituye al favicon
  del theme; la portada de Vol. 1 Nº 1 ya lleva el sello nuevo.

### Fixed
- Theme `revistalogos` 0.2.17: sin imagen destacada, `og:image` es la
  tarjeta 1200×630 (`og-twitter-card.jpg`), la misma que `twitter:image`.
  Facebook recortaba el logo cuadrado a 1,91:1 y la vista previa perdía
  «LOGOS ET SPES». Se añaden `og:image:alt` y `twitter:image:alt`: el sello
  en la tarjeta, o el texto alternativo de la imagen destacada si lo tiene.
  El JSON-LD de `Periodical` sigue con el logo cuadrado.

## [0.3.19] — 2026-11-09

Release etiquetado para FTPS de producción (ADR 0020). Theme `revistalogos`
**0.2.16**; el plugin `revistalogos-core` sigue en **0.2.26**, sin cambios desde
`v0.3.18`. Línea live (ADR 0015, nota 2026-11-02); no incluye la major FSE de
`feat/fse`. Sello, tarjeta social y favicon del renombrado quedan cerrados; el
resto del cierre fuera de Git sigue pendiente ([ADR 0023](docs/adr/0023-nombre-de-la-revista-logos-et-spes.md)).

### Added
- Sello de la revista con el nombre corregido **LOGOS ET SPES** en
  `assets/img/` del theme: SVG maestros (transparente y fondo blanco), PNG
  de 1024 y 2048 y favicons. Los textos son contornos de Frank Ruhl Libre
  Black (OFL 1.1). Theme 0.2.16
  ([ADR 0023](docs/adr/0023-nombre-de-la-revista-logos-et-spes.md)).

### Changed
- `logo-revista.png` (theme y maqueta `static/`) pasa al sello nuevo: la
  cabecera, la imagen de la revista en `og:image` y el logo del JSON-LD ya
  dicen LOGOS ET SPES. Antes era un JPEG con extensión `.png`; ahora es un
  PNG de 256 colores de 1024 px y peso similar.
- El favicon (`favicon.png` y `favicon.svg`, también en `static/`), la
  tarjeta social `og-twitter-card.jpg` y `logo-revista.svg` pasan al sello
  nuevo.
- La cabecera de WordPress carga `logo-revista-cabecera.png` (156 px, 32 KB)
  en lugar del PNG de 1024 px (229 KB).
- Las URLs del logo, la tarjeta social y el favicon llevan `?ver=` con la
  versión del theme, para que navegadores, redes y buscadores no sigan
  mostrando el sello anterior desde caché.
- `docs/fase3-execution-state.md`: `v0.3.18` ya está live desde el
  2026-11-09 (theme 0.2.15, plugin 0.2.26); no despachar desde una
  etiqueta anterior.

## [0.3.18] — 2026-11-09

Release etiquetado para FTPS de producción (ADR 0020). Theme `revistalogos`
**0.2.15** y plugin `revistalogos-core` **0.2.26**, de la línea live
(ADR 0015, nota 2026-11-02). No incluye la major FSE de `feat/fse`. El cierre del
renombrado fuera de Git sigue pendiente ([ADR 0023](docs/adr/0023-nombre-de-la-revista-logos-et-spes.md)).

### Fixed
- El nombre de la revista es **LOGOS ET SPES** en el theme, el plugin, las
  citas, los metadatos académicos, `/llms.txt`, wp-admin, `static/` y la
  documentación vigente ([ADR 0023](docs/adr/0023-nombre-de-la-revista-logos-et-spes.md)).
  El dominio `logo-et-spes.cenfiss.net` no cambia. Theme 0.2.14, plugin 0.2.26
  (0.2.25 lo usa la rama FSE).
- La cabecera ya no solapa el logo con el menú ni desborda la página. En
  producción el solape ocurría a cualquier ancho de escritorio y el desborde,
  entre 769 y 1196 px. Si el menú no cabe junto al logo, baja a su propia fila; a
  1024 px o menos se usa el menú desplegable, que hace scroll propio cuando no cabe
  en la pantalla. Theme 0.2.15.

### Changed
- `docs/fase3-execution-state.md`: `v0.3.17` ya está live desde el
  2026-11-06 (theme 0.2.13, plugin 0.2.24); no despachar desde una
  etiqueta anterior.
- ADR 0015, nota 2026-11-07: la copia de producción en Docker y su
  comparación ([#103](https://github.com/refo44/demo-revistalogos/issues/103))
  van después de la sesión 9 y antes de fusionar `feat/fse` en `main`,
  sobre el commit que se va a fusionar. Mientras quede una discrepancia
  sin resolver no hay fusión ni switch. Recogido en `docs/adr/BACKLOG.md`,
  `docs/fse-implementation-prompt.md`, `docs/fase3-execution-state.md` y
  `CLAUDE.md`.

## [0.3.17] — 2026-11-04

Release etiquetado para FTPS de producción (ADR 0020). Theme `revistalogos`
**0.2.13** y plugin `revistalogos-core` **0.2.24**, de la línea live
(ADR 0015, nota 2026-11-02). No incluye la major FSE de `feat/fse`.

### Added
- Antes del switch a FSE (ADR 0015, nota 2026-11-02,
  [#103](https://github.com/refo44/demo-revistalogos/issues/103)): no hay
  switch hasta cargar en Docker local una copia exacta de la base de
  producción, con los `uploads/` que el contenido referencia, y comparar
  esas URLs con la versión live. El switch no habilita la versión nueva
  del theme ni la del plugin. Una discrepancia sin resolver lo bloquea.
  No bloquea las sesiones 2–9 ni los minor de la línea live.

### Fixed
- Theme **0.2.13**: una noticia (`single.php`) ya no desborda en
  horizontal. WordPress pone la clase `single-post` en `<body>` y la regla
  de ancho de lectura `.single-post` de `pages/article.css`, que ningún
  marcado usa, encogía toda la página a unos 655 px: el menú se salía por
  la derecha a 1280 px. Se quita ese selector (también en la copia de
  `static/`, donde no cambia nada). A 320 px, una palabra larga en el
  título de una tarjeta de «Entradas Relacionadas» ya no sale de la
  tarjeta: `.card` parte palabras que no caben. Sube el `?v=` de
  `components.css` y `pages/article.css` en `main.css`.
- Plugin **0.2.24**: los listados ya no cambian de orden entre visitas
  cuando varias entradas comparten fecha. Core ordena los archivos solo por
  `post_date`, y con fechas iguales MySQL devuelve las filas en cualquier
  orden: la paginación repetía o saltaba artículos (en Docker, 15 artículos
  de demostración comparten fecha; los de Vol. 1 Nº 1 pueden también). Un
  `pre_get_posts` del plugin desempata por ID, en la misma dirección, en
  los archivos públicos y el índice de noticias que siguen en el orden por
  defecto; un `orderby` explícito no se toca. También desempatan
  `Queries::issue_articles()`, `author_articles()` y `search_query()`. Los
  números 0.2.22 y 0.2.23 ya los usa la rama `feat/fse`.
- Maqueta `static/`: restaura `assets/img/logo-revista.png` y
  `assets/pdf/politicas-editorial.pdf`, borrados por error en `1c6d2c2`.
  El logo de cabecera volvía 404 en todas las páginas, también en el
  espejo de GitHub Pages.
- Maqueta `static/`: los botones PDF de `articulo-02`…`06` y de
  `numero-v11n1`, `v11n2` y `v12n1` apuntaban a archivos que nunca
  existieron. Ahora usan los PDF de ejemplo compartidos
  (`articulo-01.pdf`, `numero-v12n2-2025.pdf`), como ya hacen las
  tarjetas con el artículo compartido.

### Changed
- ADR 0015, nota 2026-11-02: el FSE es una major del mismo theme
  `revistalogos` y del mismo plugin `revistalogos-core`. La línea live
  (theme 0.2.x, plugin 0.2.x) sigue habilitada y puede publicar minor y
  patch. El switch no habilita la major del theme ni la del plugin. No
  hay directorio `revistalogos-classic` ni release A. Alineados
  `docs/fse-implementation-prompt.md`, `docs/adr/BACKLOG.md`, `CLAUDE.md`
  y `VERSION.md`.
- ADR 0015, nota 2026-10-29: tras el corte FSE, producción conserva una
  copia congelada `revistalogos-classic` junto al block theme, elegible en
  Apariencia → Temas, con un solo plugin para los dos. El corte pasa a dos
  releases. Alineados `docs/fse-implementation-prompt.md`,
  `docs/adr/BACKLOG.md` y `CLAUDE.md`.
- Contrato de conversión FSE (ADR 0015, nota 2026-10-19) y
  `docs/fse-implementation-prompt.md`: la plantilla no crea contenido, el
  bloque devuelve vacío si falta el dominio, la cabecera conserva el
  walker, y la paridad es captura contra `static/`.
- FSE sesión 2 (bootstrap del block theme) registrada como hecha en
  `feat/fse` ([#92](https://github.com/refo44/demo-revistalogos/pull/92),
  [#76](https://github.com/refo44/demo-revistalogos/issues/76)) en
  `docs/fase3-execution-state.md` y en el ítem 7 de `docs/adr/BACKLOG.md`.
  La paridad visual queda a revisión del propietario.
- FSE sesión 3 (cabecera y pie) registrada como hecha en `feat/fse`
  ([#95](https://github.com/refo44/demo-revistalogos/pull/95),
  [#77](https://github.com/refo44/demo-revistalogos/issues/77)) en
  `docs/fase3-execution-state.md` y en el ítem 7 de `docs/adr/BACKLOG.md`;
  la siguiente acción pasa a la sesión 4
  ([#78](https://github.com/refo44/demo-revistalogos/issues/78)). La
  paridad visual queda a revisión del propietario.
- FSE sesión 4 (bloques de dominio) registrada como hecha en `feat/fse`
  ([#97](https://github.com/refo44/demo-revistalogos/pull/97),
  [#78](https://github.com/refo44/demo-revistalogos/issues/78)) en
  `docs/fase3-execution-state.md` y en el ítem 7 de `docs/adr/BACKLOG.md`;
  la siguiente acción pasa a la sesión 5
  ([#79](https://github.com/refo44/demo-revistalogos/issues/79)).
- FSE sesión 5 (portada y páginas institucionales) registrada como hecha
  en `feat/fse`
  ([#100](https://github.com/refo44/demo-revistalogos/pull/100),
  [#79](https://github.com/refo44/demo-revistalogos/issues/79)) en
  `docs/fase3-execution-state.md` y en el ítem 7 de `docs/adr/BACKLOG.md`;
  la siguiente acción pasa a la sesión 6
  ([#80](https://github.com/refo44/demo-revistalogos/issues/80)). La
  paridad visual queda a revisión del propietario.
- FSE sesión 6 (archivos, búsqueda, noticias y 404) registrada como
  hecha en `feat/fse`
  ([#106](https://github.com/refo44/demo-revistalogos/pull/106),
  [#80](https://github.com/refo44/demo-revistalogos/issues/80)) en
  `docs/fase3-execution-state.md` y en el ítem 7 de `docs/adr/BACKLOG.md`;
  la siguiente acción pasa a la sesión 7
  ([#81](https://github.com/refo44/demo-revistalogos/issues/81)). La
  paridad visual queda a revisión del propietario.
- BACKLOG ítem 10 (identificadores digitales de la revista) marcado HECHO
  en `v0.3.10` ([#58](https://github.com/refo44/demo-revistalogos/issues/58)
  cerrado).
- `docs/fase3-execution-state.md`: `v0.3.16` ya está live desde el
  2026-09-24; la siguiente acción pasa a FSE sesión 3
  ([#77](https://github.com/refo44/demo-revistalogos/issues/77)).

## [0.3.16] — 2026-09-24

Release etiquetado para FTPS de producción (ADR 0020). Plugin
`revistalogos-core` **0.2.21**. Theme `revistalogos` **0.2.12** (sin cambio).

### Removed
- Plugin `revistalogos-core` **0.2.21**: retira el ajuste temporal
  Ajustes → LOGO ET SPES que rellenaba Nombres y Apellidos. El título,
  los nombres ya guardados y el apellido para citar no cambian. El
  upgrade borra la option del snapshot (ADR 0022).

### Changed
- BACKLOG ítem 12 / ADR 0022 marcado HECHO en `v0.3.15`
  ([#67](https://github.com/refo44/demo-revistalogos/issues/67) cerrado).
- Contact Form 7 **6.1.7** activo en producción (`/contacto/`,
  formulario id 202); docs operativos actualizados
  ([#62](https://github.com/refo44/demo-revistalogos/issues/62) cerrado).

## [0.3.15] — 2026-09-16

Release etiquetado para FTPS de producción (ADR 0020). Plugin
`revistalogos-core` **0.2.20**. Theme `revistalogos` **0.2.12**.

### Added
- Plugin `revistalogos-core` **0.2.20** y theme `revistalogos` **0.2.12**:
  Nombres (`given_names`) y Apellidos (`family_names`) en el autor
  (obligatorios en ficha nueva); `citation_surname` opcional en Cómo
  Citar; relleno temporal en Ajustes → LOGO ET SPES con Restaurar
  ([#67](https://github.com/refo44/demo-revistalogos/issues/67),
  ADR [0022](docs/adr/0022-nombres-y-apellidos-de-autor.md)).
- ADR [0022](docs/adr/0022-nombres-y-apellidos-de-autor.md): Nombres y
  Apellidos de autor como atributos almacenados; `citation_surname`
  opcional; backfill por ajuste temporal con Restore, retirado en el
  deploy siguiente ([#67](https://github.com/refo44/demo-revistalogos/issues/67)).

## [0.3.14] — 2026-09-15

Release etiquetado para FTPS de producción (ADR 0020). Plugin
`revistalogos-core` **0.2.19**. Theme `revistalogos` **0.2.11**.

### Added
- Plugin `revistalogos-core` **0.2.19** y theme `revistalogos` **0.2.11**:
  apellido bibliográfico opcional (`citation_surname` en el autor) y
  override opcional por formato de Cómo Citar (`citation_override_*` en
  el artículo), con Regenerar uno a uno ([#64](https://github.com/refo44/demo-revistalogos/issues/64),
  ADR [0021](docs/adr/0021-apellido-bibliografico-y-override-como-citar.md)).
  El seed demo local usa nombres naturales en varios idiomas (no «Autora
  de Ejemplo N») para revisar Cómo Citar.
- ADR [0021](docs/adr/0021-apellido-bibliografico-y-override-como-citar.md):
  apellido bibliográfico hispano y override opcional de Cómo Citar.

## [0.3.13] — 2026-09-14

Release etiquetado para FTPS de producción (ADR 0020). Plugin
`revistalogos-core` **0.2.18**. Theme `revistalogos` **0.2.10**.

### Added
- Plugin `revistalogos-core` 0.2.18: si Contact Form 7 está activo,
  crea (una vez) el formulario público de `/contacto/` y guarda su ID
  en `revistalogos_contact_form_id` ([#62](https://github.com/refo44/demo-revistalogos/issues/62)).
  Destinatario `revista.cenfiss@gmail.com`; honeypot propio; sin
  Flamingo ni reCAPTCHA. Theme `revistalogos` 0.2.10: tokens en el
  formulario CF7 y dequeue de su CSS por defecto.

## [0.3.12] — 2026-09-11

Release etiquetado para FTPS de producción (ADR 0020). Plugin
`revistalogos-core` **0.2.17**. Theme `revistalogos` **0.2.9**.

### Changed
- Theme `revistalogos` 0.2.9 y plugin `revistalogos-core` 0.2.17: la
  tarjeta Secciones se omite cuando el número no tiene secciones
  asignadas (Vol. 1 Nº 1, decisión editorial). Estadísticas del Número
  puede mostrar Visitas (WP Statistics, solo esa ficha) y Descargas
  (PDF del número: Ver y Descargar). Cada tarjeta se oculta si el
  valor es 0 o el plugin de analítica no está.

## [0.3.11] — 2026-09-11

Release etiquetado para FTPS de producción (ADR 0020). Plugin
`revistalogos-core` **0.2.16**. Theme sin cambio (**0.2.8**).

### Changed
- Plugin `revistalogos-core` 0.2.16: ISSN, depósito legal y prefijo DOI
  en Ajustes ya no muestran el pie «Pie, Acerca y /llms.txt» ni
  «Inerte hasta Crossref».

## [0.3.10] — 2026-09-11

Release etiquetado para FTPS de producción (ADR 0020). Theme
`revistalogos` **0.2.8** y plugin `revistalogos-core` **0.2.15**.

### Added
- Plugin `revistalogos-core` 0.2.15 y theme `revistalogos` 0.2.8:
  Ajustes → LOGO ET SPES guarda ISSN, depósito legal y prefijo DOI de
  la edición digital ([#58](https://github.com/refo44/demo-revistalogos/issues/58)).
  El pie y Acerca leen esos valores (vacío = «Próximamente»). `/llms.txt`
  declara solo los que hay; no escribe «Próximamente».

## [0.3.9] — 2026-09-10

Release etiquetado para FTPS de producción (ADR 0020). Theme
`revistalogos` **0.2.7**. Plugin sin cambio (**0.2.14**).

### Fixed
- Theme `revistalogos` 0.2.7: X recibe `summary_large_image` con
  tarjeta 1200×630, `twitter:title` y `twitter:description`. `og:image`
  sigue siendo el logo (WhatsApp / Search Console).

## [0.3.8] — 2026-09-10

Release etiquetado para FTPS de producción (ADR 0020). Theme
`revistalogos` **0.2.6** y plugin `revistalogos-core` **0.2.14**.

### Changed
- Theme `revistalogos` 0.2.6: el pie declara © 2026 CENFISS.
- Plugin `revistalogos-core` 0.2.14: Políticas y Contacto dejan de
  ofrecer CC BY 4.0. El upgrade reescribe esas páginas en producción.
  `/llms.txt` declara todos los derechos reservados y MIT.

## [0.3.7] — 2026-09-10

Release etiquetado para FTPS de producción (ADR 0020). Theme
`revistalogos` **0.2.5**: el contenido editorial pasa a todos los
derechos reservados. Plugin sin cambio (**0.2.13**).

### Changed
- Theme `revistalogos` 0.2.5: el pie, Acerca, Ética y Privacidad
  declaran todos los derechos reservados. Ya no ofrecen CC BY 4.0.
  El código del sitio sigue en MIT.

## [0.3.6] — 2026-09-10

Release etiquetado para FTPS de producción (ADR 0020). Theme
`revistalogos` **0.2.4**: X recibe `twitter:card=summary` para el
logo 1:1. Plugin sin cambio (**0.2.13**).

### Fixed
- Theme `revistalogos` 0.2.4: la portada declara `twitter:card=summary`
  para el logo 1024×1024. `summary_large_image` exige ~2:1; X no
  pintaba la tarjeta. WhatsApp/Facebook siguen leyendo `og:image`.

## [0.3.5] — 2026-09-10

Release etiquetado para FTPS de producción (ADR 0020). Incluye la
tarjeta social de portada
([#51](https://github.com/refo44/demo-revistalogos/pull/51), theme
`revistalogos` **0.2.3**), `donaciones` en `/llms.txt` (plugin
`revistalogos-core` **0.2.13**) y el candado de deploy solo desde
etiqueta ([#50](https://github.com/refo44/demo-revistalogos/pull/50)).

### Added
- Plugin `revistalogos-core` 0.2.13: `/llms.txt` incluye la Page
  `donaciones` cuando está publicada. El contenido de pago sigue en
  wp-admin; no hay plantilla de theme. Mapa: `docs/04`.

### Fixed
- Theme `revistalogos` 0.2.3: la portada emite `og:image` (con
  ancho/alto), `twitter:card` / `twitter:image` y `Periodical.image`
  con el logo de la revista. X y WhatsApp no mostraban tarjeta: el
  theme solo declaraba imagen en singular con destacada, y la ruta
  estática `/assets/img/logo-revista.png` es 404. Facebook/Threads
  sí raspaban otra imagen de la página.

### Changed
- `deploy-wordpress.yml` y `tools/require-production-release-tag.sh`
  rechazan un `workflow_dispatch` desde `main` (o cualquier rama)
  aunque HEAD lleve una etiqueta anotada `vX.Y.Z`. El ref de GitHub
  tiene que ser `refs/tags/vMAJOR.MINOR.PATCH`. GitHub no oculta
  ramas en *Use workflow from*; el candado es el job (ADR 0020).
  El Environment `wordpress-production` queda restringido a tags
  `v*.*.*` (ajuste vivo vía `gh`, 2026-09-10). Regresión:
  `tools/qa-require-production-release-tag.sh` y
  `tests/Features/despliegue-produccion-desde-etiqueta.feature`.

## [0.3.4] — 2026-09-10

Release etiquetado para FTPS de producción (ADR 0020). Incluye
`/llms.txt` ([#47](https://github.com/refo44/demo-revistalogos/issues/47)
/[#48](https://github.com/refo44/demo-revistalogos/pull/48), plugin
`revistalogos-core` **0.2.12**) y el resto de `main` acumulado desde
`v0.3.3`. Theme sin cambio.

### Added
- Plugin `revistalogos-core` 0.2.12: `/llms.txt` generado en cada
  petición (issue #47). Mapa estable de archivos + número actual y
  artículos publicados vía `Queries`. Sin catálogo fijo ni SiteSEO.
  Un administrador puede activarlo, desactivarlo o actualizarlo a mano
  desde Ajustes → LOGO ET SPES — llms.txt (opción ausente = activado).
  Incluye las páginas institucionales publicadas (acerca, normas, ética,
  políticas, comité, envío, contacto, enlaces, noticias, privacidad).

## [0.3.3] — 2026-09-10

Release etiquetado para FTPS de producción (ADR 0020). Incluye el
sitemap nativo ([#44](https://github.com/refo44/demo-revistalogos/pull/44),
plugin `revistalogos-core` **0.2.11**) y el resto de `main` acumulado
desde `v0.3.2`. Theme sin cambio.

### Added
- Plugin `revistalogos-core` 0.2.11: sitemap nativo sin provider `users`,
  `/buscar/` fuera del sitemap de páginas y con `noindex,follow` vía
  `wp_robots`, y HTTP 200 temporal solo en WordPress 7.1 (Trac #65945;
  se apaga en 7.1.1+). Un 404 ordinario no se convierte en 200.
  Sin SiteSEO.

## [0.3.2] — 2026-09-05

Release etiquetado para FTPS de producción (ADR 0020). Incluye el
hero de portada ([#40](https://github.com/refo44/demo-revistalogos/issues/40)
/[#41](https://github.com/refo44/demo-revistalogos/pull/41), theme
`revistalogos` **0.2.2**) y el resto de `main` acumulado desde
`v0.3.1`. Plugin sin cambio (**0.2.10**).

### Changed
- Home hero: banner letter-free (same landscape, cropped to 1714×356)
  and the description drops the redundant `LOGO ET SPES` already in the
  title. Theme **0.2.2**. Owner-directed copy
  ([#40](https://github.com/refo44/demo-revistalogos/issues/40)).
- Backlog ítem 5 (PDF de número): registra la intención de propietario
  del 2026-08-31 (objeto a color, estructura de revista, identidad
  institucional, cubierta como archivo, paleta solo por etiquetas).
  Sigue DEFERRED; ADR propio; no se implementa
  ([#33](https://github.com/refo44/demo-revistalogos/issues/33)).
  Separata de artículo en gris sin cambio.

## [0.3.1] — 2026-08-31

Release etiquetado para FTPS de producción (ADR 0020). Incluye el fix
urgente de Gutenberg [#30](https://github.com/refo44/demo-revistalogos/issues/30)
/[#31](https://github.com/refo44/demo-revistalogos/pull/31) (plugin
`revistalogos-core` **0.2.10**) y el resto de `main` acumulado desde
`v0.3.0`. Theme sin cambio (**0.2.1**).

### Fixed
- Plugin `revistalogos-core` 0.2.10: publicar un artículo en borrador
  desde Gutenberg ya no falla cuando el autor publicado está asignado
  en el picker ([#30](https://github.com/refo44/demo-revistalogos/issues/30)).
  Dos huecos: el CPT `article` no declaraba soporte `custom-fields`,
  así que REST no exponía ni persistía `meta`; y el picker/metabox
  solo escribía inputs clásicos, así que Gutenberg enviaba `status` +
  `content` sin `meta`. El metabox ahora copia autores, número,
  `pdf_file` y el resto de campos de revista al store `core/editor`.
  El guard de autor publicado no se relaja. Regresión: Gherkin
  `tests/Features/article-author-publication.feature`, PHPUnit
  WordPress `ArticleAuthorPublicationRestTest` (`composer test:wp`) y
  `tools/qa-article-editorial-ux.sh`.

### Added
- SonarQube Cloud Automatic Analysis scope: `.sonarcloud.properties`
  (plugin `revistalogos-core` + theme `revistalogos`; `tests/` as tests).
  Not `sonar-project.properties` (ignored while Automatic Analysis is ON).
  Coverage is not imported; 0.0% on the Quality Gate comment is expected.
  Does not close D12b.
- `tools/check-release-pending.sh` y el workflow `Release pending`: avisan
  cuando `main` acumula commits de theme/plugin sin una etiqueta de release
  posterior, y cuando código publicado cambió sin subir la versión que
  declara (constante `REVISTALOGOS_CORE_VERSION` en el plugin, cabecera
  `Version:` en el theme). Advisory: no bloquea merges, no usa secretos y no
  despliega.
- Política de etiquetas de issues y PRs (ADR 0019 §7): tres ejes que
  conviven —`type: *` derivada del prefijo Conventional Commits del título
  (obligatoria, una), `next`/`planned`/`deferred` solo en issues, y los
  defaults de GitHub como eje complementario opcional. Workflow `Labels`
  (`.github/workflows/labels.yml`) que deriva `type: *` al abrir, reabrir,
  retitular o sacar de draft un PR y retira el estado de backlog al cerrar
  un issue; sin secretos, sin acciones de terceros y sin checkout del código
  del PR. Advisory: no bloquea el merge.

### Changed
- Los pies de `docs/` dejan de repetir la versión del proyecto. Siete
  documentos declaraban `0.2.0` mientras `package.json` iba por 0.3.0, y
  ningún paso del procedimiento de publicación los tocaba. Los 26 pies
  quedan uniformes como `**Proyecto:** Revista de Filosofía LOGO ET SPES`;
  la versión vive solo donde es canónica. El `**Versión:**` de cada
  documento es su propia revisión y no cambia.
- `tools/require-production-release-tag.sh` ya no se conforma con que
  *exista* una etiqueta anotada `vX.Y.Z` en HEAD: exige además que
  `package.json` declare exactamente esa versión y que el commit etiquetado
  sea alcanzable desde `main` (ADR 0020 §2 y §4). Una etiqueta bien formada
  sobre el commit equivocado pasaba el gate y habría desplegado un árbol que
  no es ese release, incluso reinstalando un plugin anterior al que ya sirve
  producción (ocurrido el 2026-08-29 con `v0.3.0`). `deploy-wordpress.yml`
  pasa a `fetch-depth: 0` y trae `main` explícitamente, porque la
  comprobación de alcanzabilidad no puede responderse en un clon superficial;
  si `main` no se resuelve, el gate falla en vez de omitir la comprobación.

## [0.3.0] — 2026-08-29

Primer release etiquetado desde `v0.2.0`. Recoge la generación automática
de PDF de artículo completa (ADR 0017 WU1–6B), su diseño editorial, el
picker de autores, WordPress 7.1 y PHP 8.3. Habilita el FTPS a producción
según ADR 0020: `v0.2.0` es **anterior** al 0.2.8 que ya sirve producción y
despachar desde ella bajaría el plugin.

### Security
- `picomatch` 2.3.2 en `package-lock.json`
  ([GHSA-3v7f-55p6-f55p], dependencia transitiva de desarrollo). Cubre
  también GHSA-c2c7-rcm5-vvqj (ReDoS) sobre el mismo rango.

### Added
- Plugin `revistalogos-core` 0.2.9: diseño editorial profesional del PDF de
  artículo (`Article_Pdf_Editorial_Template`, [issue #10]). Separata
  «Clásico filológico» en escala de grises: masthead bibliográfico
  (Vol./N.º/año/pp./ISSN/sección leídos del número publicado), DOI, ORCID y
  afiliación inertes, fechas en español, resúmenes y palabras clave. Los
  campos vacíos se omiten sin etiquetas huérfanas; título + cuerpo + autores
  sigue generando. La aplicación en publicación permanece **OFF** por
  defecto; sin backfill ni regeneración al guardar.

- Plugin `revistalogos-core` 0.2.8: Gutenberg REST publish still
  generates/persists the Article PDF; the later meta-box-loader
  request no longer clears `pdf_file` when it submits stale `0`.
  Cross-request keep is a one-shot transient consumed only by that
  follow-up. Ordinary "Quitar PDF" still clears immediately. Default
  OFF, no backfill, no regenerate-on-save.

- Plugin `revistalogos-core` 0.2.7: admin-configurable Article PDF
  publication enforcement (ADR 0017 WU6B). Default OFF (missing
  option = OFF). Classic and REST/Gutenberg share the setting.
  Deploy or upgrade does not enable it.

- ADR 0017 work unit 6B: admin-configurable Article PDF publication
  enforcement (`Article_Pdf_Publication_Settings`,
  `Article_Pdf_Publication_Enforcer`). Option
  `revistalogos_article_pdf_publication_enforcement` defaults OFF
  (missing option = OFF). Settings → LOGO ET SPES. Classic and
  REST/Gutenberg share the setting. ON preserves a valid PDF,
  generates a missing one from the publication candidate, and
  blocks publish on failure. Toggling does not backfill or mutate
  Articles. Isolated QA:
  `tools/qa-article-pdf-publication-enforcement.sh`. Shipped as
  plugin 0.2.7.

- ADR 0017 work unit 6A: Article PDF source HTML
  (`Article_Pdf_WordPress_Source_Builder`) and explicit end-to-end
  composition (`Article_Pdf_WordPress_Generator`). Isolated QA:
  `tools/qa-article-pdf-composition.sh`. Valid existing `pdf_file` is
  preserved; missing PDF builds local HTML → Dompdf → Media Library.
  Publication enforcement remains inactive. Future enforcement will be
  a wp-admin setting defaulting to OFF (WU6B). No plugin version bump.

- ADR 0017 work unit 5: persist generated article PDF bytes as a
  normal Media Library `application/pdf` attachment and set Article
  `pdf_file` to that attachment ID
  (`Article_Pdf_WordPress_Persister`). Isolated QA:
  `tools/qa-article-pdf-persistence.sh`. Invalid artifact or
  non-Article ID returns `WP_Error` and writes nothing. Same-call
  rollback only. Still unwired: no publication hook, no REST change,
  no source builder. Publish with a valid Author and no PDF remains
  allowed. No plugin version bump.

- ADR 0017 work unit 4: real Dompdf renderer
  (`Dompdf_Article_Pdf_Renderer`, `dompdf/dompdf` ^3.1.6) owned by
  plugin-local Composer (`composer.json` + tracked lock, generated
  `vendor/` ignored). Isolated QA:
  `tools/qa-article-pdf-renderer.sh`. CI installs/audits plugin
  Composer. Deploy packages `vendor/` with `--no-dev` before FTPS
  (`setup-php` is the Actions runner only; production PHP stays 8.3).
  Still unwired: no Media Library write, no publication-rule change.
  No plugin version bump.

- ADR 0017 work unit 3: generation orchestration and replaceable
  renderer seam (`Article_Pdf_Generation_Orchestrator`,
  `Article_Pdf_Renderer`). KEEP_EXISTING skips rendering;
  GENERATE_REQUIRED calls the renderer; empty output is generation
  failure and blocks publication via the WU1 policy. No real PDF
  library, no Media Library write, no publication hooks. Plugin
  `require_once` only (loaded, not wired). No plugin version bump.

- ADR 0017 work unit 2: read-only WordPress adapter
  (`Article_Pdf_WordPress_Adapter`) that inspects `pdf_file` and returns
  the WU1 keep/generate decision. Isolated QA:
  `tools/qa-article-pdf-adapter.sh`. No hooks, no renderer, no attachment
  creation, no publication-rule change. Plugin source adds the class and
  a `require_once`; publication/runtime behavior is unchanged (loaded,
  not wired). No plugin version bump.

- ADR 0017 work unit 1: pure domain publication/PDF policy in
  `revistalogos-core` (`Article_Pdf_Publication_Policy`). Gherkin
  `tests/Features/article-pdf-generation.feature` (Spanish, not
  executable). PHPUnit covers keep-existing / generate-required /
  block-on-failure / allow-on-success. No WordPress hook, no renderer,
  no Media Library creation, no publication-rule change. Plugin source
  adds the class and a `require_once`; publication/runtime behavior is
  unchanged (loaded, not wired). No plugin version bump. ADR 0017 remains
  accepted and only partially started.

- Dependabot (`.github/dependabot.yml`): weekly Composer and GitHub
  Actions PRs, limit 5 each, **no auto-merge**. Does not cover npm or
  Docker. GitHub Dependabot alerts/security updates require owner
  verification in the repository UI. ADR 0017 remains unimplemented.

- Tests workflow uses `actions/cache@v5` (Node 24). Same path/key/
  restore-keys. No deploy-workflow change.

- Composer lockfile security audit in the fast gate: native
  `composer audit --locked` / `composer audit:deps`. `composer test` runs
  lint → audit → PHPUnit. CI `test.yml` audits before units. Covers root
  Composer dev/test deps only (not WordPress, npm, or hosting). No extra
  scanner package. No runtime bump. ADR 0017 remains unimplemented.

- First-party PHP syntax gate: native `php -l` via `tools/php-lint.sh` and
  `composer lint:php`. No PHPStan/Psalm/PHPCS. No runtime bump.
  ADR 0017 remains unimplemented.

- Testing Foundation (ADR 0018, `docs/23-testing-foundation.md`): PHPUnit
  9.6 via root Composer **dev-only**, `tests/Unit` proof tests,
  `tests/Features/` for Gherkin (no Behat), `./tools/run-phpunit.sh`, CI
  workflow `test.yml` (unit only, no production secrets). Does not bump
  plugin/theme runtime versions. ADR 0017 remains unimplemented.

- Plugin `revistalogos-core` 0.2.6: searchable Author picker (WordPress
  REST `/wp/v2/author`, on demand, published Authors, bounded results).
  Storage remains `authors` int[]. Gutenberg stays enabled; Save → Publish.

- Plugin `revistalogos-core` 0.2.5: author checkboxes with an explicit
  empty state; publish requires at least one published Author CPT
  (draft/pending may have none); Article/Issue PDF Media Library picker
  with `application/pdf` sanitization. Gutenberg remains the Article
  editor; the publication rule is server-side (post.php and REST).
  Isolated QA: `tools/qa-article-editorial-ux.sh`. No formal test suite.

- Plugin `revistalogos-core` 0.2.4: temporary wp-admin tool Tools →
  Volume 1 Editorial Bootstrap (`Bootstrap_Admin`). Hosting has no usable
  SSH/WP-CLI path; the screen is an execution bridge over the existing
  `Fixtures::plan` / `bootstrap` / `verify` methods. No teardown, no force,
  no backup-evidence field (owner exception for this Volume 1 operation
  only). Explicit confirmation remains mandatory. Remove after production
  bootstrap and frontend verification.

### Fixed
- Los 8 harnesses QA de `tools/` dejan de depender de ripgrep y usan `grep`
  POSIX. En un host sin `rg`, `if rg -q …` salía 127 y el `if` lo leía como
  «sin coincidencias»: los guards estáticos **pasaban en silencio**. Ahora
  se tratan explícitamente los códigos de salida de `grep` (0/1/≥2) y de
  `find`, y la extracción de IDs usa `awk` en vez de `grep -Eo` (no POSIX).
- `stylelint.config.mjs`: los globs de `overrides` no casaban con ninguna
  ruta real. `tokens.css` perdía la exención que se le concede a propósito
  (16 errores de lint) y `color-no-hex` no se aplicaba a **ningún** fichero.
  Rutas ahora explícitas, acotadas a los dos árboles CSS del proyecto.
- Composer lockfile vs PHP platform: `doctrine/instantiator` 2.1.0
  (`php ^8.4`) replaced with 2.0.0 so `composer install` respects
  `config.platform.php` 8.2.0 on CI PHP 8.2. PHPUnit remains 9.6.36.
  `tools/run-phpunit.sh` no longer uses `--ignore-platform-reqs`.
  No runtime bump. ADR 0017 remains unimplemented.

### Changed
- ADR 0020: production WordPress FTPS only from an annotated git tag
  `vMAJOR.MINOR.PATCH`. Merge to `main` is not a deploy. GitHub Pages
  auto-publish on `main` is unchanged. `deploy-wordpress.yml` fails
  without that tag (`tools/require-production-release-tag.sh`). Do not
  dispatch from `v0.2.0` (live plugin is 0.2.8).
- GitHub *Automatically delete head branches* (`delete_branch_on_merge`)
  enabled. Merged PR head branches are deleted; `main` and tags are not.

- Production PHP for `logo-et-spes.cenfiss.net`: **8.0.30 → 8.3**
  (owner, cPanel CloudLinux PHP Selector, Site Isolation,
  per-domain). `cenfiss.net` and `test.cenfiss.net` unchanged.
  MultiPHP Manager was not the path used. WordPress stays **7.1**.
  `config.platform.php` stays **8.2.0**. `Requires PHP: 7.4`
  unchanged. No plugin/theme/project version bump. Documentation
  close only; this changelog entry does not execute the hosting
  change. ADR 0017 remains unimplemented.
- Local Docker and CI runtime: PHP 8.2 → **8.3**
  (`wordpress:7.1.0-php8.3-apache`, `wordpress:cli-php8.3`,
  `test.yml` `php-version: "8.3"`). WordPress stays **7.1**. MariaDB 11
  unchanged. `config.platform.php` stays **8.2.0**. Plugin/theme
  `Requires PHP: 7.4` unchanged. Production was still PHP **8.0.30**
  when this local/CI alignment landed. No runtime version bump.
  ADR 0017 remains unimplemented.
- Baseline local Docker: WordPress 7.0.4 → **7.1**
  (`wordpress:7.1.0-php8.2-apache`). PHP 8.2 y MariaDB 11 sin cambio.
- GitHub Actions a runtime Node 24: `actions/checkout@v5`,
  `SamKirkland/FTP-Deploy-Action@v4.4.0`, `actions/upload-pages-artifact@v5`,
  `actions/deploy-pages@v5`. Semántica FTPS sin cambio. Sin deploy en este
  mantenimiento.
- Theme `revistalogos` 0.2.1: CTA `.btn` anchors keep an accessible
  foreground in `:link` and `:visited`. Global `a:visited` no longer
  overrides button-like CTAs. Ordinary content links are unchanged.

- Plugin `revistalogos-core` 0.2.3: `wp revistalogos fixtures bootstrap`
  is now a Volume 1 **editorial** bootstrap (owner Option 2: one published
  issue + sample article structure adapted from the static Vol. 12 Nº 2
  maquette, retargeted to Vol. 1 Nº 1). It reuses the existing Author
  `rafael-eduardo-figueredo-oropeza`, never marks or deletes that author,
  never writes fake DOI/ORCID/ISSN or dummy page ranges, and never
  overwrites objects whose content has drifted from the bootstrap hash
  (`_les_bootstrap_adopted`). Plan/dry-run writes nothing. Production
  writes still require `--confirm-production` and `--backup`. Test fixtures
  (`fixtures seed`, `_les_fixture=1`) remain disposable and separate.

### Removed
- Plugin `revistalogos-core` 0.2.6: temporary wp-admin tool Tools →
  Volume 1 Editorial Bootstrap (`Bootstrap_Admin`). Production bootstrap
  already completed; Fixtures domain and CLI remain. No teardown.

- Temporary wp-admin tool Tools → Institutional Content Import
  (`Content_Recovery_Admin`). Institutional recovery in production
  completed successfully; Pages already imported are real content. Durable
  `Content_Migrator` and `wp revistalogos content validate|plan|import|verify`
  are unchanged. No cleanup deletes imported Pages.

### Fixed
- CPT `author` singles at `/revista/autores/{slug}/` 404ed because the
  default query var collided with WordPress’s native user `author` var.
  Registration now uses `query_var=journal_author`. Public URL unchanged.
  One rewrite flush is required after this plugin version lands.

### Added
- WP-CLI `wp revistalogos fixtures plan`: read-only Volume 1 bootstrap plan.

### Documentación
- ADR 0017 (2026-08-20): generación automática del PDF de artículo al
  publicar, arquitectura aceptada, implementación aplazada (Testing
  Foundation + TDD). El PDF sigue siendo opcional y manual hasta entonces.
- Corte a WordPress clásico en producción (2026-08-19): snapshot
  `docs/operations/produccion-wordpress.md`; runbook canónico PRE/DEPLOY/POST/
  ROLLBACK en `docs/operations/wordpress-manual-deployment.md`; notas de
  implementación en ADR 0009/0015/0016 (sin reescribir decisiones).
- Despliegue: Environment `wordpress-production`, FTPS acotado, jaula FTP,
  rutas remotas relativas, activación distinta de la transferencia.
- Producción: WordPress clásico live en producción; carga de contenido
  editorial real iniciada y actualmente en proceso desde wp-admin (**no**
  completa). Existe un administrador wp-admin asignado a esa gestión
  (identidad no documentada). Dataset demo de fixtures: no importar.
  Indexación: no asumir abierta.
- Decisión de propietario 2026-08-19: bootstrap editorial restringido
  (`wp revistalogos fixtures bootstrap`) permitido como excepción a ADR 0004
  en implementación — primero como 1+1+1 borradores; **Option 2** (misma
  fecha) lo convierte en Volume 1 editable adaptando campos de presentación
  de la maqueta Vol. 12 Nº 2, sin identificadores falsos ni autores dummy.
  No ejecutado en producción. Indexación no se abre con fixtures demo
  públicas.

### Retirado
- Workflow estático `.github/workflows/deploy.yml` («Deploy to Hostinger»).
  Producción de código: solo `deploy-wordpress.yml`. GitHub Pages (`pages.yml`)
  se conserva.

### Por hacer
- Resolver el backlog de decisiones en ADR (ver `docs/adr/BACKLOG.md`): queda **D12b** (momento de automatización CI/CD), a decidir tras la auditoría profesional.
- Verificar tras el próximo despliegue que `http://` devuelve 301 y que las cuatro cabeceras nuevas llegan al navegador.
- Confirmar con el proveedor el plazo de conservación de los registros de acceso y completar el marcador `[Por confirmar]` del aviso de privacidad.
- Someter el aviso de privacidad a asesoría legal antes de abrir la indexación.
- Investigar el Programa de Sponsors de Crossref para Venezuela/Latinoamérica y confirmar el coste real de membresía DOI con el volumen del primer número (ADR 0013 §2.1 — puede avanzar ya, sin esperar a la Fase 4).
- Tramitar el ISSN electrónico (e-ISSN) ante la Biblioteca Nacional, en paralelo al DOI y sin depender de él (ADR 0013, ADR 0004).
- Designar quién en CENFISS gestiona las solicitudes de acceso/corrección/baja de datos de autor frente a Crossref, y revisar `page-politicas` §6 y la Solicitud de Publicación/Declaración de Ética con asesoría legal (ADR 0013 §6).
- QA de producción clásica en `https://logo-et-spes.cenfiss.net` (permalinks, cookies, privacidad, restos HTML del estático) **sin** importar fixtures ni pisar el contenido cargado en wp-admin.
- Revisar PHP efectivo 8.0.30 vs MultiPHP Inherited 8.2; evaluar plugins Softaculous; instalar CF7 y WP Statistics.
- Confirmar en el próximo `workflow_dispatch` FTPS (y en el próximo push a
  `main` de Pages) que desaparecen las anotaciones Node.js 20. La
  configuración ya apunta a acciones Node 24; este mantenimiento no dispara
  esos workflows.
- Borrar en GitHub (Repository secrets) `FTP_HOST`, `FTP_USERNAME`, `FTP_PASSWORD`, `FTP_PORT`, `FTP_REMOTE_DIR` tras retirar `deploy.yml`. No tocar `PRODUCTION_*`.
- Bootstrap FSE en Docker (ADR 0015); el corte WordPress (ADR 0016) ya está hecho con el theme clásico.

## [0.2.0] — 2026-08-18

Fase 3 WordPress en el monorepo, runtime Docker local en WordPress 7.0.4
y alineación de metadatos del theme/plugin.

### Añadido
- Monorepo `static/` + `wordpress/` (ADR 0007).
- Plugin first-party `revistalogos-core` (CPTs, taxonomías, meta, rol, migración, fixtures) y theme clásico `revistalogos`.
- Entorno local Docker (ADR 0014): `wordpress:7.0.4-php8.2-apache`, PHP 8.2, MariaDB 11, WP-CLI.
- Workflow manual FTPS de theme+plugin y espejo GitHub Pages desde `static/`.
- ADR 0010–0016 (contacto, analítica, cabeceras, DOI/ORCID, Docker, FSE, topología cPanel `cenfiss2`).
- `page-privacidad.html` — aviso de privacidad del sitio, **provisional**.
- `.htaccess` — redirección HTTPS y cabeceras reversibles (ADR 0012).
- `docs/22-identificadores-academicos-doi-orcid.md`.
- `screenshot.png` (1200×900) para Apariencia → Temas.

### Corregido
- URLs canónicas del HTML estático a `logo-et-spes.cenfiss.net`.
- Aviso de privacidad: declara GitHub Pages como segundo alojamiento.
- `.htaccess` versionado (el workflow de despliegue ya no era un no-op).
- `placeholder-banner.jpg` era un data URI de SVG con extensión `.jpg`; ahora es un JPEG real (fallback de números sin portada).

### Cambiado
- Core WordPress local 6.8.3 → **7.0.4**; theme y plugin `Tested up to: 7.0`.
- Enlace «Privacidad» del footer al aviso dedicado; `sitemap.xml` incluye `/page-privacidad`.
- Eliminado el prompt maestro de agente `docs/FABLE5-Fase3-WordPress-Master-Prompt-v4.md` (alcance ya cubierto por ADR y `docs/17`).
- README y `docs/13`/`docs/15` alineados al layout `static/` + `wordpress/` (ADR 0007); `docs/17` deja de marcar la Fase 3 como «SIGUIENTE».

### Notas
- El contenido dummy (Vol. 12 Nº 2, ISSN/DOI/ORCID ficticios) no se publica en producción (ADR 0004).
- Single CPT `author` (`/revista/autores/{slug}/`) sigue en 404 por colisión de query var; archivo y REST sí resuelven.

## [0.1.0] — 2026-07-23

Primera versión etiquetada. Línea base del prototipo estático «WP-ready»,
con la infraestructura de gobierno del proyecto en su sitio.

### Añadido
- Maqueta estática multipágina (HTML/CSS/JS) mapeada 1:1 a la *template hierarchy* de WordPress.
- Marco de ADR en `docs/adr/` (README, plantilla, backlog de decisiones D1–D12).
- ADR 0001 — Maqueta estática como base definitiva (Aceptada).
- ADR 0002 — WordPress como adaptación sin rediseño (Aceptada).
- `sitemap.xml` para el dominio `logo-et-spes.cenfiss.net`.
- `CHANGELOG.md` y `VERSION.md` (higiene de versiones).

### Eliminado
- `deploy.sh` obsoleto (hacía `git push` y referenciaba GitHub Pages y una ruta `prototype/` inexistente). El despliegue al host se dispara manualmente desde GitHub Actions.

### Notas
- El contenido editorial de la maqueta es demostrativo y **no** se publica en producción (ver `docs/17-implementation-order` §3.1).
- `robots.txt` permanece en `Disallow: /` mientras el sitio es prototipo.

[Sin publicar]: https://github.com/refo44/demo-revistalogos/compare/v0.3.20...HEAD
[0.3.20]: https://github.com/refo44/demo-revistalogos/compare/v0.3.19...v0.3.20
[0.3.19]: https://github.com/refo44/demo-revistalogos/compare/v0.3.18...v0.3.19
[0.3.18]: https://github.com/refo44/demo-revistalogos/compare/v0.3.17...v0.3.18
[0.3.17]: https://github.com/refo44/demo-revistalogos/compare/v0.3.16...v0.3.17
[0.3.16]: https://github.com/refo44/demo-revistalogos/compare/v0.3.15...v0.3.16
[0.3.15]: https://github.com/refo44/demo-revistalogos/compare/v0.3.14...v0.3.15
[0.3.14]: https://github.com/refo44/demo-revistalogos/compare/v0.3.13...v0.3.14
[0.3.13]: https://github.com/refo44/demo-revistalogos/compare/v0.3.12...v0.3.13
[0.3.12]: https://github.com/refo44/demo-revistalogos/compare/v0.3.11...v0.3.12
[0.3.11]: https://github.com/refo44/demo-revistalogos/compare/v0.3.10...v0.3.11
[0.3.10]: https://github.com/refo44/demo-revistalogos/compare/v0.3.9...v0.3.10
[0.3.9]: https://github.com/refo44/demo-revistalogos/compare/v0.3.8...v0.3.9
[0.3.3]: https://github.com/refo44/demo-revistalogos/compare/v0.3.2...v0.3.3
[0.3.2]: https://github.com/refo44/demo-revistalogos/compare/v0.3.1...v0.3.2
[0.3.1]: https://github.com/refo44/demo-revistalogos/compare/v0.3.0...v0.3.1
[0.3.0]: https://github.com/refo44/demo-revistalogos/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/refo44/demo-revistalogos/releases/tag/v0.2.0
[0.1.0]: https://github.com/refo44/demo-revistalogos/releases/tag/v0.1.0
[issue #10]: https://github.com/refo44/demo-revistalogos/issues/10
[GHSA-3v7f-55p6-f55p]: https://github.com/advisories/GHSA-3v7f-55p6-f55p
