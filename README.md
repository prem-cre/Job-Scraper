# 🔍 LinkedIn Job Scraper (Streamlit + Selenium)

A **LinkedIn Job Scraper App** built using **Streamlit**, **Selenium**, and **BeautifulSoup** that automates LinkedIn login, fetches job listings for a given company, and displays them in a structured, downloadable format (CSV + JSON).

---

## 📘 Features

- ✅ Automated LinkedIn login (using credentials from `config.json`)
- ✅ Search job listings for any company (e.g., Google, TCS, Infosys, etc.)
- ✅ Extracts job title, company name, location, date posted, and job link
- ✅ Displays data as a **table** and a **JSON viewer**
- ✅ One-click **CSV download** of results
- ✅ Optionally supports **headless scraping** (no browser window)
- ✅ Built-in **error handling** and **loading animations**

---

## 🧩 Tech Stack

- **Python 3.8+**
- **Streamlit** – Frontend UI
- **Selenium** – Web automation for LinkedIn
- **BeautifulSoup (bs4)** – HTML parsing
- **Pandas** – Data manipulation & CSV export
- **Google Chrome + ChromeDriver**

---

## ⚙️ Installation Guide

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/<your-username>/linkedin-job-scraper.git
cd linkedin-job-scraper
2️⃣ Create a Virtual Environment (Recommended)
bash
Copy code
python -m venv venv
# Activate environment:
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
3️⃣ Install Dependencies
bash
Copy code
pip install -r requirements.txt
If you don’t have a requirements.txt yet, create one with the following content:

txt
Copy code
streamlit
selenium
beautifulsoup4
pandas
🧠 Configuration
Before running the scraper, create a config.json file in your project root directory.

Example config.json file:
json
Copy code
{
  "email": "your_linkedin_email@example.com",
  "password": "your_linkedin_password"
}
⚠️ Important Security Note:

Do NOT commit this file to GitHub or share it publicly.

Use environment variables for production setups (explained below).

🌐 ChromeDriver Setup
Make sure Google Chrome is installed.

Download ChromeDriver matching your Chrome version:
👉 https://chromedriver.chromium.org/downloads

Place the chromedriver executable:

In your project folder, or

Add it to your system PATH

You can test your ChromeDriver by running:

bash
Copy code
chromedriver --version
🚀 How to Run the App
Run the Streamlit app using:

bash
Copy code
streamlit run app.py
Replace app.py with your script filename if different.

🖥️ Usage Instructions
Open the Streamlit interface in your browser (it will auto-open).

Enter a company name (e.g., Google, TCS, Infosys).

Choose how many jobs you want to fetch (5–50).

Click Fetch Jobs.

Wait for the login → scraping → data display process.

View results in:

Interactive Data Table

Expandable JSON Viewer

Export as CSV

📸 Screenshots
🏠 Main UI
(You can add an image here — e.g., ![App Screenshot](screenshots/home.png))

mathematica
Copy code
🔍 LinkedIn Job Scraper
[ Company Input Box ]
[ Fetch Jobs Button ]
📋 Output Example
Title	Company	Location	Date Posted	Link
Software Engineer	Google	Bengaluru, India	2025-10-10	https://linkedin.com/jobs/view/...

⚙️ Optional: Run in Headless Mode
If you want to run without opening a Chrome window (for background automation):

In your script, uncomment this line inside get_driver():

python
Copy code
options.add_argument("--headless=new")
🧩 File Structure
bash
Copy code
linkedin-job-scraper/
│
├── app.py                 # Main Streamlit app
├── config.json            # LinkedIn credentials (ignored by git)
├── requirements.txt       # Python dependencies
├── README.md              # Documentation
└── screenshots/           # (Optional) App screenshots
🧰 Troubleshooting
Issue	Possible Cause	Solution
❌ Login failed	Incorrect credentials or CAPTCHA	Double-check config.json; try manual login first
❌ “Job list did not load.”	LinkedIn page took too long to load	Increase wait time or check your network
❌ Selenium error “chromedriver not found”	ChromeDriver not installed / not in PATH	Reinstall ChromeDriver
Blank results	LinkedIn changed UI structure	Update the HTML selectors in the scraper

🧑‍💻 Environment Variables (Advanced)
To avoid storing credentials in config.json, use environment variables:

bash
Copy code
set LINKEDIN_EMAIL="your_email@example.com"
set LINKEDIN_PASSWORD="your_password"
Then modify your code:

python
Copy code
import os
email = os.getenv("LINKEDIN_EMAIL")
password = os.getenv("LINKEDIN_PASSWORD")
🧪 Future Improvements
 Integrate Gemini or GPT to parse job details semantically

 Support company career pages (not just LinkedIn)

 Export in Excel (.xlsx) format

 Add pagination and deep job scroll

 Implement proxy support for IP rotation
