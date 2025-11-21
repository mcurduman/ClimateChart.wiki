### Server

- The backend exposes gRPC endpoints for weather data retrieval.
- Weather data is stored in MongoDB and accessed via repository/service layers.
- The main logic for fetching weather data is implemented in:
  - `server/handlers/weather_service_servicer.py`
  - `server/repositories/weather_repository.py`
  - `server/services/weather_service.py`
- Supports queries for daily, historical, and location-based weather data.
- Handles authentication and API key validation for secure access.

### Web Client

- The web client interacts with the backend via HTTP/JSON (proxied through Envoy).
- Weather data is fetched and visualized using React components:
  - `src/components/WeatherChart.tsx`
  - `src/components/WeatherChartTable.tsx`
  - `src/components/WeatherChartDisplay.tsx`
- Users can select locations, date ranges, and view weather characteristics.
- Data is displayed in interactive charts and tables for easy analysis.

**This integration enables users to seamlessly request, view, and analyze weather data through a modern web interface backed by robust server APIs.**