## 2) Arquitectura y módulos

- **UI (`ui`)**
  - `MainActivity`: landing con dos botones (Driver / Admin).
  - `DriverDashboardActivity`: tablero del conductor.
  - `AdminSettingsActivity`: límites y base.
  - `SettingsStore`: acceso a `SharedPreferences`.
- **Dominio (`domain`)**
  - `DriverSettings` (builder), `RoadType`, `TimeOfDay`.
  - `WeatherSnapshot`, `WeatherType`.
  - `SpeedRuleEngine`: motor de reglas y justificación textual.
- **Datos remotos (`data.remote`)**
  - `OpenMeteoWeatherService`: HTTP (GET) a Open-Meteo, parser JSON, `WeatherCallback`.
  - `WeatherMapper`: traducción de la API al modelo `WeatherSnapshot`.

**Flujo de alto nivel (Driver):**

`UI (click Recalculate)` → lee settings (`SettingsStore`) + estado de UI → `OpenMeteoWeatherService` (clima) → `SpeedRuleEngine` (cálculo) → UI (animación de progreso, número, historial, explicación).