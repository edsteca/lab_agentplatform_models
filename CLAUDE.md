# CLAUDE.md — Contexto del Lab Vertex AI + AutoARIMA

Este archivo existe para que una futura sesión de Claude Code retome el trabajo sin re-derivar contexto. Todo lo relevante que aprendimos en las sesiones anteriores está acá.

---

## Qué es este proyecto

Hands-on Lab para ~20 participantes de Qualitas, sobre **Vertex AI Pipelines + AutoARIMA/SARIMAX** (`pmdarima`), con dataset de Walmart Sales Forecasting. Formato **notebook-first en Colab Enterprise**.

**Idioma:** todo en español.
**Working dir:** `H:\Mi unidad\Charlas\Qualitas` (Windows, PowerShell).

## Estructura del repo

```
Qualitas/
├─ CLAUDE.md                    ← este archivo
├─ README.md                    ← corta, apunta al notebook
├─ .gitignore
├─ Data/                        ← 4 CSVs originales de Walmart (referencia; ya en BQ)
├─ colab/
│  ├─ vertex_lab.ipynb          ← EL LAB (29 celdas, 4 fases)
│  └─ INSTRUCTOR_SETUP.md       ← setup admin (SA, permisos, runtime template)
└─ docs/
   └─ architecture.html         ← diagrama; publicado en Artifact
                                   https://claude.ai/code/artifact/d42ef65a-45fc-4876-9f54-2f11ab575cd0
```

**Notas:** `Data/stores.csv` usa CRs sueltos (Mac clásico) — se normaliza en memoria al leer. Los 4 CSVs ya están cargados en BigQuery.

## GCP — estado configurado

| Recurso | Valor |
|---|---|
| Proyecto | `nv-workshop-qualitas` (billing enabled) |
| Región | `us-central1` |
| Bucket artifacts | `gs://nv-workshop-qualitas-vertex-lab` |
| Notebook en GCS | `gs://nv-workshop-qualitas-vertex-lab/notebooks/vertex_lab.ipynb` |
| BigQuery dataset | `walmart_sales` con tablas `train` (~421k), `features` (~8k), `stores` (45), `test` (~115k) |
| SA del pipeline | `sa-vertex-lab@nv-workshop-qualitas.iam.gserviceaccount.com` |
| APIs habilitadas | aiplatform, storage, bigquery, notebooks |
| Runtime template | `qualitas-vertex-lab` en Colab Enterprise, `e2-standard-4`, 100 GB SSD, EUC deshabilitado, 30 min idle shutdown |

**Roles otorgados:**
- `sa-vertex-lab`: `aiplatform.user`, `storage.objectAdmin`, `bigquery.dataViewer`, `bigquery.jobUser` (sobre proyecto).
- Vertex AI Service Agent (`service-572795187874@gcp-sa-aiplatform.iam.gserviceaccount.com`): `iam.serviceAccountTokenCreator` sobre `sa-vertex-lab` (permite impersonation al arrancar runtimes).
- Usuario `ecamelo@nowvertical-es.com`: `aiplatform.notebookExecutor`, `aiplatform.user`, `bigquery.dataViewer`, `bigquery.jobUser` sobre proyecto + `iam.serviceAccountUser` sobre `sa-vertex-lab`.
- Compute default SA `572795187874-compute@developer.gserviceaccount.com`: tiene los mismos 4 roles del pipeline (residuo de iteración anterior — el runtime NO los usa porque el pipeline se ejecuta como `sa-vertex-lab`, no como compute default).

**Para los 20 participantes:** falta darles los 5 roles (mismo set que ecamelo). Idealmente vía Google Group.

## Decisiones clave que ya se tomaron (no re-discutir)

1. **Notebook-first**: se pivotó desde una arquitectura CLI/local a que todo el Lab viva en un único `.ipynb`. Los componentes del pipeline se definen inline con `@dsl.component`. Cualquier código anterior con `pipeline/`, `scripts/`, `ops/` fue borrado.
2. **AutoARIMA/SARIMAX (`pmdarima`)** como modelo: se pivotó desde TabFM (foundation model tabular de Google) por razones de infra — ver Gotchas. Ventajas de AutoARIMA acá: corre en CPU sin GPU, entrena en 20-60s, es interpretable (order p,d,q + estacional), y con exógenas (IsHoliday, MarkDown*, CPI, etc.) captura los efectos calendario que son el driver real de los picos.
3. **Serie temporal por tienda (una obs por semana)**: la Fase 1 y el pipeline agregan `Store×Dept×Date` → `Store×Date` sumando ventas y markdowns, promediando variables continuas. AutoARIMA trabaja sobre UNA serie, no sobre múltiples deptos.
4. **Modelo por tienda**: cada corrida del pipeline entrena UN modelo para UNA tienda × freq × horizon. La clonación (20 personas × N combinaciones) genera N modelos independientes. NO es un modelo multi-tienda.
5. **Clonación manual desde la UI de Vertex** (no CLI de configs): el participante clona la ejecución, cambia `store_id`/`freq`/`horizon` en el paso 2 del wizard, envía. Confirmado con screenshot del usuario.
6. **Runtime SA = compute default** (limitación de Colab Enterprise SDK 570: no expone `--service-account` en `runtime-templates create` ni en la UI cuando EUC está deshabilitado). Los participantes acceden al notebook con EUC deshabilitado, el código Python corre como compute default, pero el `job.submit(service_account=PIPELINE_SA)` hace que el pipeline se ejecute AS `sa-vertex-lab`. Compute default tiene los roles necesarios para submitear.
7. **Serving container = `sklearn-cpu`**: no tiene `pmdarima`, así que `endpoint.predict()` HTTP puede fallar al deserializar. Documentado en la celda como esperado y aceptable para el Lab. Para producción se construiría un container custom con Cloud Build.
8. **SEASONAL_M**: `13` para freq=weekly (trimestre en semanas), `12` para monthly. Con historia de ~143 semanas (~2.7 años), m=52 tiene sólo ~2 ciclos observables → estimadores estacionales débiles. Los picos anuales los capturan las exógenas (IsHoliday), no la parte estacional.

## Gotchas aprendidos (dolieron, no repetir)

- **PowerShell 5.1**: no soporta `&&`. Comandos separados o `; if ($?) { ... }`.
- **Execution policy**: bloquea `.ps1` no firmados por default. Fix: `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`. Alternativa puntual: `powershell -ExecutionPolicy Bypass -File script.ps1`.
- **gcloud.ps1 wrapper**: emite errores cosméticos de `Test-Path` (busca un Python bundled que no está). Si el script tiene `$ErrorActionPreference = 'Stop'`, esos warnings se vuelven terminantes y abortan — **NO** usar Stop; usar `$LASTEXITCODE` explícito.
- **KFP + PEP 563**: `from __future__ import annotations` rompe la introspección de KFP en `@dsl.pipeline`. NO usarlo en archivos con decoradores KFP.
- **Colab Enterprise runtime template UI/CLI no expone service account**: si querés SA custom en el runtime, hay que usar API directa o esperar a que Google agregue el flag. Workaround actual: EUC deshabilitado → compute default SA + roles.
- **`stores.csv`** original tiene line endings de Mac (`\r`). Ya está en BQ, pero si hay que resubir, normalizar en memoria.
- **TabFM en CPU es inviable para workshop**: TabFM v1 PyTorch es in-context → cada `predict` atiende sobre TODO el training. Con ~11k rows en CPU tarda 20-40 min por corrida. Bajando contexto a 500 filas en `e2-standard-4` (2 cores físicos) seguía tardando >6 min sin retornar. Motivo del pivot a AutoARIMA.
- **GPU en Colab Enterprise us-central1 = tres problemas encadenados**:
  1. **Stock volátil**: L4 (`g2-standard-4`) frecuentemente devuelve `does not have enough resources to fulfill the request` — reintentar es una lotería.
  2. **Cuotas por tipo GPU en el proyecto** (chequeadas 2026-07): T4=16, L4=32, V100=8, A100=16, P100=64. Para 20 participantes simultáneos T4 NO alcanza (falta 4); L4/P100 sí. Subir cuota tarda 1-3 días hábiles.
  3. **Disco 100 GB del runtime template no aguanta `jax[cuda12]`**: la build CUDA de JAX baja ~5-8 GB de libs NVIDIA (nvidia-cudnn, nvidia-cublas, etc.) y llena el disco al 87%. Si se va a usar GPU habría que subir el disco a 150 GB o más.
- **`jax[cuda12]` no viene por default con `pmdarima`** — irrelevante ahora que estamos en CPU, pero registrado para el futuro.
- **Flax en Colab Enterprise (histórico, TabFM)**: el runtime traía Flax vieja sin `flax.nnx.ModelAndOptimizer`; el import top-level de `tabfm` fallaba. Fix histórico: `flax>=0.10.0` explícito. Ya no aplica.

## Estado actual (cuando se cortó la sesión)

- Todo el setup admin listo (SA, runtime template, notebook subido a GCS, ecamelo con permisos).
- **Notebook pivotado de TabFM a AutoARIMA** en H:\Mi unidad\Charlas\Qualitas\colab\vertex_lab.ipynb (29 celdas). Falta subir a GCS.
- El usuario está por reiniciar el smoke test end-to-end con la versión AutoARIMA, con `USER_ALIAS = "ecamelo"` (o similar), usando el runtime CPU original `qualitas-vertex-lab`.
- **Runtime template T4 (`qualitas-vertex-lab-t4`) creado en el intento de acelerar TabFM** — ya no se necesita. Se puede borrar cuando el usuario quiera.
- **Falta verificar** end-to-end:
  - Fase 0 (deps `pmdarima`) instala limpio en Colab.
  - Fase 1 corre en <2 min con métricas razonables (MAE/RMSE/MAPE + plot).
  - Fase 2 compila y submitea el pipeline `autoarima-walmart-forecast`; el DAG aparece verde en la UI.
  - Fase 3: clonar ejecución muestra `store_id`, `freq`, `horizon` como parámetros editables.
  - Fase 4: cleanup borra el endpoint `ep-autoarima-{alias}-*`.

## Próximos pasos

1. Re-subir el `.ipynb` actualizado a GCS: `gcloud storage cp .\colab\vertex_lab.ipynb gs://nv-workshop-qualitas-vertex-lab/notebooks/vertex_lab.ipynb`.
2. Correr el smoke test completo (Fase 0 → 4) en runtime CPU original.
3. Borrar el runtime template T4 residual (`qualitas-vertex-lab-t4`) si el smoke test confirma que CPU alcanza.
4. Darle a los 20 participantes los 5 roles (idealmente vía Google Group — batch de comandos en `colab/INSTRUCTOR_SETUP.md`).
5. Verificar en la UI de Colab Enterprise que el notebook se puede importar desde GCS y abrir.
6. Enviar el link del notebook y el diagrama a los participantes.

## Comandos útiles

**Ver la SA y sus roles:**
```powershell
gcloud iam service-accounts describe sa-vertex-lab@nv-workshop-qualitas.iam.gserviceaccount.com --project=nv-workshop-qualitas
gcloud projects get-iam-policy nv-workshop-qualitas --flatten="bindings[].members" --filter="bindings.members:sa-vertex-lab"
```

**Ver runtime templates:**
```powershell
gcloud beta colab runtime-templates list --region=us-central1
```

**Borrar el runtime template T4 residual:**
```powershell
gcloud beta colab runtime-templates delete <RESOURCE_NAME_T4> --region=us-central1
```

**Re-subir el notebook a GCS:**
```powershell
gcloud storage cp .\colab\vertex_lab.ipynb gs://nv-workshop-qualitas-vertex-lab/notebooks/vertex_lab.ipynb
```

**Chequear cuotas de GPU en la región (por si algún día vale la pena volver):**
```powershell
gcloud compute regions describe us-central1 --project=nv-workshop-qualitas --format="value(quotas)" | Select-String -Pattern "NVIDIA"
```

**Editar el .ipynb desde herramientas de Claude:** usar `NotebookEdit` (no Edit ni Write — el .ipynb es JSON con reglas propias).

## Preferencias del usuario

- Español en todo output.
- Respuestas cortas y accionables (comandos listos para pegar).
- Un comando por bloque cuando son varios (PowerShell no soporta `&&`).
- Cuando hay error, explicar el "qué" y el "por qué" en 1-2 frases, después la solución.
- No inventar valores de recursos — pedir confirmación si algo suena a typo (aprendido con `coe-ds-prepacakges-nv` vs `coe-ds-prepackages-nv`).
