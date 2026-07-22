# Hands-on Lab · Vertex AI Pipelines + AutoARIMA

Pipeline de ML end-to-end sobre **Vertex AI Pipelines** que entrena **AutoARIMA/SARIMAX** con variables exógenas (`pmdarima`) para predecir ventas semanales de Walmart. Diseñado para un workshop de ~20 participantes en formato **notebook-first** sobre **Colab Enterprise** de GCP.

> **TL;DR** — abrí `colab/vertex_lab.ipynb` en Colab Enterprise, cambiá `USER_ALIAS`, corré las celdas. En ~90 min vas a haber entrenado un modelo, definido y ejecutado un pipeline de Kubeflow en Vertex, y llamado a un endpoint online. Todo en Python puro, todo sin salir del notebook.

---

## Qué vas a aprender

Este Lab está diseñado para llevarte de "corro un modelo en un notebook" a "tengo un pipeline reproducible en la nube que otros pueden ejecutar y reejecutar sin tocar código". Vas a ver:

- **Forecasting con exógenas.** Cómo un modelo estadístico clásico (SARIMAX) puede competir con arquitecturas complejas cuando las variables externas capturan bien los shocks (feriados, promociones, temperatura).
- **Kubeflow Pipelines (KFP v2).** El modelo de programación: componentes = funciones Python con deps propias, pipeline = DAG que las conecta, todo compilado a JSON.
- **Vertex AI Pipelines.** Cómo GCP orquesta pipelines KFP: caching automático entre pasos, artefactos en GCS con lineage, métricas visibles en la UI, y clonación de ejecuciones con nuevos parámetros.
- **Model Registry + Endpoint.** Cómo un modelo entrenado se versiona y se despliega a un endpoint HTTP para inferencia online.
- **Costs y cleanup.** Por qué borrar tus endpoints al terminar importa (cobran por hora aunque no los uses).

---

## Estructura del repo

```
Qualitas/
├─ colab/
│  ├─ vertex_lab.ipynb       ← EL LAB — abrilo en Colab Enterprise.
│  └─ INSTRUCTOR_SETUP.md    ← preparación del workshop (solo instructor).
├─ docs/
│  └─ architecture.html      ← diagrama de la arquitectura (abrí en el browser).
├─ Data/                     ← CSVs originales de Walmart (referencia; ya en BigQuery).
├─ CLAUDE.md                 ← contexto interno de trabajo (Claude Code).
└─ README.md                 ← este archivo.
```

---

## Prerequisitos

**Si sos participante del workshop:**

- Cuenta Google corporativa con acceso al proyecto `nv-workshop-qualitas`.
- Que el instructor ya te haya dado los roles IAM (`aiplatform.notebookExecutor`, `aiplatform.user`, `bigquery.jobUser`).
- Link al notebook (te lo pasa el instructor).
- Ganas de leer código con comentarios pedagógicos en cada celda.

**Si querés clonar el repo para leer o adaptarlo:**

- `git`, y opcionalmente Python 3.11+ si querés ejecutar el notebook fuera de Colab (necesitarías replicar el setup GCP — ver `colab/INSTRUCTOR_SETUP.md`).

---

## Cómo se corre (participante)

Todo el Lab vive en `colab/vertex_lab.ipynb`. **No instalás nada local** — abrís el link, seleccionás el runtime `qualitas-vertex-lab`, y corrés las celdas de arriba a abajo.

El notebook tiene **4 fases** que se corren en orden:

| Fase | Qué hace | Dónde corre | Tiempo |
|---|---|---|---|
| **0. Setup** | Config del participante, dependencias, auth implícita | Notebook (Colab) | ~2 min |
| **1. Experimentación** | Carga BQ, EDA, agregación semanal, fit AutoARIMA inline, métricas y plot | Notebook | ~2 min |
| **2. Pipeline** | Define los 4 componentes KFP, compila a JSON, submitea el job | Notebook → Vertex Pipelines | ~1 min submit |
| **3. Vertex AI** | Ver el DAG en la UI, clonar ejecución con nuevos params, llamar al endpoint | Consola GCP | ~5-10 min pipeline |
| **4. Cleanup** | Borrar endpoints propios (siguen cobrando si no los borrás) | Notebook | <1 min |

**Antes de arrancar:** cambiá `USER_ALIAS` en la celda 2 por tu alias (3-8 letras minúsculas, ej. `ana`, `juan2`). Todos los recursos que crees van a llevar ese prefijo — así 20 personas pueden correr en el mismo proyecto sin pisarse.

---

## Diagrama de arquitectura

Los 4 pasos del pipeline y cómo se conectan a los servicios de GCP:

```
BigQuery ──► [1. Preprocess] ──► [2. Train] ──► [3. Inference] ──► [4. Deploy]
              (parquet)          (model.joblib)   (metrics)         │
                    │                 │                             ▼
                    └─── artefactos ──┴─── Cloud Storage       Model Registry
                                                                    │
                                                                    ▼
                                                                Endpoint online
```

Diagrama HTML interactivo: [`docs/architecture.html`](docs/architecture.html) (abrilo local con doble click, o publicado en Artifact: https://claude.ai/code/artifact/d42ef65a-45fc-4876-9f54-2f11ab575cd0).

---

## Los 3 parámetros que después vas a poder cambiar

Cuando **clonás la ejecución** en la UI de Vertex (Fase 3), estos 3 son los que podés editar sin tocar código:

| Parámetro | Valores | Qué controla |
|---|---|---|
| `store_id` | 1–45 | Tienda a modelar. Cada corrida = un modelo independiente. |
| `freq` | `weekly` \| `monthly` | Granularidad temporal. Monthly agrega ventas del mes. |
| `horizon` | 4 \| 8 \| 12 | Períodos futuros a predecir (semanas o meses según `freq`). |

**Combinaciones sugeridas para experimentar:**

| store_id | freq | horizon | Qué probás |
|---|---|---|---|
| 1 | weekly | 4 | Default — arrancá acá. |
| 5 | monthly | 8 | Agregación mensual, horizonte medio. |
| 20 | weekly | 12 | Horizonte largo — MAPE debería subir. |
| 10 | monthly | 12 | Combinación agresiva para comparar. |

---

## Por qué AutoARIMA y no un modelo más "moderno"

Es una decisión pedagógica y práctica:

- **Corre en CPU sin dolor.** No necesita GPU, no baja gigabytes de pesos. El runtime `e2-standard-4` (2 cores físicos) le sobra.
- **Es interpretable.** Al terminar el fit ves `order=(p,d,q) × seasonal=(P,D,Q,m)` — sabés exactamente qué está haciendo el modelo. Los coeficientes de las exógenas te dicen cuánto impacta cada feature.
- **Con exógenas es competitivo para forecasting de retail.** Los picos anuales (Thanksgiving, Christmas, Super Bowl) se explican con la variable `IsHoliday`, no con la componente estacional — y eso es lo que hace que un modelo simple ande bien.
- **El foco del Lab está en la orquestación,** no en el estado del arte de forecasting. El pipeline KFP + Vertex es igualmente válido si mañana reemplazás AutoARIMA por Prophet, LightGBM, PatchTST, o un LLM tabular.

---

## Costo aproximado del Lab

Estimación **por participante × 2h de workshop** en `us-central1`:

| Recurso | Costo aprox. |
|---|---|
| Runtime Colab Enterprise (`e2-standard-4`) | ~$0.30 |
| Pipeline jobs (~5-10 min × 2-3 corridas) | ~$0.20 |
| Endpoint desplegado (`n1-standard-2`, 2h) | ~$0.20 |
| BigQuery queries | < $0.01 |
| Cloud Storage | < $0.01 |
| **Total participante** | **~$0.70** |
| **Total workshop (20 personas)** | **~$14** |

**Ojo:** si nadie corre la Fase 4 (Cleanup), los endpoints siguen cobrando **$0.10/hora cada uno** hasta que alguien los borre. Con 20 endpoints olvidados = ~$48/día.

---

## Rol de cada persona

- **Instructor:** seguí [`colab/INSTRUCTOR_SETUP.md`](colab/INSTRUCTOR_SETUP.md) una vez para preparar service accounts, permisos, runtime template, y subir el notebook a Colab Enterprise.
- **Participantes:** abrís el link del notebook, cambiás `USER_ALIAS`, corrés celdas. Ni siquiera necesitás `gcloud` local.

---

## Troubleshooting rápido

| Síntoma | Causa | Solución |
|---|---|---|
| `USER_ALIAS != "tualias"` assert falla | No cambiaste el alias | Cambialo en la celda 2 |
| `PermissionDenied` en BigQuery | Falta rol IAM | Pedile al instructor `bigquery.jobUser` |
| Pipeline queda en `PIPELINE_STATE_FAILED` | Ver logs del step rojo en la UI | Suele ser `packages_to_install` o auth de SA |
| Endpoint tarda >10 min en desplegar | Normal la primera vez | Esperá; si >15 min, mirá el step 4 en la UI |
| `endpoint.predict()` devuelve error de unpickling | `sklearn-cpu` no tiene `pmdarima` | **Es esperado** — el objetivo pedagógico del deploy se cumplió igual |
| Fase 4 dice "endpoint no encontrado" | Corriste cleanup dos veces | Nada que hacer, ya está borrado |

---

## Referencias

- **Modelo:** [`pmdarima`](https://alkaline-ml.com/pmdarima/) · AutoARIMA/SARIMAX · MIT License.
- **Dataset:** [Walmart Recruiting - Store Sales Forecasting](https://www.kaggle.com/competitions/walmart-recruiting-store-sales-forecasting) (Kaggle).
- **Vertex AI Pipelines:** https://cloud.google.com/vertex-ai/docs/pipelines/introduction
- **Kubeflow Pipelines v2 SDK:** https://www.kubeflow.org/docs/components/pipelines/v2/
- **Colab Enterprise:** https://cloud.google.com/colab/docs/introduction
- **SARIMAX theory:** [Hyndman & Athanasopoulos · Forecasting: Principles and Practice, Ch. 9](https://otexts.com/fpp3/arima.html)

---

## Licencia y créditos

Lab educativo desarrollado para Qualitas por NowVertical. Código bajo MIT.

Dataset original: Kaggle / Walmart. `pmdarima`: MIT License, Taylor G. Smith y contribuidores.
