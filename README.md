<div align="center">

# SPAM//SCAN

**An explainable spam and scam checker for Indian SMS and e-mail (English, Hinglish and Hindi).**

Paste a message. You get a verdict (Spam, Unsure or Not spam), the reason for it, the scam rules that fired, and the words that pushed the score up or down.

[![Live demo](https://img.shields.io/badge/live%20demo-spam--scan.onrender.com-46E3B7?logo=render&logoColor=white)](https://spam-scan.onrender.com)
[![Python](https://img.shields.io/badge/python-3.12%2B-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![Flask](https://img.shields.io/badge/flask-3.x-000000?logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![scikit-learn](https://img.shields.io/badge/scikit--learn-1.9.1-F7931E?logo=scikitlearn&logoColor=white)](https://scikit-learn.org/)
[![License: MIT](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**[Try the live demo](https://spam-scan.onrender.com)** · [Quick start](#quick-start) · [Deployment](#deployment) · [How it works](#how-it-works) · [Results](#results) · [Limitations](#limitations) · [Documentation](#documentation)

<img src="docs/images/verdict-spam-skull.png" alt="SPAM//SCAN flagging a fake SBI KYC message as Spam, with three red flags and a neon skull" width="820">

</div>

> [!IMPORTANT]
> SPAM//SCAN is an educational project, not a security product. A "Not spam" verdict is not a guarantee.
> Never share an OTP, UPI PIN or card details, and never pay through a link in a message, whatever the verdict says.
> If you have been defrauded in India, call **1930** or report it at [cybercrime.gov.in](https://cybercrime.gov.in).

---

## Features

- **Three verdicts, not two.** The result is *Spam*, *Unsure* or *Not spam*, with a sentence that explains how it was decided. An ML score between 35% and 65% counts as uncertain.
- **Machine learning you can inspect.** TF-IDF word 1–2 grams plus character 3–5 grams feed a logistic regression with **470,995 features**. Every word is highlighted by how much it pushed the score, and the exact contribution of each top feature is listed.
- **15 named red-flag rules for Indian scams:** UPI PIN to *receive* money, KYC/SIM block threats, parcel fees, "digital arrest", fake customer care, CEO fraud/BEC, job registration fees, emergency money requests, electricity disconnection, kidnap/sextortion extortion, prize claims, OTP requests, look-alike domains, brand/link mismatches and suspicious links. Each rule shows the exact text it matched.
- **8 safe signals for genuine alerts.** These recognise the format of bank debit/credit alerts, UPI confirmations, OTP notices, courier updates, official e-challans, KYC-complete notices and expense approvals, plus links that go only to an official domain. They are switched off by any red flag, payment request, PIN/OTP request, short link or non-official link.
- **Official-domain check.** There is a hand-checked allowlist of **96 official domains** (banks, UPI apps, telecoms, couriers, shops and government), and any `*.gov.in`, `*.nic.in`, `*.bank.in` or `.sbi` address counts as official. Look-alikes such as `hdfcbnk.com`, `1cici.co`, `hdfcbank.com.evil.xyz` and `onlinesbi.sbi@evil.xyz` are caught.
- **Works with messy text.** It handles misspellings (`u won 1 milion dolars`), Hinglish (`account band ho jayega`) and Devanagari Hindi.
- **Cyberpunk "hacker" UI.** The interface has a boot sequence, Matrix rain, a live scan log and a **Threat Matrix** of 18 example categories (83 example messages). There is also a random-payload button (or press <kbd>R</kbd>), optional Web Audio sound effects, and a neon skull, angel or ghost for each verdict. It respects *reduced motion*.
- **Transparency page** at `/how-it-works`, generated from `metrics.json`. It lists the datasets, per-dataset test scores, probe results, the strongest features, every rule and the full domain allowlist.
- **JSON API** (`POST /api/predict`) that returns everything the UI shows.
- **Runs locally and offline, or online.** No external CDNs, fonts or trackers are used, and the app doesn't store your messages. A [live demo](https://spam-scan.onrender.com) runs on Render.

## Screenshots

| Threat Matrix with the Gray zone drawer open | Not spam: genuine alert with an official link |
|---|---|
| <img src="docs/images/threat-matrix-gray.png" alt="Threat Matrix grid of 18 category tiles, with the Gray zone drawer open" width="420"> | <img src="docs/images/verdict-notspam-angel.png" alt="A genuine HDFC debit alert marked Not spam, with the neon angel" width="420"> |
| **Unsure: borderline message (ghost)** | **How it works page** |
| <img src="docs/images/verdict-unsure-ghost.png" alt="A Netflix payment-failed message marked Unsure, with the ghost" width="420"> | <img src="docs/images/how-it-works.png" alt="The how-it-works transparency page" width="420"> |

<details>
<summary>Mobile screenshots</summary>

| Spam | Not spam | Unsure | Gray zone |
|---|---|---|---|
| <img src="docs/images/mobile-spam-skull.png" alt="Mobile: Spam verdict" width="190"> | <img src="docs/images/mobile-notspam-angel.png" alt="Mobile: Not spam verdict" width="190"> | <img src="docs/images/mobile-unsure-ghost.png" alt="Mobile: Unsure verdict" width="190"> | <img src="docs/images/mobile-gray-zone.png" alt="Mobile: Threat Matrix with Gray zone" width="190"> |

</details>

## Quick start

You need **Python 3.12 or newer** (`requirements.txt` pins numpy 2.5 and scipy 1.18, which need 3.12+). It was tested with Python 3.13 and scikit-learn 1.9.1. The trained model (`model.joblib`, about 8 MB) is in the repository, so you **don't** need to train anything.

```bash
git clone https://github.com/Rishabh-bgp/spam-scan.git
cd spam-scan
```

| OS | One-step start |
|----|----------------|
| macOS / Linux | `./run.sh` |
| Windows | `run.bat` (double-click it, or run it in Command Prompt) |

Then open **http://127.0.0.1:5000**. The script creates `.venv`, installs `requirements.txt` and starts the server. It only trains a model if `model.joblib` is missing.

<details>
<summary>Manual setup</summary>

**macOS / Linux**

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py                       # http://127.0.0.1:5000
PORT=8000 python app.py             # another port
```

**Windows (PowerShell)**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1          # or: .venv\Scripts\activate.bat in cmd
pip install -r requirements.txt
python app.py
$env:PORT=8000; python app.py       # another port
```

If PowerShell blocks the activate script, run `Set-ExecutionPolicy -Scope CurrentUser RemoteSigned` once, or skip activation and call `.venv\Scripts\python.exe app.py`.

</details>

Try it from the command line:

```bash
curl -s -X POST http://127.0.0.1:5000/api/predict \
     -H "Content-Type: application/json" \
     -d '{"text": "Your SBI account will be blocked today, update KYC"}'
# -> "verdict": "spam", ML 63.7% plus the medium kyc_block rule (see docs/API.md)
# The same works against the live demo: https://spam-scan.onrender.com/api/predict
```

Problems? See [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md). Port 5000 is taken by AirPlay Receiver on many Macs.

## Project structure

```text
spam-scan/
├── app.py                 # Flask app: UI, /how-it-works, /api/predict, /api/health, /api/model-info
├── explain.py             # exact per-feature explanations + the final verdict logic (decide)
├── redflags.py            # 15 red-flag rules and 8 safe signals (hand-written, readable regexes)
├── domains.py             # official-domain allowlist (96), link parsing, look-alike detection
├── textnorm.py            # text normalisation shared by training and serving
├── train.py               # trains the model, evaluates per dataset + probes, writes model.joblib + metrics.json
├── prepare_data.py        # downloads the 7 public datasets and builds data/combined.csv.gz
├── probes.py              # 167 hand-written robustness probes + 43 domain-matcher cases
├── examples.json          # Threat Matrix gallery: 18 categories, 83 messages (fake numbers/links)
├── metrics.json           # metrics written by train.py (shown on /how-it-works)
├── model.joblib           # trained scikit-learn pipeline (scikit-learn 1.9.1, ~8 MB)
├── templates/             # index.html, how.html, base_style.html, fx.html (no external assets)
├── requirements.txt       # pinned runtime deps: scikit-learn 1.9.1, numpy, scipy, joblib, flask, gunicorn
├── requirements-data.txt  # + pandas, pyarrow (only to rebuild the dataset)
├── run.sh / run.bat       # one-step local setup and start
├── render.yaml            # Render Blueprint for the live demo (free web service, gunicorn)
├── Dockerfile             # generic production image (python:3.13-slim + gunicorn), plus .dockerignore
├── docs/                  # detailed documentation + images/ (screenshots)
├── .github/               # issue templates
├── README.md · CHANGELOG.md · CONTRIBUTING.md · SECURITY.md · LICENSE
└── data/                  # (git-ignored) combined.csv.gz and raw downloads, created by prepare_data.py
```

## Deployment

The live demo at **[spam-scan.onrender.com](https://spam-scan.onrender.com)** runs on Render's free plan from [`render.yaml`](render.yaml): one gunicorn worker, a health check on `/api/health`, and an auto-deploy on every push to `main`. The free plan has **512 MB of RAM** and **sleeps after about 15 idle minutes**, so the first visit after that takes around a minute.

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/Rishabh-bgp/spam-scan)

Prefer containers? The generic [`Dockerfile`](Dockerfile) runs on any Docker host:

```bash
docker build -t spam-scan . && docker run --rm -p 8000:8000 spam-scan   # http://127.0.0.1:8000
```

[docs/DEPLOY.md](docs/DEPLOY.md) covers Render, Docker, the production server settings and troubleshooting, and explains why Hugging Face Spaces isn't used (it needs a PRO plan for Docker Spaces).

## How it works

There are two independent parts. A **machine-learning model** gives a spam probability, and **hand-written rules** look for known scam patterns and genuine-alert formats. A small, fixed decision procedure combines them, so the reason for a verdict can always be stated in one sentence.

```mermaid
flowchart LR
    A["Message text"] --> N["Normalise<br/>URL, email, phone, money and number placeholders"]
    N --> W["TF-IDF word 1-2 grams"]
    N --> C["TF-IDF char_wb 3-5 grams"]
    W --> LR["Logistic Regression<br/>P(spam)"]
    C --> LR
    A --> RF["Red-flag rules<br/>12 high, 2 medium,<br/>kyc_block high or medium"]
    A --> SS["Safe signals<br/>8 genuine-alert formats"]
    A --> DM["domains.py<br/>allowlist and look-alikes"]
    DM --> RF
    DM --> SS
    RF --> SS
    LR --> V{"Verdict logic"}
    RF --> V
    SS --> V
    V --> OUT["Spam / Unsure / Not spam<br/>+ reason, highlights, top features"]
```

**Verdict logic** (`explain.decide`, thresholds `UNSURE_LOW = 0.35`, `UNSURE_HIGH = 0.65`):

1. **No red flag fired and a safe signal applies:**
   - alert format **plus** an official link gives **Not spam**, even if the ML score is very high;
   - otherwise, an ML score **≥ 95%** gives **Unsure**, and anything lower gives **Not spam**.
2. ML **≥ 65%** → **Spam**.
3. Any **high** red flag → **Spam**. Rules override the ML score.
4. A **medium** red flag and ML **≥ 35%** → **Spam**.
5. ML between **35% and 65%** → **Unsure**.
6. A **medium** red flag with ML < 35% → **Unsure**.
7. Otherwise → **Not spam**.

The full decision diagram is in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md). The rules are explained one by one in [docs/RULES.md](docs/RULES.md).

## Results

All numbers come from `metrics.json`, written by `train.py`. Each of the 7 datasets is split 80/20 (stratified, seed 42). The model is trained on the 80% (48,554 messages) and tested on the held-out 20% (12,142 messages) at a 50% threshold. I re-ran the held-out evaluation on the shipped `model.joblib`, and it reproduces these figures exactly.

| Test set | n | Accuracy | Precision | Recall | F1 |
|---|---:|---:|---:|---:|---:|
| **All** | 12,142 | **0.981** | 0.985 | 0.967 | **0.976** |
| SMS (UCI + Indian + Hindi) | 2,836 | 0.974 | 0.943 | 0.929 | 0.936 |
| E-mail (Enron + SpamAssassin) | 7,175 | 0.979 | 0.989 | 0.964 | 0.976 |
| `india_sms` | 401 | 0.985 | 0.967 | 0.993 | 0.980 |
| `india_2011` (English + Hinglish) | 387 | 0.969 | 0.995 | 0.943 | 0.968 |
| `hindi_mt` (machine-translated Hindi) | 1,022 | 0.966 | 0.882 | 0.833 | 0.857 |

**Hand-written robustness probes** (`probes.py`, never used for training): 167 messages in 13 groups.

| | ML model alone (P ≥ 0.5) | ML + rules (final verdict) |
|---|---:|---:|
| Original 12 groups (138 probes) | 108 / 138 | **131 / 138** (5 of the 7 misses are *Unsure*) |
| Official-domain group (29 probes) | 19 / 29 | **28 / 29** (the miss is *Unsure*) |
| **All 167 probes** | 127 / 167 (76%) | **159 / 167 (95%)** (6 of the 8 misses are *Unsure*) |
| Domain-matcher unit cases | | **43 / 43** |

> [!NOTE]
> The rules were written while looking at these probes, so the "ML + rules" column is **optimistic**. The "ML alone" column is the fairer test of the model.
> Per-group scores and the full list of misses are in [docs/TESTING.md](docs/TESTING.md).

## Limitations

These are known weaknesses. Please read them before trusting a verdict.

- **Genuine alerts without a link often come back *Unsure*.** There's very little public data of genuine Indian transactional SMS, so the ML model scores many real bank and UPI alerts at 95% or more. The safe signals can then only lower them to Unsure, not Not spam. Example: the HDFC debit alert without a link scores 100% and comes back Unsure.
- **Some formats aren't covered and become false positives.** "Please complete your periodic KYC update by visiting your nearest branch" scores 99.5% with the ML model and is marked **Spam**.
- **Typo-heavy promotional spam gets missed.** `Hot singels in ur area want to met u tonite, reply YES` is marked *Not spam* (22%). `Claime ur reward now!! limted time ofer` only reaches *Unsure*.
- **The ML model alone is much weaker than the full system** on modern Indian scams. It catches 0 of 4 emergency-money gallery examples and 1 of 4 CEO-fraud examples on its own, and the rules do the work there.
- **The probe scores are optimistic**, because the rules and the probes were written together.
- **The domain allowlist is hand-made.** A genuine domain that's missing from it but contains a brand name (a bank's sister company, a new campaign site) is flagged as a look-alike.
- **Non-Latin look-alike letters aren't caught.** This covers punycode/IDN homoglyphs such as a Cyrillic "а" in `pаypal.com`. Brand names in the link *path* (`evil.xyz/hdfcbank.com`) and bare IP-address links aren't caught by the look-alike rule either.
- **Old and thin data.** The e-mail corpora are from about 2000–2005. There are only a few hundred real Hinglish messages, and the Devanagari Hindi data is machine-translated, which shows in its lower F1 (0.857).
- **Bag of n-grams.** The model doesn't understand intent. "I won the match" and "you won a prize" share words.

## Roadmap

These are ideas, not promises. Contributions are welcome.

- [ ] Collect consented, anonymised **genuine Indian transactional SMS** to cut false positives at the source.
- [ ] Detect **IDN/punycode homoglyphs** and IP-address links in `domains.py`.
- [ ] Calibrate probabilities (for example with `CalibratedClassifierCV`) and re-tune the Unsure band.
- [ ] Move the probes into a `pytest` suite with CI on GitHub Actions.
- [ ] Add a separate, *untouched* test set for the rules so their real-world precision can be measured.
- [x] Production deployment: gunicorn, a Dockerfile and a live demo on Render.
- [ ] Add more languages and scripts (Bengali, Tamil, Marathi...) and more real Hinglish data.

## Documentation

| Page | What's inside |
|---|---|
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Components, request flow, the exact verdict logic, how explanations and highlights are computed |
| [MODEL.md](docs/MODEL.md) | Datasets, normalisation, features, classifier, training, evaluation and how to retrain |
| [RULES.md](docs/RULES.md) | Every red-flag rule and safe signal, the domain allowlist and look-alike matching, and how to add your own |
| [API.md](docs/API.md) | Every route, with request/response schemas and real captured responses |
| [TESTING.md](docs/TESTING.md) | Probe groups, current scores, misses and how to add probes |
| [UI.md](docs/UI.md) | Threat Matrix, Random Payload, SFX, the skull/angel/ghost, the Gray zone, deep links and accessibility |
| [DEPLOY.md](docs/DEPLOY.md) | The live Render deployment, Deploy to Render, Docker, production settings and deployment troubleshooting |
| [FAQ.md](docs/FAQ.md) | Common questions |
| [TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Port in use, scikit-learn version mismatch, Mac background process, and more |
| [CONTRIBUTING.md](CONTRIBUTING.md) · [CHANGELOG.md](CHANGELOG.md) · [SECURITY.md](SECURITY.md) | How to help, version history, responsible use |

## Contributing

Bug reports, **false positives and false negatives** (with personal details removed), new rules, new official domains and new probes are all welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) and the issue templates.

## License

The code is released under the [MIT License](LICENSE) © 2026 Er. Rishabh Aryan.

The training datasets are **not** part of this repository and keep their own licences (see below). `model.joblib` is a model trained on them. If you plan to redistribute it or use it commercially, check the dataset licences first, because two of them are GPL.

## Author

**Author · Scholar Profile:** [Rishabh Aryan](https://rishabh-bgp.github.io/scholar-profile/)

**Er. Rishabh Aryan**, M.Tech student in Artificial Intelligence and Data Science, IIIT Bhagalpur.
GitHub: [@Rishabh-bgp](https://github.com/Rishabh-bgp)

## Acknowledgements

The model is trained only on real, public datasets. Thanks to their authors:

| Key | Dataset | Messages after de-dup (spam / ham) | Licence |
|---|---|---|---|
| `sms` | [UCI SMS Spam Collection](https://archive.ics.uci.edu/dataset/228/sms+spam+collection), Almeida & Gómez Hidalgo (2011) | 5,129 (629 / 4,500) | CC BY 4.0 |
| `enron` | [Enron-Spam, preprocessed CSV by M. Wiechmann](https://github.com/MWiechmann/enron_spam_data), from the corpus by Metsis, Androutsopoulos & Paliouras (2006) | 30,089 (14,537 / 15,552) | GPL-3.0 (CSV repository). Original corpus: see source |
| `spamassassin` | [Apache SpamAssassin public corpus](https://spamassassin.apache.org/old/publiccorpus/) | 5,785 (1,677 / 4,108) | No explicit licence. Its readme says copyright stays with the original senders; see source |
| `deysi` | [Deysi/spam-detection-dataset](https://huggingface.co/datasets/Deysi/spam-detection-dataset) (Hugging Face) | 10,653 (5,498 / 5,155) | Apache-2.0 |
| `india_sms` | [Indian Telecom SMS Spam Collection](https://github.com/junioralive/india-spam-sms-classification) by junioralive | 2,001 (728 / 1,273) | MIT |
| `india_2011` | IIIT-Delhi crowdsourced Indian SMS (Yadav, Kumaraguru, Goyal, Gupta & Naik, 2011), via a [GitHub mirror](https://github.com/princebari/-SMS-Spam-Classification-on-Indian-Dataset-A-Crowdsourced-Collection-of-Hindi-and-English-Messages) | 1,932 (965 / 967) | Not stated in the mirror; see source |
| `hindi_mt` | [SMS Spam Multilingual Collection](https://huggingface.co/datasets/dbarbedillo/SMS_Spam_Multilingual_Collection_Dataset) (Hindi column, UCI SMS machine-translated) | 5,107 (630 / 4,477) | GPL (as tagged on Hugging Face) |

Licences were checked on the source pages in October 2026. Please confirm them at the source before reusing any dataset.

Also built with [scikit-learn](https://scikit-learn.org/), [Flask](https://flask.palletsprojects.com/), [NumPy](https://numpy.org/) and [joblib](https://joblib.readthedocs.io/). The skull, angel and ghost are original inline SVGs.

## 🔗 Other repositories by Rishabh Aryan

| Repository | Description | Live |
|---|---|---|
| [100-days-of-python](https://github.com/Rishabh-bgp/100-days-of-python) | My original, offline, no-API-key solutions to all 100 projects of the 100 Days of Code Python bootcamp curriculum… | — |
| [Agentic-Engineering-Ebook](https://github.com/Rishabh-bgp/Agentic-Engineering-Ebook) | Agentic Engineering is a practical notebook-book on specifying, generating, verifying, and refining multi-tenant… | — |
| [beed-ml-study](https://github.com/Rishabh-bgp/beed-ml-study) | Provenance audit and leakage-aware benchmark of seizure-type classifiers on the Bangalore EEG Epilepsy Dataset — IIT… | — |
| [boston-house-price-prediction](https://github.com/Rishabh-bgp/boston-house-price-prediction) | Boston house price prediction with machine learning: scikit-learn gradient boosting, repeated K-fold CV, race… | [open](https://rishabh-bgp.github.io/boston-house-price-prediction/) |
| [Brain-Computer-Interfaces-and-Cognitive-Computing-An-Introduction](https://github.com/Rishabh-bgp/Brain-Computer-Interfaces-and-Cognitive-Computing-An-Introduction) | Brain–computer interfaces (BCIs) link neural activity to external devices, translating brain signals via algorithms… | — |
| [brain-tumor-mri-classification](https://github.com/Rishabh-bgp/brain-tumor-mri-classification) | Brain tumour MRI classification (glioma, meningioma, pituitary, no tumour): near-duplicate audit of the Kaggle… | [open](https://rishabh-bgp.github.io/brain-tumor-mri-classification/) |
| [building-a-virtual-cell-in-python](https://github.com/Rishabh-bgp/building-a-virtual-cell-in-python) | A cell has a normal gene-activity pattern. Knock out one gene and that pattern changes. This project trains a small… | — |
| [california-house-price-prediction](https://github.com/Rishabh-bgp/california-house-price-prediction) | California house price prediction with machine learning: scikit-learn gradient boosting, repeated K-fold and spatial… | [open](https://rishabh-bgp.github.io/california-house-price-prediction/) |
| [Chronic-Kidney-Disease-Stage-Identification-in-HIV-Infected-Patients-Using-Supervised-ML](https://github.com/Rishabh-bgp/Chronic-Kidney-Disease-Stage-Identification-in-HIV-Infected-Patients-Using-Supervised-ML) | ML is transforming Chronic Kidney Disease (CKD) detection in HIV patients, catching early asymptomatic stages to… | — |
| [cobratate](https://github.com/Rishabh-bgp/cobratate) | Cobratate, an esoteric imperative programming language. Tate-flavored syntax, ordinary semantics, and a Python… | [open](https://rishabh-bgp.github.io/cobratate/) |
| [coda-synth](https://github.com/Rishabh-bgp/coda-synth) | CoDA-Synth: stylometric detection of LLM-rewritten dark-web documents with sparse TF-IDF + LinearSVC. Research lab,… | [open](https://shale-ember-delta-kite.grok.me/) |
| [IIT-ROPAR-GENAI-FOUNDATIONS](https://github.com/Rishabh-bgp/IIT-ROPAR-GENAI-FOUNDATIONS) | Free open-source Generative AI foundations ebooks (2026) covering Claude, Grok, Gemini, Cursor, OpenAI and more —… | — |
| [iris-classification](https://github.com/Rishabh-bgp/iris-classification) | Iris flower classification in Python: scikit-learn model comparison, tuning and evaluation, FastAPI /predict API,… | [open](https://rishabh-bgp.github.io/iris-classification/) |
| [kbc-game](https://github.com/Rishabh-bgp/kbc-game) | Kaun Banega Crorepati (KBC) quiz game for the terminal in Python: 16-question prize ladder, safe levels and 4… | — |
| [knn-classifier](https://github.com/Rishabh-bgp/knn-classifier) | Simple K-Nearest Neighbors classifier on the classic Iris dataset using scikit-learn. Loads data, trains the model,… | — |
| [linear-regression-model-](https://github.com/Rishabh-bgp/linear-regression-model-) | Supervised linear regression on the scikit-learn diabetes dataset. A single feature (BMI) is used to predict… | — |
| [logistic-regression](https://github.com/Rishabh-bgp/logistic-regression) | This graduate capstone applies multi-class logistic regression to the Iris dataset. It includes EDA, stratified… | — |
| [logistics-website-capstone](https://github.com/Rishabh-bgp/logistics-website-capstone) | Logistics website capstone: Kargonaut Logistics, a premium freight site mixing claymorphism, glassmorphism and… | [open](https://rishabh-bgp.github.io/logistics-website-capstone/) |
| [lovelight-leap](https://github.com/Rishabh-bgp/lovelight-leap) | 💖 Lovelight Leap: a love-themed 2D platformer in vanilla JS canvas. 4 worlds, a boss you cheer up, original… | [open](https://rishabh-bgp.github.io/lovelight-leap/) |
| [machine-learning-part-1](https://github.com/Rishabh-bgp/machine-learning-part-1) | Machine learning in Python with scikit-learn: heart disease classification and medical insurance cost regression… | — |
| [machine-learning-part-2](https://github.com/Rishabh-bgp/machine-learning-part-2) | Computer vision with YOLO11: detection, segmentation, pose & potato leaf disease classification | — |
| [machine-learning-part-3](https://github.com/Rishabh-bgp/machine-learning-part-3) | Road damage detection with YOLO11: potholes, cracks & manholes, in-browser demo | [▶ open](https://rishabh-bgp.github.io/machine-learning-part-3/) |
| [Meeting-of-Machines-Consumer-Agents-Seller-Agents-and-Hidden-Fulfilment-Risk-in-Online-Retail](https://github.com/Rishabh-bgp/Meeting-of-Machines-Consumer-Agents-Seller-Agents-and-Hidden-Fulfilment-Risk-in-Online-Retail) | Agentic commerce lets shopping and seller agents place orders without showing operational truth. This IS case argues… | — |
| [morocco-city-aware-load-forecasting](https://github.com/Rishabh-bgp/morocco-city-aware-load-forecasting) | City-aware short-term load forecasting and peak detection on high-resolution Moroccan smart-meter data (5 zones).… | — |
| [NIELIT-DATA-SCIENCE](https://github.com/Rishabh-bgp/NIELIT-DATA-SCIENCE) | Hands-on NumPy, Pandas, and Matplotlib Jupyter notebooks for the NIELIT Data Science curriculum — practical,… | — |
| [NIELIT-MACHINE-LEARNING-PROJECTS](https://github.com/Rishabh-bgp/NIELIT-MACHINE-LEARNING-PROJECTS) | Nineteen end-to-end machine learning projects: classification, regression, clustering, and recommendation, with… | — |
| [NIELIT-PYTHON-](https://github.com/Rishabh-bgp/NIELIT-PYTHON-) | Open-source Python teaching notebooks: a language reference and five capstone programs, with detailed documentation.… | — |
| [pan-cancer-classification](https://github.com/Rishabh-bgp/pan-cancer-classification) | Leakage, equivalence, conformal reliability and data efficiency on the UCI TCGA Pan-Cancer RNA-Seq dataset — IIT… | — |
| [Predicting-Hot-Events-in-the-Early-Period-through-Bayesian-Model-for-Social-Networks](https://github.com/Rishabh-bgp/Predicting-Hot-Events-in-the-Early-Period-through-Bayesian-Model-for-Social-Networks) | This notebook details the implementation and evaluation of a Bayesian perspective Early stage Event Prediction… | — |
| [prediction-as-power](https://github.com/Rishabh-bgp/prediction-as-power) | Laboratory and working paper on prediction as power in European electricity markets. A DE-like hourly simulator… | — |
| [real-estate-valuation-taiwan](https://github.com/Rishabh-bgp/real-estate-valuation-taiwan) | Taiwan real estate valuation (Xindian, New Taipei): house price per ping prediction with scikit-learn gradient… | [open](https://rishabh-bgp.github.io/real-estate-valuation-taiwan/) |
| [snakes-and-ladders](https://github.com/Rishabh-bgp/snakes-and-ladders) | 🐍🪜 Original Snakes & Ladders browser game: hand-drawn SVG snakes and ladders, 3D dice, 2-4 humans or bots, sound,… | [open](https://rishabh-bgp.github.io/snakes-and-ladders/) |
| [vedic-math-hybrid-kt](https://github.com/Rishabh-bgp/vedic-math-hybrid-kt) | Hybrid Vedic Math AI: rule-based sutras (Urdhva-Tiryagbhyam, Nikhilam, Yavadunam) plus RF classifier that cleans… | — |
| [wind-turbine-power-model](https://github.com/Rishabh-bgp/wind-turbine-power-model) | Single-turbine power curves + wind-farm simulation. Weibull wind stats, hourly NASA-style speed data, and… | — |
| [zoo-website-capstone](https://github.com/Rishabh-bgp/zoo-website-capstone) | Capstone project: a fictional zoo website built twice — a beginner-style simple version and a cinematic advanced… | [open](https://rishabh-bgp.github.io/zoo-website-capstone/) |
