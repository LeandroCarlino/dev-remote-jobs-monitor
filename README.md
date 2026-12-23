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

![Security](https://img.shields.io/badge/Security-49%20vacantes-indigo) ![React](https://img.shields.io/badge/React-29%20vacantes-indigo) ![DevOps](https://img.shields.io/badge/DevOps-22%20vacantes-indigo) ![AI](https://img.shields.io/badge/AI-19%20vacantes-indigo) ![Node](https://img.shields.io/badge/Node-18%20vacantes-indigo) ![Java](https://img.shields.io/badge/Java-17%20vacantes-indigo) ![AWS](https://img.shields.io/badge/AWS-16%20vacantes-indigo) ![Python](https://img.shields.io/badge/Python-16%20vacantes-indigo)

<sub>427 ofertas activas · 7 fuentes · 25% con salario publicado · actualizado cada 6 h</sub>
<!-- STATS_END -->

## Últimas vacantes

<!-- JOBS_START -->
*Última actualización automática: **2026-12-23 13:29 UTC** · Ofertas activas: **427***

| Puesto | Empresa | Categoría | Tags | Ubicación | Fecha |
|:-------|:--------|:----------|:-----|:----------|:------|
| **[[VKS] Mobile Software Engineer (React Native/TypeScript)](https://himalayas.app/companies/software-mind/jobs/vks-mobile-software-engineer-react-native-typescript-9722640039?utm_source=api)** | Software Mind | `Mobile` | `TypeScript` `React` `React Native` | Romania | 23/12/2026 |
| **[Solution Architect - Quantum Error Correction (customer-facing)](https://himalayas.app/companies/qblox/jobs/solution-architect-quantum-error-correction-customer-facing?utm_source=api)** | Qblox | `Backend` | - | Netherlands | 23/12/2026 |
| **[Software Development Engineer, Full Stack](https://himalayas.app/companies/zillow/jobs/software-development-engineer-full-stack?utm_source=api)** | Zillow | `Fullstack` | - | United States | 23/12/2026 |
| **[Software Architect](https://himalayas.app/companies/draftkings-inc/jobs/software-architect-8507070042?utm_source=api)** | DraftKings Inc. | `Backend` | - | United States | 23/12/2026 |
| **[Site Reliability Engineer (w/m/d)](https://himalayas.app/companies/wire/jobs/site-reliability-engineer-w-m-d?utm_source=api)** | Wire | `DevOps / Cloud` | - | Austria | 23/12/2026 |
| **[Senior Statistical Programmer - FSP](https://himalayas.app/companies/parexel/jobs/senior-statistical-programmer-fsp?utm_source=api)** | Parexel | `General` | - | Poland | 23/12/2026 |
| **[Senior Solutions Engineer (Singapore, Remote)](https://himalayas.app/companies/broadcom/jobs/senior-solutions-engineer-singapore-remote?utm_source=api)** | Broadcom | `General` | - | Albania, Andorra, Austria, Belarus, Belgium, Bosnia and Herzegovina, Bulgaria… | 23/12/2026 |
| **[Senior Manager, Data Platform Engineering](https://himalayas.app/companies/irhythm/jobs/senior-manager-data-platform-engineering?utm_source=api)** | iRhythm | `AI / Data` | - | United States | 23/12/2026 |
| **[Senior Data Engineer](https://weworkremotely.com/remote-jobs/livekit-senior-data-engineer?utm_source=rss&utm_medium=feed&utm_campaign=remote-devops-sysadmin-jobs)** | LiveKit | `AI / Data` | - | Worldwide / Remote | 23/12/2026 |
| **[Senior Business Intelligence Engineer](https://himalayas.app/companies/humana/jobs/senior-business-intelligence-engineer?utm_source=api)** | Humana | `General` | - | United States | 23/12/2026 |
| **[Senior .Net Developer](https://himalayas.app/companies/8-west-consulting/jobs/senior-net-developer?utm_source=api)** | 8 West Consulting | `General` | `.NET` | Ireland | 23/12/2026 |
| **[Semi Senior Developer Back-end Golang (Bilingüe)](https://www.getonbrd.com/jobs/semi-senior-developer-backend-golang-bilingue-23people-remote)** | 23people | `Backend` | `Go` | Remote · Remote (local) | 23/12/2026 |
| **[Security Engineer](https://himalayas.app/companies/paubox/jobs/security-engineer?utm_source=api)** | Paubox | `DevOps / Cloud` | `Security` | United States | 23/12/2026 |
| **[Security Analyst - Vulnerability Management](https://himalayas.app/companies/ahead/jobs/security-analyst-vulnerability-management?utm_source=api)** | AHEAD | `DevOps / Cloud` | `Security` | United States | 23/12/2026 |
| **[Principal Engineer, Network Security Engineering](https://himalayas.app/companies/amerisourcebergen/jobs/principal-engineer-network-security-engineering?utm_source=api)** | AmerisourceBergen | `DevOps / Cloud` | `Security` | United States | 23/12/2026 |
| **[Principal Architect (CXOS)](https://himalayas.app/companies/circles-co/jobs/principal-architect-cxos?utm_source=api)** | Circles | `Backend` | - | United States | 23/12/2026 |
| **[Platform Security Engineer](https://himalayas.app/companies/beazley-security/jobs/platform-security-engineer?utm_source=api)** | Beazley Security | `DevOps / Cloud` | `Security` | United States | 23/12/2026 |
| **[Pigment Developer](https://himalayas.app/companies/ergomedplc/jobs/pigment-developer-5264606386?utm_source=api)** | Ergomed | `General` | - | India | 23/12/2026 |
| **[Middle DevOps - TechCore](https://himalayas.app/companies/boosta/jobs/middle-devops-techcore?utm_source=api)** | Boosta | `DevOps / Cloud` | `DevOps` | Albania, Andorra, Austria, Belarus, Belgium, Bosnia and Herzegovina, Bulgaria… | 23/12/2026 |
| **[Java Software Developer + Inglés (100% teletrabajo)](https://himalayas.app/companies/buzzmn/jobs/java-software-developer-ingles-100-teletrabajo?utm_source=api)** | knowmad mood | `Backend` | `Java` | Spain | 23/12/2026 |
| **[Health Curriculum Developer](https://himalayas.app/companies/miaplaza/jobs/health-curriculum-developer?utm_source=api)** | Miaplaza | `General` | - | United States | 23/12/2026 |
| **[Full stack .NET Developer (Data Management solutions)](https://himalayas.app/companies/psi-cro/jobs/full-stack-net-developer-data-management-solutions-3078803157?utm_source=api)** | PSI CRO | `Fullstack` | `.NET` | United Kingdom | 23/12/2026 |
| **[Data Architect](https://himalayas.app/companies/sdg-group/jobs/data-architect?utm_source=api)** | SDG Group | `Backend` | - | Spain | 23/12/2026 |
| **[Cloud Solutions Engineer](https://himalayas.app/companies/integrated-technology-strategies-inc/jobs/cloud-solutions-engineer?utm_source=api)** | Integrated Technology Strategies, Inc | `DevOps / Cloud` | - | United States | 23/12/2026 |
| **[BigData Data Analyst Specialist - Remote](https://himalayas.app/companies/aircompany/jobs/bigdata-data-analyst-specialist-remote?utm_source=api)** | AIR | `AI / Data` | - | Brazil | 23/12/2026 |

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
