# Airline Flight Delays and Cancellations Dashboard

## Description
This Power BI project provides an interactive dashboard to visualize and analyze cancelled and delayed flights in the USA. The dashboard helps identify patterns in flight disruptions, including causes of delays and cancellations, trends over time, and impacts by airlines and airports.

## Data Sources
The project uses the following CSV files containing flight data:
- **airlines.csv**: Contains information about airlines, including airline codes and names.
- **airports.csv**: Includes details on airports, such as airport codes, names, cities, and states.
- **cancellation_codes.csv**: Lists codes and descriptions for flight cancellation reasons.
- **flights.csv**: The main dataset with flight records, including departure/arrival times, delays, cancellations, and related metrics.

## Setup Instructions
1. Ensure you have Power BI Desktop installed on your machine.
2. Open `Flight Status Dashboard.csv` in Power BI Desktop.
3. 
## Usage
- **Filters**: Use slicers to filter by date range, airline, airport, or cancellation reason.
- **Visualizations**:
  - View delay distributions by cause (e.g., weather, carrier issues).
  - Analyze cancellation rates over time.
  - Explore geographic patterns of delays and cancellations.
- Interact with the dashboard by clicking on charts to drill down into specific data points.

## Files
- `airlines.csv`: Airline reference data.
- `airports.csv`: Airport reference data.
- `cancellation_codes.csv`: Cancellation reason codes.
- `flights.csv`: Core flight data.
- `README.md`: This file.

## Requirements
- Power BI Desktop (free download from Microsoft).
- Basic knowledge of Power BI for building the dashboard.

## Data Model
![Data Model](data_model.png)

## Visualizations
![Dashboard](dashboard.png)

## Insights
This dashboard can reveal insights such as peak delay periods, most affected airlines, and common cancellation causes, aiding in operational improvements for airlines and better planning for travelers.