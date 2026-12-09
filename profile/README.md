<p align="center">
  <img src="https://raw.githubusercontent.com/emlyon-hids-python-2026/.github/main/profile/banner.svg" alt="Python Programming, HIDS programme, emlyon business school, 2026-2027" width="100%">
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white" alt="pandas">
  <img src="https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white" alt="Streamlit">
  <img src="https://img.shields.io/badge/uv-DE5FE9?logo=uv&logoColor=white" alt="uv">
  <img src="https://img.shields.io/badge/Ruff-261230?logo=ruff&logoColor=D7FF64" alt="Ruff">
  <img src="https://img.shields.io/badge/Google_Colab-F9AB00?logo=googlecolab&logoColor=white" alt="Google Colab">
  <img src="https://img.shields.io/badge/VS_Code-007ACC" alt="VS Code">
  <img src="https://img.shields.io/badge/Git-F05032?logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/GitHub-181717?logo=github&logoColor=white" alt="GitHub">
  <img src="https://img.shields.io/badge/GitHub_Copilot-000000?logo=githubcopilot&logoColor=white" alt="GitHub Copilot">
</p>

## 👋 Welcome

This is the home of the **Python Programming** course of the HIDS programme at [emlyon business school](https://em-lyon.com).
Students learn to turn messy, real-looking data into clean analyses, readable code and small web apps, with the tools used by data teams.

## ⭐ Start here

### 🩺 [VitaCheck: diabetes screening](https://github.com/emlyon-hids-python-2026/do_course06)

You are a data analyst at a network of preventive health centres. Replace the manual Excel work with code, on **100,000 screened patients**.
The same analysis is delivered in four versions, so you can see a project grow:

**Notebook** → **Script with cells** → **Script with functions** → **Streamlit web app**

### 🏥 [MetroCare: emergency room analysis](https://github.com/emlyon-hids-python-2026/group1_metrocare)

A student group project: consolidate emergency room data, then study patient volumes, referrals, satisfaction and waiting times.

### 🗂️ [Course datasets](https://github.com/emlyon-hids-python-2026/course_dataset)

Deliberately **messy** datasets to practise loading, cleaning and merging with pandas.

📘 [Browse the instructor's reference repositories](https://github.com/orgs/emlyon-hids-python-2026/repositories?q=topic%3Areference)

## 👥 Group projects

Each team automates the consolidation and analysis of emergency room data for MetroCare Community Hospital.

| Group | Students | Project |
|:---:|---|---|
| **1** | Bartouilh de Taillac · Kiritharan · Mouchlidi | [group1_metrocare](https://github.com/emlyon-hids-python-2026/group1_metrocare) |
| **2** | Alarcon · Felefle · Maire | [group2_project](https://github.com/emlyon-hids-python-2026/Group2_Project) |
| **3** | El Khoury · Hammouche · Kant | [group3_metrocare_analysis](https://github.com/emlyon-hids-python-2026/group3_metrocare_analysis) |
| **5** | Nguyen · Wu · Zhu | [group5_project_metrocare](https://github.com/emlyon-hids-python-2026/group5_project_metrocare) |
| **6** | Belo · Castillo Sanchez · Masdal | [project_group_06](https://github.com/emlyon-hids-python-2026/Project_Group_06) |

[Browse all group projects](https://github.com/orgs/emlyon-hids-python-2026/repositories?q=topic%3Agroup-project)

## 🧭 Learning path

| Course | What you practise | Reference repository | All repositories |
|:---:|---|---|:---:|
| **01 · 02** | Discovering Python in Google Colab: print, variables, lists, dictionaries, reading errors, functions, methods, loops, conditions, indexing and slicing | — | — |
| **03** | Setting up VS Code and discover modern Python tooling for Data | [do_course03](https://github.com/emlyon-hids-python-2026/do_course03) | [Browse](https://github.com/orgs/emlyon-hids-python-2026/repositories?q=topic%3Acourse-03) |
| **04** | Ingesting, merging and analysing patient data with pandas | [do_course04](https://github.com/emlyon-hids-python-2026/do_course04) | [Browse](https://github.com/orgs/emlyon-hids-python-2026/repositories?q=topic%3Acourse-04) |
| **05** | Structuring a project with uv, Git and VS Code | [do_course05](https://github.com/emlyon-hids-python-2026/do_course05) | [Browse](https://github.com/orgs/emlyon-hids-python-2026/repositories?q=topic%3Acourse-05) |
| **06** | Case study: from notebook to web app | [do_course06](https://github.com/emlyon-hids-python-2026/do_course06) | [Browse](https://github.com/orgs/emlyon-hids-python-2026/repositories?q=topic%3Acourse-06) |

## 🚀 Get started

You need [Git](https://git-scm.com/) and [uv](https://docs.astral.sh/uv/).

```bash
git clone https://github.com/emlyon-hids-python-2026/do_course05.git
cd do_course05
uv sync
uv run scripts/demo.py
```

### Contributing (students)

Work on a branch, then open a pull request. Do not push straight to `main`.

```bash
git switch -c my-feature
git add .
git commit -m "Describe your change"
git push -u origin my-feature
```

---

<p align="center">
  <sub>Course taught by <b>Cao Tri DO</b> · emlyon business school · All case studies use course datasets for teaching purposes.</sub>
</p>
