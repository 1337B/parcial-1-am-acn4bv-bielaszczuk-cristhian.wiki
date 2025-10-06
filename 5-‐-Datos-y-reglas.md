### 5.1 Motor de reglas (resumen)
- Base: configurable por Admin.
- Penalizaciones: `ripio (-20)`, `noche (-10)`, clima `lluvia (-10)`, `nieve (-20)`, `hielo (-30)`.
- Clamps globales: `[20..110]`.
- Clamps admin (si min/max seteados): ajusta al rango definido.
- Razón legible: `"base 80, -20 gravel, -10 night → admin bounds [min=60, max=90] → final 90"`.

### 5.2 Persistencia local
- `SharedPreferences`: `min_speed`, `max_speed`, `base_speed`.

### 5.3 API de clima
- **Open-Meteo** (GET): temperatura, precipitación y `weather_code`.
- Mapper a `WeatherType` (`CLEAR`, `RAIN`, `SNOW`, `ICE`).
- Fallback offline si hay error o el usuario lo fuerza.
