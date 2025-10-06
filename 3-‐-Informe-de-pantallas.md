### 3.1 MainActivity – Menú principal
**Objetivo:** entrada clara al flujo: Driver vs Admin.  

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