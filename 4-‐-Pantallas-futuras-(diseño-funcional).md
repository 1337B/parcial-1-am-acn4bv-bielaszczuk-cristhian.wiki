> Estas secciones son base para los **mocks** y el desarrollo posterior.

### 4.1 Login
**Objetivo:** acceso por rol.

**Requisitos:**
- Email/usuario + contraseña.
- “Recordarme” (opcional).
- Feedback de error y bloqueo tras intentos fallidos.

**Flujo:**
1) Usuario ingresa credenciales → Auth (API o local demo).  
2) Si `role=ADMIN` → `AdminSettingsActivity` (con acceso a ABM).  
3) Si `role=DRIVER` → `DriverDashboardActivity`.

**Seguridad mínima:**
- No guardar contraseñas.  
- (En MVP se mockea autenticación.)

---

### 4.2 Registro (alta de usuarios por Admin)
**Objetivo:** **solo el Admin** puede crear cuentas.

**Formulario:**
- Nombre, email/usuario, rol (`DRIVER`/`ADMIN`), contraseña inicial.
- Estado (activo/inactivo).

**Reglas:**
- Emails únicos.
- Drivers solo acceden al dashboard; Admin tiene menú con Settings + ABM.

---

### 4.3 ABM de Usuarios (Admin)
**Listado:**
- Tabla simple con: nombre, email, rol, estado.
- Acciones: crear, editar (rol/estado), reset password, eliminar.

**Flujos:**
- **Crear** → formulario de registro (arriba).
- **Editar** → modal o pantalla con cambios de rol/estado.
- **Eliminar** → confirmación.

**Permisos:**
- Solo Admin ve este módulo.