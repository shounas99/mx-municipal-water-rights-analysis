# Mexican Municipal Water Rights Analysis 💧

Data Science and Python project focused on data cleaning, exploratory data analysis (EDA), and visualization of public municipal water rights data in Mexico (SHCP) using Python and Pandas.

- **Data Source:** [datos.gob.mx – Derechos de Agua Municipal (SHCP)](https://www.datos.gob.mx/dataset/derechos_agua_municipal/resource/e258368b-3cb1-46d4-bf76-b80ec86af29b)
- **Dataset Size:** 36,960 records across 14 columns (raw values).

---

## 🛠️ Tech Stack

- **Python:** Main programming language.
- **Pandas:** Data manipulation and cleaning.
- **NumPy:** Numerical computing.
- **Matplotlib:** Data visualization.
- **Seaborn:** Statistical data visualization.
- **Jupyter Notebook:** Interactive data analysis.

## Local Setup & Environment 📥 

### 1. Check or Install Python

Verify that Python is installed on your machine:

```bash
python --version
```

If Python is not installed, download it from [python.org](https://www.python.org/) and make sure to check **Add Python to PATH** during installation.

### 2. Create and Activate the Virtual Environment (.venv)

From the project root in your terminal, create the virtual environment:

```bash
python -m venv .venv
```

Activate it in Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

With `.venv` active, install the required packages and record them in `requirements.txt`:

```bash
pip install pandas numpy ipykernel matplotlib seaborn
pip freeze > requirements.txt
```

## Project Structure

```text
mx-municipal-water-rights-analysis/
├── .venv/
├── data/
│   ├── raw/
│   │   └── registros_der_agua.csv
│   └── processed/
├── notebooks/
│   └── 01_data_exploration.ipynb
├── .gitignore
├── README.md
└── requirements.txt
```