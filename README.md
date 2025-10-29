# 🔍 LinkedIn Job Scraper

A robust **LinkedIn Job Scraper App** built with **Streamlit**, **Selenium**, and **BeautifulSoup**. This tool automates LinkedIn login, fetches job listings for any target company, and presents them in a structured, interactive format—ready for data analysis or export.

---

## 🚀 Overview

Easily search and extract job postings from LinkedIn by company name. The app logs in automatically (using credentials from `config.json` or environment variables), scrapes essential job details, and displays them in both tabular and JSON formats. Download your results in one click as a CSV file.

---

## ✨ Features

- **Automated LinkedIn Login**  
  Securely logs in using credentials from `config.json` or environment variables.
- **Company-wide Job Search**  
  Search for job postings from any company (e.g., Google, TCS, Infosys).
- **Rich Data Extraction**  
  Extracts job title, company, location, posting date, and direct job links.
- **Interactive Output**  
  Results are displayed as a sortable table and expandable JSON viewer.
- **Easy Data Export**  
  Download your dataset as a CSV with a single click.
- **Headless Scraping**  
  Option to run Chrome in headless mode for background automation.
- **Error Handling & Feedback**  
  Built-in error messages and loading animations enhance user experience.

---

## 🧰 Tech Stack

- **Python 3.8+**
- **Streamlit** – Intuitive frontend UI
- **Selenium** – Browser automation
- **BeautifulSoup (bs4)** – HTML parsing
- **Pandas** – Data handling and CSV export
- **Google Chrome + ChromeDriver**

---

## ⚙️ Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/<your-username>/linkedin-job-scraper.git
cd linkedin-job-scraper
```

### 2. Set Up a Virtual Environment (Recommended)

```bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

#### If `requirements.txt` does not exist, create it with:

```
streamlit
selenium
beautifulsoup4
pandas
```

---

## 🔑 Configuration

Before running the app, create a `config.json` file in your project root directory:

```json
{
  "email": "your_linkedin_email@example.com",
  "password": "your_linkedin_password"
}
```

> **⚠️ Security Note:**  
> Never commit this file to GitHub or share it publicly. For production, use environment variables instead.

---

## 🌐 ChromeDriver Setup

1. Ensure [Google Chrome](https://www.google.com/chrome/) is installed.
2. Download the matching [ChromeDriver](https://chromedriver.chromium.org/downloads) version for your browser.
3. Place the `chromedriver` executable in your project directory or add it to your system PATH.

Test installation with:
```bash
chromedriver --version
```

---

## 🚦 Running the App

Launch the Streamlit app:
```bash
streamlit run app.py
```
*(Replace `app.py` if your script has a different name.)*

---

## 🖥️ How to Use

1. **Open the Streamlit interface** (usually auto-opens in your browser).
2. **Enter a company name** (e.g., Google, TCS, Infosys).
3. **Select number of jobs** to fetch (5–50).
4. **Click "Fetch Jobs"** and wait for the process to complete.
5. **View results** in the interactive table or JSON viewer.
6. **Export data** as a CSV if desired.

---

## 🏗️ Project Structure

```
linkedin-job-scraper/
│
├── app.py            # Main Streamlit app
├── config.json       # LinkedIn credentials (excluded from git)
├── requirements.txt  # Python dependencies
├── README.md         # Documentation
└── screenshots/      # (Optional) App screenshots
```

---

## 🖼️ Screenshots

- **Main UI:**  
  *(Add screenshots to `screenshots/` and embed here, e.g., ![App Screenshot](screenshots/home.png))*

- **Example Output Table:**

| Title             | Company | Location         | Date Posted | Link                       |
|-------------------|---------|------------------|-------------|----------------------------|
| Software Engineer | Google  | Bengaluru, India | 2025-10-10  | https://linkedin.com/jobs/… |

---

## ⚙️ Advanced: Headless Mode

To run Chrome without opening a browser window, enable headless mode in your script (in `get_driver()`):

```python
options.add_argument("--headless=new")
```

---

## 🛠️ Troubleshooting

| Issue                                  | Possible Cause                          | Solution                                  |
|-----------------------------------------|-----------------------------------------|-------------------------------------------|
| ❌ Login failed                         | Wrong credentials/CAPTCHA               | Check `config.json`; try manual login     |
| ❌ "Job list did not load."             | Page load timeout                       | Increase wait time or check internet      |
| ❌ Selenium error "chromedriver not found" | ChromeDriver not installed/not in PATH | Install ChromeDriver, check PATH          |
| Blank results                          | LinkedIn UI changed                     | Update HTML selectors in scraper          |

---

## 🔐 Environment Variables (Recommended for Security)

Avoid storing credentials in `config.json`. Instead, set:

```bash
set LINKEDIN_EMAIL="your_email@example.com"
set LINKEDIN_PASSWORD="your_password"
```

Update your code to use:

```python
import os
email = os.getenv("LINKEDIN_EMAIL")
password = os.getenv("LINKEDIN_PASSWORD")
```

---

## 🧪 Future Roadmap

- [ ] Integrate Gemini or GPT to semantically parse job descriptions
- [ ] Support for scraping company career pages (not just LinkedIn)
- [ ] Export to Excel (.xlsx) format
- [ ] Pagination and deep job scroll for more results
- [ ] Proxy support for IP rotation and anonymity

---

## 🤝 Contributions & Feedback

PRs and suggestions are welcome! Please open an issue for bug reports or feature requests.

---

**Happy scraping! 🚀**
