# Azərbaycan dili üçün ASR (Common Voice)

Bu repo Azərbaycan dili üçün ASR pipeline qurur: baza inferens, WER/CER qiymətləndirmə və kiçik dataset üzərində fine‑tuning. İş axını əsasən notebook‑larda verilir, nəticələr isə `report.pdf` və `results\` qovluğunda toplanır.

## Layihə strukturu
- `part_a\part_a_inference.ipynb` — baza model ilə transkripsiya və ilkin qiymətləndirmə (A1–A3)
- `part_b\part_b_finetuning.ipynb` — fine‑tuning və müqayisə (B1–B3)
- `results\` — ölçmə cədvəlləri və qrafiklər (`b3\`, `whisper-az-finetuned\`)
- `report.pdf` — Hissə C analitik hesabatı
- `cv-corpus-25.0-2026-03-09\` — Common Voice dataseti (AZ alt qovluğu daxil)

## Environment tələbləri
- Python **3.10+**
- **FFmpeg** (audio faylların oxunması üçün, sistem PATH‑da olmalıdır)
- Fine‑tuning üçün **GPU (CUDA)** tövsiyə olunur; CPU‑da proses xeyli uzun çəkə bilər
- Common Voice AZ üçün kifayət qədər disk sahəsi (bir neçə GB)

## Modellər və parametrlər
- **Baza (A hissəsi):** `openai/whisper-medium`, dil: `azerbaijani`, task: `transcribe`
- **Fine‑tuning (B hissəsi):** `openai/whisper-small`
  - Epoch: 5, LR: 1e-5, batch size: 16
  - Ən yaxşı checkpoint: **checkpoint‑42** (val WER ən aşağı)

## Nəticələr (WER/CER)
| Mərhələ | Model | WER (%) | CER (%) |
| --- | --- | ---: | ---: |
| A (baseline) | whisper‑medium | 45.71 | 12.45 |
| B3 (base) | whisper‑small | 65.05 | 20.61 |
| B3 (fine‑tuned) | whisper‑small (checkpoint‑42) | 53.67 | 15.83 |

**Fine‑tuning müqayisəsi:** WER **‑11.38 pp**, CER **‑4.77 pp** yaxşılaşma.

## Quraşdırma
1. Python mühiti yaradın:
   ```
   python -m venv venv
   .\venv\Scripts\activate
   ```
2. Lazımi kitabxanaları requirements.txt vasitəsilə yükləyin:
   ```
   pip install -r requirements.txt
   ```
3. Dataseti `cv-corpus-25.0-2026-03-09\az` qovluğuna yerləşdirin (Common Voice AZ).
   - Qovluqda ən azı `validated.tsv` və `clips\` olmalıdır.

## İstifadə
- **Hissə A:** `part_a\part_a_inference.ipynb`
- **Hissə B:** `part_b\part_b_finetuning.ipynb`

Notebook‑ları Jupyter/VS Code ilə açıb celləri ardıcıllıqla run edə bilərsiniz.
Yaradılan nəticələr `results\` qovluğuna yazılır; yekun analitik hesabat `report.pdf`‑dır.

## Qeydlər
- `results\` qovluğu yeni ölçmələrə görə yenilənə bilər.
