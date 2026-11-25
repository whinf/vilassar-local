# Vilassar de Dalt Avui

Web local de Vilassar de Dalt (Maresme), en catalán, castellano e inglés, hermana de [Cerdanyola Avui](https://cerdanyola.horaverda.es), [Sant Cugat Avui](https://santcugat.horaverda.es) y [Sant Esteve Avui](https://santesteve.horaverda.es) (mismo código, copiado de Sant Esteve y adaptado a las fuentes de Vilassar de Dalt). Reúne:
- la previsión del tiempo;
- las horas más baratas de la luz;
- los avisos de tren: Rodalies R1 (estación de Vilassar de Mar; en Vilassar de Dalt no hay tren), con enlace a la página de transporte público del Ajuntament;
- la agenda (Agenda cultural de Catalunya; la del Ajuntament solo se enlaza), con las fiestas y conciertos marcados con el icono de fiesta y los actos infantiles con el suyo;
- los plazos de ayudas, oposiciones y licitaciones que cierran en 14 días;
- redes («Xarxes»): los vídeos más vistos del último año de canales locales de YouTube y un directorio de perfiles (`curated/social.json`; añadir un perfil = una línea, y con `youtube_id` sus vídeos entran solos);
- recomendaciones de la semana: lugares y experiencias elegidos a mano (`curated/picks.json`), que rotan cada semana. De momento solo hay experiencias (`"kind": "experience"`); al añadir seis o más fichas `"kind": "food"` aparece «Dónde comer»;
- «Participa»: guía neutral de participación política del municipio al planeta (Ajuntament, Consell Comarcal, Diputació, Generalitat, Estado, UE, ONU): quién decide qué, cómo se elige y cómo influir, con enlaces oficiales (`curated/politics.json`, escrito a mano; `--check` avisa si `checked` tiene más de un año);
- una página «Ahorra»: horas baratas de la luz, gasolinera más barata, actos gratuitos y ayudas para particulares;
- una guía de ocio: plan para hoy según el tiempo, próximas fiestas, rutas, fuentes, miradores, patrimonio, restaurantes, bares y pubs;
- las ayudas, becas y subvenciones que se pueden pedir ahora (Ajuntament, Consell Comarcal del Maresme, Diputació, Generalitat y Estado), con su plazo;
- empleo: ofertas de Feina Activa (SOC) en Vilassar de Dalt y municipios vecinos, y oposiciones y bolsas públicas del CIDO;
- los precios de hoy de las gasolineras de Vilassar de Dalt y alrededores;
- inversiones y empresas: grandes contratos públicos (1 M€ o más), licitaciones abiertas, contratos anunciados y altas, traslados y cambios de capital de empresas de Vilassar de Dalt según el BORME, con un canal Atom por idioma. Es información, no consejo de inversión;
- la calidad del aire (Vilassar de Dalt no tiene estación: Mataró y Badalona);
- un directorio de equipamientos públicos y puntos de recarga;
- una página de emergencias con los teléfonos útiles;
- las farmacias de Vilassar de Dalt (directorio) y el enlace al buscador oficial de farmacias de guardia;
- buscador y filtros en las listas largas (empleo, ayudas y agenda), sin servidor: `static/filter.js`;
- `agenda.ics`, la agenda como calendario para suscribirse desde el móvil.

Se actualiza sola cuatro veces al día con GitHub Actions y se publica en GitHub Pages. Funciona sin dependencias y sin cookies.

## Lo que cambia respecto a Cerdanyola

| | Cerdanyola | Vilassar de Dalt |
|---|---|---|
| Agenda municipal | HTML de `cerdanyola.cat/agenda` | No se lee: `vilassardedalt.cat` no publica RSS ni iCal (en nov. 2026 el enlace RSS estaba comentado en el HTML). Solo Agenda cultural de Catalunya (unos 140 actos registrados) + enlace a la agenda del Ajuntament |
| Avisos municipales | RSS de noticias filtrado por palabras clave | No hay (mismo motivo) |
| Trenes | Renfe R4, R7, R8 | Renfe R1 (Vilassar de Mar, a 3 km); sin FGC |
| Comarca | Vallès Occidental, AMB | Maresme, sin AMB |
| Farmacias de guardia | Calendario mensual en PDF del Ajuntament | No hay calendario abierto: directorio de OpenStreetMap + enlace a Farmaguia (Col·legi de Farmacèutics de Barcelona) |
| Agenda UAB y entidades | Sí | No (`TRIBE_FEEDS` vacío; añadir una entidad = una línea) |
| Tablón vecinal | En marcha | Apagado hasta que tenga su worker: la sección solo sale si `board_api_url` está en `config.json` |

## Fuentes

| Dato | Fuente | Licencia |
|---|---|---|
| Tiempo | MET Norway `locationforecast` | CC BY 4.0 |
| Agenda | Generalitat (`rhpv-yr4f`) | Llicència oberta Catalunya. Si no hay actos futuros, la página remite a la agenda del Ajuntament |
| Equipamientos, recarga, aire | Generalitat (`8gmd-gz7i`, `tb2m-m33b`, `tasf-thgu`) | Llicència oberta Catalunya. En nov. 2026 no había ningún punto de recarga registrado en Vilassar de Dalt |
| Avisos de trenes | Renfe GTFS-RT `alerts.json` | CC BY 4.0 |
| Farmacias | OpenStreetMap vía Overpass (misma consulta que la guía de ocio) | ODbL. Sin guardias: se enlaza `farmaguia.net` |
| Luz | web hermana Hora Verda (`light_api_url` en `config.json`) | Red Eléctrica, uso informativo |
| Empleo | CIDO de la Diputació (`api.diba.cat`) y XML de Feina Activa (SOC) | CC BY 4.0 y Llicència oberta Catalunya |
| Carburantes | API del Ministerio para la Transición Ecológica (`FiltroMunicipio`) | Reutilización libre citando fuente y fecha |
| Redes | Feed Atom público de cada canal de YouTube + `curated/social.json` (comprobadas a mano) | Solo título, fecha, visitas y enlace; miniaturas servidas por YouTube. Instagram y TikTok: solo se enlazan perfiles |
| Recomendaciones | `curated/picks.json`, escrito a mano | Propio; `--check` avisa si una ficha lleva más de un año sin revisar (`checked`) |
| Participa | `curated/politics.json`, escrito a mano a partir de las leyes y webs oficiales enlazadas | Propio; sin datos de personas ni de partidos concretos; revisión anual (`checked`) |
| Guía de ocio | OpenStreetMap vía Overpass API (una consulta al día) | ODbL: `data/leisure.json`, `data/pharmacy.json`, `tests/fixtures/osm*.json` y `geo/vilassar.json` (término municipal, relación 343445) son © colaboradores de OpenStreetMap, bajo ODbL |
| Más locales nocturnos | Overture Maps, PMTiles de lugares de la última versión, leído por rangos HTTP | CDLA Permissive 2.0; se descartan los registros con otras licencias. `_NIGHT_SKIP` en `sources.py` excluye por nombre los clubs de alterne |
| Ayudas | Base de Datos Nacional de Subvenciones (`infosubvenciones.es/bdnstrans/api`) | Reutilización libre (Ministerio de Hacienda) |
| Inversiones y licitaciones | Plataforma de serveis de contractació pública (`ybgg-dgi6`): Ajuntament (INE 08214), Vilassar de Dalt Aigües (ViDA) y el Consorci del teatre La Massa | Llicència oberta Catalunya. Los nombres de adjudicatarios particulares no se publican. No incluye la plataforma del Estado |
| Empresas | BORME sección A de Barcelona (API de datos abiertos del BOE + página HTML del día) | Reutilización libre citando la fuente. Solo nombre, acto, capital y actividad. La primera vez lee un año entero en varias ejecuciones (40 días por pasada) |

## Comandos locales (Python 3.12 o superior)

```bash
python -m unittest discover tests
```

```bash
python src/build.py
```

```bash
python src/build.py --offline
```

```bash
python -m http.server 8005 -d _site
```

`data/*.json` guarda la última versión buena de cada fuente. Si una fuente cae, la web sigue mostrando lo último que tenía, y el workflow solo falla (y te avisa por email) si lleva 3 días sin responder.

## Publicación

1. Repositorio público en GitHub (`vilassar-local`), Settings → Pages → Source: «GitHub Actions».
2. DNS: `CNAME vilassar → <usuario>.github.io`; en Settings → Pages, dominio personalizado `vilassar.horaverda.es` y «Enforce HTTPS».
3. Contador de visitas: lo sirve el worker del tablón de Cerdanyola (`visits_url` en `config.json`, `site=vd`); hay que volver a desplegarlo para que acepte `vd`.
4. Tablón vecinal (opcional): seguir `worker/README.md` con un worker propio (`vilassar-board`; `database_id` de `worker/wrangler.toml` pendiente) y poner su URL en `board_api_url` y la clave pública de Turnstile en `turnstile_site_key`.

## Diseño
- El marco común (`static/base.css`, `static/ui.js`, `static/fonts/`, `src/icons.py`, `src/tz.py`) se sincroniza desde `llum-hores` con `python ..\tools\sync_base.py`; no se edita aquí. Las reglas propias están en `static/site.css`; el generador sirve un solo `static/style.css`.
- Iconos meteorológicos: `static/wx/*.svg`, de [MET Norway weathericons](https://github.com/metno/weathericons) (MIT). Resto de iconos: Lucide (ISC) vía `src/icons.py`.
- PNG (iconos PWA, `apple-touch-icon`, `og.png`): `py tools/make_assets.py` (Pillow, solo en local).
- App instalable (PWA): `static/app.js`, `static/sw.js` (servido en `/sw.js`) y un manifest por idioma, igual que en Cerdanyola.
