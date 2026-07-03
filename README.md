# WAF Attack Detection — Machine Learning Classifier

A machine learning-based Web Application Firewall (WAF) that classifies HTTP payloads into attack categories such as **SQLi, XSS, SSTI, LFI, RCE/Shell, NoSQL Injection, and CRLF Injection**, with a custom web UI for testing payloads in real time.

## Overview

This project uses a character-level TF-IDF vectorizer combined with a Logistic Regression classifier to detect malicious payloads and classify them by attack type. The model is trained on a merged dataset combining multiple attack-type sources, cleaned and deduplicated for consistency.

## Features

- Multi-class classification of common web attack payloads
- Custom-built web interface (UI) for submitting and testing payloads
- Merged and cleaned dataset pipeline (EDA + preprocessing scripts included)
- Trained with scikit-learn (`TfidfVectorizer` + `LogisticRegression`)
- Evaluation via accuracy, precision, recall, F1-score, and confusion matrix

## Attribution

This project is based on and adapted from an existing WAF payload-classification approach (model architecture: character n-gram TF-IDF + Logistic Regression pipeline). We modified the training pipeline, retrained the model on our own merged/cleaned dataset, and built a completely custom UI from scratch.

If you are the original author of the base notebook/approach this project was adapted from and would like explicit credit/linking here, please open an issue or contact us — we're happy to add a direct reference.

## Tech Stack

- Python, pandas, scikit-learn
- matplotlib / seaborn (EDA & visualization)

## How It Works

1. Individual attack-type datasets (SQLi, XSS, SSTI, LFI, Shell, NoSQL, CRLF) are merged and cleaned (`EDA.py`).
2. Labels are normalized (`edit.py`).
3. A TF-IDF + Logistic Regression pipeline is trained on the merged dataset (`train.py`).
4. The trained model is saved (`waf_model.sav`) and served through the custom web application for real-time payload classification.

## Team

This is a graduation project built by a multi-track team. Each member owned a self-contained module (see [Project Structure](#project-structure) below).

### 🔴 Cyber Security Track
| Name | Folder | Responsibility |
|---|---|---|
| Ahmed | `Ahmed_Cyber` | WAF Core Engine + 15 OWASP Detection Rules |
| Tahseen | `Tahseen_Cyber` | Rate Limiting + IP Firewall + Blacklist |
| Yousef | `Yousef_Cyber` | VirusTotal API + Telegram Alerts + Logs |

### 🤖 AI Track
| Name | Folder | Responsibility |
|---|---|---|
| **Menna Elzayat** | `Menna_AI` | **ML Model Training (TF-IDF + Logistic Regression)** |
| Noran | `Noran_AI` | Dataset + Sanity Check + False Positive Reduction |

### ⚙️ Backend Track
| Name | Folder | Responsibility |
|---|---|---|
| Sandy | `Sandy_Backend` | Flask Routes + Auth + Session Management |
| Moaz | `Moaz_Backend` | Database (SQLite) + Settings + Export Logs |

### 🎨 Frontend Track
| Name | Folder | Responsibility |
|---|---|---|
| Shahd | `Shahd_Frontend` | Dashboard + WAF Test Page + Base Template |
| Malak | `Malak_Frontend` | Login + All Pages + CSS + JS |

## Project Structure

```
WAF_Team_Project/
│
├── Ahmed_Cyber/
│   ├── README.md
│   ├── app.py
│   └── my_code/
│       └── detection_engine.py     ← 15 OWASP rules + before_request
│
├── Tahseen_Cyber/
│   ├── README.md
│   ├── blacklist.txt
│   ├── trusted_ips.txt
│   ├── attacker_log.csv
│   └── my_code/
│       └── rate_limit_firewall.py  ← Config + block/unblock + rate limit
│
├── Yousef_Cyber/
│   ├── README.md
│   ├── security.log
│   ├── attack_log.csv
│   └── my_code/
│       └── vt_telegram_logs.py     ← VirusTotal + Telegram + log routes
│
├── Menna_AI/                         ← Menna Elzayat's module
│   ├── README.md
│   ├── waf_model.sav
│   └── my_code/
│       └── model_training.py        ← Pipeline + TF-IDF + LR + evaluation
│
├── Noran_AI/
│   ├── README.md
│   ├── attack_log.csv
│   └── my_code/
│       └── dataset_sanity_check.py  ← Training data + sanity check logic
│
├── Sandy_Backend/
│   ├── README.md
│   ├── app.py
│   ├── users.db
│   └── my_code/
│       └── auth_routes.py           ← login/logout/session/decorators
│
├── Moaz_Backend/
│   ├── README.md
│   ├── users.db
│   └── my_code/
│       └── db_settings_export.py    ← init_db + settings + export + delete
│
├── Shahd_Frontend/
│   ├── README.md
│   └── templates/
│       ├── base.html
│       ├── dashboard.html
│       └── waf_test.html
│
└── Malak_Frontend/
    ├── README.md
    ├── templates/
    │   ├── login.html
    │   ├── blacklist.html
    │   ├── trusted.html
    │   ├── check_ip.html
    │   ├── settings.html
    │   └── manage_users.html
    └── static/
        ├── style.css
        ├── main.js
        └── logo.png
```

## Disclaimer

This project is intended for **educational and defensive security research purposes only**. Do not use it to attack systems you do not have explicit permission to test.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
