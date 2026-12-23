<p align="center">
  <img src="docs/banner.svg" alt="DevJobs Remote — vacantes remotas para developers, foco Latam y Argentina" width="100%">
</p>

<h1 align="center">DevJobs Remote</h1>

<p align="center">
  Monitor de vacantes remotas para developers, con foco en <strong>Latam y Argentina</strong>.<br>
  Pipeline completo en GitHub Actions: sin servidores, sin base de datos y sin claves de API.
</p>

<p align="center">
  <a href="https://leandrocarlino.github.io/dev-remote-jobs-monitor/"><b>Dashboard</b></a> ·
  <a href="https://raw.githubusercontent.com/LeandroCarlino/dev-remote-jobs-monitor/main/data/jobs.json"><b>API JSON</b></a> ·
  <a href="https://leandrocarlino.github.io/dev-remote-jobs-monitor/feed.xml"><b>RSS</b></a> ·
  <a href="https://github.com/LeandroCarlino/dev-remote-jobs-monitor/issues"><b>Issues</b></a>
</p>

<p align="center">
  <a href="https://github.com/LeandroCarlino/dev-remote-jobs-monitor/actions/workflows/update-jobs.yml"><img alt="Update" src="https://github.com/LeandroCarlino/dev-remote-jobs-monitor/actions/workflows/update-jobs.yml/badge.svg"></a>
  <a href="https://github.com/LeandroCarlino/dev-remote-jobs-monitor/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/LeandroCarlino/dev-remote-jobs-monitor/actions/workflows/ci.yml/badge.svg"></a>
  <a href="https://github.com/LeandroCarlino/dev-remote-jobs-monitor/actions/workflows/deploy-pages.yml"><img alt="Deploy" src="https://github.com/LeandroCarlino/dev-remote-jobs-monitor/actions/workflows/deploy-pages.yml/badge.svg"></a>
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <img alt="Sin dependencias" src="https://img.shields.io/badge/dependencias-0-emerald.svg">
  <img alt="Python 3.12+" src="https://img.shields.io/badge/python-3.12%2B-3776ab.svg">
</p>

---

## El problema

Las búsquedas remotas globales están llenas de ofertas que no son de desarrollo y de puestos que no admiten Latam. Los tableros locales, en cambio, casi nunca tienen API. Este repo junta **siete fuentes abiertas**, filtra lo que no es un rol técnico, deduce la región y el seniority, y publica todo como **JSON y RSS** que cualquiera puede consumir sin registrarse.

## Qué incluye

| Producto | Datos | Ingeniería |
|:--|:--|:--|
| Dashboard con búsqueda, filtros combinables, orden, favoritos y carga por demanda | 7 fuentes abiertas, deduplicadas y normalizadas | 81 tests offline, cero dependencias |
| Fechas en formato argentino y badge `Nuevo` | API JSON + feed RSS públicos | CI en Python 3.12 y 3.13 |
| Filtro **Latam/AR**, nivel de seniority y badges | Vocabulario controlado de ~75 tecnologías | Guard que impide publicar datos rotos |

## Fuentes

| Fuente | Cobertura | Acceso | Qué aporta |
|:--|:--|:--|:--|
| [RemoteOK](https://remoteok.com) | Global | API JSON | Volumen y salarios en USD |
| [WeWorkRemotely](https://weworkremotely.com) | Global | RSS (Programming / DevOps) | Ofertas de empresas grandes |
| [Remotive](https://remotive.com) | Global | API JSON | Categoría software-dev |
| [Get on Board](https://www.getonbrd.com) | **Latam** | API v0 pública | Chile, Argentina, Colombia, Perú, México y remoto regional |
| [Jobicy](https://jobicy.com) | Global con `geo=latam` | API JSON | Empresas que contratan en Argentina y Latam |
| [Himalayas](https://himalayas.app) | Global | API JSON (cursor) | Sueldos anuales y seniority declarado por el aviso |
| [Working Nomads](https://www.workingnomads.com) | Global | API JSON | Categoría Development, útil para Europa/Latam |

> [!NOTE]
> Todas las vacantes enlazan a la publicación original y cada fuente se acredita acá y en el sitio, como piden sus términos de API. No se scrapea ningún portal que bloquee el acceso automatizado.

<!-- STATS_START -->
### Tecnologías con más demanda hoy

![Security](https://img.shields.io/badge/Security-48%20vacantes-indigo) ![React](https://img.shields.io/badge/React-30%20vacantes-indigo) ![DevOps](https://img.shields.io/badge/DevOps-22%20vacantes-indigo) ![AI](https://img.shields.io/badge/AI-21%20vacantes-indigo) ![Node](https://img.shields.io/badge/Node-18%20vacantes-indigo) ![Python](https://img.shields.io/badge/Python-17%20vacantes-indigo) ![Java](https://img.shields.io/badge/Java-17%20vacantes-indigo) ![AWS](https://img.shields.io/badge/AWS-15%20vacantes-indigo)

<sub>436 ofertas activas · 7 fuentes · 24% con salario publicado · actualizado cada 6 h</sub>
<!-- STATS_END -->

## Últimas vacantes

<!-- JOBS_START -->
*Última actualización automática: **2026-12-23 22:45 UTC** · Ofertas activas: **436***

| Puesto | Empresa | Categoría | Tags | Ubicación | Fecha |
|:-------|:--------|:----------|:-----|:----------|:------|
| **[Yield Engineer](https://himalayas.app/companies/dataannotation/jobs/yield-engineer?utm_source=api)** | DataAnnotation | `General` | - | Australia, Canada, Ireland, New Zealand, United Kingdom, United States | 23/12/2026 |
| **[Vice President - Engineering](https://himalayas.app/companies/r3-lithium-inc/jobs/vice-president-engineering?utm_source=api)** | R3 Lithium Inc. | `General` | - | United States | 23/12/2026 |
| **[UX Architect](https://himalayas.app/companies/cico-it-solution/jobs/ux-architect?utm_source=api)** | CICO IT SOLUTION | `Frontend` | - | United Arab Emirates | 23/12/2026 |
| **[Technical Support Engineer](https://himalayas.app/companies/nexthop-ai/jobs/technical-support-engineer-7104246625?utm_source=api)** | Nexthop AI | `General` | - | United States | 23/12/2026 |
| **[Staff Site Reliability Engineer, Tools & Systems](https://himalayas.app/companies/mozilla/jobs/staff-site-reliability-engineer-tools-systems?utm_source=api)** | Mozilla | `DevOps / Cloud` | - | United Kingdom | 23/12/2026 |
| **[Staff AI Engineer](https://himalayas.app/companies/experian/jobs/staff-ai-engineer?utm_source=api)** | Experian | `AI / Data` | `AI` | Brazil | 23/12/2026 |
| **[Sr Software Engineer](https://himalayas.app/companies/harris/jobs/sr-software-engineer-5096916393?utm_source=api)** | Harris | `General` | - | India | 23/12/2026 |
| **[Senior Underground Transmission Line Engineer 1 - Grid](https://himalayas.app/companies/sargent-lundy/jobs/senior-underground-transmission-line-engineer-1-grid?utm_source=api)** | Sargent & Lundy | `General` | - | United States | 23/12/2026 |
| **[Senior Threat Detection and Response Engineer - Philippines](https://himalayas.app/companies/cloudtrace/jobs/senior-threat-detection-and-response-engineer-philippines?utm_source=api)** | Cloudtrace | `General` | - | Philippines | 23/12/2026 |
| **[Senior Staff Security Engineer](https://himalayas.app/companies/sysdig/jobs/senior-staff-security-engineer?utm_source=api)** | Sysdig | `DevOps / Cloud` | `Security` | Italy | 23/12/2026 |
| **[Senior Solutions Engineer](https://himalayas.app/companies/zepto/jobs/senior-solutions-engineer-1946829563?utm_source=api)** | Zepto | `General` | - | Australia | 23/12/2026 |
| **[Senior Solutions Architect, Deployment Readiness Engineering - DSX OS](https://weworkremotely.com/remote-jobs/nvidia-senior-solutions-architect-deployment-readiness-engineering-dsx-os?utm_source=rss&utm_medium=feed&utm_campaign=remote-devops-sysadmin-jobs)** | NVIDIA | `Backend` | - | Worldwide / Remote | 23/12/2026 |
| **[Senior Software Engineer, Privacy](https://himalayas.app/companies/mozilla/jobs/senior-software-engineer-privacy?utm_source=api)** | Mozilla | `General` | - | Belgium | 23/12/2026 |
| **[Senior Software Engineer (Node.js)](https://himalayas.app/companies/magmalabs/jobs/senior-software-engineer-node-js?utm_source=api)** | MagmaLabs | `Backend` | `Node` | Anguilla, Antigua and Barbuda, Argentina, Aruba, Bahamas, Barbados, Belize… | 23/12/2026 |
| **[Senior QA Engineer](https://himalayas.app/companies/cial-dun-bradstreet/jobs/senior-qa-engineer-9054027216?utm_source=api)** | CIAL Dun & Bradstreet | `General` | - | Brazil | 23/12/2026 |
| **[Senior Network Engineer](https://himalayas.app/companies/gracemark-solutions/jobs/senior-network-engineer?utm_source=api)** | Gracemark Solutions | `DevOps / Cloud` | - | Mexico | 23/12/2026 |
| **[Senior Data Engineer](https://weworkremotely.com/remote-jobs/livekit-senior-data-engineer?utm_source=rss&utm_medium=feed&utm_campaign=remote-devops-sysadmin-jobs)** | LiveKit | `AI / Data` | - | Worldwide / Remote | 23/12/2026 |
| **[Senior Backend Engineer](https://himalayas.app/companies/myome/jobs/senior-backend-engineer?utm_source=api)** | MyOme | `Backend` | - | United States | 23/12/2026 |
| **[Senior Application Security Engineer](https://himalayas.app/companies/new-balance/jobs/senior-application-security-engineer?utm_source=api)** | New Balance | `DevOps / Cloud` | `Security` | United States | 23/12/2026 |
| **[Semi Senior Java/Python Developer](https://www.getonbrd.com/jobs/semi-senior-java-python-developer-23people-remote-c0cf)** | 23people | `Backend` | `Python` `Java` | Remote · Remote (local) | 23/12/2026 |
| **[Semi Senior Developer Back-end Golang (Bilingüe)](https://www.getonbrd.com/jobs/semi-senior-developer-backend-golang-bilingue-23people-remote)** | 23people | `Backend` | `Go` | Remote · Remote (local) | 23/12/2026 |
| **[Security Engineer (MXC)](https://jobicy.com/jobs/170929-security-engineer-mxc)** | AlertMedia | `DevOps / Cloud` | `Security` | Mexico | 23/12/2026 |
| **[SENIOR BACKEND DEVELOPER (ALL NATIONALITIES)](https://himalayas.app/companies/karackterz/jobs/senior-backend-developer-all-nationalities?utm_source=api)** | Karackterz | `Backend` | - | Lebanon | 23/12/2026 |
| **[React Sr Developer - Offshore -](https://himalayas.app/companies/photon-interactive-uk-limited/jobs/react-sr-developer-offshore?utm_source=api)** | Photon Interactive UK Limited | `Frontend` | `React` | India | 23/12/2026 |
| **[QA Engineer - Offshore](https://himalayas.app/companies/photon-interactive-uk-limited/jobs/qa-engineer-offshore?utm_source=api)** | Photon Interactive UK Limited | `General` | - | India | 23/12/2026 |

<!-- JOBS_END -->

---

## Cómo funciona

```
cron cada 6 h ──► update-jobs.yml
                    ├─ unittest (81 tests, sin red)
                    ├─ src/main.py ──► fetcher.py ──► classify.py
                    │                   (HTTP + parse)  (tags, categoría, región, filtro)
                    ├─ guard: aborta si hay <20 ofertas o una caída >50 %
                    └─ commit de data/*.json + data/feed.xml + README

push a main ────────► ci.yml (tests en 3.12 y 3.13)
                    └─ deploy-pages.yml (web/ + data/ ──► GitHub Pages)
```

- `data/` es la **única fuente de verdad**. `web/` no guarda copias de los datos.
- El deploy copia `data/` junto al `index.html`, así el dashboard usa la misma ruta en local y en producción.
- Si todas las fuentes fallan, el guard aborta **antes** de escribir: la API pública nunca queda vacía.

## API pública

Tres endpoints estáticos, sin token, sin rate limit y con CORS abierto:

| Recurso | URL |
|:--|:--|
| Vacantes | `https://raw.githubusercontent.com/LeandroCarlino/dev-remote-jobs-monitor/main/data/jobs.json` |
| Estadísticas | `https://raw.githubusercontent.com/LeandroCarlino/dev-remote-jobs-monitor/main/data/stats.json` |
| Feed RSS | `https://raw.githubusercontent.com/LeandroCarlino/dev-remote-jobs-monitor/main/data/feed.xml` |

```bash
curl -s https://raw.githubusercontent.com/LeandroCarlino/dev-remote-jobs-monitor/main/data/jobs.json \
  | jq '.[0]'
```

```js
const jobs = await (
  await fetch('https://raw.githubusercontent.com/LeandroCarlino/dev-remote-jobs-monitor/main/data/jobs.json')
).json();

const latam = jobs.filter(j => j.region === 'argentina' || j.region === 'latam');
```

### Esquema de `jobs.json`

| Campo | Tipo | Descripción |
|:--|:--|:--|
| `id` | `string` | Hash estable de 12 caracteres (derivado de la URL) |
| `title` | `string` | Puesto |
| `company` | `string` | Empresa |
| `url` | `string` | Link directo a la postulación original |
| `location` | `string` | Ubicación o restricción geográfica tal como la publica la fuente |
| `region` | `string` | `argentina`, `latam`, `worldwide`, `usa`, `canada`, `europe`, `spain`, `apac`, `africa` u `other` |
| `seniority` | `string \| null` | `junior`, `semi`, `senior` o `lead` (null si el aviso no lo indica) |
| `date` | `string` | `YYYY-MM-DD` (ISO 8601, más reciente primero) |
| `category` | `string` | `Frontend`, `Backend`, `Fullstack`, `AI / Data`, `DevOps / Cloud`, `Mobile` o `General` |
| `tags` | `string[]` | Hasta 5 tecnologías del vocabulario controlado |
| `salary` | `string \| null` | Rango salarial cuando la fuente lo publica |
| `source` | `string` | `RemoteOK`, `WeWorkRemotely`, `Remotive`, `Get on Board` o `Jobicy` |

### Recetas

```bash
# Cantidad de vacantes abiertas para Latam/Argentina
curl -s .../data/jobs.json | jq '[.[] | select(.region=="argentina" or .region=="latam")] | length'

# Vacantes con salario publicado, ordenadas de mayor a menor
curl -s .../data/jobs.json | jq '[.[] | select(.salary != null)] | sort_by(.salary) | reverse | .[:5]'

# Ofertas de Go en los últimos 7 días
curl -s .../data/jobs.json | jq --arg d "$(date -d '7 days ago' +%F)" \
  '[.[] | select((.tags | index("Go")) and .date >= $d)]'
```

### Suscripción RSS

El feed trae las últimas 100 vacantes en RSS 2.0. Pegás la URL en Feedly, NetNewsWire, Thunderbird o cualquier lector y recibís las nuevas sin escribir código:

- Web: <https://leandrocarlino.github.io/dev-remote-jobs-monitor/feed.xml>
- Raw: <https://raw.githubusercontent.com/LeandroCarlino/dev-remote-jobs-monitor/main/data/feed.xml>

## Región, seniority y fechas

La región se deduce de la ubicación, ignorando acentos:

1. **`argentina`** — Argentina, Buenos Aires, CABA, Córdoba, Rosario, Mendoza…
2. **`latam`** — LATAM, Latin America o cualquiera de los países de la región.
3. **`worldwide`** — remoto global, "anywhere"…
4. El resto se reparte entre `usa`, `canada`, `europe`, `spain`, `apac`, `africa` u `other`.

Get on Board es un tablero regional: cuando dice "Remote", se marca `latam` (remoto dentro de Latam), no `worldwide`.

El **seniority** sale de lo que declara la fuente (Himalayas lo publica) y, si no viene, se deduce del título con límites de palabra: `Senior Backend` → senior, `Semi Senior` / `SSR` → semi, `Jr` / `Trainee` → junior, `Staff` / `Tech Lead` / `Engineering Manager` → lead. "Semi Senior" se evalúa antes que "Senior" para no comerse el prefijo.

La API mantiene `date` en ISO 8601 para que sea fácil de ordenar; el dashboard lo muestra como **dd/mm/yyyy**, con la fecha relativa en el tooltip y un badge **Nuevo** para lo publicado en los últimos 2 días.

## El dashboard

- Búsqueda instantánea (con debounce) por puesto, empresa, tecnología o ubicación.
- Filtros combinables de categoría, región (Latam/AR), fuente y **seniority** (junior, semi, senior, lead).
- Orden por fecha, salario o empresa.
- **Carga por demanda**: la página arranca con 40 tarjetas y un botón **Ver las N restantes** que muestra todas de una vez, así el footer queda cerca.
- **Favoritos** en `localStorage`: marcás con la estrella y volvés cuando quieras.
- Botón **volver arriba** al hacer scroll.
- Enlaces directos a cada postulación y badge de la fuente.

## Calidad de datos

| Problema típico | Qué hace este repo |
|:--|:--|
| Se cuelan ofertas que no son de desarrollo | `is_dev_job`: solo roles de software/IT (nunca "Registered Nurse" ni "Accountant") |
| Categorías erróneas por `if "ai" in titulo` | Reglas con límites de palabra: "p**ai**d" ya no cuenta como IA |
| "Fullstack" como cajón de sastre | Fallback explícito `General`, así los filtros sirven |
| Etiquetas basura (`Medical`, `Travel`) | Vocabulario cerrado de ~75 tecnologías |
| Texto mal codificado por la fuente (`â€”`) | Reparación de mojibake en la normalización |
| Un feed roto vacía la API | Guard: aborta sin escribir si hay <20 ofertas o una caída >50 % |
| Sin tests | 81 tests con `unittest` y fixtures congeladas |

## Correr en local

Solo Python 3.12+. No hay `pip install`:

```bash
# Regenera jobs.json, stats.json, feed.xml y la tabla del README
python src/main.py

# Escribe igual aunque el guard se dispare (primera ejecución)
python src/main.py --force

# Tests
python -m unittest discover -s tests -v

# Preview del dashboard (servir la raíz del repo)
python -m http.server 8000
# → http://localhost:8000/web/
```

## Estructura

```
src/
  classify.py   reglas puras: tags, categorías, región y filtro dev (testeable)
  fetcher.py    HTTP + parsers de las 7 fuentes + dedupe
  main.py       orquestación, guard, stats, README y feed RSS
tests/
  test_classify.py     reglas de clasificación y regiones
  test_fetcher.py      parsers con fixtures, dedupe, guard, README y RSS
  test_dependencies.py verifica que no haya imports de terceros
  fixtures/            payloads congelados de las 7 fuentes
web/
  index.html    dashboard estático (Tailwind CDN + Lucide)
data/
  jobs.json     API pública
  stats.json    agregados para el dashboard y los badges
  feed.xml      feed RSS con las últimas 100 ofertas
docs/
  banner.svg    portada del README
.github/workflows/
  update-jobs.yml  cron de 6 h: tests + crawl + commit
  ci.yml           tests en cada push y PR
  deploy-pages.yml publica web/ + data/ en GitHub Pages
```

## Limitaciones

- Solo el ~33 % de las ofertas trae salario: depende de cada fuente.
- La cobertura argentina es limitada: Get on Board publica poco para AR y el resto de los portales locales no tiene feed público (403).
- 4 commits automáticos por día: el histórico crece. Se puede mover la escritura a una rama `data` o hacer squash periódico.
- Las fuentes cambian de formato sin avisar: los parsers fallan suave y el guard evita publicar datos rotos.

## Roadmap

- [x] Campo `seniority` (junior / semi / senior / lead) y filtro en el dashboard.
- [x] Más fuentes abiertas: Himalayas y Working Nomads.
- [ ] Alertas por Telegram o Discord leyendo el JSON.
- [ ] Filtros compartibles por URL (`?region=latam&cat=backend`).
- [ ] Filtro por salario mínimo.
- [ ] PWA instalable con datos offline.

## Contribuir

Los PRs son bienvenidos. Para agregar una fuente nueva:

1. Sumá un `fetch_*` y un `parse_*` en `src/fetcher.py` (el parser tiene que ser puro).
2. Guardá un fixture real en `tests/fixtures/`.
3. Escribí tests de parseo en `tests/test_fetcher.py`.
4. Registrá el colector en `get_all_jobs()`.

Los tests corren sin red, así que el CI no depende de las fuentes.

## Licencia

MIT — ver [LICENSE](LICENSE). Los datos pertenecen a cada tablero de origen; este repo solo los agrega y enlaza.
