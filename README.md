# Hi, I'm Muhammet Hanifi Dikici 👋

**Mechanical Engineer** · M.Sc. (thesis) student at **İstanbul University-Cerrahpaşa**

I combine **engineering analysis** — finite element analysis, mechanical vibrations and energy systems — with **data analytics & machine learning** to build models that are both physically grounded and data-driven. On the side, I build small, privacy-friendly **open-source Python tools** that run entirely on your own computer.

- 🔩 **Structural analysis:** ANSYS Mechanical & MAPDL (APDL) — ASME VIII-2 stress linearization, limit analysis, mesh convergence (GCI)
- 📈 **Mechanical vibrations:** FFT, PSD and SRS signal analysis
- ☀️ **Energy systems:** bifacial PV modelling, view-factor models, techno-economic analysis
- 🤖 **Machine learning:** XGBoost, Random Forest, LSTM and neural networks for engineering and tabular data
- 🗄️ **Data engineering:** SQL, ETL and data warehouse work with Oracle Data Integrator
- 🧰 **Tooling:** command-line Python tools for documents, media, privacy and LLM workflows

## 🛠️ Tech Stack

![ANSYS](https://img.shields.io/badge/ANSYS-Mechanical%20%7C%20APDL-FFB71B?style=flat-square)
![MATLAB](https://img.shields.io/badge/MATLAB-Simulink-0076A8?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-337AB7?style=flat-square)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square&logo=opencv&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=flat-square&logo=jupyter&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat-square)
![Oracle ODI](https://img.shields.io/badge/Oracle-Data%20Integrator-F80000?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)

## 🚀 Featured Engineering Projects

### ☀️ [Light from the Ground — Bifacial PV & Ground Albedo](https://github.com/hanifidikici/g-ne-paneli) · [Live site](https://hanifidikici.github.io/g-ne-paneli/)
How ground surface type changes the annual yield and return on investment of bifacial PV plants.
- Original 2D view-factor model, validated against **pvlib** and **NREL bifacialvf** (±0.5% on the front side)
- 14,400-scenario dataset (12 provinces × 150 geometries × 8 albedos); six ML models compared — best ANN: **test R² = 0.9986**, unseen province R² = 0.988
- Bifacial gain ranges from 3.5% (asphalt) to 17.9% (fresh snow); interactive investment calculator on the site

`Python` `pvlib` `scikit-learn` `PVGIS` `Chart.js`

### 🔩 [Reactor Head FEA — Bolted Flat Closure](https://github.com/hanifidikici/reakt-r) · [Live site](https://hanifidikici.github.io/reakt-r/)
Finite element analysis of the bolted flat closure head of a nuclear pressure vessel.
- ANSYS Workbench model compared with two models rebuilt in **MAPDL (APDL)**: bolted/gasketed vs. integral head
- Linearized stresses per **ASME VIII-2 Part 5**, limit analysis (TES / TI), normalization series and **GCI**
- Interactive 3D result viewer (von Mises, σ1, displacement)

`ANSYS Mechanical` `APDL` `JavaScript`

### 🏠 [Heating & Cooling Load Prediction with GBM](https://github.com/hanifidikici/Heating-Cooling-Load-Prediction-with-GBM)
Regression of building heating and cooling loads with Gradient Boosting.

`Python` `Jupyter` `Gradient Boosting`

## 🧰 Open-Source Tools

Single-purpose Python tools, MIT licensed. They work offline wherever possible, so your files never leave your computer.

| Tool | What it does |
|---|---|
| [belge-tarayici](https://github.com/hanifidikici/belge-tarayici) | Turns a phone photo of a document into a flat, shadow-free PDF with one command (OpenCV, offline) |
| [token-diyet](https://github.com/hanifidikici/token-diyet) | Shrinks command output, logs and JSON before they are sent to an LLM — a single-file tool |
| [wiki-humanizer](https://github.com/hanifidikici/wiki-humanizer) | Finds and cleans AI-writing patterns in Turkish and English text, based on Wikipedia's *Signs of AI writing* |
| [ders-dokum](https://github.com/hanifidikici/ders-dokum) | Transcribes lecture recordings with timestamps and finds the minute a word was said (Whisper) |
| [foto-iz](https://github.com/hanifidikici/foto-iz) | Shows and removes location, time and device metadata from photos without losing quality |
| [link-bak](https://github.com/hanifidikici/link-bak) | Inspects a suspicious link without opening it and points out the real site and the fake part |
| [abonelik-avcisi](https://github.com/hanifidikici/abonelik-avcisi) | Finds subscriptions and silent price increases in a bank statement |
| [sohbet-ozeti](https://github.com/hanifidikici/sohbet-ozeti) | Builds a year-in-review summary from WhatsApp chats; messages stay on your computer |

## 📚 Learning Resources

Interactive, from-scratch study sites (in Turkish) that I build and maintain — all collected at **[hanifidikici.github.io](https://hanifidikici.github.io/)**.

| Site | Topic |
|---|---|
| [APDL 2D Çizim Rehberi](https://hanifidikici.github.io/apdl-2d-cizim/) | Learning Ansys MAPDL by drawing three 2D parts step by step |
| [ANSYS Mesh Rehberi](https://hanifidikici.github.io/ansys-mesh-rehberi/) | Element types, mesh quality metrics and convergence |
| [Sonlu Elemanlar Çalışma Defteri](https://hanifidikici.github.io/sonlu-elemanlar/) | FEM fundamentals and the direct formulation |
| [Mühendislik Matematiği I](https://hanifidikici.github.io/muhendislik-matematigi-1/) | Vector calculus in 16 lessons with interactive 3D figures |

## 🇹🇷 Hakkımda

Makine mühendisiyim ve İstanbul Üniversitesi-Cerrahpaşa'da tezli yüksek lisans yapıyorum. Sonlu elemanlar analizi (ANSYS), mekanik titreşim ve enerji sistemleri alanındaki mühendislik bilgimi veri analitiği ve makine öğrenmesiyle birleştiriyorum. Boş zamanlarımda belgeler, fotoğraflar, gizlilik ve yapay zekâ iş akışları için bilgisayarda çalışan açık kaynak Python araçları geliştiriyorum.

## 📫 Contact

📧 hanifidikici16@gmail.com
