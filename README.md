# 🌦️ Australian Weather Pipeline — Microsoft Fabric + Open-Meteo

A real-world end-to-end data engineering project built on **Microsoft Fabric**, ingesting live weather data from the [Open-Meteo API](https://open-meteo.com/) for three Australian cities and surfacing it via a **Fabric Data Agent** for natural language querying.

---

## What This Project Does

- Calls the Open-Meteo API daily (free, no API key required) for **Melbourne, Sydney, and Brisbane**
- Lands raw JSON into a **Bronze layer** in OneLake
- Transforms and cleans data into **Silver Delta tables** (current conditions, hourly forecast, daily forecast)
- Aggregates into a **Gold layer** — one clean summary row per city per day
- Exposes the Gold table via a **Fabric Data Agent** for natural language queries like:
  - *"Which city will be warmest this week?"*
  - *"What's the rain forecast for Melbourne?"*
  - *"Which day has the highest UV index across all cities?"*

---

## Architecture

```
Open-Meteo API
      │
      ▼
Data Pipeline (Fabric Data Factory)
      │  Scheduled daily @ 11pm AEST
      ▼
Lakehouse — Bronze (raw JSON files in OneLake)
      │
      ▼
Notebook (PySpark)
      │
      ├──▶ Silver: silver_weather_current   (current conditions)
      ├──▶ Silver: silver_weather_hourly    (168 hours × 3 cities)
      └──▶ Silver: silver_weather_daily     (7-day forecast × 3 cities)
                        │
                        ▼
               Gold: gold_weather_daily_summary
               (aggregated: avg/max temp, rain, wind, humidity, visibility)
                        │
                        ▼
               Fabric Data Agent
               (natural language queries over live weather data)
```

---

## Tech Stack

| Layer | Tool |
|---|---|
| Platform | Microsoft Fabric |
| Storage | OneLake (Delta / Parquet) |
| Ingestion | Fabric Data Pipeline + PySpark Notebook |
| Transformation | PySpark (medallion architecture) |
| Serving | Fabric Data Agent (preview) |
| API | Open-Meteo (free, no key needed) |

---

## Medallion Architecture

| Layer | Table | Description |
|---|---|---|
| Bronze | Files/bronze/weather/*.json | Raw API response, one file per city per run |
| Silver | silver_weather_current | Current conditions snapshot |
| Silver | silver_weather_hourly | Hourly forecast (temperature, rain, wind, visibility, cloud cover) |
| Silver | silver_weather_daily | Daily forecast (min/max temp, UV, sunrise/sunset, rain sum) |
| Gold | gold_weather_daily_summary | Aggregated daily summary per city — built for reporting and AI querying |

---

## Gold Layer Fields

The `gold_weather_daily_summary` table contains one row per city per day with:

- **Temperature** — avg, max, min, feels-like (°C)
- **Rain** — total mm, max probability %
- **Wind** — avg speed, max speed, max gusts (km/h)
- **Comfort** — avg humidity %, dew point, visibility (km), cloud cover %
- **Pressure** — avg hPa
- **Metadata** — last fetched timestamp

---

## How to Use This

### Prerequisites
- Microsoft Fabric workspace (F2 capacity or trial)
- A Lakehouse named `WeatherLakehouse` in a workspace named `Weather`
- No external API keys required

### Setup
1. Create a new Lakehouse called `WeatherLakehouse` in your Fabric workspace
2. Create a new Notebook and paste the contents of `weather_fabric_notebook.py` cell by cell
3. Attach `WeatherLakehouse` as the default Lakehouse in the notebook
4. Run all cells — tables will be created automatically
5. Create a Data Pipeline, add a Notebook activity pointing to this notebook
6. Schedule it for 11pm daily (AUS Eastern time)
7. Create a Fabric Data Agent, connect it to `WeatherLakehouse`, select `gold_weather_daily_summary`

### Customising Cities
Edit the `CITIES` list in Cell 1 to add or remove cities:

```python
CITIES = [
    {"name": "Melbourne", "latitude": -37.814,  "longitude": 144.9633},
    {"name": "Sydney",    "latitude": -33.8688, "longitude": 151.2093},
    {"name": "Brisbane",  "latitude": -27.4698, "longitude": 153.0251},
    # Add more cities here
]
```

---

## Sample Data Agent Queries

Once the Data Agent is set up, try asking:

- *"Which city had the highest temperature today?"*
- *"What's the total rainfall forecast for each city this week?"*
- *"Which day will Melbourne have the strongest wind gusts?"*
- *"Compare average humidity across all three cities"*

---

## Author

**Ivy Fiecas-Borjal** — Associate Consultant, Data & AI  
[ifiecas.com](https://ifiecas.com) · [Substack](https://substack.com/@ifiecas)

---

## License

MIT — free to use and adapt.
