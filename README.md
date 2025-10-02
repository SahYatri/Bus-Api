# Bus Occupancy API

## Overview

Bus Occupancy API is a FastAPI-based backend service for tracking and managing bus occupancy data. It integrates with a PostgreSQL database and provides endpoints for submitting, retrieving, and analyzing occupancy and alert data for buses equipped with cameras. The API is designed for real-time monitoring, alerting, and historical analysis of bus occupancy.

---

## Features

- **Submit Occupancy Data**: Record occupancy and capacity for a bus (camera).
- **Alerts**: Automatically generates alerts for overcapacity and near-full buses.
- **Retrieve Latest Occupancy**: Get the most recent occupancy data for a bus.
- **Occupancy History**: Fetch historical occupancy logs for a bus.
- **System Statistics**: View system-wide stats (active buses, records, alerts, averages).
- **Bus List**: Get all buses with their latest status.
- **Bus Alerts**: Retrieve recent alerts for a specific bus.
- **Health Check**: Check API and database health.

---

## API Endpoints

| Endpoint                        | Method | Description                                 |
|---------------------------------|--------|---------------------------------------------|
| `/`                             | GET    | Root endpoint with API info and endpoints    |
| `/health`                       | GET    | Health check for API and database           |
| `/api/occupancy`                | POST   | Submit occupancy data                       |
| `/api/occupancy/{camera_id}`    | GET    | Get latest occupancy for a bus              |
| `/api/history/{camera_id}`      | GET    | Get occupancy history for a bus             |
| `/api/stats`                    | GET    | Get system-wide statistics                  |
| `/api/buses`                    | GET    | Get all buses with latest status            |
| `/api/alerts/{camera_id}`       | GET    | Get recent alerts for a bus                 |

---

## Data Models

### OccupancyData
```python
class OccupancyData(BaseModel):
    camera_id: str
    occupancy: int
    capacity: int
    timestamp: Optional[datetime] = None
```

### AlertData
```python
class AlertData(BaseModel):
    camera_id: str
    alert_type: str
    message: str
    occupancy: int
    capacity: int
```

---

## Database Tables (expected)

- **buses**: Stores bus info (camera_id, bus_number, route)
- **occupancy_logs**: Stores occupancy records (camera_id, occupancy, capacity, timestamp)
- **alerts**: Stores alerts (camera_id, alert_type, message, occupancy, capacity, created_at)

---

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone <repo-url>
   cd Bus-Api
   ```
2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```
3. **Set up PostgreSQL database**
   - Create a database and set the `DATABASE_URL` environment variable:
     ```bash
     export DATABASE_URL=postgresql://<user>:<password>@<host>:<port>/<dbname>
     ```
   - Ensure tables (`buses`, `occupancy_logs`, `alerts`) exist as described above.
4. **Run the API server**
   ```bash
   uvicorn bus_api:app --host 0.0.0.0 --port 8000
   ```

---

## Usage Examples

### Submit Occupancy Data
```http
POST /api/occupancy
Content-Type: application/json
{
  "camera_id": "CAM123",
  "occupancy": 45,
  "capacity": 50
}
```

### Get Latest Occupancy
```http
GET /api/occupancy/CAM123
```

### Get Occupancy History
```http
GET /api/history/CAM123?hours=24&limit=100
```

### Get System Stats
```http
GET /api/stats
```

### Get All Buses
```http
GET /api/buses
```

### Get Alerts for a Bus
```http
GET /api/alerts/CAM123?limit=10
```

---

## Environment Variables

- `DATABASE_URL`: PostgreSQL connection string (required)
- `PORT`: Port for API server (default: 8000)

---

## Logging

- Uses Python's `logging` module for info, warnings, and errors.

---

## CORS

- CORS is enabled for all origins, allowing cross-origin requests.

---

## Requirements

See `requirements.txt` for all dependencies:
- fastapi
- uvicorn[standard]
- asyncpg
- pydantic
- python-multipart

---

## License

Specify your license here.

---

## Author

Specify author/contact info here.
