### 3.1 MainActivity – Menú principal
**Objetivo:** entrada clara al flujo: Driver vs Admin.  


## Pantalla Main:

> Expectativa mock vs Realidad

<img width="370" height="830" alt="MainDash" src="https://github.com/user-attachments/assets/fedcc4fa-897f-47ad-9ef7-29e3ebe3e80b" /> <img width="461" height="808" alt="main" src="https://github.com/user-attachments/assets/7b8e83a8-45a8-4bf5-af78-e8c05a4a7dcd" />

## Admin Dashboard

> Expectativa mock vs Realidad

<img width="370" height="830" alt="AdminSpeed" src="https://github.com/user-attachments/assets/5be69062-ff59-4f71-9ef8-9d2cb5ea246e" />
<img width="423" height="749" alt="adminv" src="https://github.com/user-attachments/assets/c0ff474a-2622-4828-b17b-00a1513c711d" />

## Driver Dashboard

> Expectativa mock vs Realidad

<img width="440" height="960" alt="DriverDashb" src="https://github.com/user-attachments/assets/647a827f-ff1d-4c96-88be-72b9c2ce880d" />
<img width="458" height="946" alt="driverc" src="https://github.com/user-attachments/assets/b7b9d478-4c54-48de-b17c-1688592bdc5b" />




**Componentes clave:**
- Título “Fleet Safety”.
- Ícono/ilustración `velocity` (SVG).
- Botones `Driver Dashboard` y `Admin Settings` (MaterialButton).

**Eventos:**
- `onClick` → navegación a `DriverDashboardActivity` o `AdminSettingsActivity`.
**Diseño:**
- `ConstraintLayout`, tipografía y colores de tema, botones redondeados.

---

### 3.2 DriverDashboardActivity – Tablero del conductor
**Objetivo:** mostrar **velocidad segura** y **explicación** con la menor fricción posible.

**Layout y UI:**
- Encabezado con clima: temperatura y precipitación.
- **Indicador central**:
  - `ProgressBar` horizontal estilizado tipo “gauge”.
  - `TextView` grande con el valor (km/h).
  - Ícono `car` (SVG) alineado al valor.
- Controles:
  - `Switch` “Use offline weather”.
  - `RadioGroup`: `Day` / `Night`.
  - `Spinner`: `Asphalt` / `Gravel`.
  - Botón **Recalculate**.
- **Historial** (scroll): tarjetas dinámicas con hora, “Max: N km/h” y razón.

**Lógica:**
- Si `offline`: usa `WeatherSnapshot` por defecto; si no, consulta **Open-Meteo**.
- Construye `DriverSettings` desde UI + `SettingsStore`.
- `SpeedRuleEngine` aplica penalizaciones (ripio/noche/lluvia/nieve/hielo), clamps globales (20–110) y límites admin; genera una **razón** legible.
- UI actualiza número, **anima** el progreso, persiste una **card** en historial.

**Estados de error:**
- Fallo de red → `Toast` + fallback a condiciones por defecto.

---

### 3.3 AdminSettingsActivity – Configuración del administrador
**Objetivo:** definir parámetros de política de velocidad.

**Controles:**
- Campos: `Minimum Speed`, `Maximum Speed`, `Base Speed`.
- Botón **Save**.

**Validaciones:**
- Campos obligatorios, enteros, `min ≤ max`.

**Persistencia:**
- `SettingsStore` (`SharedPreferences`): `min_speed`, `max_speed`, `base_speed`.

TO-DO
**Futuro cercano:**
- Botón “Gestionar usuarios” (navega al ABM).
<img width="706" height="1600" alt="AdminABM" src="https://github.com/user-attachments/assets/92301602-f194-4316-b3d3-3b1e542f24ee" />

