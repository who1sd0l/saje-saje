# Intelligent Insider Threat Prevention (Final Year Project)

This project is a **final year project prototype** of an **Insider Threat Detection System**. It uses
AI and User Behaviour Analytics (UBA) to analyse synthetic (fake) user activity logs and
highlight **suspicious users and days** on a web dashboard.

The goal is to **show the full pipeline**:

1. Generate synthetic user activity data (fake company logs)
2. Clean and transform the data
3. Build machine learning models to detect risky behaviour
4. Turn model outputs into alerts and save them in a database
5. Visualise the alerts and user risk in a **Flask web dashboard**

> ⚠️ **Very Important**: This is an **academic prototype** that uses only synthetic data.
> It is **not** a real security product and must **not** be used for real-world security
> monitoring.

---

## 1. Big Picture: What Does This System Do?

Imagine a company that records activities like:

- When users log in and log out of their computers
- What files they open
- Whether they plug in USB devices
- How many emails they send and to whom
- What websites they visit

Some days, a user might behave **very differently** from normal, for example:

- Many more logins, especially at night
- Accessing many sensitive files
- Copying a lot of data to USB
- Sending many emails with attachments to external (outside company) addresses
- Uploading large files to cloud storage websites

These can be signs of an **insider threat** (someone inside the company doing something
malicious or risky).

This project:

1. **Simulates** this kind of data (no real users)
2. **Extracts features** that describe behaviour (e.g. number of logins at night)
3. **Trains models** to distinguish normal vs. risky days
4. **Generates alerts** whenever behaviour looks suspicious
5. **Shows alerts** in a web interface so an analyst can review them

---

## 2. Main Components

At a high level, the project has two main parts:

### A. Machine Learning Pipeline (folder: `ml/`)

This part is responsible for all data and AI logic.

- `generate_synthetic_data.py` – creates fake user activity logs
- `load_data.py` – reads those logs from CSV files
- `preprocess.py` – cleans and transforms the raw logs
- `feature_engineering.py` – builds User Behaviour Analytics (UBA) features
- `train_models.py` – trains the machine learning models
- `evaluate.py` – evaluates model performance
- `detect_threats.py` – runs the models on test data and writes alerts to the database

### B. Web Dashboard (file: `app.py`, folder: `templates/`)

This part is the **Flask** web application that:

- Connects to the alerts database (SQLite)
- Shows:
  - Main dashboard with all alerts
  - List of users with their overall risk
  - Detailed alert pages
  - Detailed user profiles

Important files:

- `app.py` – Flask application (routes and database access)
- `templates/dashboard.html` – main alerts dashboard page
- `templates/user_list.html` – table of all users with alerts
- `templates/user_profile.html` – per-user risk and alert history
- `templates/alert_detail.html` – detailed explanation of a single alert
- `static/style.css` – custom styling on top of Bootstrap

Configuration for both parts is in:

- `config.yaml` – central configuration file (paths, model settings, thresholds, etc.)

---

## 3. How the Whole Pipeline Works (Step by Step)

### Step 0: Install Requirements

1. Make sure you have **Python 3.9 or newer**.
2. Open a terminal in this project folder.
3. (Recommended) Create and activate a virtual environment:

   **PowerShell (Windows):**

   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   ```

4. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

All important settings (number of users, days, thresholds, etc.) are in `config.yaml`.

---

### Step 1: Generate Synthetic Data

Script: `ml/generate_synthetic_data.py`

Command:

```bash
python ml/generate_synthetic_data.py
```

What it does (simple explanation):

- Creates fake users (e.g. 30 users over 60 days)
- Generates different types of logs:
  - `logon.csv` – login / logout events
  - `file.csv` – file access events
  - `device.csv` – USB device usage
  - `email.csv` – emails sent
  - `http.csv` – web browsing
- Randomly marks some user-days as **insider threat days** according to the
  `insider_ratio` in `config.yaml`
- Saves all CSV files into the folder defined by `data.synthetic_dir` in `config.yaml`

Result: You now have a folder of CSV log files that **look like** real security logs
(but are fake).

---

### Step 2: Load and Preprocess the Data

This is done **inside** `ml/train_models.py`.

- `load_data.py` loads all CSV files from the synthetic data folder.
- `preprocess.py` converts timestamps to real `datetime` objects and adds useful
  columns like:
  - `date` (day only)
  - `hour`
  - `is_after_hours` (is this outside normal working hours?)
  - `is_sensitive` (for files with names like "confidential", "financial", etc.)
  - `is_suspicious` (for URLs like Dropbox, Mega, file-sharing sites)
- Label information (0 = normal, 1 = insider) comes from `labels.csv`.

You rarely run these scripts directly; they are called by the training pipeline.

---

### Step 3: Feature Engineering (User Behaviour Analytics)

This is handled by `ml/feature_engineering.py` (called by `train_models.py`).

It transforms raw events into **daily behaviour features per user**, for example:

- How many times did the user log in today?
- How many of those logins were **after hours**?
- How many sensitive files did they access?
- How much data was written to USB?
- How many emails went to external addresses?
- How many suspicious websites did they visit?

These numbers become columns in a **feature matrix**, where each row is a
`(user, date)` pair with a label (normal / insider).

The configuration (such as the rolling window size for behavioural statistics)
comes from the `features` section of `config.yaml`.

---

### Step 4: Train the Machine Learning Models

Script: `ml/train_models.py`

Command:

```bash
python ml/train_models.py
```

The training script does the following:

1. Loads and preprocesses the data
2. Uses UBA feature engineering to build the feature matrix
3. Splits data by time into **training** and **test** sets (for example, first 80%
   of days for training, last 20% for testing). The ratio is in `evaluation.train_ratio`.
4. Standardises features using `StandardScaler` (so all features are on a similar scale)
5. Trains two models:
   - **Random Forest Classifier** (supervised – uses labels)
   - **Isolation Forest** (unsupervised anomaly detection)
6. Saves:
   - Trained models (`random_forest.pkl`, `isolation_forest.pkl`)
   - Fitted scaler (`scaler.pkl`)
   - List of feature names (`feature_names.pkl`)
   - Test data and metadata (`X_test.npy`, `y_test.npy`, `test_metadata.csv`)

Model hyperparameters (e.g. number of trees, maximum depth, contamination
rate for anomalies) come from the `models` section in `config.yaml`.

---

### Step 5: Evaluate the Models (Optional but Recommended)

Script: `ml/evaluate.py`

Command:

```bash
python ml/evaluate.py
```

This script:

- Loads trained models and test data
- Calculates metrics such as:
  - Accuracy
  - Precision
  - Recall
  - F1-score
  - ROC-AUC
- Creates plots like confusion matrix and feature importance (depending on the
  implementation)
- Saves metrics and plots in a `results/` directory (e.g. `metrics.json`,
  `confusion_matrix.png`, `feature_importance.png`)

This helps you understand **how good** your models are on synthetic data.

---

### Step 6: Detect Threats and Generate Alerts

Script: `ml/detect_threats.py`

Command:

```bash
python ml/detect_threats.py
```

What it does:

1. Loads trained models and the test feature set
2. For each `(user, date)` in the test set:
   - The Random Forest outputs a **probability** of insider threat
   - The Isolation Forest outputs an **anomaly score** (lower = more abnormal)
3. Uses thresholds from `config.yaml`:
   - `alerts.rf_threshold` (e.g. 0.7)
   - `alerts.if_threshold` (e.g. -0.5)
4. If either model is suspicious enough, an **alert** is created.
5. Each alert has:
   - `user`
   - `date`
   - `rf_probability` (risk score)
   - `if_anomaly_score`
   - `severity` (High / Medium / Low) based on the scores
   - `top_features` – which features contributed most to this alert

The script then:

- Creates (or reinitialises) a SQLite database at `alerts.db` path defined in `config.yaml`
- Saves all alerts into a table called `alerts`

This is the same database the Flask app will read from.

---

### Step 7: Run the Web Dashboard

Script: `app.py`

Command:

```bash
python app.py
```

What happens:

1. `app.py` loads settings from `config.yaml` (host, port, debug)
2. It checks if the SQLite database at `alerts.db` exists; if not, it creates it and
the `alerts` table
3. It starts a Flask web server (by default at `http://127.0.0.1:5000`)

Then open your browser and visit:

```
http://127.0.0.1:5000
```

You will see the dashboard.

---

## 4. Web Dashboard Pages

### 4.1 Dashboard (`/`)

Template: `templates/dashboard.html`

Shows a table of all alerts from the `alerts` table in the database, including:

- Alert ID
- User
- Date
- Severity badge (High / Medium / Low)
- Risk score (Random Forest probability, shown as a progress bar)
- Anomaly score (Isolation Forest)

It also includes:

- Summary cards for how many **High**, **Medium**, and **Low** alerts exist
- Filters to restrict alerts by **severity** and **user**

### 4.2 User List (`/users`)

Template: `templates/user_list.html`

Shows one row per user with:

- Total number of alerts
- Number of High / Medium / Low severity alerts
- Average risk score
- Date of the last alert

Users are sorted by average risk and total alerts so the riskiest users appear
at the top.

### 4.3 User Profile (`/user/<user_id>`) 

Template: `templates/user_profile.html`

For a selected user, this page shows:

- Summary cards:
  - Total alerts
  - Count of High / Medium / Low alerts
- Average risk score (as a large progress bar)
- First and last alert dates
- An alert history table for that user only

This is useful for investigating a particular user’s behaviour over time.

### 4.4 Alert Detail (`/alert/<alert_id>`)

Template: `templates/alert_detail.html`

For a selected alert, this page typically includes:

- Basic alert info (user, date, severity, scores)
- A breakdown of **top contributing features**, e.g.:
  - `after_hours_logons=5.00 (importance=0.123)`
  - `sensitive_files_accessed=12.00 (importance=0.087)`

This explains **why** the models considered this day suspicious.

### 4.5 API Endpoint (`/api/stats`)

Flask route: `api_stats` in `app.py`

Returns JSON with:

- Total alerts
- Counts by severity
- Number of unique users with alerts

This could be used by other tools or JavaScript front-ends.

---

## 5. Configuration (`config.yaml`)

Key sections:

- `data` – number of users, number of days, insider ratio, data folder
- `features` – settings for feature engineering (e.g. rolling window size)
- `models` – hyperparameters for Random Forest and Isolation Forest
- `alerts` – thresholds and database path
- `evaluation` – train/test split ratio
- `app` – Flask host, port, debug mode

You can tune these values to experiment with different behaviours
(e.g. more insiders, stricter thresholds, different model depth).

---

## 6. Technology Stack

- **Python** for all scripts
- **Pandas / NumPy** for data handling
- **Scikit-Learn** for machine learning models
- **SQLite** as a simple file-based database for alerts
- **Flask** as the web framework
- **Bootstrap 5** + custom CSS for a simple, responsive UI

---

## 7. Important Notes and Limitations

- All data is **synthetic**, not from real users.
- The ML models are trained on artificial patterns, so performance numbers do
  **not** represent real-world security accuracy.
- This prototype focuses on **explainability and pipeline structure**, not on
  full security coverage or production robustness.
- The system assumes you run scripts in the **correct order**:
  1. `generate_synthetic_data.py`
  2. `train_models.py`
  3. (optional) `evaluate.py`
  4. `detect_threats.py`
  5. `app.py`

---

## 8. If You Are Totally New to This

If you feel lost, here is a quick way to experience the project:

1. Install Python 3.9+ and `pip`.
2. Open this project in VS Code.
3. Open a terminal in the project folder.
4. Run, in order:

   ```bash
   pip install -r requirements.txt
   python ml/generate_synthetic_data.py
   python ml/train_models.py
   python ml/detect_threats.py
   python app.py
   ```

5. Open your browser and go to `http://127.0.0.1:5000`.

Now you can click around the dashboard and see how an AI-based
insider threat detection pipeline might look in a simplified
academic setting.

---

## 9. Credits and Disclaimer

- Developed as a **Final Year Project** to demonstrate how AI and
  User Behaviour Analytics can be combined for insider threat
  detection using synthetic data.
- For **educational and research purposes only**.
- **Do not** use this code to monitor real employees or real systems.
