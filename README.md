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

![React](https://img.shields.io/badge/React-33%20vacantes-indigo) ![Security](https://img.shields.io/badge/Security-30%20vacantes-indigo) ![Python](https://img.shields.io/badge/Python-19%20vacantes-indigo) ![Java](https://img.shields.io/badge/Java-18%20vacantes-indigo) ![Node](https://img.shields.io/badge/Node-18%20vacantes-indigo) ![AI](https://img.shields.io/badge/AI-16%20vacantes-indigo) ![.NET](https://img.shields.io/badge/.NET-16%20vacantes-indigo) ![TypeScript](https://img.shields.io/badge/TypeScript-14%20vacantes-indigo)

<sub>429 ofertas activas · 7 fuentes · 25% con salario publicado · actualizado cada 6 h</sub>
<!-- STATS_END -->

## Últimas vacantes

<!-- JOBS_START -->
*Última actualización automática: **2026-12-03 06:51 UTC** · Ofertas activas: **429***

| Puesto | Empresa | Categoría | Tags | Ubicación | Fecha |
|:-------|:--------|:----------|:-----|:----------|:------|
| **[[MP] ANALISTA DE QA PLENO](https://himalayas.app/companies/iblue-consulting/jobs/mp-analista-de-qa-pleno?utm_source=api)** | iblue Consulting | `General` | - | Brazil | 03/12/2026 |
| **[Systems Engineer (m/f/x)](https://himalayas.app/companies/naxcon-gmbh/jobs/systems-engineer-m-f-x?utm_source=api)** | NAXCON GmbH | `DevOps / Cloud` | - | Germany | 03/12/2026 |
| **[Swift Engineer](https://himalayas.app/companies/sme-careers/jobs/swift-engineer?utm_source=api)** | SME Careers | `Mobile` | `Swift` | Bangladesh, Bhutan, Brazil, Cambodia, Germany, India, Indonesia, Malaysia… | 03/12/2026 |
| **[Staff Product Technical Support Engineer](https://himalayas.app/companies/johnson-controls/jobs/staff-product-technical-support-engineer?utm_source=api)** | Johnson Controls | `General` | - | United States | 03/12/2026 |
| **[Sociology Quality Assurance Lead (QAL)](https://himalayas.app/companies/sme-careers/jobs/sociology-quality-assurance-lead-qal?utm_source=api)** | SME Careers | `General` | - | United States | 03/12/2026 |
| **[Senior Software Engineer New Markets - EU](https://himalayas.app/companies/alpaca/jobs/senior-software-engineer-new-markets-eu?utm_source=api)** | Alpaca | `General` | - | United Kingdom | 03/12/2026 |
| **[Senior Security Engineer](https://himalayas.app/companies/tierpoint/jobs/senior-security-engineer?utm_source=api)** | Tierpoint | `DevOps / Cloud` | `Security` | United States | 03/12/2026 |
| **[Senior Security Detection Engineer](https://himalayas.app/companies/coalfire/jobs/senior-security-detection-engineer?utm_source=api)** | Coalfire | `DevOps / Cloud` | `Security` | Worldwide | 03/12/2026 |
| **[Senior Enterprise Security Engineer](https://weworkremotely.com/remote-jobs/upstart-senior-enterprise-security-engineer)** | Upstart | `DevOps / Cloud` | `Security` | Worldwide / Remote | 03/12/2026 |
| **[Senior Data Engineer, Network Platform](https://himalayas.app/companies/cisco/jobs/senior-data-engineer-network-platform?utm_source=api)** | Cisco | `AI / Data` | - | Worldwide | 03/12/2026 |
| **[Senior Data Engineer [AI-Native]](https://himalayas.app/companies/zappts/jobs/senior-data-engineer-ai-native?utm_source=api)** | Zappts | `AI / Data` | `AI` | Worldwide | 03/12/2026 |
| **[Security Engineer (Corporate & Client Security)](https://himalayas.app/companies/virtuslab/jobs/security-engineer-corporate-client-security?utm_source=api)** | VirtusLab | `DevOps / Cloud` | `Security` | Poland | 03/12/2026 |
| **[SRE Sênior — Site Reliability Engineer](https://himalayas.app/companies/asaptech-tecnologia-em-meios-de-pagamentos-ltda/jobs/sre-senior-site-reliability-engineer?utm_source=api)** | ASAPTECH TECNOLOGIA EM MEIOS DE PAGAMENTOS LTDA. | `DevOps / Cloud` | `SRE` | Brazil | 03/12/2026 |
| **[SR Machine Learning Engineer (Data Enablement)](https://himalayas.app/companies/zallpy-software-ltda/jobs/sr-machine-learning-engineer-data-enablement?utm_source=api)** | Zallpy Software LTDA | `AI / Data` | `Machine Learning` | Worldwide | 03/12/2026 |
| **[Rural Health Tech Lead](https://himalayas.app/companies/guidehouse/jobs/rural-health-tech-lead?utm_source=api)** | Guidehouse | `General` | - | Worldwide | 03/12/2026 |
| **[QA - Tech Lead](https://himalayas.app/companies/mjv-innovation/jobs/qa-tech-lead?utm_source=api)** | MJV INNOVATION | `General` | - | Worldwide | 03/12/2026 |
| **[Python Developer - Remote in Brazil](https://himalayas.app/companies/anyone-ai/jobs/python-developer-remote-in-brazil-5782827109?utm_source=api)** | Anyone AI | `General` | `Python` | Brazil | 03/12/2026 |
| **[Python Developer - Paraguay](https://himalayas.app/companies/anyone-ai/jobs/python-developer-paraguay-6472896461?utm_source=api)** | Anyone AI | `General` | `Python` | Paraguay | 03/12/2026 |
| **[Profissional Desenvolvedor Full Stack Pleno/Sênior](https://himalayas.app/companies/radix/jobs/profissional-desenvolvedor-full-stack-pleno-senior?utm_source=api)** | Radix | `Fullstack` | - | Worldwide | 03/12/2026 |
| **[Principal Engineer - Offshore Structure](https://himalayas.app/companies/t-en-career-site/jobs/principal-engineer-offshore-structure?utm_source=api)** | T.EN Career Site | `General` | - | Worldwide | 03/12/2026 |
| **[PCIe ASIC Design Engineer](https://himalayas.app/companies/cornelis-networks/jobs/pcie-asic-design-engineer?utm_source=api)** | Cornelis Networks | `General` | - | United States | 03/12/2026 |
| **[IT Systems Engineer, Client Platform Engineer, ChromeOS](https://weworkremotely.com/remote-jobs/anthropic-it-systems-engineer-client-platform-engineer-chromeos)** | Anthropic | `DevOps / Cloud` | - | Worldwide / Remote | 03/12/2026 |
| **[Environmental Science Content Developer](https://himalayas.app/companies/arch-ford-education-service-cooperative/jobs/environmental-science-content-developer?utm_source=api)** | Arch Ford Education Service Cooperative | `General` | - | United States | 03/12/2026 |
| **[Enterprise Platform Engineer, EMEA](https://weworkremotely.com/remote-jobs/abnormal-enterprise-platform-engineer-emea)** | Abnormal | `DevOps / Cloud` | - | Worldwide / Remote | 03/12/2026 |
| **[Embedded Linux Senior Software Engineer - Optimisation](https://jobicy.com/jobs/158514-embedded-linux-senior-software-engineer-optimisation)** | Canonical | `General` | - | EMEA, LATAM, Canada, USA | 03/12/2026 |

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
