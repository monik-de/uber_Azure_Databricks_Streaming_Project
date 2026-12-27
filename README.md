# Uber Ride Streaming Pipeline using Azure Event Hubs and Databricks

> **Status: In progress.** This README describes the design. The pipeline code is not in this repository yet.

## Overview

This project is designed to be an end-to-end streaming pipeline for ride booking data. A web app creates ride events, Azure Event Hubs receives them, Azure Data Factory (ADF) brings in the lookup files, and Azure Databricks cleans them using the Medallion Architecture (Bronze → Silver → Gold), with Silver combining the data into one big stream.

The final Gold layer is planned to be a star schema with a fact table and dimension tables that are ready for analytics and reporting.

## Architecture Diagram

```mermaid
flowchart LR
    A[Web app] --> B[Azure Event Hubs]
    F[GitHub lookup files] --> G[Azure Data Factory]
    G --> H[Azure Data Lake]
    B --> C[Bronze: raw data]
    H --> C
    subgraph Databricks
        C --> D[Silver: one big stream]
        D --> E[Gold: star schema]
    end
```

## Planned Features

- **Streaming ingestion:** the web app sends ride events to Event Hubs as they are created.
- **Batch ingestion:** ADF copies the lookup files from GitHub into Azure Data Lake.
- **Medallion Architecture:**
  - Bronze keeps the raw events.
  - Silver removes duplicates, fixes data types and adds city and vehicle names.
  - Gold organises the data for reporting.
- **Incremental loading:** only new events are processed each time.
- **History tracking:** SCD Type 2 keeps old and new versions of records that change.
- **Data quality checks:** flag rides with missing IDs or negative fares.
- **Safe secrets:** the connection string stays in a `.env` file that is not uploaded.

## Tech Stack

- **Streaming:** Azure Event Hubs
- **Batch ingestion:** Azure Data Factory (ADF)
- **Storage:** Azure Data Lake Storage
- **Processing:** Azure Databricks
- **Source app:** FastAPI
- **Languages:** Python, PySpark, SQL
- **Package manager:** uv
- **Version control:** Git and GitHub

## Planned Dataset

| Data | Example columns |
|---|---|
| Ride events | ride_id, passenger_id, driver_id, city_id, vehicle_type_id, fare_amount, booking_time |
| Cities | city_id, city_name |
| Vehicle types | vehicle_type_id, vehicle_type_name |

## Project Structure (planned)

```
uber_Azure_Databricks_Streaming_Project/
├── src/              # web app and Event Hubs sender
├── databricks/       # Bronze, Silver and Gold code
├── pyproject.toml    # Python dependencies
└── README.md
```

## Setup and Usage

Setup steps, run commands and sample queries will be added once the pipeline is working.

## Author

**Moni**
