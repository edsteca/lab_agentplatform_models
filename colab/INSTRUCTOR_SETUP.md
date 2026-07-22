# Setup del instructor — Colab Enterprise

Pasos que **vos (instructor) hacés una sola vez** para dejar todo listo antes del workshop. Los 20 participantes solo abren el notebook y corren celdas.

Todos los comandos van en PowerShell / Cloud Shell. Requerís ser **Owner** o **Project IAM Admin** del proyecto.

---

## Prerequisitos

- Proyecto GCP: `nv-workshop-qualitas` con **billing habilitado**.
- CSVs de Walmart cargados a BigQuery (`walmart_sales.train`, `.features`, `.stores`, `.test`).
- gcloud CLI autenticado como tu cuenta de instructor.

Verificá:

```powershell
gcloud config get-value project
```

Si no imprime `nv-workshop-qualitas`:

```powershell
gcloud config set project nv-workshop-qualitas
```

---

## Paso 1 — Habilitar APIs

```powershell
gcloud services enable aiplatform.googleapis.com storage.googleapis.com bigquery.googleapis.com notebooks.googleapis.com
```

---

## Paso 2 — Crear bucket de artefactos

```powershell
gcloud storage buckets create gs://nv-workshop-qualitas-vertex-lab --location=us-central1 --uniform-bucket-level-access
```

Si ya existe, ignora el error.

---

## Paso 3 — Crear la service account del Lab

```powershell
gcloud iam service-accounts create sa-vertex-lab --project=nv-workshop-qualitas --display-name="Vertex AI Pipeline Lab SA" --description="SA que ejecuta el pipeline AutoARIMA del hands-on Lab"
```

Otorgarle los 4 roles que el pipeline necesita:

```powershell
gcloud projects add-iam-policy-binding nv-workshop-qualitas --member="serviceAccount:sa-vertex-lab@nv-workshop-qualitas.iam.gserviceaccount.com" --role="roles/aiplatform.user" --condition=None --quiet
```

```powershell
gcloud projects add-iam-policy-binding nv-workshop-qualitas --member="serviceAccount:sa-vertex-lab@nv-workshop-qualitas.iam.gserviceaccount.com" --role="roles/storage.objectAdmin" --condition=None --quiet
```

```powershell
gcloud projects add-iam-policy-binding nv-workshop-qualitas --member="serviceAccount:sa-vertex-lab@nv-workshop-qualitas.iam.gserviceaccount.com" --role="roles/bigquery.dataViewer" --condition=None --quiet
```

```powershell
gcloud projects add-iam-policy-binding nv-workshop-qualitas --member="serviceAccount:sa-vertex-lab@nv-workshop-qualitas.iam.gserviceaccount.com" --role="roles/bigquery.jobUser" --condition=None --quiet
```

---

## Paso 4 — Permitir que Vertex impersone la SA

Sin esto, cuando lanzás pipelines actuando como `sa-vertex-lab` desde otra SA (por ejemplo la del runtime), Vertex rechaza el impersonation.

```powershell
$PROJECT_NUMBER = gcloud projects describe nv-workshop-qualitas --format="value(projectNumber)"
```

```powershell
gcloud iam service-accounts add-iam-policy-binding sa-vertex-lab@nv-workshop-qualitas.iam.gserviceaccount.com --project=nv-workshop-qualitas --member="serviceAccount:service-$PROJECT_NUMBER@gcp-sa-aiplatform.iam.gserviceaccount.com" --role="roles/iam.serviceAccountTokenCreator" --condition=None --quiet
```

---

## Paso 5 — Runtime template de Colab Enterprise

Los 20 participantes van a levantar runtimes desde este template. El template ejecuta el runtime **actuando como `sa-vertex-lab`**, por lo que no necesitan permisos IAM adicionales para lanzar pipelines.

Desde la consola:

1. **Vertex AI → Colab Enterprise → Runtime templates → CREATE**.
2. Rellenar:
   - **Display name:** `qualitas-vertex-lab`
   - **Region:** `us-central1`
   - **Machine type:** `e2-standard-4` (4 vCPU / 16 GB — AutoARIMA entra cómodo, no requiere GPU)
   - **Disk:** 100 GB standard
   - **Service account:** `sa-vertex-lab@nv-workshop-qualitas.iam.gserviceaccount.com`
   - **Idle shutdown:** 30 min
3. **CREATE**.

---

## Paso 6 — Subir el notebook

Desde la consola:

1. **Vertex AI → Colab Enterprise → Notebooks → IMPORT**.
2. Subir `colab/vertex_lab.ipynb`.
3. Guardarlo en `us-central1`.
4. Copiar el link del notebook (tipo `https://console.cloud.google.com/vertex-ai/colab/notebooks/…?project=nv-workshop-qualitas`).

Este link es el que compartís con los 20.

---

## Paso 7 — Dar acceso a los participantes

Cada participante necesita **3 roles**:

- `roles/aiplatform.notebookExecutor` — abrir y correr notebooks en Colab.
- `roles/aiplatform.user` — llamar a la API de Vertex desde el notebook.
- `roles/bigquery.jobUser` — para la query de BigQuery de la Fase 1 (si la corren desde su usuario y no desde la SA del runtime; con runtime SA ya la cubre).

**Batch para todos con lista separada por comas** (reemplazá los mails):

```powershell
$EMAILS = @("juan@empresa.com","maria@empresa.com","pedro@empresa.com")
foreach ($e in $EMAILS) {
  foreach ($r in "roles/aiplatform.notebookExecutor","roles/aiplatform.user","roles/bigquery.jobUser") {
    gcloud projects add-iam-policy-binding nv-workshop-qualitas --member="user:$e" --role=$r --condition=None --quiet | Out-Null
  }
  Write-Host "grants ok para $e"
}
```

**Mejor con un Google Group** (más escalable: agregar/quitar gente es instantáneo, sin re-correr grants):

```powershell
$GROUP = "qualitas-vertex-lab@nowvertical-es.com"
foreach ($r in "roles/aiplatform.notebookExecutor","roles/aiplatform.user","roles/bigquery.jobUser") {
  gcloud projects add-iam-policy-binding nv-workshop-qualitas --member="group:$GROUP" --role=$r --condition=None --quiet
}
```

---

## Paso 8 — Smoke test

**Corré el notebook vos mismo antes del workshop.** Usá `USER_ALIAS = "test1"`. Deberías ver:

- Fase 1: fit de AutoARIMA en 20-60s, MAE/RMSE/MAPE razonables, plot con predichas siguiendo la real
- Fase 2: pipeline compila y submitea, el link a Vertex AI abre el DAG
- Fase 3: el pipeline termina verde en ~5-10 min, modelo aparece en Registry, endpoint desplegado
- Fase 4: cleanup borra tu endpoint

Si algo falla, resolvelo antes que los 20 lo peguen.

---

## Paso 9 — Compartir con los participantes

Mensaje sugerido para Slack/email:

```
Workshop Vertex AI · Qualitas

Abrí este link: <URL del notebook en Colab Enterprise>

1. Arriba a la derecha: seleccioná el runtime "qualitas-vertex-lab"
   y esperá que arranque (~1 min).
2. Cambiá USER_ALIAS al principio (3-8 letras, tu alias).
3. Corré las celdas de arriba a abajo.

Diagrama de arquitectura para referencia:
<link al artifact/docs/architecture.html>

Duración: 60-90 min. Al final corran la Fase 4 (Cleanup) o van a dejar
endpoints costando.
```

---

## Checklist final

- [ ] Billing habilitado
- [ ] APIs habilitadas (aiplatform, storage, bigquery, notebooks)
- [ ] Bucket `gs://nv-workshop-qualitas-vertex-lab` creado
- [ ] Data en BigQuery verificada (train~421k, features~8k, stores=45)
- [ ] SA `sa-vertex-lab` creada con 4 roles
- [ ] Vertex Service Agent puede impersonar `sa-vertex-lab`
- [ ] Runtime template `qualitas-vertex-lab` creado apuntando a la SA
- [ ] Notebook subido a Colab Enterprise
- [ ] 20 participantes con `notebookExecutor` + `aiplatform.user` + `bigquery.jobUser`
- [ ] Smoke test corrido con `USER_ALIAS="test1"` end-to-end
- [ ] Budget alert configurado (~$50 para el workshop)
- [ ] Link del notebook + diagrama enviado a los participantes
