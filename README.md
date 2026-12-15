# 🌍 Earthquake Monitoring Dashboard

An interactive global earthquake monitoring dashboard built with **Python, Streamlit, PySpark, and Supabase PostgreSQL**.

This project processes earthquake data from the USGS API through a data engineering pipeline and presents the processed information through an interactive dashboard.

<p align="center">
  <a href="https://earthquake-app-amal.streamlit.app/">
    <strong>🚀 Live Dashboard</strong>
  </a>
</p>

---

## 📌 Project Overview

The **Earthquake Monitoring Dashboard** provides an interactive way to explore global earthquake activity through statistical metrics, magnitude distribution, and geographical visualization.

The project demonstrates a data engineering workflow, starting from data collection and processing to database storage and interactive visualization.

## ✨ Features

- **Earthquake Statistics** — Monitor total events, average magnitude, maximum magnitude, and tsunami alerts.
- **Magnitude Distribution** — Visualize earthquake frequency across magnitude categories.
- **Interactive Epicenter Map** — Explore earthquake locations geographically.
- **Data Filtering** — Filter earthquake records by minimum magnitude and location.
- **Data Refresh** — Refresh dashboard data from the Supabase database.
- **Cleaned Data Table** — Explore processed earthquake records directly.

## 🔄 Data Engineering Pipeline

The project follows this data processing architecture:

```text
       USGS Earthquake API
                |
                ▼
        Data Collection
                |
                ▼
          PySpark
       (Google Colab)
                |
                ▼
      Data Transformation
                |
                ▼
     Supabase PostgreSQL
                |
                ▼
       Streamlit Dashboard
                |
                ▼
       Interactive Analytics
```

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| USGS API | Earthquake data source |
| PySpark | Data processing and transformation |
| Pandas | Data manipulation |
| PostgreSQL | Data storage |
| Supabase | Cloud database platform |
| SQLAlchemy | Database connection |
| Streamlit | Dashboard development |
| Plotly | Data visualization |

## 📊 Dashboard Metrics

The dashboard provides four key indicators:

| Metric | Description |
|---|---|
| Total Events | Number of earthquakes matching the selected filters |
| Average Magnitude | Average earthquake magnitude |
| Maximum Magnitude | Highest recorded magnitude in the filtered data |
| Tsunami Alerts | Total tsunami alert indicators in the filtered records |

## 📁 Project Structure

```text
earthquake-streamlit-dashboard/
│
├── app.py
├── requirements.txt
└── README.md
```

## ⚙️ Installation & Setup

### 1. Clone the Repository

```bash
git clone https://github.com/akmalzaidan-boop/earthquake-streamlit-dashboard.git

cd earthquake-streamlit-dashboard
```

### 2. Create a Virtual Environment

```bash
python -m venv venv
```

Activate the environment:

**Windows:**
```bash
venv\Scripts\activate
```

**Linux / macOS:**
```bash
source venv/bin/activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Database Credentials

Create a `.streamlit/secrets.toml` file:

```toml
[database]
user = "YOUR_DATABASE_USER"
password = "YOUR_DATABASE_PASSWORD"
host = "YOUR_DATABASE_HOST"
port = "5432"
dbname = "postgres"
```

Replace the placeholder values with your Supabase PostgreSQL credentials.

**Important:** Never upload database credentials or secrets to GitHub.

### 5. Run the Application

```bash
streamlit run app.py
```

The dashboard will be available at:

```text
http://localhost:8501
```

## ☁️ Deployment

The application is deployed using **Streamlit Community Cloud** and connects to a Supabase PostgreSQL database.

🔗 **Live Application:** https://earthquake-app-amal.streamlit.app/

---

## 👨‍💻 Author

**Akmal Zaidan**

GitHub: [@akmalzaidan-boop](https://github.com/akmalzaidan-boop)

---

<p align="center">
  Built with Python and Streamlit 🌍
</p>
