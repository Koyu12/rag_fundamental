# Roadmap RAG — 7 Hari

Data: dokumentasi FastAPI. Tool: `uv`. Semua komponen ditulis sendiri sebelum memakai library.

## Aturan Latihan

- Tulis setiap komponen sendiri dulu, baru bandingkan dengan library.
- Tidak ada perubahan tanpa angka eval sebelum dan sesudah.
- Setiap fase dicatat di `NOTES.md`: apa yang dicoba, hasilnya, dan alasannya.
- Kalau buntu, tanyakan konsepnya, jangan minta kodenya.

---

## Hari 1 — Setup + Ingestion

- [ ] `git init`, lalu `uv init`
- [ ] Buat `.gitignore` berisi `.venv/`, `.env`, `__pycache__/`, `data/`
- [ ] `uv add sentence-transformers numpy`
- [ ] Commit `pyproject.toml` dan `uv.lock`
- [ ] `git clone https://github.com/fastapi/fastapi ../fastapi-src`
- [ ] Salin 30 file `.md` dari `../fastapi-src/docs/en/docs/` ke `data/raw/`
- [ ] `src/ingest.py`: tulis `load_docs(folder) -> list[dict]` (teks + nama file)
- [ ] `src/ingest.py`: tulis `chunk(text, size, overlap) -> list[str]`
- [ ] Jalankan `uv run src/ingest.py`, lalu print jumlah chunk dan 3 contoh chunk
- [ ] Periksa chunk dengan mata: apakah terpotong di tengah kalimat atau code block? Catat di `NOTES.md`

**Pahami:** kenapa dokumen perlu di-chunk, dan apa fungsi overlap.
**Selesai jika:** semua dokumen ter-chunk, dan kamu bisa print chunk mana pun beserta sumbernya.

## Hari 2 — Embedding + Storage Manual

- [ ] Embed semua chunk dengan `SentenceTransformer("BAAI/bge-small-en-v1.5")`
- [ ] Simpan vektor ke `data/embeddings.npy` dan metadata ke `data/chunks.json`
- [ ] Ingestion idempotent: jangan embed ulang kalau dokumen tidak berubah (pakai hash isi)
- [ ] Cek dimensi vektor dan apakah vektornya sudah ternormalisasi

**Pahami:** apa itu embedding, kenapa teks yang mirip punya vektor yang dekat, dan bagaimana model embedding dipilih.
**Selesai jika:** file embedding + metadata tersimpan dan bisa di-load ulang.

## Hari 3 — Retrieval + Generation

- [ ] `src/retrieve.py`: tulis `search(query, k) -> list[dict]` dengan cosine similarity numpy manual
- [ ] Coba 5 query, lalu nilai: apakah chunk yang terambil relevan?
- [ ] `uv add` satu client LLM (`anthropic` atau `openai`). API key disimpan di `.env`, jangan di kode
- [ ] `src/generate.py`: susun prompt (instruksi + context + pertanyaan), panggil LLM
- [ ] Prompt mewajibkan sitasi sumber dan jawaban "tidak tahu" kalau context tidak cukup
- [ ] CLI: `uv run src/ask.py "pertanyaan"` menampilkan jawaban + sumber
- [ ] Print jumlah token input/output per query

**Pahami:** struktur prompt RAG, kenapa context diperlakukan sebagai data (bukan instruksi), dan dari mana cost per query berasal.
**Selesai jika:** CLI bisa tanya-jawab dengan sumber yang benar.

## Hari 4 — Evaluasi (WAJIB sebelum eksperimen)

- [ ] Tulis 15 pertanyaan di `eval/questions.jsonl` (`question`, `answer`, `source_file`)
  - [ ] 10 pertanyaan fakta langsung
  - [ ] 3 pertanyaan yang menggabungkan beberapa bagian dokumen
  - [ ] 2 pertanyaan yang jawabannya tidak ada di data
- [ ] `src/eval.py`: hitung recall@k (apakah `source_file` benar masuk top-k?)
- [ ] Tambahkan MRR
- [ ] Nilai jawaban: manual dulu, lalu coba LLM-as-judge
- [ ] Satu perintah `uv run src/eval.py` mencetak tabel skor
- [ ] Simpan skor baseline di `NOTES.md`

**Pahami:** kenapa retrieval dan generation diukur terpisah, dan cara melacak jawaban salah ke penyebabnya.
**Selesai jika:** ada skor baseline yang bisa diulang.

## Hari 5 — Eksperimen

Ubah satu variabel per eksperimen, ukur, lalu catat.

- [ ] Ukuran chunk: bandingkan 2 variasi (misal 500 vs 1000 karakter)
- [ ] Chunking berdasarkan heading Markdown vs fixed-size
- [ ] Variasi top-k
- [ ] `uv add rank_bm25`, lalu buat keyword search BM25
- [ ] Gabungkan BM25 + vector dengan RRF (tulis RRF sendiri)
- [ ] Reranker cross-encoder (misal `BAAI/bge-reranker-base`), lalu ukur akurasi dan latency
- [ ] Tabel perbandingan semua eksperimen di `NOTES.md`

**Pahami:** kenapa keyword search masih dibutuhkan, cara kerja RRF, dan trade-off reranker (lebih akurat tapi lebih lambat).
**Selesai jika:** konfigurasi terbaik dipilih berdasarkan angka, dan alasannya bisa dijelaskan.

## Hari 6 — Production Dasar

- [ ] `docker-compose.yml` berisi Postgres + `pgvector`
- [ ] Pindahkan storage dari `.npy` ke tabel pgvector (chunk, metadata, vektor)
- [ ] `uv add fastapi uvicorn psycopg pgvector`
- [ ] Endpoint `POST /query`, dan `POST /ingest` (opsional)
- [ ] Semua config (model, k, DB URL) lewat env var
- [ ] Log per request: query, chunk yang terambil, token in/out, latency, estimasi cost
- [ ] Timeout + retry dengan backoff untuk panggilan LLM
- [ ] Jalankan ulang eval terhadap versi pgvector: skornya harus sama dengan versi numpy

**Pahami:** kenapa vector DB dipakai (index, skala, filter metadata), apa saja yang perlu dilog, dan di mana cost terbesar.
**Selesai jika:** `docker compose up` jalan, `/query` menjawab, dan setiap request tercatat lengkap.

## Hari 7 — Cadangan + Review

- [ ] Kejar tugas yang tertinggal
- [ ] Tulis ulang seluruh flow RAG dari ingatan di `NOTES.md`, tanpa melihat kode
- [ ] Ambil 3 jawaban yang salah, lalu jelaskan penyebabnya dengan bukti log dan skor
- [ ] Rapikan `README.md`: cara menjalankan, arsitektur, hasil eval

**Selesai jika:** kamu bisa menjelaskan kenapa sebuah jawaban salah, dan membuktikannya dengan data.

---

## Minggu 2 (opsional)

- [ ] Query rewriting (model kecil/murah)
- [ ] Eval otomatis di CI setiap ada perubahan
- [ ] Guard prompt injection dari isi dokumen
- [ ] Data PDF: UU Indonesia dari JDIH, lalu bandingkan dampak parsing terhadap skor
- [ ] Caching: embedding query + jawaban yang sama, dan prompt caching
- [ ] Bandingkan dengan LangChain/LlamaIndex: apa yang mereka sembunyikan?
