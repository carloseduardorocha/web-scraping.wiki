# Installation Guide

## 📌 Pre-requisites

Make sure you have the following installed on your machine:
- [Python](https://docs.python.org/3/) (version 3.8 or higher)
- [pip](https://pip.pypa.io/en/stable/getting-started/) (Python package installer)

If you don’t have Python installed, you can download it from [python.org](https://www.python.org/downloads/).

## 📌 Project Setup and Dependencies

### 1 - Clone the project repository
Run the following command in your terminal:
```bash
git clone git@github.com:carloseduardorocha/web-scraping.git
```

### 2 - Set up the environment
Navigate to the project directory:
```bash
cd web-scraping/
```

Duplicate the `.env.example` file and rename it to `.env`:
```bash
cp .env.example .env
```

### 3 - Create a virtual environment
```bash
python -m venv venv
source venv/bin/activate  # On Windows use: venv\Scripts\activate
```

### 4 - Install dependencies
```bash
pip install -r requirements.txt
```

### 5 - Install Playwright Browsers
```bash
python -m playwright install
```

### 6 - Run the script
```bash
python src/extract_csv_files.py
```

## ⚡ Ready!
Your data will be saved in the `results/products.csv` file.

## 💡 Tips

### 1 - Updating dependencies
If you need to update dependencies:
```bash
pip install --upgrade -r requirements.txt
```

### 2 - Run Playwright in Headless Mode
The script runs the browser in headless mode, but you can change this by modifying the following line in `extract_csv_files.py`:
```bash
browser = p.chromium.launch(headless=True)  # Change to False for a visible browser
```

### 3 - Deactivating the virtual environment
When finished, deactivate the virtual environment:
```bash
deactivate
```