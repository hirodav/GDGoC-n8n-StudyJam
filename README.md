# GDGoC n8n Study Jam - David Karuna Guldi

Tugas n8n AI & Automation Study Jam, GDG on Campus Universitas Widyatama.

| Pertemuan | Workflow | Bukti |
| :---: | :--- | :--- |
| P1 | [P1_David_Karuna_Guldi.json](Pertemuan-01/P1_David_Karuna_Guldi.json) | [P1_David_Karuna_Guldi.png](Pertemuan-01/P1_David_Karuna_Guldi.png) |
| P2 | [P2_David_Karuna_Guldi.json](Pertemuan-02/P2_David_Karuna_Guldi.json) | [P2_David_Karuna_Guldi.png](Pertemuan-02/P2_David_Karuna_Guldi.png) |
| P3 | [P3_David_Karuna_Guldi.json](Pertemuan-03/P3_David_Karuna_Guldi.json) | [P3_David_Karuna_Guldi.png](Pertemuan-03/P3_David_Karuna_Guldi.png) |

- **P1 (Webhook Aspirasi)**: Webhook (POST) → Edit Fields → Respond to Webhook.
- **P2 (Otak AI Gemini — AI Persona Generator)**: Webhook (POST) → Edit Fields → Google Gemini (`Message a model`, Retry On Fail) → Respond to Webhook.
- **P3 (Logika Flow Control — Smart Review Desk)**: Input Webhook (POST) → Format Input → Reviewer (Gemini Classifier) → Klasifikasi (Switch 4 kategori + Fallback) → 4 jalur cabang (`POSITIF` + Kode Voucher, `NETRAL`, `NEGATIF`, `SPAM`) → Respond to Webhook (JSON 6 field).

Tidak ada API key atau kredensial rahasia di dalam seluruh file workflow.
