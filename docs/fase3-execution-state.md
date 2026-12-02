---
phase: "Fase 3"
status: "classic_in_production"
current_work_unit: ""
current_branch: ""
last_verified_commit: "8ebc8ee"
last_checkpoint_commit: "8ebc8ee"
updated_at: "2026-12-01"
next_action: "FSE sesión 9 (#83) ejecutada contra producción el 2026-12-01 (rama feat/fse-session-9-production-parity, theme 0.3.11): mismas clases, landmarks y enlaces en 41 rutas; corregidos el foco oculto del submenú a 200 %, el desborde de /politicas/ a 320 px y los colores de botones y menú, que vuelven a los de producción. Abierto: Contact Form 7, WP Statistics y GoSMTP en el subdominio, y Managing Editor sin comprobar. Después, #103 en el subdominio antes de fusionar feat/fse en main. v0.3.20 ya está live; no despachar desde una etiqueta anterior."
blocked: false
---

# Fase 3 execution state

`last_verified_commit` y `last_checkpoint_commit` **no** son «HEAD actual» ni
«último cambio documental». Son el último commit **ya en Git** contra el que
hubo evidencia de harness/QA o un checkpoint de código durable. Hoy:
`8ebc8ee` (workflow de producción FTPS; `Pass (transfer)` del primer deploy).
Un commit posterior de solo docs (p. ej. retirar `deploy.yml`) **no** los
mueve. Tras commitear la fila de matriz «Retirada workflow estático»,
sustituir «pendiente» por el hash real; estos dos campos se actualizan solo
si hay nueva QA de runtime o un checkpoint de harness, no un hash inventado.

Estado de ejecución durable de la Fase 3 (WordPress). Cualquier sesión futura debe
poder reanudar el trabajo desde este archivo sin historial de chat, siguiendo el
protocolo de reanudación del final.

## Current objective

Implementar la Fase 3 completa según `docs/17-implementation-order` y los
ADR: reorganización del monorepo (ADR 0007), plugin `revistalogos-core`
(ADR 0005), theme `revistalogos` (ADR 0001–0003; FSE según ADR 0015,
pendiente), migración institucional determinista, fixtures (solo Docker),
integraciones aprobadas (CF7, WP Statistics), búsqueda, metadatos académicos
de Fase 3 y workflow manual de despliegue FTPS (ADR 0009). El corte in situ
(ADR 0016) está hecho; producción sirve el theme clásico.

## Current strategy

Ejecución por unidades de trabajo (WU) con commits pequeños y revisables, en el
orden de `docs/17-implementation-order`:

| WU | Alcance | Commit previsto |
| -- | ------- | --------------- |
| WU0 | Harness (este archivo + matriz + ledger + runbooks) | `docs: add fase 3 harness` |
| WU1 | Reorg monorepo `static/` + `wordpress/` (tag `pre-fase3-reorg`) | `refactor: move static site to static/` |
| WU2 | Scaffold `revistalogos-core` | `feat(plugin): scaffold` |
| WU3 | Modelo de contenido (CPTs, taxonomías, meta, rol, relaciones) | `feat(plugin): content model` |
| WU4 | Scaffold theme + assets de presentación | `feat(theme): scaffold` |
| WU5 | Migración de plantillas (familias) | `feat(theme): templates` |
| WU6 | Generador + importador de contenido institucional | `feat(plugin): content migration` |
| WU7 | Fixtures seed/verify/teardown | `feat(plugin): fixtures` |
| WU8 | Integración CF7 + operaciones WP Statistics | `feat(plugin): integrations` |
| WU9 | Búsqueda `/buscar/?q=` y URLs | dentro de WU3/WU5 |
| WU10 | Metadatos académicos (Highwire, Schema.org, OG) | `feat(theme): metadata` |
| WU11 | Workflow manual FTPS WordPress | `ci: manual wordpress deploy workflow` |
| WU12 | Gate final + correcciones de documentación | `docs: ...` (separado) |

Runtime local: Docker (ADR 0014). La QA de niveles 2–4 no dependiente del
hosting se registra como `Pass (local)` en la matriz. La QA de nivel 1
(sintaxis, greps, checksums, YAML/JSON) se ejecuta siempre. El corte in situ
en `logo-et-spes.cenfiss.net` (ADR 0016) **ya se ejecutó** el 2026-08-19 con
el theme **clásico**; FSE (ADR 0015) queda para después, primero en Docker.
Hechos de producción: `docs/operations/produccion-wordpress.md`.

## Acceptance criteria

Los de `docs/17-implementation-order` y los ADR de Fase 3. Resumen operativo:

- Separación static/wordpress según ADR 0007 sin romper el despliegue estático.
- Theme solo presentación; plugin dueño del dominio; sin CPT `submission`.
- CSS byte a byte idéntico al estático (checksums abajo).
- Migración institucional determinista, idempotente y con verificación de texto.
- Fixtures aisladas con `_les_fixture = 1` e identificadores falsos detectables.
- Despliegue WordPress solo `workflow_dispatch`, acotado a theme + plugin.
- Nada se declara verificado sin evidencia de ejecución.

## Completed work

- **WU0 (2026-07-31):** lectura de fuentes vinculantes; creación de artefactos
  durables; snapshot del repositorio; baseline de checksums CSS/JS (abajo).
  Commit `df3ad90`.
- **WU1 (2026-07-31):** reorganización del monorepo (ADR 0007). Tag de rollback
  `pre-fase3-reorg`; `git mv` de HTML, `assets/`, `partials/`, `.htaccess`,
  `robots.txt` y `sitemap.xml` a `static/`; estructura `wordpress/wp-content/`
  creada; `deploy.yml` apunta a `static/`; nuevo `pages.yml` para el espejo
  beta (pendiente acción del propietario en Settings → Pages); scripts de
  stylelint actualizados; `wordpress/wp-content/uploads/` ignorado. QA: YAML
  parse OK, `git diff --check` OK, 12/12 checksums CSS/JS idénticos tras el
  movimiento, estructura de imagen plana preservada.
- **WU2 (2026-07-31):** scaffold de `revistalogos-core` (ADR 0005). Bootstrap
  con guard de acceso directo, constante de versión, hooks de
  activación/desactivación (flush de rewrite solo ahí) y rutina de upgrade
  idempotente; sin efectos secundarios al incluir, sin dependencia del theme.
  Commit `8e5ebfc`.
- **WU3 (2026-07-31, mismo commit que WU2):** modelo de contenido. CPTs
  `issue`/`article`/`author` con slugs `revista/*` (ADR 0008, docs/11) y
  capabilities por CPT; sin CPT `submission` (aplazado, ADR 0005 §4).
  Taxonomías `section` (jerárquica, términos iniciales aprobados),
  `article_type` (valores canónicos en inglés, etiquetas admin en español) y
  `keyword`. `register_post_meta` con sanitización, auth callbacks y esquemas
  REST; `issn`/`doi`/`orcid` almacenados solo como campos inertes (ADR 0013 —
  sin validación ni URLs derivadas, límite de Fase 4). Meta boxes nativas con
  nonce y chequeo de capacidad; relaciones artículo↔autores (many-to-many) y
  artículo↔número (many-to-one) normalizadas y limpiadas al borrar posts
  referenciados. Rol Managing Editor de mínimo privilegio, distinto del
  Editor nativo. Query del número actual derivada (más reciente por
  `date_published`, sin flag almacenado) y queries de dominio acotadas para
  el theme. Comentarios desactivados globalmente (invariante cero-cookies,
  ADR 0011) e integración de honeypot con CF7 guardada tras `class_exists`
  (ADR 0010). Commit `8e5ebfc`.
- **WU4 (2026-07-31):** scaffold del theme `revistalogos` + assets de
  presentación. `style.css` solo cabecera; `theme.json` restrictivo (paleta
  aprobada, colores/gradientes/duotono/tamaños de fuente/espaciado
  personalizados desactivados, ADR 0003 §1). `functions.php`: soporte de
  title-tag/thumbnail, ubicaciones de menú, `main.css` como único punto de
  entrada de hoja de estilos, `main.js` diferido en el footer, dequeue
  auditado de estilos de bloque nativos no usados (ADR 0003 §3), fallback de
  favicon y aviso admin + fallbacks seguros de front-end si
  `revistalogos-core` está inactivo. CSS/JS copiados byte a byte desde
  `static/` (SHA-256 agregado verificado igual; espacios en blanco finales
  preexistentes preservados deliberadamente). Shell de sitio con paridad
  estática: header con skip link y navegación primaria congelada (menu
  walker con clases `nav__*`, enlace dinámico al número actual, fallback
  hardcodeado), footer con listas de enlaces menú-o-fallback, breadcrumbs,
  paginación y estado vacío, `page.php` como renderizador institucional
  compartido vía `the_content()`, `index.php` de respaldo, `404.php`,
  `comments.php` desactivado. Commit `b46d313`.
- **WU5 (2026-07-31, mismo commit que WU4, mas `1cd5ab0`):** migración de
  plantillas por familias — todos los archivos/singles de
  `issue`/`article`/`author`/`post`, taxonomías `article_type`/`keyword`/
  `section`, todas las páginas institucionales (`page-acerca`, `page-etica`,
  `page-normas`, `page-politicas`, `page-enlaces`,
  `page-enviar-colaboracion`, `page-comite-editorial`, `page-contacto`),
  `privacy-policy.php`, `home.php`, `front-page.php`, `404.php`. Script de
  citación extraído de inline a `assets/js/citation.js` +
  `inc/citations.php`, con lógica de enqueue en el theme (commit `1cd5ab0`).
- **WU9:** ruta de búsqueda resuelta dentro de WU3/WU5 — `page-buscar.php`
  (`/buscar/?q=`) como plantilla principal y `search.php` como delegado fino
  para `/?s=` (ver «Decisions and assumptions», ya no es una WU separada).
- **WU10 (2026-07-31):** metadatos académicos — Highwire Press tags,
  JSON-LD Schema.org y Open Graph (`inc/metadata-output.php`, 250 líneas).
  Incluido en `b46d313` + `1cd5ab0`.

- **WU6 (2026-07-31):** migración institucional en dos pasos. Generador Node
  (`tools/generate-content-payload.mjs`, sin dependencias) → payload
  versionado + semillas de media en `resources/` del plugin; `etica`
  convertida literalmente del canon con verificación estricta de texto
  (falla ante divergencia); resto de páginas desde el cuerpo estático
  validado con enlaces reescritos, PDFs tokenizados a adjuntos y avatares a
  assets del theme; cobertura canónica informativa: normas 18/27,
  politicas 10/18 párrafos verbatim (pendiente confirmación editorial).
  Importador WP-CLI `wp revistalogos content validate|plan|import|verify`,
  dry-run por defecto, `--apply` para escribir, producción exige
  `--confirm-production` + `--backup`; identidad `_les_source_*`,
  detección de deriva (fuente cambiada vs ediciones manuales; `--force`
  solo reafirma campos poseídos), ajustes de sitio y menús idempotentes
  sin pisar menús del propietario. Commit `5c1697b`.
- **WU7 (2026-07-31):** fixtures seed/verify/teardown (`da375c6`): primera
  edición mockeada Vol. 1 Nº 1 + stubs de paginación, todo con
  `_les_fixture=1`, claves estables idempotentes e identificadores falsos
  detectables; guard de producción; teardown limpio de posts/media/meta/
  términos propios.
- **WU8 (2026-07-31; provision 2026-09-14; producción 2026-09-17):** integraciones — honeypot
  CF7 en el plugin (WU2). Plugin 0.2.18 provisiona el formulario
  público y `revistalogos_contact_form_id` cuando el CPT de CF7 existe
  (issue #62). Inventario en `docs/operations/third-party-plugins.md`.
  **Producción 2026-09-17:** CF7 6.1.7 activo en
  `logo-et-spes.cenfiss.net`; formulario id 202 en `/contacto/`
  ([issue #62](https://github.com/refo44/demo-revistalogos/issues/62)
  cerrado). WP Statistics sigue pendiente en el live.
- **WU11 (2026-07-31; producción 2026-08-19):** workflow manual FTPS
  (`.github/workflows/deploy-wordpress.yml`, solo `workflow_dispatch`,
  acotado a theme+plugin, sin delete/mirror). Renombrado a producción
  (`wordpress-production`, secretos `PRODUCTION_*`). Primer run real
  **Success** (~27 s, theme + plugin). Commit de workflow `8ebc8ee`.
- **WU12 (2026-07-31):** gate final nivel 1 completo (ver matriz),
  correcciones de documentación (README árbol monorepo, nota de reorg en
  `docs/13`), matriz de cobertura completa con 20 pantallas
  `Implemented`.
- **Post-WU12 (2026-08-18):** upgrade del runtime Docker local de WordPress
  6.8.3 a **7.0.4** (`wordpress:7.0.4-php8.2-apache`) sin destruir `db_data`
  ni `wp_data`; core en el volumen actualizado con `wp core update
  --version=7.0.4` + `wp core update-db`. PHP 8.2.33; MariaDB 11 sin cambio.
  Theme y plugin `Tested up to: 7.0`, versión de proyecto **0.2.0**.
  Placeholder `placeholder-banner.jpg` sustituido por un JPEG real.
  `screenshot.png` (1200×900) en la raíz del theme para Apariencia → Temas.
  Eliminado el prompt maestro de agente FABLE5 (decisiones en ADR y `docs/17`).

- **Corte producción clásica (2026-08-19):** WordPress 7.0.4 instalado con
  Softaculous in situ en `logo-et-spes.cenfiss.net` (BD nueva, sin tocar
  `cenfiss.net` ni `test.cenfiss.net`). FTPS run #1 **Success** (theme +
  plugin). Activación **en wp-admin**, no en CI. WordPress clásico live en
  producción; carga de contenido editorial real iniciada y actualmente en
  proceso desde wp-admin (**no** completa). Existe un administrador
  asignado a esa gestión (identidad no documentada). Fixtures **no**
  importados. Indexación: verificar (no asumir abierta). Abrirla es
  decisión explícita del propietario, no un efecto del deploy; el 100 %
  del contenido editorial **no** es prerequisito. FSE no bloqueó el corte.
  Launch gate, snapshot y runbook:
  `docs/operations/produccion-wordpress.md`,
  `docs/operations/wordpress-manual-deployment.md`.
- **Recovery institucional temporal (working tree, 2026-08-19):**
  `revistalogos-core` 0.2.2 añade Herramientas → Institutional Content
  Import, solo `manage_options`, POST+nonce, primer plan read-only firmado,
  clasificación de 12 slugs, bloqueo `MANUAL EXISTING`/`AMBIGUOUS`,
  evidencia de backup + confirmación, import siempre sin force y Verify.
  Reutiliza `Content_Migrator`; CLI refactorizado para consumir los mismos
  reportes de validación/plan/import. QA completa en proyecto Docker aislado:
  12 Pages, 3 media, 3 menús, settings, 15/15 verify, re-plan idempotente y
  12 rutas HTTP 200. El harness calculó SHA-256 de posts/postmeta, opciones
  de lectura/theme mods y tablas de términos antes/después del plan y exigió
  igualdad exacta.
  No se tocó producción, no se ejecutó workflow, no hubo commit/push.
- **Recuperación institucional en producción (2026-08-19, declaración del
  propietario):** Pages importadas, Verify pasó, navegación pública
  restaurada. Contenido institucional permanente. UI temporal retirada en
  el working tree 0.2.3; migrador/CLI conservados.
- **Volume 1 editorial bootstrap (working tree, 2026-08-19):** plugin
  0.2.3 adapta `fixtures bootstrap` a estructura editorial reutilizable
  (no disposable). Autor canónico reutilizado; adopción por hash. QA
  aislada: `tools/qa-editorial-bootstrap.sh`. No deploy, no ejecución en
  producción.

## Active work

- Recuperación institucional **completada en producción** (2026-08-19,
  declaración del propietario): Pages importadas, Verify pasó, navegación
  pública restaurada. Las Pages institucionales son contenido real y
  permanente. La UI temporal Tools → Institutional Content Import está
  **retirada en este working tree** (plugin 0.2.3); `Content_Migrator` y
  `wp revistalogos content *` se conservan. No hay cleanup que borre Pages.
- Volume 1 editorial bootstrap implementado (plugin 0.2.3+): dominio
  `Fixtures` + CLI. **0.2.4** añade Tools → Volume 1 Editorial Bootstrap
  como puente temporal (hosting sin SSH/WP-CLI usable). Reutiliza plan/
  bootstrap/verify. Sin teardown, sin force, sin campo de backup (excepción
  de propietario para esta operación). Confirmación explícita obligatoria.
  **No ejecutado en producción. No desplegado.** Retirar la UI tras Verify
  y QA de front.
- WordPress clásico live en producción (`https://logo-et-spes.cenfiss.net`);
  carga de contenido editorial real iniciada y actualmente en proceso desde
  wp-admin (**no** completa). Existe un administrador asignado a esa
  gestión; no documentar identidad ni credenciales. No importar el dataset
  demo de fixtures (`wp revistalogos fixtures seed`).
- QA del theme clásico en producción. Backlog operativo en
  `docs/operations/produccion-wordpress.md` (permalinks, PHP 8.0.30 vs
  MultiPHP 8.2, plugins Softaculous, WP Statistics, cookies, restos
  HTML, indexación a verificar, FSE después en Docker). CF7 en
  producción **hecho** 2026-09-17 (issue #62).

## QA status of completed work

**Actualización 2026-08-28 (working tree, rama
`feat/article-pdf-editorial-design`):** diseño editorial de la separata
PDF (issue #10, BACKLOG ítem 3) implementado con TDD. Fase 1: 3 mockups +
PDFs Dompdf reales en `tmp/article-pdf-mockups/` (desechables); el
propietario aprobó la **opción 1 «Clásico filológico»** con la restricción
**blanco y negro / escala de grises, sin color**. Fase 2: nueva
`Article_Pdf_Editorial_Template` (presentación pura, 7 tests unitarios) y
Source Builder como recolector de contexto editorial (issue publicado
vol/nº/año/ISSN, pp., sección, título EN, resúmenes, palabras clave,
afiliación/ORCID/DOI inertes ADR 0013, fechas en español; vacíos
omitidos). El propietario autorizó instalar la **suite PHPUnit/WordPress**
(`wp-phpunit` 7.1, `tools/run-phpunit-wp.sh`, Docker aislado puerto 8090,
5 tests de integración). Gates: lint 79 OK, audit sin advisories, unit
18/18, WP 6/6, re-run `qa-article-pdf-composition.sh` completo (KEEP,
default OFF, guard de autor intactos). API del builder sin cambios;
enforcement/persistencia no tocados; sin bump de versión; sin deploy.
Hallazgo Dompdf documentado: floats dentro de `position:fixed` se filtran
al flujo y pueden provocar bucle de paginación; el pie usa técnica segura.

**Actualización 2026-07-31:** existe runtime WordPress local vía Docker
(ADR 0014, `docker-compose.yml`). Ejecutado y registrado en la matriz como
`Pass (local)`: `php -l` (59 archivos, 0 errores), activación de
plugin/theme, permalinks, migración completa
(`content validate|plan|import --apply|verify`, 12/12 OK), idempotencia del
re-plan, guard de producción del importador, ciclo completo de fixtures
(teardown/seed/verify, 39 objetos), CF7 renderizando en `/contacto/`,
WP Statistics activo con assets locales, 15 URLs clave en 200, cero cookies
y cero recursos externos en front-end. Permanece `Unverified`: protocolo
completo de paridad visual (nivel 4), meta boxes/REST/limpieza de
relaciones, y todo lo dependiente del hosting real (FTPS, cabeceras,
cPanel `cenfiss2`) — ver `docs/fase3-validation-matrix.md`.

**Actualización 2026-08-18:** smoke sobre WordPress 7.0.4 en Docker
(`Pass (local)` en la matriz): core 7.0.4, PHP 8.2.33, MariaDB 11.8.8,
theme y plugin activos, portada/archivos issue-article/institucionales/
búsqueda/404/media/login OK. Excepción conocida hasta plugin 0.2.1:
single CPT `author` 404 (colisión de query var; corregido en código local
2026-08-19, **no desplegado** — ver Failures).

**Actualización 2026-08-19:** primer deploy FTPS a producción **Success**
(run #1, ~27 s). Transferencia OK; activación en wp-admin (el workflow no
activa). PHP efectivo del hosting: **8.0.30** (wp-admin); MultiPHP lista
Inherited 8.2 — discrepancia abierta. QA de paridad visual, cookies, CF7,
WP Statistics, caché y cabeceras en el hosting sigue `Unverified`. No se
importaron fixtures. Upload success ≠ sitio verificado.

**Actualización 2026-09-17:** CF7 **6.1.7** activo en producción
(issue [#62](https://github.com/refo44/demo-revistalogos/issues/62)
cerrado). `/contacto/` renderiza formulario id 202 (Nombre, Email,
Asunto, Mensaje, honeypot `les_website_url`, enlace a privacidad); sin
fallback `mailto:`; GET anónimo sin `Set-Cookie`. El propietario
confirma el envío a `revista.cenfiss@gmail.com`. WP Statistics sigue
pendiente.

**Actualización recovery 2026-08-19 (working tree):** QA
`tools/qa-content-recovery-admin.sh` en Docker aislado WordPress 7.0.4:
administrador 200, suscriptor 403, anónimo→login, POST sin nonce 403;
Validate/Plan sin escritura (hash relevante idéntico); missing,
migration-owned, colisión manual y ambigua; guards de backup/confirmación/
plan; force no expuesto; error runtime de media detiene Pages/settings;
import 12 Pages + 3 media + 3 menús/settings;
marcadores `_les_source_*`, cero `_les_fixture`; cero cambios en
issue/article/author/users; Verify 15/15; re-plan 12 skip; 12 rutas 200.
Volúmenes QA efímeros retirados al terminar. Producción no consultada ni
modificada.

**Actualización Volume 1 bootstrap 2026-08-19 (working tree):** QA
`tools/qa-editorial-bootstrap.sh` en Docker aislado
`revistalogos-bootstrap-qa` (puerto 8082, WordPress 7.0.4): plugin carga
sin `Content_Recovery_Admin`; `content validate/import/verify` OK; plan
sin escritura; bootstrap 1 issue + 7 articles; Rafael reutilizado y sin
marcadores; HTTP 200 institucionales + archivos + singles; adopción no
pisada; teardown no borra adoptado/Rafael/Pages. Volúmenes QA efímeros
retirados al terminar. Producción no consultada ni modificada.

## Validation evidence

Ver `docs/fase3-validation-matrix.md`. Baseline de paridad CSS/JS del estático
(SHA-256, tomado en `5fedf8a`, 2026-07-31):

```text
0b3c6452f805be5925b11895cc79d03f17159a4bcced6d7d189f9f58abdd65ce  assets/css/base.css
6737e0335487bae090c86263257304e7669590fadbc3c203b1e9029d0a871125  assets/css/components.css
01bf4101d184bf8d15b980600c3c92703c0c626dbf99280270a1f6fdd7a0e4a8  assets/css/layout.css
d20aefbafb03b4c8bd36f82d4bfe583f65ffbcde4c4555d0c24666308f8d89ab  assets/css/main.css
30fe2260367a0585940c4bcf5da0abc98c78aa4144925e5f346108023ed29252  assets/css/tokens.css
fdffc0ebfebda05b806996f2a50186106406142c5c0c3fffd670466bd5996907  assets/css/utilities.css
52e5adb59a72a9a3f84f3149f5879910e33b1280dbb12b8d75a3ee5d8cf2d884  assets/css/pages/archive.css
7f0d80a7caf91d5e1e9be0501b4abd915cddd35a8cf9cc20253f79031afc32a0  assets/css/pages/article.css
48c58fab6ea848edc07cdc2227ff4f678199d56e378a2896a005ed9b6cfb70fd  assets/css/pages/home.css
7ae2ab58e6acdb14d27911e32b198f9b366a978aeef64bec09628baee3f3b807  assets/css/pages/issue.css
d75e7fbd757c5402c2d4a94e6836883819579ca1245daa142c0b235555e69b93  assets/css/pages/static-pages.css
2bd3e97fa31242fbc70536d1c602c8ff31f3a780f23957f72a7c5b5b118f7f79  assets/js/main.js
```

## Failures and root causes

- **Single CPT `author` (`/revista/autores/{slug}/`) HTTP 404** (2026-08-18,
  WP 7.0.4; **corregido en código local 2026-08-19, no desplegado**): el CPT
  se registra como `author` y la query var por defecto chocaba con la nativa
  de WordPress (`index.php?author={slug}` se interpreta como usuario). El
  archivo `/revista/autores/` y REST `wp/v2/author/{id}` sí resolvían.
  Arreglo: `query_var=journal_author` en `Content_Types`; flush en
  `Plugin::maybe_upgrade` al pasar a plugin `0.2.1`. Tras desplegar hay que
  dejar que corra el upgrade (primera petición o wp-admin) o guardar
  Enlaces permanentes. **No desplegado en esta tarea.**
- **`placeholder-banner.jpg` no era un JPEG** (corregido 2026-08-18): el
  archivo era un data URI de SVG con extensión `.jpg`; Apache lo servía
  como `image/jpeg` y el navegador mostraba imagen rota en `issue-card`
  cuando el número no tiene thumbnail (fixture stub B). Sustituido por un
  JPEG real 400×300.
- **`PHP Warning: Constant WP_DEBUG already defined`:** la imagen oficial
  define `WP_DEBUG` en `wp-config.php` y `WORDPRESS_CONFIG_EXTRA` lo
  redefine. Preexistente del compose; no introducido por el tag 7.0.4.

## Decisions and assumptions

- **Herramientas (2026-07-31):** PHP, WP-CLI, Composer y actionlint **no** están
  instalados en la máquina de desarrollo; Node 20.17 y npm 10.8 sí. No se
  instala toolchain global sin autorización. **Superado el mismo día** por el
  entorno Docker local (ADR 0014): `docker-compose.yml` provee WordPress
  **7.0.4** (`wordpress:7.0.4-php8.2-apache`) + PHP 8.2 + MariaDB 11 +
  WP-CLI sin toolchain global. El core vive en `wp_data`; un cambio de tag
  exige `wp core update --version=…` + `wp core update-db` (no
  `docker compose down -v`). La QA de runtime no dependiente del hosting
  se ejecuta localmente. El sitio público es ya WordPress en
  `logo-et-spes.cenfiss.net` (ADR 0016, corte 2026-08-19); Docker sigue
  siendo el entorno de desarrollo. PHP de producción observado: 8.0.30.
- El generador de payload de migración se implementa en **Node** (herramienta
  del repo, sin dependencias nuevas), porque es la única runtime disponible y el
  payload es un artefacto local versionado; el importador es PHP/WP-CLI dentro
  de `revistalogos-core` y no depende de rutas del repositorio.
- `docs/12-theme-file-structure` §8 sitúa los CPT en `inc/` del theme; ADR 0005
  §3 lo ajusta explícitamente: se sigue ADR 0005 (CPTs en el plugin).
- `docs/11` fija la ruta preferida `/buscar/?q=` (`page-buscar.php`);
  `docs/17` §2.2 mapea `search.html → search.php`. Se sigue `docs/11`,
  manteniendo `search.php` como delegado fino para `/?s=` sin crear
  variantes indexables en competencia.

## Documentation discrepancies

Registradas para corrección en commit de documentación separado (WU12):

1. **GitHub Pages tras la reorg (material):** el espejo beta de GitHub Pages
   publica hoy desde la **raíz** de `main` (Pages «deploy from branch»;
   `_config.yml` con `baseurl: /demo-revistalogos`). Al mover el estático a
   `static/`, Pages dejará de servir el sitio (la raíz ya no tendrá HTML).
   Resolución aplicada: se añade un workflow de Pages (`.github/workflows/pages.yml`,
   push a `main`, publica `static/`) que preserva el comportamiento automático
   deliberado (backlog 2026-07-28). **Acción del propietario pendiente:**
   cambiar en Settings → Pages la fuente de «Deploy from a branch» a
   «GitHub Actions». Hasta entonces el espejo queda roto o sirviendo la raíz.
2. **`docs/13-static-file-structure`** describe el estático en la raíz; tras la
   reorg queda obsoleto (actualización separada).
3. **`docs/15-assets-strategy`/`docs/12`** documentan subcarpetas
   `assets/img/logos/`, `placeholders/`, etc.; la estructura real es **plana**
   (`assets/img/*.svg|jpg|png`). Se preserva la estructura plana (ADR 0007 /
   reorg a `static/`); reorganizar imágenes requiere decisión explícita.
4. **`docs/03` §3** almacena `article.doi_url` como campo; ADR 0013/`docs/22`
   lo definen **computado, no almacenado**. Gana ADR 0013: en Fase 3 solo se
   registra almacenamiento inerte de `issue.issn`, `issue.doi`, `article.doi`,
   `author.orcid`; sin `doi_url`/`orcid_url` almacenados ni validación (Fase 4).
5. **`docs/03` §1/§3/§6/§8 y `docs/12` §2/§4.0** describen el CPT `submission`,
   rol Author y área privada: **aplazados** por ADR 0005 §4; no se implementan
   en Fase 3 (el texto de los docs ya lo señala vía ADR, no requiere edición).
6. **`docs/16` §1** lista `assets/img/` con nombres sin subcarpetas pero
   `docs/15` §1 con subcarpetas — misma discrepancia que (3).
7. **`content-source/` está en `.gitignore`** (línea `/content-source/`): el
   material canónico existe solo en el working tree local, no en Git. El
   generador de migración lo trata como entrada local y el payload generado
   (versionado) como artefacto reproducible con checksum de la fuente.

## Blockers

- Ninguno duro para la QA de producción clásica. FSE (ADR 0015) queda
  **después** de estabilizar este corte; no bloqueó la instalación.
- Acción del propietario: cambiar la fuente de GitHub Pages a «GitHub
  Actions» (ver discrepancia 1). No bloquea la QA de producción.

## Repository state

- Rama: `main`; tags publicados: `v0.1.0`, `v0.2.0` (anotadas). Versión de
  proyecto **0.2.0** (canónica en `package.json`). Plugin
  `revistalogos-core` **0.2.8** y theme `revistalogos` **0.2.1**
  en Git y **en producción** (hotfix: Gutenberg meta-box-loader no debe
  borrar el `pdf_file` generado; enforcement default OFF). Primer
  transfer 0.2.8: Actions run `32698488419` (`d9bf6d2`, 2026-08-24
  06:43 UTC); `readme.txt` live `Stable tag: 0.2.8`. Smoke Gutenberg
  del checkpoint ([issue #9](https://github.com/refo44/demo-revistalogos/issues/9))
  **pendiente**. ADR 0020: el próximo FTPS exige un **nuevo** `vX.Y.Z`;
  no despachar desde `v0.2.0` ni tras cada merge. Sin backfill. WU7 no
  iniciado.
- Despliegues: WordPress de la revista en `logo-et-spes.cenfiss.net`
  (`deploy-wordpress.yml`, `workflow_dispatch` **desde etiqueta
  `vX.Y.Z`**, ADR 0020, Environment `wordpress-production`, cuenta FTP
  `deploy_revista@…`). Merge a `main` no es un deploy. El workflow
  estático `deploy.yml` está **retirado**. GitHub Pages automático
  desde `static/` (`pages.yml`) sigue como espejo beta. Panel: cPanel
  `cenfiss2`, no Hostinger.

## Files changed

Se actualiza al cierre de cada WU. WU0: artefactos del harness (execution-state,
matriz, ledger, runbooks).

**2026-08-18 (versión 0.2.0):** `package.json` / `VERSION.md` / `CHANGELOG.md` /
`README.md`; cabeceras Version del theme y plugin; `screenshot.png`; docs 00,
12, 13, 15, 17, README de docs, matriz, inventario de terceros, `CLAUDE.md`,
este archivo. Tag Git `v0.2.0` anotada el mismo día.

**2026-08-19 (corte + runbook de producción):** snapshot
`docs/operations/produccion-wordpress.md`; runbook canónico
`docs/operations/wordpress-manual-deployment.md` (PRE/DEPLOY/POST/ROLLBACK);
ADR 0009/0015/0016/0014 (notas de implementación); README, `CLAUDE.md`,
`docs/17`, CHANGELOG, BACKLOG, matriz.

**2026-08-19 (recovery institucional, working tree):** migrador y CLI
compartidos; nueva clase admin temporal; bootstrap/version/readme del plugin;
harness `tools/qa-content-recovery-admin.sh`; CHANGELOG; matriz; snapshot de
operaciones y este estado. Sin commit, push ni deploy.

**2026-08-19 (UI temporal Volume 1 bootstrap, working tree):** plugin 0.2.4
`Bootstrap_Admin` + `tools/qa-volume1-bootstrap-admin.sh`; helpers de plan/
verify en `Fixtures`; docs de operaciones. Sin commit, push ni deploy.

**2026-08-20 (plugin 0.2.6 / theme 0.2.1, working tree):** picker de autores
con REST de núcleo; retiro de `Bootstrap_Admin`; CTA `:visited` en
`components.css`; harnesses `qa-article-editorial-ux.sh` y
`qa-volume1-bootstrap-admin.sh` (ausencia de UI). 320px / 200% zoom del CTA:
solo preflight estático de CSS (**NOT LIVE-VERIFIED**; verificación manual
tras deploy).

**2026-08-20 (ADR 0017, working tree):** arquitectura de generación automática
del PDF de artículo al publicar **aceptada**; implementación **aplazada**
hasta Testing Foundation + TDD. El código de 0.2.6 no cambia. PDF sigue
opcional y manual en producción.

**2026-08-22 (ADR 0017 WU1, working tree):**
`includes/article-pdf/class-article-pdf-publication-policy.php`;
`tests/Features/article-pdf-generation.feature`;
`tests/Unit/ArticlePdfPublicationPolicyTest.php`; bootstrap PHPUnit;
`Plugin::load_modules` require (sin hooks). Docs de estado/matriz/ADR.
Sin bump de plugin. Fuente del plugin cambia; comportamiento de
publicación sin cambio. No deploy.

**2026-08-23 (ADR 0017 WU2, working tree):**
`includes/article-pdf/class-article-pdf-wordpress-adapter.php`;
`Plugin::load_modules` require (sin hooks);
`tools/qa-article-pdf-adapter.sh`. Keep / generate-required de solo
lectura. Publicar sin PDF sigue permitido. Sin renderer, sin adjuntos
nuevos de ADR 0017, sin bump. No commit, push ni deploy.

**2026-08-20 (infra, working tree):** baseline local Docker alineada a
WordPress **7.1** (`wordpress:7.1.0-php8.2-apache`); PHP 8.2.33 sin cambio.
QA aislada + permalinks: PASS. Workflows: `actions/checkout@v5`,
`FTP-Deploy-Action@v4.4.0`, Pages `upload-pages-artifact@v5` /
`deploy-pages@v5`. Sin deploy, sin commit. Testing Foundation: ver párrafo
siguiente.

**2026-08-20 (Testing Foundation, working tree):** ADR 0018 + `docs/23`;
PHPUnit 9.6 (Composer `require-dev` en la raíz); `composer test:unit` /
`./tools/run-phpunit.sh`; 2 unit tests de `revistalogos_split_name`; CI
`.github/workflows/test.yml` (sin secretos, sin deploy). Harnesses
`tools/qa-*.sh` conservados. ADR 0017 **no** implementado. Commit y push:
`9fc88b1`.

**2026-08-21 (PHP syntax gate + Composer audit):** `tools/php-lint.sh` +
`composer lint:php` (`php -l` nativo, PHP 8.2). `composer audit --locked`
/ `composer audit:deps` en el gate rápido y en CI (lint → audit → units).
Solo lockfile Composer de raíz; no garantizado offline. 0 advisories. Sin
PHPStan/Psalm/PHPCS ni escáner extra. ADR 0017 **no** implementado. Sin
deploy. Commit y push: `85b843b`.

**2026-08-21 (CI lockfile vs platform, working tree):** `composer install`
fallaba (exit 2) porque `doctrine/instantiator` 2.1.0 exige `php ^8.4` y
`config.platform.php` es 8.2.0. Lock generado con `--ignore-platform-reqs`
vía `composer:2` (PHP 8.5). Reparación: instantiator **2.0.0** (`php ^8.1`);
PHPUnit 9.6.36 sin cambio; wrapper local sin `--ignore-platform-reqs`. ADR
0017 **no** implementado. Commit: `f057412`.

**2026-08-21 (Dependabot + cache@v5, working tree):**
`.github/dependabot.yml` (Composer + GitHub Actions, semanal, límite 5,
sin auto-merge). `actions/cache@v5` en `test.yml`. Deploy FTPS sigue
`workflow_dispatch`. Alerts/Security Updates: verificar en GitHub UI. ADR
0017 **no** implementado. Sin commit, push ni deploy.

**2026-08-21 (PHP 8.3 local + CI, working tree):** runtime canónico
Docker `wordpress:7.1.0-php8.3-apache` + `wordpress:cli-php8.3`; CI
`php-version: "8.3"`. `config.platform.php` permanece **8.2.0**.
`Requires PHP: 7.4` sin cambio. Producción **sigue 8.0.30**. Volúmenes
primarios conservados (recreate del contenedor wordpress, sin
`down -v`). QA: lint 61, PHPUnit 2/2, harnesses permalinks / bootstrap /
editorial-ux / bootstrap-admin PASS. ADR 0017 **no** implementado. Sin
commit, push, deploy ni cambio de cPanel.

**2026-08-22 (PHP 8.3 producción, working tree):** el propietario migró
a mano `logo-et-spes.cenfiss.net` a PHP **8.3** (WP **7.1**) con
CloudLinux PHP Selector, Site Isolation y PHP per-domain. Solo ese
dominio. `cenfiss.net` y `test.cenfiss.net` intactos. MultiPHP Manager
no se usó. Validación **manual** en frontend, wp-admin, Gutenberg,
picker, Media Library, PDF y Site Health «Bueno». Esta unidad
**solo documenta**; no toca cPanel ni despliega. `config.platform.php`
**8.2.0**. `Requires PHP: 7.4`. Sin commit/push en esa unidad.

**2026-08-22 (ADR 0017 work unit 1, working tree):** política de
dominio pura keep / generate / block en
`includes/article-pdf/class-article-pdf-publication-policy.php`.
Gherkin `tests/Features/article-pdf-generation.feature`. PHPUnit 6/6.
Sin librería PDF, sin hooks WordPress, sin cambio de publicación en
runtime. Plugin **0.2.6** sin bump (código de dominio cargado, no
cableado a WordPress). Commit de esta unidad en el mismo árbol.

**2026-08-23 (ADR 0017 work unit 2, working tree):** adaptador
WordPress de solo lectura; `tools/qa-article-pdf-adapter.sh` PASS;
`qa-article-editorial-ux.sh` PASS. Publicación sin PDF sigue
permitida. Plugin **0.2.6** sin bump. Sin commit, push ni deploy.

**2026-08-23 (ADR 0017 work unit 3, working tree):** orquestación de
generación + seam de renderer (`Article_Pdf_Renderer`,
`Article_Pdf_Generation_Orchestrator`). PHPUnit 9/9.
`tools/qa-article-pdf-adapter.sh` PASS (carga de módulos). Sin
librería PDF, sin persistencia, sin hooks. Publicación sin PDF
sigue permitida. Plugin **0.2.6** sin bump. Sin commit, push ni
deploy. `qa-article-editorial-ux.sh` no re-ejecutado: no se
tocaron guards, Meta_Boxes ni REST.

**2026-08-23 (ADR 0017 work unit 4, working tree):** renderer real
Dompdf (`dompdf/dompdf` ^3.1.6) + Composer local del plugin.
PHPUnit 11/11. `tools/qa-article-pdf-renderer.sh` PASS
(PHP Apache del servicio `wordpress` + WP-CLI);
`qa-article-pdf-adapter.sh` PASS. Sin persistencia, sin hooks.
Publicación sin PDF sigue permitida. Plugin **0.2.6** sin bump.
Sin commit, push ni deploy. `qa-article-editorial-ux.sh` no
re-ejecutado: no se tocaron guards, Meta_Boxes ni REST.

**2026-08-23 (ADR 0017 work unit 5, working tree):** persistencia
Media Library (`Article_Pdf_WordPress_Persister`).
`tools/qa-article-pdf-persistence.sh` PASS (WordPress 7.1 /
PHP 8.3; bytes Dompdf → adjunto `application/pdf` → `pdf_file`
ID; artifact inválido no escribe). Publicación sin PDF sigue
permitida. Plugin **0.2.6** sin bump. Sin commit, push ni
deploy. `qa-article-editorial-ux.sh` no re-ejecutado: no se
tocaron guards, Meta_Boxes ni REST.

**2026-08-23 (ADR 0017 work unit 6A, working tree):** source HTML
(`Article_Pdf_WordPress_Source_Builder`) + composición explícita
(`Article_Pdf_WordPress_Generator`).
`tools/qa-article-pdf-composition.sh` PASS (WordPress 7.1 /
PHP 8.3). Publicación sin PDF sigue permitida; enforcement
inactiva. Enforcement futura: wp-admin, default OFF (WU6B).
Plugin **0.2.6** sin bump. Sin commit, push ni deploy.

**2026-08-23 (ADR 0017 work unit 6B, working tree):** ajuste
wp-admin `revistalogos_article_pdf_publication_enforcement`
(default OFF; ausente = OFF) +
`Article_Pdf_Publication_Enforcer` classic/REST.
`tools/qa-article-pdf-publication-enforcement.sh` PASS
(WordPress 7.1 / PHP 8.3). Toggle no muta artículos. REST
delta +1, no doble generación. Plugin **0.2.6** sin bump.
Sin commit, push ni deploy. Activación en producción:
decisión del propietario.

**2026-08-24 (plugin 0.2.8 hotfix):** Gutenberg REST publish genera
el PDF; el follow-up `meta-box-loader` ya no borra `pdf_file` (keep
one-shot, solo esa petición). Quitar PDF en un save normal sigue
limpiando de inmediato. Default OFF. Sin backfill. WU7 no iniciado.
Commit en Git `d9bf6d2`. Theme **0.2.1**. Proyecto **0.2.0**.

**2026-08-24 (plugin 0.2.8 en producción, Pass (transfer)):** el
propietario disparó `deploy-wordpress.yml`. Primer Success con 0.2.8:
[run 32698488419](https://github.com/refo44/demo-revistalogos/actions/runs/32698488419)
(`d9bf6d2`, 06:43 UTC). Re-runs Success
[32785940259](https://github.com/refo44/demo-revistalogos/actions/runs/32785940259)
(22:42 UTC, `b5d5bd3`) y
[32799914335](https://github.com/refo44/demo-revistalogos/actions/runs/32799914335)
(2026-08-25 02:03 UTC, `58e7566`). Evidencia live: `readme.txt` del
plugin en `logo-et-spes.cenfiss.net` responde 200, `Stable tag: 0.2.8`,
`Last-Modified: Mon, 24 Aug 2026 06:44:05 GMT`. Theme `style.css`
`Version: 0.2.1`. CTA PDF de un artículo bootstrap ya publicado
sigue visible (PDF del 2026-08-20; **no** es evidencia de generación
Gutenberg). Smoke wp-admin del checkpoint **no** hecho como Pass de
matriz. [Issue #9](https://github.com/refo44/demo-revistalogos/issues/9)
**cerrado** 2026-08-25 por el propietario: el checkpoint queda en el
transfer registrado. Default OFF no se activó por el deploy. Sin
backfill.

**2026-08-24 (ADR 0019, ruleset GitHub):** `main` protegida con
ruleset `Protect main (trunk-based)` (`21337399`), activo, sin
bypass. Exige PR + check Tests; 0 approvals; sin force-push ni
borrado. Documentación en working tree de `chore/protect-main-ruleset`
(sin commit hasta el propietario). No relitiga ADR 0009.
`delete_branch_on_merge` **activado** el mismo día (ajuste de repo,
no ruleset); cinco ramas remotas ya mergeadas eliminadas.

**2026-08-24 (ADR 0020):** FTPS de producción solo desde etiqueta
anotada `vMAJOR.MINOR.PATCH`. Merge a `main` no es un deploy. Gate en
`deploy-wordpress.yml` + `tools/require-production-release-tag.sh`.
No disparo al pushear el tag. Plugin 0.2.8 live es excepción histórica
(sin tag de proyecto de ese transfer). Próximo envío: release nuevo.

**2026-09-11 (estadísticas del número):** Vol. 1 Nº 1 no usa
secciones por decisión editorial; la tarjeta se omite si el conteo
es 0. Visitas (WP Statistics, solo la ficha) y Descargas (PDF del
número: Ver y Descargar) se muestran solo si el valor es > 0.
Plugin **0.2.17**, theme **0.2.9**. Suites:
`IssueSectionStatsTest`, `IssuePageViewsTest`, `IssuePdfDownloadsTest`.

**2026-09-10 (ADR 0020, ref de rama):** el gate también rechaza
`workflow_dispatch` desde `main` cuando HEAD está etiquetado. El ref
tiene que ser `refs/tags/vX.Y.Z`. Harness
`tools/qa-require-production-release-tag.sh`. GitHub no oculta ramas
en el desplegable; el job aborta antes del FTPS. El Environment
`wordpress-production` quedó restringido a tags `v*.*.*` el mismo
día (`gh api`, política `59657382`; `can_admins_bypass` sigue true).

## Next exact action

La implementación **clásica** está live en producción
(`https://logo-et-spes.cenfiss.net`, WordPress 7.1, PHP **8.3**).
Recuperación institucional **ya hecha** (Pages reales permanentes). Carga
editorial real en proceso desde wp-admin (**no** completa). Docker local:
`http://localhost:8080` (WordPress 7.1, PHP **8.3**).

Renombrado a **LOGOS ET SPES** ([ADR 0023](adr/0023-nombre-de-la-revista-logos-et-spes.md),
2026-11-08): hecho en código (theme **0.2.14**, plugin **0.2.26**) y live
desde `v0.3.18`. Queda fuera de Git el cierre listado en `docs/adr/BACKLOG.md`. La migración
de dominio y la reindexación son una fase posterior y aún no tienen plan.

Sello LOGOS ET SPES (2026-11-09, [#115](https://github.com/refo44/demo-revistalogos/pull/115),
theme **0.2.16**, live desde `v0.3.19`): masters de marca, cabecera, `og:image`, logo
del JSON-LD, favicon y tarjeta social muestran el sello nuevo. Las URLs del
logo, la tarjeta y el favicon llevan `?ver=` con la versión del theme.
En wp-admin (2026-11-09, fuera de Git): el Icono del sitio es el sello
(medio 209, desde `favicon-512.png`) y sustituye al favicon del theme; la
portada destacada de Vol. 1 Nº 1 pasa a `portada-revista-logos-et-spes.jpg`
(medio 208), la misma imagen con el sello nuevo en lugar del antiguo.
En código, sin publicar (theme **0.2.17**): `og:image` sin imagen destacada
pasa a la tarjeta 1200×630, porque Facebook recortaba el logo cuadrado y
perdía los textos del sello; se añaden `og:image:alt` y `twitter:image:alt`.

Cabecera (2026-11-09): solape logo/menú y desborde corregidos en código
(theme **0.2.15**) y live desde `v0.3.18`. El menú de producción (9 entradas, 982 px)
no cabe en una fila junto al logo dentro del contenedor de 1200 px, así que allí baja
a su propia fila y la cabecera pasa de 93 a 145 px. El menú desplegable cubre hasta
1024 px.

Cómo citar (2026-11-18): desborde a 320 px corregido en código (theme
**0.2.18**), sin desplegar. En producción la cuadrícula de formatos (280 px en
246) y la URL (261 px en 212) se salen del recuadro; en Docker, 12 artículos
quedan en `scrollWidth` 320 y la sección no cambia a 1280 px.

Siguiente acción priorizada — ítem 12 / [#67](https://github.com/refo44/demo-revistalogos/issues/67)
**HECHO** en `main` (`v0.3.15`, [#70](https://github.com/refo44/demo-revistalogos/pull/70)).
Plugin 0.2.20 / theme 0.2.12 entregó los campos. El puente Apply/Restore
quedó retirado en plugin **0.2.21**, release de proyecto **0.3.16**, live
desde el 2026-09-24 (`workflow_dispatch` desde `v0.3.16`, run
`36034264767`, success). Release de proyecto **0.3.17** (theme **0.2.13**,
[#105](https://github.com/refo44/demo-revistalogos/pull/105); plugin
**0.2.24**, [#104](https://github.com/refo44/demo-revistalogos/pull/104))
live desde el 2026-11-06 (`workflow_dispatch` desde `v0.3.17`, run
`42224925587`, success). Release de proyecto **0.3.18** (theme **0.2.15** y
plugin **0.2.26**, [#111](https://github.com/refo44/demo-revistalogos/pull/111) y
[#112](https://github.com/refo44/demo-revistalogos/pull/112)) live desde el
2026-11-09 (`workflow_dispatch` desde `v0.3.18`, run `42657873756`, success).
Release de proyecto **0.3.19** (theme **0.2.16**, plugin **0.2.26** sin
cambios, [#115](https://github.com/refo44/demo-revistalogos/pull/115) y
[#116](https://github.com/refo44/demo-revistalogos/pull/116)) live desde el
2026-11-09 (`workflow_dispatch` desde `v0.3.19`, run `42687458236`, success).
Release de proyecto **0.3.20** (theme **0.2.17**, plugin **0.2.26** sin
cambios, [#120](https://github.com/refo44/demo-revistalogos/pull/120) y
[#121](https://github.com/refo44/demo-revistalogos/pull/121)) live desde el
2026-11-10 (`workflow_dispatch` desde `v0.3.20`, run `42875067649`, success).
**No** despachar desde una etiqueta anterior.
Siguiente: FSE sesión 9 ([#83](https://github.com/refo44/demo-revistalogos/issues/83)),
puerta visual de las plantillas de bloques, sobre `feat/fse`, en Docker
(ver punto 6). La sesión 8 está fusionada en `feat/fse`
([#125](https://github.com/refo44/demo-revistalogos/pull/125)).
`feat/fse` lleva `main` fusionado hasta `8804383`
([#128](https://github.com/refo44/demo-revistalogos/pull/128)), con el
plugin en **0.2.27** solo en esa rama: la línea live salta ese número.
El propietario dio la firma visual de las sesiones 5 a 8 el 2026-11-19
(`Pass (local)` en `docs/fase3-validation-matrix.md`).

**Subdominio FSE (2026-11-18, [ADR 0024](adr/0024-fse-en-subdominio-propio.md)).**
La producción `logo-et-spes.cenfiss.net` no se sustituye y nunca recibe la
major FSE: no hay switch in situ. El FSE completo se despliega en
`logos-et-spes.cenfiss.net`, un WordPress aparte con su base, su cuenta FTP
y su workflow:
- Sustituye al host desechable de
  [#73](https://github.com/refo44/demo-revistalogos/issues/73)–[#75](https://github.com/refo44/demo-revistalogos/issues/75).
- [#84](https://github.com/refo44/demo-revistalogos/issues/84) pasa a ser
  su primer despliegue.
- Indexación cerrada allí.
- El 2026-11-18 el nombre aún no resuelve en DNS. El propietario lo dio de
  alta en cPanel el 2026-11-20 (#74): PHP 8.3, cuenta FTP
  `deploy_fse@…` enjaulada, WordPress vacío con Softaculous, noindex con
  `robots.txt` físico y HTTPS forzado. Comprobado desde fuera.
- Workflow listo (2026-11-19, #75): `deploy-fse-subdomain.yml`, solo
  `workflow_dispatch` desde `feat/fse`, Environment
  `wordpress-fse-subdomain` y secretos `FSE_*`. Una puerta rechaza la
  cuenta FTP de producción y cualquier ruta fuera del theme y el plugin.
  Al final, un job de solo lectura comprueba el noindex. Vive en `main`
  porque GitHub solo lista ahí los `workflow_dispatch`; luego se fusiona
  `main` en `feat/fse`. El Environment y sus secretos existen desde el
  2026-11-21. El 2026-11-22 el propietario copió la base y los `uploads/`
  de producción, con el host reescrito solo en la copia (ADR 0024 §6).
  El mismo día se hizo el primer run, #84: theme 0.3.8 y plugin 0.2.27
  desde `feat/fse` (715bc45), después de que #141 excluyera un `.gitkeep`
  vacío que cortaba el FTPS. El propietario activó el plugin a mano; el
  sitio sigue en noindex. Runbook:
  [operations/fse-subdomain-deployment.md](operations/fse-subdomain-deployment.md).

[#103](https://github.com/refo44/demo-revistalogos/issues/103) sigue: una
copia exacta de la base de producción en Docker local, comparada con la
versión live. Va después de la sesión 9 y antes de fusionar `feat/fse` en
`main` (ADR 0015, nota 2026-11-07).

La línea live sigue habilitada en producción y puede publicar minor y
patch. Nada de esto adelanta ni retrasa las sesiones.

Puntos abiertos del propietario (ADR 0024):
- el futuro del clásico: no convive sin fecha, se retira o se redirige
  pronto; falta cuál y cuándo. Hasta entonces `feat/fse` sigue aparte y
  luego se fusiona en `main` con un solo theme (nota 2026-11-19);
- dónde se edita;
- la release del subdominio y qué pasa con `main` tras fusionar `feat/fse`;
- indexación y canónicas.
Trabajo pendiente aceptado (no duplicar aquí):
`docs/adr/BACKLOG.md` § Trabajo pendiente aceptado.

1. el default OFF sigue permitiendo publicar sin PDF;
2. no dejar `revistalogos_article_pdf_publication_enforcement` ON
   en producción tras el smoke; el deploy **no** la activó;
3. **no cambiar** el PHP 8.3 de producción. Antes del primer deploy
   que suba `vendor/`, solo **verificar** que `ext-dom` y
   `ext-mbstring` estén habilitadas en ese PHP 8.3 ya configurado.
   `setup-php` del workflow es solo el runner de Actions, no el
   hosting;
4. plugin `revistalogos-core` **0.2.8** y theme `revistalogos`
   **0.2.1** ya están en el live; **no** otro `workflow_dispatch` para
   este checkpoint. El próximo FTPS es un release etiquetado nuevo
   (ADR 0020), no `v0.2.0`;
5. no re-ejecutar bootstrap ni teardown en producción;
6. Bootstrap_Admin ya no forma parte del plugin.

No importar el dataset demo de fixtures. After ordinary theme QA,
FSE remains deferred:

1. No importar el dataset demo de fixtures.
2. QA del theme clásico (portada, nav, CSS/JS, CPTs, páginas, 404) sobre
   el sitio live, **sin** dataset dummy. Registrar en
   `docs/fase3-validation-matrix.md`.
3. **No** recrear `deploy.yml`. **No** tocar `cenfiss.net` ni
   `test.cenfiss.net`.
4. Indexación: **verificar** (no asumir abierta). Abrirla es decisión
   explícita del propietario, no un efecto del deploy. El 100 % del
   contenido editorial **no** es prerequisito. Launch gate:
   `docs/operations/produccion-wordpress.md`. **No** abrirla en esta
   reanudación.
5. Luego, cuando el rollback al dummy ya no haga falta: limpiar restos HTML
   del document root; evaluar plugins Softaculous; instalar/configurar
   WP Statistics (CF7 **hecho** 2026-09-17, issue #62); vigilar
   SpeedyCache. La discrepancia PHP 8.0.30 vs
   MultiPHP Inherited 8.2 de la revista quedó **cerrada** (2026-08-22:
   PHP 8.3 vía CloudLinux PHP Selector + Site Isolation). Site Health
   residual (OPcache, módulos, tamaños de upload) es otra unidad.
6. **FSE (ADR 0015) después**, incremental, **primero en Docker**. Contrato
   de esa conversión (2026-10-19, sin cambiar la decisión): nota en ADR 0015
   y `docs/fse-implementation-prompt.md`. La plantilla no crea contenido; el
   bloque devuelve cadena vacía si falta el dominio; la cabecera conserva el
   walker; la paridad es captura contra `static/`. El trabajo sigue en
   [#12](https://github.com/refo44/demo-revistalogos/issues/12). Desde el
   2026-11-18 el destino en hosting es el subdominio propio
   `logos-et-spes.cenfiss.net`, no la producción
   ([ADR 0024](adr/0024-fse-en-subdominio-propio.md)).
   - **Sesión 2 (bootstrap) HECHA en `feat/fse`** (2026-10-28,
     [#92](https://github.com/refo44/demo-revistalogos/pull/92), squash
     `958c234`; [#76](https://github.com/refo44/demo-revistalogos/issues/76)).
     Theme **0.3.0** solo en `feat/fse`: `templates/index.html` (envoltorio
     mínimo) hace `wp_is_block_theme()` verdadero; `global-styles` deja de
     desencolarse en esa rama; `tokens.css` alía `--color-*` a
     `--wp--preset--color--*`; `inc/foreign-styles.php` retira
     `wp-block-library` y CF7. Gate en Docker: Site Editor abre, cambiar
     **primary** en Estilos llega a `--color-primary`, las vistas PHP
     siguen en 200, la cabecera conserva `nav__*`. `composer test:wp`
     82 OK. La paridad visual (escritorio y 320px) queda a revisión del
     propietario; **no** hay Pass visual. `main` y producción siguen en
     el theme clásico con el dequeue.
   - `feat/fse` alineada con `main` (merge `d8973f7`, 2026-10-28; trae
     [#91](https://github.com/refo44/demo-revistalogos/pull/91) y
     [#94](https://github.com/refo44/demo-revistalogos/pull/94)).
   - **Sesión 3 (cabecera y pie) HECHA en `feat/fse`** (2026-10-29,
     [#95](https://github.com/refo44/demo-revistalogos/pull/95), squash
     `40870df`; [#77](https://github.com/refo44/demo-revistalogos/issues/77)).
     Theme **0.3.1** solo en `feat/fse`: `parts/header.html` y
     `parts/footer.html` son cascarones de los bloques
     `revistalogos/site-header` y `revistalogos/site-footer`
     (`inc/site-blocks.php`), que renderizan `template-parts/header.php` y
     `footer.php`, la misma fuente que las vistas PHP. El nav sigue en
     `Revistalogos_Nav_Walker` (sin `core/navigation`); el pie conserva
     `footer-quick` / `footer-norms` con sus respaldos. El skip-link pasa
     a `template-parts/header.php` y se desengancha el de núcleo.
     `templates/index.html` compone cabecera, `main#main-content` y pie.
     Gate en Docker: `composer test:wp` 89 OK; `/`, `/noticias/` y
     `/2026/` con un solo skip-link; comparación contra `static/` a
     1280px, 320px y 640px (sustituto del zoom 200 %, no zoom real) sin
     diferencias en cabecera, nav, menú del toggle ni pie. El Site Editor
     no se revisó con sesión iniciada. La paridad visual queda a revisión
     del propietario; **no** hay Pass visual.
   - **Sesión 4 (bloques de dominio) HECHA en `feat/fse`** (2026-10-29,
     [#97](https://github.com/refo44/demo-revistalogos/pull/97), squash
     `d3ad387`; [#78](https://github.com/refo44/demo-revistalogos/issues/78)).
     Plugin **0.2.22** y theme **0.3.2** solo en `feat/fse`. El plugin
     registra `revistalogos/current-issue`, `issue-card`, `issue-toc`,
     `article-card`, `article-metadata`, `article-citation` y
     `author-card` (`includes/blocks/`, un archivo por familia, cada
     bloque con `block.json` y `render_callback`). El plugin resuelve los
     datos y el marcado sale de `template-parts/` del theme, la misma
     fuente que las vistas PHP. Sin datos, con otro tipo de post o sin la
     parte en el theme, el bloque devuelve cadena vacía. Solo hay script
     de editor; nada se encola en el front. El theme extrae
     `template-parts/current-issue.php` y `citation-section.php` (Cómo
     Citar sin cambios). Migas y paginación quedan fuera hasta que una
     plantilla las pida. Gate en Docker: `composer test:unit` 65 OK,
     `composer test:wp` 102 OK (13 nuevos en `DomainBlocksTest`);
     portada y artículo clásicos en `localhost:8080` sin cambios ni
     avisos PHP. Ninguna plantilla usa aún los bloques; el Site Editor
     no se revisó con sesión iniciada.
   - **Sesión 5 (portada y páginas institucionales) HECHA en `feat/fse`**
     (2026-11-02,
     [#100](https://github.com/refo44/demo-revistalogos/pull/100);
     [#79](https://github.com/refo44/demo-revistalogos/issues/79)).
     Theme **0.3.3** y plugin **0.2.23** solo en `feat/fse`. Plantillas
     `templates/front-page.html`, `page.html`, una HTML por cada
     `page-{slug}.php` institucional y `privacy-policy.html`. Bloques de
     theme `front-hero`, `front-sidebar`, `page-header`, `page-aside` y
     `contact-form`; el plugin añade `recent-articles`. Cada bloque
     imprime la misma parte de `template-parts/` que la vista PHP. Sin
     post, o con un aside desconocido, el bloque devuelve cadena vacía.
     Ningún PHP se borra. `/buscar/` sigue en PHP (sesión 6). El
     skip-link añade `tabindex="-1"` al destino cuando falta
     (`3cfe02c`). Gate en Docker: `composer test:unit` 65 OK,
     `composer test:wp` 121 OK; `/`, las institucionales, `/contacto/`,
     `/privacidad/` y `/donaciones/` responden 200 por la plantilla de
     bloques; `/buscar/` y `/noticias/` siguen en PHP. Capturas contra
     `static/` (índice, acerca, contacto; escritorio y 320px) sin
     desborde horizontal. La paridad visual queda a revisión del
     propietario; **no** hay Pass visual.
   - **Sesión 6 (archivos, búsqueda, noticias y 404) HECHA en `feat/fse`**
     (2026-11-04,
     [#106](https://github.com/refo44/demo-revistalogos/pull/106);
     [#80](https://github.com/refo44/demo-revistalogos/issues/80)).
     Theme **0.3.4** y plugin **0.2.25** solo en `feat/fse` (`8c4c511`).
     Once plantillas HTML y el bloque de theme `revistalogos/view`, que
     imprime la misma parte de `template-parts/view/` que la vista PHP.
     La redirección de `?s=` pasa a `template_redirect`; el feed no se
     redirige. Los años del filtro salen de `Queries::article_years()`.
     La salida de los bloques `revistalogos/*` pasa por
     `revistalogos_shield_from_texturize()` y conserva el texto de la
     vista clásica tras `wptexturize()`. Ningún PHP se borra.
     `single-author` no entra. Gate en Docker: `composer test:unit` 65 OK,
     `composer test:wp` 150 OK. La paridad visual queda a revisión del
     propietario; **no** hay Pass visual. No llega a producción.
   - **Sesión 7 (ficha del número) HECHA en `feat/fse`**
     (2026-11-17,
     [#122](https://github.com/refo44/demo-revistalogos/pull/122);
     [#81](https://github.com/refo44/demo-revistalogos/issues/81)).
     Theme **0.3.5** y plugin **0.2.27** solo en `feat/fse` (`4fbc5fa`).
     Antes, `main` se fusiona en `feat/fse` hasta `v0.3.20`: el cambio de
     nombre a LOGOS ET SPES llega también a las cadenas que la sesión 5
     movió a `inc/template-tags.php` y a las partes de vista, y el plugin
     pasa a **0.2.27** solo en `feat/fse` (la línea live salta ese número).
     Theme **0.3.5**: `templates/single-issue.html` compone
     `revistalogos/view` con la vista `issue-single`; el cuerpo de
     `single-issue.php` pasa a `template-parts/view/issue-single.php`, que
     la vista PHP imprime dentro de su bucle y que devuelve vacío fuera de
     la ficha de un número. Ningún PHP se borra. Gate en Docker:
     `php-lint` 146 OK, `composer audit` sin avisos, `composer test:unit`
     68 OK, `composer test:wp` 168 OK. En `localhost:8080`, dos números
     responden 200 por la plantilla de bloques, sin avisos PHP del theme,
     y su `<main>` coincide línea a línea con el de la vista clásica.
     Capturas contra `static/single-issue.html` a 1280 y 320 px: mismas
     posiciones y anchos de sección, sin desborde horizontal. No llega a
     producción.
   - **Sesión 8 (ficha del artículo) HECHA en `feat/fse`**
     (2026-11-19,
     [#125](https://github.com/refo44/demo-revistalogos/pull/125);
     [#82](https://github.com/refo44/demo-revistalogos/issues/82)).
     Theme **0.3.6** solo en `feat/fse` (`3162c96`).
     `templates/single-article.html` compone `revistalogos/view` con la
     vista `article-single`; el cuerpo de `single-article.php` pasa a
     `template-parts/view/article-single.php`, que la vista PHP imprime
     dentro de su bucle y que devuelve vacío fuera de la ficha de un
     artículo. Highwire, JSON-LD y Open Graph no cambian; `citation.js`
     sigue encolado. Ningún PHP se borra. Gate en Docker: `php-lint` 148
     OK, `composer audit` sin avisos, `composer test:unit` 68 OK,
     `composer test:wp` 175 OK. En `localhost:8080`, cuatro artículos
     responden 200 por la plantilla de bloques, sin avisos PHP del theme;
     su `<main>` decodificado y sus metadatos coinciden con los de la
     vista clásica. No llega a producción.
   - **Vista previa del Site Editor** (2026-11-19,
     [#127](https://github.com/refo44/demo-revistalogos/pull/127); theme
     **0.3.7** solo en `feat/fse`, `0ad963c`): los archivos que importa
     `main.css` son estilos de editor y las páginas se abren con su
     plantilla, así que Estilos e Identidad muestran la portada con su
     diseño y los cambios de paleta se ven en vivo. Después, `main` se
     fusiona en `feat/fse` hasta `8804383`
     ([#128](https://github.com/refo44/demo-revistalogos/pull/128)): entran
     ADR 0024 y el arreglo de «Cómo citar» a 320 px (#124).
   - **Firma visual de las sesiones 5 a 8** (2026-11-19): el propietario
     revisó en Docker, contra `static/`, a escritorio y 320 px, y todo
     pasa. Queda como `Pass (local)` en
     `docs/fase3-validation-matrix.md`. La paridad completa (200 %,
     teclado, foco) sigue `Unverified` hasta la sesión 9.
   - **Sesión 9 (puerta visual) EJECUTADA en Docker** (2026-11-19,
     [#83](https://github.com/refo44/demo-revistalogos/issues/83), rama
     `feat/fse-session-9-visual-gate`, theme 0.3.7 sin cambios). Chrome
     headless por CDP: 19 pantallas de `static/` contra su URL en
     WordPress, más una taxonomía, a 1280, 768 y 320 px; teclado,
     skip-link y 200 % en la cabecera y el CTA del artículo; rol
     `managing_editor` sin `edit_theme_options`. Sin regresiones de la
     conversión: mismas clases BEM y geometría, 0 px de desborde, mismo
     orden de foco. Hallazgos anteriores al FSE, también en la línea
     clásica: la navegación no marca la página actual
     (`aria-current="page"`), los comentarios HTML del contenido de
     cuatro páginas generan párrafos vacíos y, a 200 % con el menú
     plegado, el submenú recibe foco oculto (igual en la maqueta). La
     pasada en el subdominio (`logos-et-spes.cenfiss.net`, ADR 0024)
     espera a que exista; `robots.txt` y Lectura `noindex` se comprueban
     allí.
   - **`aria-current` corregido en la sesión 9** (theme **0.3.8**, misma
     rama). El walker lo emite a partir del `current` de núcleo, y el menú
     de reserva por pantalla. El marcador `#les-current-issue` del menú
     migrado recalcula `current` al resolverse. Nunca se marca el
     disparador «Revista». Tests WP en `SiteHeaderFooterPartsTest`. Tras
     el arreglo, Docker coincide con `static/` en las 19 pantallas, y el
     `nav__link` tiene la misma geometría a 1280 px. La fila de paridad
     y la tabla de cobertura pasan a `Pass (local)`, salvo
     `single-author`, que sigue en PHP. Almacenamiento y copy ES quedan
     en una fila propia, `Unverified`. Solo en `feat/fse`: la línea
     clásica (0.2.x en `main` y producción) sigue sin `aria-current`, y
     llevarlo allí es decisión del propietario.
   - **Sesión 9 contra producción EJECUTADA** (2026-12-01, rama
     `feat/fse-session-9-production-parity`, decisión del propietario
     del 2026-11-23 (#150): comparar `logos-et-spes.cenfiss.net` con
     `logo-et-spes.cenfiss.net`, no con `static/`). 41 rutas a 1280 y
     320 px, teclado y 200 %. Mismas clases, landmarks y enlaces. Theme
     **0.3.11** corrige dos fallos que también tiene producción: el
     submenú con foco oculto a 200 % y el desborde de `/politicas/` a
     320 px. A petición del propietario, los colores vuelven a coincidir
     con producción: los `<button>` primarios en azul primario y el ítem
     actual del menú sin estilo propio (`aria-current` se mantiene).
     Abierto: Contact Form 7, WP Statistics y GoSMTP ausentes en el
     subdominio, y el rol Managing Editor sin comprobar.
     Detalle en `docs/fase3-validation-matrix.md`.
   - Siguiente: cerrar lo abierto de la sesión 9; después, #103 en el
     subdominio antes de fusionar `feat/fse` en `main`.

D12b (checks CI de seguridad/stylelint ligados al deploy) sigue pendiente
de la auditoría (ADR 0012 §6). El workflow `test.yml` (PHPUnit unitario)
es Testing Foundation (ADR 0018), no cierra D12b. SonarQube Cloud
Automatic Analysis (`.sonarcloud.properties`) tampoco cierra D12b.

Acciones del propietario pendientes (no bloquean la QA):

- Cambiar la fuente de GitHub Pages a «GitHub Actions» (Settings → Pages).
- Revisar las divergencias canon↔maqueta de normas (18/27) y politicas
  (10/18) reportadas por el generador y decidir si el cuerpo de esas
  páginas debe regenerarse desde el canon literal (como `etica`).

## Resume procedure

```bash
git status --short && git branch --show-current && git log -5 --oneline
```

1. Leer `CLAUDE.md`, este archivo y los `docs/` / ADR de la WU activa.
   No tratar `.cursor/` como fuente versionada (está gitignored).
2. Comparar rama con Git. `last_verified_commit` / `last_checkpoint_commit`
   son el último checkpoint **verificado**, no tienen que igualar HEAD si
   HEAD es solo docs. No inventar un hash; actualizarlos tras QA o tras un
   commit de harness, no por el working tree sucio.
3. Inspeccionar cambios sin commitear; no descartar nada ajeno.
4. Releer las fuentes vinculantes de la WU activa.
5. Re-ejecutar la última QA aplicable (`docs/fase3-validation-matrix.md`).
6. Continuar desde «Next exact action».
