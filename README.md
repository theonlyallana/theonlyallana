# Hi, I'm Andrew Allan 👋

**Battery Engineer · Space Power Systems · Systems Engineering (MBSE)**

I'm a battery engineer with an MSc in Space Science & Engineering from UCL (Merit). I build open, fully explained simulations of space power systems from public data, and I'm growing my systems engineering practice through model based work: requirements, architecture and verification in SysML v2. My long term aim is to contribute to the next generation of space exploration.

I previously worked at **Jaguar Land Rover** (Sep 2024 to Nov 2026) as a Graduate Vehicle Technologies Engineer and then as Project Analyst, Battery Cell Industrialisation and Circularity. In June and July 2024 I interned at the **European Space Agency (ESA)** in Belgium, on Galileo satellite navigation.

---

## 🚀 What I'm Working On

- `space-power-sims`: one lunar outpost power model, built a layer at a time, behind a weekly technical series on LinkedIn
- A SysML v2 model of a lunar rover road study, traced from requirements to verification
- `rmhub`: open tooling for the reMarkable Paper Pro

---

## 🛰️ Featured Projects

### [`space-power-sims`](https://github.com/theonlyallana/space-power-sims)
> **Battery and power system simulations for space, using only public data**

One model, added to a layer at a time. November 2026 covers cold electrochemistry and the lunar night: lithium plating on a cold charge, discharge energy, heater energy, and keep warm against hibernate. December 2026 covers ageing: the cycle count of a low Earth orbit, SEI film growth, where radiation sits, and capacity fade at three depths of discharge, read against Opportunity's 5,111 sols on Mars. Every input lives in one `params.yaml` with a source or the word ASSUMPTION. Each chart backs a post in my weekly LinkedIn technical series.

**Tech:** Python · PyBaMM · NumPy · SciPy · matplotlib

---

### [`lunar-road-mbse`](https://github.com/theonlyallana/lunar-road-mbse)
> **SysML v2 model of a VIPER class rover trip with and without a lunar road**

Logical architecture with seven defined interfaces, 27 requirements written as checkable constraints, a rover operating mode state machine, road preset variants, a 1:10 tabletop rover's physical architecture, and 14 verification cases. A script lints the model and generates the requirements traceability matrix.

**Tech:** SysML v2 · MBSE · Python

---

### [`rmhub-paper-pro`](https://github.com/theonlyallana/rmhub-paper-pro)
> **Free, self hosted companion for the reMarkable Paper Pro, run over USB**

Backs up every note with its folders and older versions, and can write a checked restore point. Turns handwriting into study: flashcards with spaced repetition marked by pen, worked problems marked step by step, and a log of mistakes. Sends Word, Markdown, pictures and PDFs to the tablet, builds a linked year planner, and lets you write a request to an AI in a notebook and get pages back. AI features are optional and use your own key. Unofficial hobby project.

**Tech:** Python

---

### [`pyshield-smr`](https://github.com/theonlyallana/pyshield-smr)
> **Point kernel radiation shielding demonstrator for small modular reactors**

Python shielding calculations with tests and CI.

**Tech:** Python

---

### [`mars-mola-dem`](https://github.com/theonlyallana/mars-mola-dem)
> **Global Mars DEM mosaic from NASA MOLA MEGDR tiles**

`build_mola_dem.py` reads four PDS MEGDR label tiles (`megt90n000gb`, `megt90n180gb`, `megt00n000gb`, `megt00n180gb`), applies GDAL's half pixel PDS offset, builds a VRT, and writes an unscaled GeoTIFF named for the 463 m product. Set `directory` in the script to the folder that holds the labels.

**Tech:** Python · GDAL

---

### [`maven-3d-distribution-visualiser`](https://github.com/theonlyallana/maven-3d-distribution-visualiser)
> **MAVEN particle distributions from local calibrated CDFs**

`maven_3d_particle_distributions.py` loads SWEA, STATIC, and SEP calibrated CDFs with pytplot, plots an omnidirectional spectrogram and 3D angular snapshots, and writes a mean flux CSV plus an omnidirectional spectrogram NetCDF. Set `base_dir` to the local data folder.

**Tech:** Python · NumPy · pandas · pytplot · xarray · matplotlib

---

### [`galileo-mission-analysis-toolkit`](https://github.com/theonlyallana/galileo-mission-analysis-toolkit)
> **Python package for Walker Delta notation, constellation availability, and a simplified delta v budget at Galileo altitude, with a CLI**

**Tech:** Python

---

## 🔧 Technical Skills

**Languages**
`Python` `C++` (foundation)

**Modelling, data & plotting**
`PyBaMM` `NumPy` `SciPy` `pandas` `matplotlib` `xarray` `pytplot` `GDAL`

**Systems engineering**
`SysML v2` `MBSE` `Requirements traceability` `Verification planning` `Interface definition`

---

## 🎓 Background

| | |
|---|---|
| 🏛️ **UCL** | MSc Space Science & Engineering, Merit (2023 to 2024) |
| 🌍 **European Space Agency (ESA)** | Internship, Galileo satellite navigation, Belgium (Jun to Jul 2024) |
| 🚗 **Jaguar Land Rover** | Graduate Vehicle Technologies Engineer (Sep 2024 to Nov 2026); Project Analyst, Battery Cell Industrialisation and Circularity (Sep 2026 to Nov 2026) |
| 🎓 **QMUL** | BSc Economics & Finance (2017 to 2020) |

---

## 📡 Certifications

- Robust Automotive Embedded Systems, WMG, University of Warwick
- Smart, Connected and Autonomous Vehicles, WMG, University of Warwick
- Six Sigma Yellow Belt, Manufacturing
- Beginning C++ Programming, Udemy
- Machine Learning A-Z™: AI, Python & ChatGPT, Udemy
- OFF-GRID Solar Energy Systems: Design and Operation, Udemy
- Intermediate Amateur Radio Licence, RSGB (ID: 0-25225)

---

## 🌱 Currently Learning

- Space power systems and simulations
- SysML v2 and model based systems engineering

---

## 📫 Connect

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Andrew_Allan-0077B5?style=flat&logo=linkedin)](https://linkedin.com/in/andrewallanwork)

---

*"It's a wonder to be alive. If you don't understand that, how can you search for anything deeper?"*
