# APP-PALABRIA: Architecture and Code Analysis

## 1. Application Components and Communication

APP-PALABRIA follows a **two-tier client-server architecture** with three main runtime components:

### Components

| Component | Technology | File(s) | Default Port |
|-----------|-----------|---------|-------------|
| **Backend** | FastAPI (Python) | `backend/main.py`, `backend/model.py`, `backend/db.py`, `backend/utils.py`, `backend/metrics.py` | 8000 |
| **Frontend** | Streamlit (Python) | `frontend/app.py` | 8501 |
| **Orchestrator** | Jupyter Notebook (Google Colab) | `APP_PALABRIA.ipynb` | N/A |

### Communication Flow

```
User (Browser)
    │
    ▼
ngrok public URL (HTTPS tunnel)
    │
    ▼
Streamlit Frontend (port 8501)
    │  HTTP REST (requests library)
    ▼
FastAPI Backend (port 8000)
    │
    ├──► SQLite Database (file-based)
    ├──► LLM Model (Mistral-7B, in-memory)
    └──► spaCy NLP Pipeline (es_core_news_lg)
```

- The **frontend** communicates with the **backend** via HTTP REST API calls using the Python `requests` library. The backend URL is configured through the `BACKEND_URL` environment variable (default: `http://localhost:8000`).
- The **backend** exposes CORS-enabled endpoints and handles all business logic: text processing, LLM inference, NLP analysis, metrics calculation, and database operations.
- A **JavaScript heartbeat** is injected into the Streamlit page, sending a POST to `/users/heartbeat` every 20 seconds directly from the browser to the backend, tracking session activity.
- Logout detection is handled client-side using `beforeunload` and `visibilitychange` browser events, which call `/users/logout` via `navigator.sendBeacon()`.

### Backend API Endpoints

| Method | Endpoint | Purpose |
|--------|----------|---------|
| `GET` | `/status/` | Check LLM model loading progress |
| `POST` | `/load/` | Trigger async model loading |
| `POST` | `/users/create` | Create a new user account |
| `POST` | `/users/login` | Log in an existing user |
| `POST` | `/users/logout` | Close user session and calculate duration |
| `POST` | `/users/heartbeat` | Keep-alive signal for session tracking |
| `POST` | `/process/` | Process an uploaded PDF file |
| `POST` | `/process_text/` | Process plain text input |
| `POST` | `/documents/{doc_id}/metrics` | Insert a metric for a document |
| `POST` | `/documents/{doc_id}/user_changes` | Update user-made correction count |
| `GET` | `/users/{username}/overview` | Retrieve aggregated user statistics |
| `GET` | `/users/{username}/documents` | List all documents for a user |
| `GET` | `/documents/{doc_id}/metrics` | Get metrics for a specific document |
| `GET` | `/users/{username}/weekly_activity` | Get 7-day activity breakdown |
| `DELETE` | `/documents/{doc_id}` | Delete a document and its metrics |

---

## 2. Database: Information Stored and Location

### Location

- **Default path**: `data/palabria.db` (relative to the project root)
- **Google Colab path**: `/content/drive/MyDrive/PALABRIA/data/palabria.db` (user's Google Drive)
- **Configurable**: Via the `DB_PATH` environment variable (set in `APP_PALABRIA.ipynb`, cell 4)
- **Configuration code**: `backend/db.py:9-21`

The database is **SQLite** with WAL (Write-Ahead Logging) journal mode enabled for better concurrent read performance.

### Schema (4 tables)

Defined in `backend/db.py:23-58`:

**Table `users`** — Registered users:
| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER PK | Auto-incremented user ID |
| `username` | TEXT UNIQUE | Username (alphanumeric, `_`, `-`, `.`, max 32 chars) |
| `created_at` | TEXT | Account creation timestamp |

**Table `documents`** — Processed documents:
| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER PK | Auto-incremented document ID |
| `user_id` | INTEGER FK | References `users.id` |
| `filename` | TEXT | Original file name |
| `uploaded_at` | TEXT | Upload timestamp |
| `text_hash` | TEXT | SHA-256 hash of the original text (duplicate detection) |

**Table `metrics`** — Per-document metrics (append-only, latest wins):
| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER PK | Auto-incremented metric ID |
| `document_id` | INTEGER FK | References `documents.id` |
| `metric_name` | TEXT | Metric identifier (e.g., `total_frases`) |
| `metric_value` | REAL | Numeric value |
| `created_at` | TEXT | Insertion timestamp |

**Table `usage_stats`** — User activity events:
| Column | Type | Description |
|--------|------|-------------|
| `id` | INTEGER PK | Auto-incremented event ID |
| `user_id` | INTEGER FK | References `users.id` |
| `event` | TEXT | Event type (`login`, `login_ts`, `heartbeat`, `session_duration`, `logout`, `pdf_uploaded`, `text_uploaded`) |
| `value` | REAL | Associated value (e.g., epoch timestamp for heartbeat, seconds for session duration) |
| `created_at` | TEXT | Event timestamp |

---

## 3. Prompts Used and Their Location

Two prompts are defined in `backend/model.py`:

### Prompt 1: Text Correction (`PROMPT_TEMPLATE`)
- **Location**: `backend/model.py:22-53`
- **Purpose**: Instructs the LLM to transform impersonal second-person singular ("tu") verbs into the impersonal "se" + third person construction in Spanish academic/scientific texts.
- **Template variable**: `[TEXTO]` is replaced with the user's input text.
- **Used by**: `_format_prompt()` at `backend/model.py:193-194`, called from `_generate_once()` at line 203.
- **Key rules in the prompt**:
  - Maintain the original verb tense
  - Maintain subject-verb agreement (singular/plural)
  - Do not change words, punctuation, or syntactic structure beyond what's necessary
  - No explanations or additional content
  - Maintain formal/academic/scientific register
- **Includes 6 Spanish-language examples** demonstrating the transformation.

### Prompt 2: Feedback Generation (`PROMPT_FEEDBACK`)
- **Location**: `backend/model.py:56-83`
- **Purpose**: Instructs the LLM to generate pedagogical feedback explaining the differences between the original and corrected text.
- **Template variables**: `[ORIGINAL]` and `[CORREGIDO]` are replaced with the original and corrected texts.
- **Used by**: `generate_feedback()` at `backend/model.py:117-127`.
- **Key rules**:
  - Explain only changes that actually appear in the corrected text
  - Do not mention errors that were not corrected
  - Do not invent errors
  - No lists or enumerations; write in 1-2 brief paragraphs
  - Maintain a clear, direct, professional, and pedagogical tone

Both prompts use the **Mistral instruction format**: `<s>[INST] <<SYS>> ... <</SYS>> ... [/INST]`.

---

## 4. What ngrok Is Used For

**ngrok** is used to expose the locally-running Streamlit frontend (port 8501) to the internet via a public HTTPS URL.

- **Location**: `APP_PALABRIA.ipynb`, cells 10-11
- **Why it's needed**: Google Colab instances run on remote virtual machines that are not directly accessible from the public internet. The Streamlit server binds to `localhost:8501` inside the Colab environment. ngrok creates a secure tunnel from a public URL (e.g., `https://9db1e3c95964.ngrok-free.app`) to that local port, allowing users to access the application from any browser.
- **How it works**:
  1. The user provides their personal ngrok authentication token (cell 10)
  2. `ngrok.connect(8501)` creates the tunnel (cell 11)
  3. The public URL is printed for the user to access
- **Library used**: `pyngrok`

---

## 5. What the Backend Does

The backend (`backend/main.py`) serves as the **application's core processing engine**. Its responsibilities:

1. **LLM Model Management**: Loads the Mistral-7B model asynchronously in a background thread, tracking progress (0-100%) so the frontend can display a loading bar. The model is loaded once and shared across all requests (singleton pattern with thread locking).

2. **Text Processing Pipeline** (triggered by `/process/` and `/process_text/`):
   - Extracts text from uploaded PDFs using `pdfplumber` (`backend/utils.py:9-17`)
   - Detects sentences with impersonal "tu" using spaCy morphological analysis (`backend/utils.py:54-75`)
   - Sends text to the LLM for correction (`backend/model.py:235-239`)
   - Generates pedagogical feedback using a second LLM prompt (`backend/model.py:117-127`)
   - Calculates text comparison metrics (`backend/metrics.py:35-38`)
   - Stores the document and all metrics in the SQLite database

3. **User Management**: Creates accounts, handles login/logout, tracks session activity through heartbeats, and calculates session duration with a 30-minute idle grace period (`backend/db.py:127-164`).

4. **Metrics & Analytics**: Computes and serves aggregated statistics per user (document counts, averages, percentages, weekly activity).

5. **Document Management**: CRUD operations on documents and their associated metrics.

---

## 6. Backend Technology

| Layer | Technology | Details |
|-------|-----------|---------|
| **Web Framework** | FastAPI | Async Python web framework with automatic OpenAPI docs |
| **ASGI Server** | Uvicorn | Runs on `127.0.0.1:8000` with `warning` log level |
| **Database** | SQLite 3 | WAL journal mode, foreign keys enabled |
| **LLM Inference** | PyTorch + Hugging Face Transformers | 4-bit NF4 quantization via `bitsandbytes` |
| **NLP** | spaCy (`es_core_news_lg`) | Spanish morphological analysis for verb person detection |
| **PDF Processing** | pdfplumber | Text extraction from PDF files |
| **Text Comparison** | rapidfuzz (Levenshtein) | Word-level edit distance calculation |
| **Middleware** | CORS (FastAPI) | All origins allowed (`*`) |
| **Concurrency** | Threading | Model loaded in daemon thread; thread-safe access via `threading.Lock` |

---

## 7. Frontend Technology

| Layer | Technology | Details |
|-------|-----------|---------|
| **Web Framework** | Streamlit | Python-based reactive web app framework |
| **Charts** | Altair | Declarative statistical visualization (weekly activity bar chart) |
| **Data** | Pandas | DataFrame operations for chart data |
| **PDF Generation** | FPDF | Creates downloadable corrected-text PDFs |
| **HTTP Client** | requests | Communication with the FastAPI backend |
| **Text Comparison** | rapidfuzz (Levenshtein) | Client-side word-level edit distance (duplicated from backend) |
| **Session Tracking** | Custom JavaScript | Injected via `st_html()` for heartbeat and logout detection |
| **Styling** | Custom CSS | Injected via `st.markdown(unsafe_allow_html=True)` |

### Frontend Features
- User authentication (login/create account) with sidebar controls
- Two input modes: PDF upload or plain text entry
- Real-time model loading progress bar
- Three read-only text displays: original, model output, feedback
- Editable text area for user corrections (auto-saves changes to backend)
- Per-document metrics display (4 metrics in 2x2 grid)
- Global statistics dashboard (6 overview metrics)
- Historical metric averages table
- Weekly activity chart (color-coded by session duration)
- Document history with expandable per-document metrics
- PDF download of corrected text
- Session tracking (JavaScript heartbeat every 20s)

---

## 8. Metrics: Types and Calculation

### Per-Document Metrics (stored in `metrics` table)

| Metric Name | How It's Calculated | Where |
|-------------|-------------------|-------|
| `total_frases` | Count of sentences from `split_into_sentences()`, which uses spaCy's sentence segmentation (`doc.sents`) | Calculated: `backend/main.py:125,179`. Sentence splitting: `backend/utils.py:19-22` |
| `frases_con_tu_impersonal` | Count of sentences containing verbs in 2nd person singular, detected via `posible_tu_impersonal()`. Uses spaCy morphological analysis: checks `Person=2` for finite verbs and `-te` enclitic for infinitives/gerunds | Calculated: `backend/main.py:126,180`. Detection: `backend/utils.py:24-75` |
| `cambios_propuestos_modelo` | Word-level Levenshtein distance between original text and LLM-corrected text, computed by `word_levenshtein_count()`. Text is first normalized (unicode quotes, dashes, ellipsis), split into word tokens, then compared using `rapidfuzz.distance.Levenshtein.distance()` | Calculated: `backend/main.py:127,181`. Function: `backend/metrics.py:35-38` |
| `cambios_realizados_usuario` | Initially set equal to `cambios_propuestos_modelo`. Updated when the user edits the corrected text in the frontend: the frontend computes `word_levenshtein_count(original, edited)` and POSTs the count to `/documents/{doc_id}/user_changes` | Initial: `backend/main.py:135,189`. Update endpoint: `backend/main.py:224-233`. Frontend calculation: `frontend/app.py:253-256,872,911` |

### Aggregated User Metrics (computed on-the-fly, not stored)

| Metric | Calculation | Where |
|--------|-----------|-------|
| Documents processed (`docs`) | `COUNT(*)` of user's documents | `backend/db.py:184-190` |
| Days in activity (`login_days`) | `COUNT(DISTINCT date(created_at))` where event is `login` | `backend/db.py:257-262` |
| Login count | `COUNT(*)` where event is `login` | `backend/db.py:249-255` |
| Average session time (`avg_session_seconds`) | `AVG(value)` where event is `session_duration` | `backend/db.py:264-269` |
| % docs with impersonal "tu" (`docs_with_tu_percent`) | (count of documents where `frases_con_tu_impersonal > 0`) / total documents * 100 | `backend/db.py:208-226` |
| % docs without user changes (`docs_no_changes_percent`) | (count of documents where `cambios_realizados_usuario = 0`) / total documents * 100 | `backend/db.py:228-247` |
| Historical metric averages (`avg_metrics`) | `AVG(metric_value)` grouped by `metric_name`, using only the latest value per document per metric | `backend/db.py:192-206` |

### Weekly Activity Metrics

| Metric | Calculation | Where |
|--------|-----------|-------|
| Daily session time | `SUM(value)` where event is `session_duration`, grouped by date, for the last 7 days | `backend/db.py:281-319` |
| Activity category | Categorical classification based on daily seconds: "No inici\u00f3 sesi\u00f3n" (0), "Hasta 5 min" (\u22645min), "Hasta 15 min" (\u226415min), "Hasta 30 min" (\u226430min), "M\u00e1s de 30 min" (>30min) | `backend/db.py:308-317` |

### Session Duration Calculation

Session duration is computed in `close_open_session()` (`backend/db.py:127-164`):
1. Finds the most recent `login_ts` event for the user
2. Checks if a `session_duration` already exists after that login (avoids double-counting)
3. Uses the last `heartbeat` timestamp as the session end if the idle time is within the grace period (1800 seconds = 30 minutes)
4. Clamps duration: minimum 10 seconds, maximum 12 hours
5. Inserts a `session_duration` event and a `logout` marker

---

## 9. Files Where Metrics Are Calculated

| File | Metrics Responsibility |
|------|----------------------|
| `backend/metrics.py:4-33` | `_normalize_for_diff()` — Text normalization before comparison |
| `backend/metrics.py:35-38` | `word_levenshtein_count()` — Core word-level Levenshtein distance function |
| `backend/utils.py:19-22` | `split_into_sentences()` — Sentence count via spaCy segmentation |
| `backend/utils.py:24-42` | `es_verbo_segunda_persona()` — 2nd person verb detection |
| `backend/utils.py:45-52` | `encontrar_verbos_segunda_persona()` — Finds 2nd person verbs in a sentence |
| `backend/utils.py:54-75` | `posible_tu_impersonal()` — Counts sentences with impersonal "tu" |
| `backend/main.py:124-135` | Metric computation and insertion for PDF processing |
| `backend/main.py:178-189` | Metric computation and insertion for text processing |
| `backend/main.py:224-233` | User changes update endpoint |
| `backend/db.py:174-179` | `insert_metric()` — Stores metrics in the database |
| `backend/db.py:181-279` | `get_user_overview()` — Aggregated statistics computation |
| `backend/db.py:281-319` | `get_user_weekly_activity()` — Weekly activity computation |
| `frontend/app.py:221-256` | `_normalize_for_diff()` and `word_levenshtein_count()` — Duplicated in frontend for real-time user edit tracking |
| `frontend/app.py:872` | Real-time `cambios_realizados_usuario` calculation as the user edits |

---

## 10. Which LLM Is Used

**Model**: `mistralai/Mistral-7B-Instruct-v0.3`

- **Defined at**: `backend/model.py:20`
- **Provider**: Mistral AI
- **Size**: 7 billion parameters
- **Type**: Instruction-tuned causal language model
- **Version**: v0.3

### Loading Configuration (`backend/model.py:137-177`)

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `load_in_4bit` | `True` | Enable 4-bit quantization to reduce memory |
| `bnb_4bit_quant_type` | `"nf4"` | NormalFloat 4-bit quantization type |
| `bnb_4bit_use_double_quant` | `True` | Double quantization for further memory savings |
| `bnb_4bit_compute_dtype` | `bfloat16` (CUDA) / `float16` (CPU) | Compute precision |
| `device_map` | `"auto"` | Automatic device placement (GPU/CPU) |
| `trust_remote_code` | `True` | Allow execution of model-specific code |

### Inference Configuration (`backend/model.py:198-226`)

| Parameter | Value | Purpose |
|-----------|-------|---------|
| `max_new_tokens` | 512 (correction) / 300 (feedback) | Maximum output length |
| `do_sample` | `False` | Greedy decoding (no randomness) |
| `temperature` | `0.0` | Deterministic output |
| `max_length` | 4096 | Maximum input token length |
| Padding | `pad_token = eos_token` | Handles padding for batch processing |

### Model Loading Progress Stages

The model loads asynchronously in a daemon thread with progress tracking:
1. **5%** — Initialization
2. **20%** — NF4 quantization config preparation
3. **40%** — Tokenizer loading
4. **75%** — Model weights loading (heaviest step)
5. **95%** — Finalization
6. **100%** — Ready for inference
