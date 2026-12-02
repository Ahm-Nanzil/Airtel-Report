# Airtel Report Automation

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF4B2B,100:FF416C&height=200&section=header&text=Airtel%20Report%20Automation&fontSize=40&fontColor=fff&fontAlignY=38&desc=Automated%20reporting%20powered%20by%20Python%20%2B%20Playwright&descAlignY=58&descSize=16" width="100%"/>

<br/>

[![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/downloads/)
[![Playwright](https://img.shields.io/badge/Playwright-Automation-2EAD33?style=for-the-badge&logo=playwright&logoColor=white)](https://playwright.dev)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010+-0078D4?style=for-the-badge&logo=windows&logoColor=white)](https://www.microsoft.com/windows)
[![License](https://img.shields.io/badge/License-Key%20Required-FF4B2B?style=for-the-badge&logo=keycdn&logoColor=white)](#-license-requirement)

<br/>

> **Fully automated Airtel reporting system** — generate hourly reports, recover missing reports, and maintain report history with minimal manual effort.

</div>

---

## 📌 Overview

Airtel Report Automation is a Python-based browser automation project designed to collect operational and performance reports from the Airtel Admin Portal.

| Feature | Description |
|---|---|
| ⏱ **Hourly Automation** | Automatically schedules report generation |
| 📊 **Current Hour Report** | Generates the report using `airtel.py` |
| 🕓 **Custom Range Report** | Generates reports for previous hours using `airtel_manual.py` |
| 🔁 **Background Scheduler** | Continuously manages report execution using `main.py` |
| 🔄 **Automatic Retry** | Retries unsuccessful report-generation attempts |
| ⏳ **Execution Timeout** | Stops an attempt if it runs longer than the configured limit |
| 🧹 **Report Cleanup** | Removes future-hour report files before generating a report |
| 📝 **Execution Logs** | Saves scheduler execution logs in the `logs` directory |
| 🔐 **License Protection** | Validates the machine-bound license locally and online |
| 🌐 **Dynamic Startup Message** | Displays an optional administrator-controlled message from GitHub |

---

## 📂 Project Structure

```text
Airtel-Report/
│
├── pyarmor_runtime_000000/  ← Required if used by protected scripts
│
├── airtel.py                ← Current hour report generator
├── airtel_manual.py         ← Previous-hour/custom range report generator
├── main.py                  ← Hourly scheduler
├── license_check.py         ← License validation and startup message
│
├── credentials.txt          ← Airtel portal credentials (create manually)
├── license.key              ← Machine-specific license (obtain from admin)
│
├── logs/                    ← Automatically created scheduler logs
├── venv/                    ← Python virtual environment (created during setup)
│
└── README.md
```

**Important:** Keep all required Python files and the `pyarmor_runtime_000000` directory together if your distributed scripts depend on that runtime.

---

## ⚙️ Requirements

Before installation, make sure you have:

- Windows 10 or Windows 11 (64-bit recommended)
- Python 3.10 or later
- Active internet connection
- Valid Airtel Admin Portal credentials
- A valid `license.key` file
- Access to the Airtel Admin Portal

---

## 🐍 Step 1: Install Python

Python must be installed before installing any project dependencies.

### 1. Download Python

Visit the official Python website:

https://www.python.org/downloads/windows/

Download a Python 3.10+ Windows installer. Python 3.11 or later is recommended.

### 2. Run the installer

**Important:** On the first installation screen, enable:

`Add python.exe to PATH`

Then select **Install Now**.

This makes Python accessible from Command Prompt.

### 3. Verify Python installation

Open Command Prompt (`cmd`) and run:

```bash
python --version
```

Also verify pip:

```bash
python -m pip --version
```

Expected output should show your installed Python version and pip version.

If `python` is not recognized, try:

```bash
py --version
```

If neither command works, reinstall Python and ensure the Python launcher and PATH options are enabled.

---

## 🛠️ Step 2: Download the Project

Open Command Prompt and run:

```bash
git clone https://github.com/Ahm-Nanzil/Airtel-Report.git
```

Enter the project directory:

```bash
cd Airtel-Report
```

If Git is not installed, download the repository as a ZIP file from GitHub and extract it.

---

## 🧪 Step 3: Create a Virtual Environment

A virtual environment keeps this project's Python dependencies separate from other Python applications.

Run:

```bash
python -m venv venv
```

If you use the Python launcher instead:

```bash
py -3 -m venv venv
```

---

## ▶️ Step 4: Activate the Virtual Environment

For Windows Command Prompt:

```bat
venv\Scripts\activate.bat
```

For PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

After successful activation, your terminal should show:

```text
(venv) C:\...\Airtel-Report>
```

If PowerShell blocks activation, use Command Prompt instead.

---

## 📦 Step 5: Upgrade pip

Run:

```bash
python -m pip install --upgrade pip
```

---

## 📥 Step 6: Install Required Dependencies

Install all required third-party Python packages:

```bash
python -m pip install playwright cryptography psutil pygetwindow
```

These packages are used for:

| Package | Purpose |
|---|---|
| `playwright` | Browser automation |
| `cryptography` | RSA-based license signature verification |
| `psutil` | Process monitoring and cleanup |
| `pygetwindow` | Windows application/window management |

Python standard-library modules such as `os`, `sys`, `json`, `time`, `subprocess`, `threading`, `datetime`, and `urllib` do not require separate installation.

---

## 🌐 Step 7: Install the Playwright Browser

The automation uses Playwright Chromium.

Install the required browser:

```bash
python -m playwright install chromium
```

This downloads the browser binaries required by Playwright.

**Note:** Installing the Python Playwright package alone is not sufficient. The Chromium browser must also be installed.

---

## 🔐 Step 8: Configure Airtel Credentials

Create a file named:

`credentials.txt`

Place it in the project root directory, alongside `airtel.py` and `main.py`.

Add your Airtel portal credentials:

```ini
USERNAME=your_email_here
PASSWORD=your_password_here
```

Replace the example values with your actual login credentials.

**Security notice:**

- Never share your credentials file publicly.
- Never commit `credentials.txt` to GitHub.
- Do not send passwords through unsecured channels.

---

## 🔑 Step 9: Configure the License

This project uses a machine-bound license system.

A valid `license.key` must be placed in the project root directory.

The license system checks:

1. Whether the license file exists.
2. Whether its JSON format is valid.
3. Whether its RSA signature is valid.
4. Whether the machine GUID matches the licensed machine.
5. Whether the local license status is active.
6. Whether the authorization key is registered and active in the online GitHub license repository.

A valid license must be obtained from the administrator.

**Important:** Each license is bound to a specific machine. Copying another machine's license will not authorize the new machine.

---

## ▶️ Usage

Activate the virtual environment before running any script:

```bat
venv\Scripts\activate.bat
```

### 📊 1. `airtel.py` — Current Hour Report

Run:

```bash
python airtel.py
```

This script:

- Opens the Airtel Admin Portal.
- Retrieves the current server time.
- Determines the target reporting hour.
- Collects the configured operational and performance reports.
- Saves the generated report as `airtel_report__<hour>.txt`.
- Removes future-hour report files before generating the new report.

### 🕓 2. `airtel_manual.py` — Custom Previous-Hour Report

Run:

```bash
python airtel_manual.py
```

The script asks:

```text
Enter how many hours back you want (e.g. 1 for previous hour):
```

Examples:

| Input | Target |
|---|---|
| `1` | Previous hour |
| `2` | Two hours back |
| `3` | Three hours back |

The report is generated using the selected hour offset.

This is useful for recovering missing reports or checking previous reporting periods.

### ⏱ 3. `main.py` — Automatic Hourly Scheduler

Run:

```bash
python main.py
```

The scheduler:

- Performs the license verification.
- Starts the reporting process immediately when launched, unless inside the quiet window.
- Schedules subsequent runs at minute `20` of each hour.
- Retries failed attempts every 30 seconds.
- Terminates an attempt if it exceeds 30 minutes.
- Cleans up leftover Edge processes associated with the AirtelReport browser profile.
- Writes execution output to the daily log file.

**Quiet window:** The scheduler exits completely between `06:40` and `07:00`. It must be started again after that window if you want it to resume.

**Important:** Keep the scheduler terminal running. Closing it or shutting down the computer stops the automation.

---

## 🔁 Scheduler Behaviour

```text
             Start main.py
                   |
                   v
             Verify License
                   |
                   v
         Check Quiet Time Window
                   |
                   v
          Start airtel.py
                   |
                   v
          Generate Airtel Report
                   |
                   v
             Is it successful?
              /          \
            Yes           No
             |             |
             v             v
        Wait until     Retry after
        next :20       30 seconds
             |             |
             |<------------|
             |
             v
       Next hourly run
```

The first report attempt starts immediately when `main.py` is launched. Later scheduled runs occur at minute `20` of each hour.

---

## 📁 Reports and Logs

### Report files

Generated reports are saved in the project directory:

```text
airtel_report__0.txt
airtel_report__1.txt
airtel_report__2.txt
...
airtel_report__23.txt
```

## 🧰 Troubleshooting

### Python is not recognized

Check:

```bash
python --version
```

If unavailable, try:

```bash
py --version
```

If neither works, install Python and enable PATH during installation.

### No module named `playwright`

Run:

```bash
python -m pip install playwright
```

### No module named `cryptography`

Run:

```bash
python -m pip install cryptography
```

### No module named `psutil`

Run:

```bash
python -m pip install psutil
```

### No module named `pygetwindow`

Run:

```bash
python -m pip install pygetwindow
```

### Playwright browser executable not found

Run:

```bash
python -m playwright install chromium
```


### Airtel login failed

Check:

- Whether `credentials.txt` exists.
- Whether the username and password are correct.
- Whether the Airtel portal is accessible.
- Whether the account requires additional authentication.

---

## 🤝 Support

For  activation, access issues, or technical support, contact the project administrator.

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF416C,100:FF4B2B&height=120&section=footer" width="100%"/>

<sub>Built with ❤️ using Python & Playwright</sub>

</div>