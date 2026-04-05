# Australian Weather Pipeline — Microsoft Fabric + Open-Meteo

An end-to-end data engineering project built on Microsoft Fabric. It pulls live weather data from the Open-Meteo API (free, no API key needed) for three Australian cities, processes it through a medallion architecture, and exposes it via a Fabric Data Agent for natural language querying.

---

## What it does

Calls the Open-Meteo API daily for Melbourne, Sydney, and Brisbane. Raw JSON lands in a Bronze layer in OneLake, gets cleaned and structured into Silver Delta tables, then aggregated into a Gold summary table — one row per city per day. A Fabric Data Agent sits on top so you can ask questions in plain English like:

- Which city will be warmest this week?
- What is the rain forecast for Melbourne?
- Which day has the highest UV index across all cities?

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
               (avg/max temp, rain, wind, humidity, visibility per city per day)
                        │
                        ▼
               Fabric Data Agent
               (natural language queries over live weather data)
```

---

## Tech stack

| Layer | Tool |
|---|---|
| Platform | Microsoft Fabric |
| Storage | OneLake (Delta / Parquet) |
| Ingestion | Fabric Data Pipeline + PySpark Notebook |
| Transformation | PySpark |
| Serving | Fabric Data Agent (preview) |
| API | Open-Meteo (free, no key needed) |

---

## Medallion layers

| Layer | Table | What is in it |
|---|---|---|
| Bronze | Files/bronze/weather/*.json | Raw API response, one file per city per run |
| Silver | silver_weather_current | Current conditions snapshot |
| Silver | silver_weather_hourly | Hourly forecast — temperature, rain, wind, visibility, cloud cover |
| Silver | silver_weather_daily | Daily forecast — min/max temp, UV, sunrise/sunset, rain sum |
| Gold | gold_weather_daily_summary | Aggregated daily summary per city, built for reporting and AI querying |

---

## How to set it up

You will need a Microsoft Fabric workspace with F2 capacity or a free trial. No external API keys required.

1. Create a Lakehouse called `WeatherLakehouse` in a workspace called `Weather`
2. Create a new Notebook and paste the contents of `weather_fabric_notebook.py` cell by cell
3. Attach `WeatherLakehouse` as the default Lakehouse in the notebook
4. Run all cells — the Delta tables will be created automatically
5. Create a Data Pipeline, add a Notebook activity pointing to this notebook, and schedule it for 11pm daily (AUS Eastern time)
6. Create a Fabric Data Agent, connect it to `WeatherLakehouse`, and select `gold_weather_daily_summary`

To add or change cities, edit the `CITIES` list in Cell 1:

```python
CITIES = [
    {"name": "Melbourne", "latitude": -37.814,  "longitude": 144.9633},
    {"name": "Sydney",    "latitude": -33.8688, "longitude": 151.2093},
    {"name": "Brisbane",  "latitude": -27.4698, "longitude": 153.0251},
]
```

---

## Things to ask the Data Agent

- Which city had the highest temperature today?
- What is the total rainfall forecast for each city this week?
- Which day will Melbourne have the strongest wind gusts?
- Compare average humidity across all three cities

---

## Author

Ivy Fiecas-Borjal — Associate Consultant, Data & AI

[ifiecas.com](https://ifiecas.com) · [Substack](https://substack.com/@ifiecas)

---

## License

MIT — free to use and adapt.
