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

![Security](https://img.shields.io/badge/Security-33%20vacantes-indigo) ![React](https://img.shields.io/badge/React-32%20vacantes-indigo) ![Java](https://img.shields.io/badge/Java-19%20vacantes-indigo) ![Python](https://img.shields.io/badge/Python-18%20vacantes-indigo) ![Node](https://img.shields.io/badge/Node-17%20vacantes-indigo) ![AI](https://img.shields.io/badge/AI-15%20vacantes-indigo) ![Angular](https://img.shields.io/badge/Angular-15%20vacantes-indigo) ![TypeScript](https://img.shields.io/badge/TypeScript-14%20vacantes-indigo)

<sub>431 ofertas activas · 7 fuentes · 24% con salario publicado · actualizado cada 6 h</sub>
<!-- STATS_END -->

## Últimas vacantes

<!-- JOBS_START -->
*Última actualización automática: **2026-12-06 20:15 UTC** · Ofertas activas: **431***

| Puesto | Empresa | Categoría | Tags | Ubicación | Fecha |
|:-------|:--------|:----------|:-----|:----------|:------|
| **[Tech Lead](https://jobicy.com/jobs/167626-tech-lead-4)** | Amplemarket | `General` | - | EMEA, LATAM, Canada, USA | 06/12/2026 |
| **[Staff Software Engineer](https://jobicy.com/jobs/167627-staff-software-engineer-21)** | Fluxon | `General` | - | Argentina | 06/12/2026 |
| **[Software Engineer – Cloud & AI](https://himalayas.app/companies/sitehost/jobs/software-engineer-cloud-ai?utm_source=api)** | SiteHost | `AI / Data` | `AI` | New Zealand | 06/12/2026 |
| **[Software Development Engineer - Java/ELR Team](https://himalayas.app/companies/avalara/jobs/software-development-engineer-java-elr-team?utm_source=api)** | Avalara | `Backend` | `Java` | Brazil | 06/12/2026 |
| **[Senior vLLM Engineer / LLM Infrastructure Engineer](https://himalayas.app/companies/virtasant/jobs/senior-vllm-engineer-llm-infrastructure-engineer?utm_source=api)** | Virtasant | `AI / Data` | `LLM` | Brazil, Canada, Mexico | 06/12/2026 |
| **[Senior Software Engineer](https://himalayas.app/companies/ecp/jobs/senior-software-engineer?utm_source=api)** | ECP | `General` | - | United States | 06/12/2026 |
| **[Senior Software Developer](https://himalayas.app/companies/fusion-technology-llc/jobs/senior-software-developer?utm_source=api)** | Fusion Technology LLC | `General` | - | United States | 06/12/2026 |
| **[Senior Security Engineer, Network & Zero Trust](https://weworkremotely.com/remote-jobs/sezzle-senior-security-engineer-network-zero-trust?utm_source=rss&utm_medium=feed&utm_campaign=remote-devops-sysadmin-jobs)** | Sezzle | `DevOps / Cloud` | `Security` | Worldwide / Remote | 06/12/2026 |
| **[Senior Security Engineer, Detection & Response](https://weworkremotely.com/remote-jobs/sezzle-senior-security-engineer-detection-response-1?utm_source=rss&utm_medium=feed&utm_campaign=remote-devops-sysadmin-jobs)** | Sezzle | `DevOps / Cloud` | `Security` | Worldwide / Remote | 06/12/2026 |
| **[Senior Rust Engineer](https://jobicy.com/jobs/167675-senior-rust-engineer)** | Polygon Labs | `Backend` | `Rust` | APAC, EMEA, LATAM, Canada, USA | 06/12/2026 |
| **[Senior QA Engineer - LATAM](https://jobicy.com/jobs/167671-senior-qa-engineer-latam)** | Lifted | `General` | - | LATAM | 06/12/2026 |
| **[Senior QA Automation Engineer (Playwright)](https://weworkremotely.com/remote-jobs/txp-senior-qa-automation-engineer-playwright?utm_source=rss&utm_medium=feed&utm_campaign=remote-devops-sysadmin-jobs)** | TXP | `General` | - | Worldwide / Remote | 06/12/2026 |
| **[Senior Node.js Developer (Poland)](https://himalayas.app/companies/flosum/jobs/senior-node-js-developer-poland-9304253005?utm_source=api)** | Flosum | `Backend` | `Node` | Poland | 06/12/2026 |
| **[Senior Microsoft Support Engineer (Azure & M365)](https://himalayas.app/companies/rew-technology/jobs/senior-microsoft-support-engineer-azure-m365?utm_source=api)** | REW Technology | `DevOps / Cloud` | `Azure` | Argentina, Australia, Brazil, Denmark, Hong Kong, Indonesia, Ireland, Israel… | 06/12/2026 |
| **[Senior Laravel Developer + React - Latin America, Remote](https://himalayas.app/companies/bluelight-consulting/jobs/senior-laravel-developer-react-latin-america-remote-6543533068?utm_source=api)** | Bluelight Consulting | `Frontend` | `React` `Laravel` | Anguilla, Antigua and Barbuda, Argentina, Aruba, Bahamas, Barbados, Belize… | 06/12/2026 |
| **[Senior Full Stack Software Engineer - Java, React, AWS](https://himalayas.app/companies/empower-com/jobs/senior-full-stack-software-engineer-java-react-aws?utm_source=api)** | Empower | `Fullstack` | `React` `Java` `AWS` | United States | 06/12/2026 |
| **[Senior Federal Platform Engineer](https://weworkremotely.com/remote-jobs/keeper-security-senior-federal-platform-engineer?utm_source=rss&utm_medium=feed&utm_campaign=remote-devops-sysadmin-jobs)** | Keeper Security | `DevOps / Cloud` | - | Worldwide / Remote | 06/12/2026 |
| **[Senior DevSecOps Integration Engineer (Remote Opportunity)](https://weworkremotely.com/remote-jobs/vetsez-senior-devsecops-integration-engineer-remote-opportunity?utm_source=rss&utm_medium=feed&utm_campaign=remote-devops-sysadmin-jobs)** | VetsEZ | `General` | - | Worldwide / Remote | 06/12/2026 |
| **[Senior DevOps Engineer, EMEA](https://weworkremotely.com/remote-jobs/keeper-security-senior-devops-engineer-emea?utm_source=rss&utm_medium=feed&utm_campaign=remote-devops-sysadmin-jobs)** | Keeper Security | `DevOps / Cloud` | `DevOps` | Worldwide / Remote | 06/12/2026 |
| **[Senior DevOps Engineer (m/f/d)](https://himalayas.app/companies/mercanis/jobs/senior-devops-engineer-m-f-d?utm_source=api)** | Mercanis | `DevOps / Cloud` | `DevOps` | Spain | 06/12/2026 |
| **[Senior DevOps Engineer (IL5 / FedRAMP High)](https://weworkremotely.com/remote-jobs/keeper-security-senior-devops-engineer-il5-fedramp-high?utm_source=rss&utm_medium=feed&utm_campaign=remote-devops-sysadmin-jobs)** | Keeper Security | `DevOps / Cloud` | `DevOps` | Worldwide / Remote | 06/12/2026 |
| **[Senior Data Engineer](https://himalayas.app/companies/foundation-finance-company-careers/jobs/senior-data-engineer?utm_source=api)** | Foundation Finance Company Careers | `AI / Data` | - | United States | 06/12/2026 |
| **[Senior Backend Software Engineer](https://jobicy.com/jobs/167617-senior-backend-software-engineer-2)** | Amplemarket | `Backend` | - | EMEA, LATAM, Canada, USA | 06/12/2026 |
| **[Senior Atlassian Cloud Engineer, Jira Service Management](https://weworkremotely.com/remote-jobs/dropbox-senior-atlassian-cloud-engineer-jira-service-management?utm_source=rss&utm_medium=feed&utm_campaign=remote-devops-sysadmin-jobs)** | Dropbox | `DevOps / Cloud` | - | Worldwide / Remote | 06/12/2026 |
| **[Senior Android Software Engineer - Brazil](https://jobicy.com/jobs/159204-senior-android-software-engineer-brazil)** | Housecall Pro | `Mobile` | `Android` | Brazil | 06/12/2026 |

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
