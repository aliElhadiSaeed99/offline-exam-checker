# On-Premise Exam Checker with an Edge-Optimized LLM (ML Project 5)

An offline system that checks Lebanese University entrance exams (English and French) and their answer keys.
It extracts the questions, lets a local language model answer each one 3 times, compares the English and French
versions, and produces a colour-coded review sheet for the professor. The project report (design and results) was submitted on Moodle.

## Folder contents

| Folder / file | What it is |
|---|---|
| `notebook*.ipynb` | The six Jupyter notebooks, to run in order (see below) |
| `dataset/`, `outputs/` | Not included in this repository: the exams and answer keys are the professor's material (submitted on Moodle). The notebooks find them automatically when they are in the same folder |
| `requirements.txt` | Python libraries |

## The notebooks (run in this order)

| Notebook | What it does | Needs a GPU / Ollama? |
|---|---|---|
| `notebook1_dataset.ipynb` | Word exams + Excel keys → `outputs/dataset.json` | no (needs `pandoc`) |
| `notebook1b_pdf_exams.ipynb` | Typed and scanned PDF exams → adds PDF questions to `dataset.json` (OCR with a local vision-language model) | yes |
| `notebook2_llm_solver.ipynb` | Local LLM (Qwen2.5 7B, 4-bit) answers every question 3 times | yes |
| `notebook3_translation_checker.ipynb` | English/French translation-error classifiers (data augmentation, 5 models, GroupKFold) | no |
| `notebook4_key_checker.ipynb` | Trust classifier, planted-errors test, review sheet | no |
| `notebook5_edge_comparison.ipynb` | Compares 4 local models: accuracy, speed, GPU memory | yes |

**Our full results are in the `outputs/` folder submitted on Moodle.** Notebooks 3 and 4 run in a few minutes from these saved outputs, without any
GPU. The model runs (Notebooks 1b, 2 and 5) took about 15 minutes, 5 hours and 1.5 hours on our laptop GPU (RTX 3060, 6 GB).

**Notebook 1b:** set `QUICK_TEST = False` at the top to process all pages. It then uses the saved transcriptions in
`outputs/ocr/` instead of reading the scans again (`QUICK_TEST = True` only reads the first 2 pages of each scanned exam,
as a quick check).

The notebooks find the `dataset/` folder automatically (they search the current folder and the usual user folders) and write
to `outputs/` in the current folder.

## Why it runs locally

The project requirement is **on-premise** processing: exams are confidential, so no cloud AI service is used. The models run
on our own GPU through [Ollama](https://ollama.com), a free program that serves language models locally.

## Running on your own computer

1. Install Python 3.10+ and `pip install -r requirements.txt`
2. Install [pandoc](https://pandoc.org) (for Notebook 1) and [Ollama](https://ollama.com) (for Notebooks 1b, 2, 5)
3. Download the models once:
   ```
   ollama pull qwen2.5:7b-instruct
   ollama pull qwen3.5:4b
   ollama pull qwen2.5:3b-instruct
   ```
4. Open the notebooks in Jupyter and run them in order (Kernel → Restart & Run All). Each long run saves after every
   question, so it can be stopped and resumed.

## Running on Google Colab

1. Upload this folder (or the zip) to Colab and unzip it in `/content`, so that `dataset/`, `outputs/` and the notebooks are
   reachable from the working folder.
2. **Notebooks 3 and 4:** run them directly; they only need the files in `outputs/`.
3. **Notebooks 1, 1b, 2 and 5:** choose a GPU runtime (Runtime → Change runtime type → T4 GPU) and run this cell first to install
   pandoc and Ollama, start the server and download the models (these steps follow Ollama's standard Linux installation; we ran
   the project locally, not on Colab):
   ```python
   !apt-get -qq install -y pandoc zstd
   !curl -fsSL https://ollama.com/install.sh | sh
   !pip -q install pymupdf openpyxl
   import subprocess, time
   subprocess.Popen(["ollama", "serve"])
   time.sleep(10)
   !ollama pull qwen2.5:7b-instruct
   !ollama pull qwen3.5:4b
   ```
   Then run the notebooks as usual. A full Notebook 2 run takes several hours; set `QUICK_TEST = 10` at the top of Notebook 2
   to try it on 10 questions first.

## Main results

- 1,340 questions extracted (17 of 17 exam files match their answer keys); overall solver accuracy 54% (language 68%, chemistry 42%)
- When all 3 votes agree the model is right 70% of the time, at 1 of 3 only 21%
- Translation checker: F1 ≈ 0.86, all 4 known translation errors found
- Planted wrong keys: 96% reach the human reviewer
- Real errors found: two questions whose English and French versions ask opposite things (Biology 2024 Q35, Biology 2023 Q28),
  a wrong Planck constant in both English Chemistry 2024 exams, duplicate option letters, an impossible key ("Z")
