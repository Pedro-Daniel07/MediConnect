# MediConnect

Sistema de gestión de salud en PHP puro (MVC, sin frameworks), MySQL y JavaScript vanilla. Cubre el ciclo de atención clínica: citas, historia clínica, recetas, telemedicina y administración.

---

## Módulos

### Paciente

- **Cuenta y perfil:** registro con validaciones, inicio de sesión y edición de datos personales y médicos.
- **Citas:** agendamiento con filtrado de médicos y horarios disponibles, cancelación y reprogramación.
- **Historial clínico:** atenciones, diagnósticos, síntomas, antecedentes y planes de tratamiento.
- **Fórmulas médicas:** recetas con dosis, frecuencia y duración, y código QR verificable.
- **Laboratorio:** resultados de exámenes con rangos de referencia y observaciones.
- **Signos vitales:** peso, altura, presión arterial, frecuencias, temperatura, saturación de O2 y glucosa. Calcula IMC y un puntaje de salud de 0 a 100.
- **Carné digital:** carné imprimible con código QR, grupo sanguíneo, alergias y contacto de emergencia.
- **Vacunación:** dosis, fecha, lote, profesional aplicador y alertas de próximas dosis.
- **Línea de tiempo:** evolución antropométrica y cardiovascular con Chart.js.
- **Orientador de síntomas:** sugiere una especialidad a partir de los síntomas reportados. Muestra un descargo de responsabilidad médica.

### Médico

- **Agenda semanal:** citas programadas, pendientes y confirmadas por día y horario.
- **Consulta:** examen físico, signos vitales, diagnóstico, observaciones y receta en una sola transacción.
- **Prescripción:** fórmulas asociadas a la consulta con código QR.
- **Pacientes atendidos:** historia clínica de pacientes con consultas previas con ese profesional.

### Administrador

- **Auditoría:** eventos del sistema (accesos, acciones clínicas, exportaciones, asignaciones) con IP y agente de usuario.
- **Usuarios y médicos:** roles, credenciales, licencias, tarifas y consultorios.
- **Especialidades:** alta, edición y activación o desactivación.
- **Lista de espera:** asignación automática de cupos liberados y panel para asignar o descartar por prioridad.
- **Reportes:** métricas operativas, citas por estado y demanda por especialidad.
- **Exportación:** citas y pacientes en CSV con codificación UTF-8.

### Funciones transversales

- **Chat clínico:** mensajería paciente–médico con persistencia en base de datos y autorización de contactos.
- **Telemedicina:** videoconsulta WebRTC con control de cámara y micrófono, pantalla compartida y notas clínicas.
- **Notificaciones:** confirmaciones, cancelaciones, asignación de cupos y avisos.
- **Tema claro y oscuro:** preferencia guardada en `localStorage`.
- **Diseño responsivo:** escritorio, tablet y móvil.

---

## Stack y requisitos

- PHP 8.0 o superior, con las extensiones `pdo`, `pdo_mysql`, `session` y `json`. Sin Composer.
- MySQL 8.0+ o MariaDB 10.4+, con InnoDB y PDO.
- Frontend: HTML5, CSS3 (variables, Flexbox, Grid) y JavaScript ES6+.
- Librerías incluidas en el repositorio: Chart.js 3.9.1 y QRCode.js.
- Servidor web: Apache (XAMPP / LAMPP) o el servidor integrado de PHP.
- Node.js 18+, solo si se van a ejecutar las pruebas con Playwright.

---

## Instalación

### 1. Clonar el repositorio

```bash
git clone https://github.com/Pedro-Daniel/MediConnect.git
cd MediConnect
```

### 2. Configurar la base de datos

En `localhost` el sistema usa por defecto el usuario `root` sin contraseña. Para otras credenciales:

```bash
cp config/database.example.php config/database.local.php
```

Edita [config/database.local.php](config/database.local.php):

```php
return [
    'DB_HOST' => 'localhost',
    'DB_NAME' => 'mediconnect',
    'DB_USER' => 'tu_usuario',
    'DB_PASS' => 'tu_contraseña',
    'DB_CHARSET' => 'utf8mb4',
];
```

### 3. Importar la base de datos

```bash
mysql -u root -e "DROP DATABASE IF EXISTS mediconnect;"
mysql -u root < database/database.sql
mysql -u root mediconnect < database/migracion_fase_b.sql
mysql -u root mediconnect < database/migracion_fase_c.sql
```

El detalle de cada script está en la sección [Base de datos](#base-de-datos).

### 4. Iniciar el servidor

**Servidor integrado de PHP** (recomendado para desarrollo):

```bash
php -S localhost:8000 -t public
```

Abre `http://localhost:8000/`.

**Apache con XAMPP o LAMPP:**

1. Copia la carpeta del proyecto a `C:\xampp\htdocs\mediconnect` en Windows, o a `/opt/lampp/htdocs/mediconnect` en Linux.
2. Inicia Apache y MySQL.
3. Abre `http://localhost/mediconnect/public/`.

---

## Base de datos

La base de datos tiene **19 tablas** con claves foráneas e índices.

### Orden de ejecución

1. **[database/database.sql](database/database.sql)** (obligatorio). Crea la base `mediconnect` y las 14 tablas base: `roles`, `intentos_login`, `usuarios`, `especialidades`, `medicos`, `pacientes`, `horarios_medicos`, `citas`, `historias_clinicas`, `medicamentos`, `formulas_medicas`, `formula_medicamentos`, `resultados_laboratorio` y `notificaciones`. Incluye datos semilla (1 administrador, 5 médicos, 10 pacientes y horarios) y la columna virtual `hora_inicio_activa` con índice único, que permite reutilizar cupos cancelados.

2. **[database/migracion_fase_b.sql](database/migracion_fase_b.sql)** (datos de demostración). Agrega 7 especialidades, 7 médicos, 24 pacientes y un histórico semestral de citas atendidas, historias clínicas y prescripciones.

3. **[database/migracion_fase_c.sql](database/migracion_fase_c.sql)** (obligatorio para los módulos avanzados). Agrega columnas de afiliación a `pacientes` y crea 5 tablas: `mensajes`, `vacunaciones`, `signos_vitales`, `lista_espera` y `auditoria_logs`.

Los archivos [database/migracion_login_seguro.sql](database/migracion_login_seguro.sql) y [database/migracion_citas_reutilizar_cupo.sql](database/migracion_citas_reutilizar_cupo.sql) son parches ya fusionados en `database.sql`. Solo hacen falta al actualizar una instalación anterior a noviembre de 2026.

---

## Usuarios de prueba

Todos usan la contraseña `password`.

| Rol | Correo | Acceso |
| :--- | :--- | :--- |
| Administrador | `admin@mediconnect.com` | Sistema completo y centro de mando |
| Médico | `dr.rodriguez@mediconnect.com` | Medicina General |
| Médico | `dr.martinez@mediconnect.com` | Cardiología |
| Médico | `dr.garcia@mediconnect.com` | Pediatría |
| Médico | `dr.lopez@mediconnect.com` | Dermatología |
| Médico | `dr.fernandez@mediconnect.com` | Ginecología |
| Paciente | `paciente1@mediconnect.com` | Laura Gómez (historial completo) |
| Paciente | `paciente2@mediconnect.com` | Pedro Sánchez |
| Paciente | `paciente3@mediconnect.com` | Sofía Ramírez |

Al importar `migracion_fase_b.sql` quedan médicos y pacientes adicionales, hasta el ID 43, con la misma contraseña.

---

## Estructura del proyecto

MVC con 12 controladores, 5 modelos, 32 vistas y 19 tablas.

```
MediConnect/
├── config/                         # Configuración y conexión
│   ├── config.php                  # Constantes, helpers, sesiones, CSRF y auditoría
│   ├── database.php                # Conexión PDO (singleton)
│   ├── database.example.php        # Plantilla de credenciales
│   └── database.local.php          # Credenciales locales (ignorado por git)
├── database/                       # Esquema y migraciones
│   ├── database.sql                # Esquema base y datos semilla
│   ├── migracion_fase_b.sql        # Datos clínicos de demostración
│   ├── migracion_fase_c.sql        # Chat, vacunación, signos, espera y auditoría
│   ├── migracion_login_seguro.sql  # Histórico: parche de intentos_login
│   ├── migracion_citas_reutilizar_cupo.sql # Histórico: parche de hora_inicio_activa
│   └── INSTALACION.md
├── docs/
│   └── ARQUITECTURA.md
├── public/                         # Raíz pública del servidor web
│   ├── index.php                   # Front controller (?page=...)
│   └── assets/
│       ├── css/style.css
│       ├── img/icons.svg
│       └── js/                     # app.js, chart.min.js, qrcode.min.js
├── src/
│   ├── controllers/                # Admin, Api, Auth, Chat, Cita, Dashboard,
│   │                               # Medico, Notificacion, Orientador, Paciente,
│   │                               # Perfil, Telemedicina
│   ├── models/                     # Cita, IntentoLogin, Medico, Paciente, Usuario
│   └── views/                      # admin, auth, chat, citas, dashboard, layout,
│                                   # medico, notificaciones, orientador, paciente,
│                                   # perfil, telemedicina
├── tests/                          # Suite E2E con Playwright
│   ├── flujos.spec.js
│   └── README.md
├── tools/
│   ├── verificar.sh
│   └── RESUMEN_FASE2.md
├── playwright.config.js
├── package.json
├── DEMO_GUIDE.md
├── DESIGN.md
├── PRODUCT.md
└── README.md
```

---

## Seguridad

1. **Fuerza bruta.** [src/models/IntentoLogin.php](src/models/IntentoLogin.php) registra intentos por hash SHA-256 de usuario e IP y bloquea el acceso 30 segundos tras 5 intentos fallidos en 5 minutos.
2. **CSRF.** Token criptográfico por sesión en cada formulario POST, con rechazo explícito si falta o no coincide.
3. **SQL injection.** Consultas preparadas con PDO y emulación de prepared statements desactivada.
4. **Contraseñas.** Hash con `password_hash()` (bcrypt) y verificación con `password_verify()`.
5. **XSS.** Escape de toda salida dinámica con `htmlspecialchars(..., ENT_QUOTES, 'UTF-8')` a través del helper `e()`.
6. **Sesiones.** Cookies `httponly` y `samesite=Lax`, regeneración periódica del identificador, y cierre de sesión solo por POST con CSRF (un GET responde 405).
7. **Roles.** Cada controlador valida sesión y rol con `tiene_rol()`. Un paciente solo ve sus registros; un médico solo ve historias y carnés de pacientes con citas previas.
8. **Auditoría.** Las acciones sensibles quedan en `auditoria_logs`: accesos, fórmulas, atenciones, lista de espera, consultas de carné y exportaciones.

---

## Pruebas

Antes de ejecutar la suite, restablece la base de datos con los comandos de la sección [Importar la base de datos](#3-importar-la-base-de-datos) y confirma que MySQL esté activo.

```bash
npx playwright test --reporter=list
```

No hace falta levantar el servidor a mano: Playwright lo inicia en el puerto 8000 según [playwright.config.js](playwright.config.js).

Los 8 flujos de [tests/flujos.spec.js](tests/flujos.spec.js):

1. Registro, inicio de sesión y dashboard del paciente.
2. Agendamiento de una cita y verificación en el listado.
3. Un paciente no puede ver el carné de otro cambiando el ID en la URL.
4. Un médico no puede consultar el carné de un paciente sin consultas previas.
5. Un paciente que entra a rutas de administración es redirigido.
6. Un médico sin atención previa no puede abrir una historia clínica.
7. Un GET a la acción de cierre de sesión responde 405 y no cierra la sesión.
8. Cancelar por POST una cita completada se rechaza y el estado no cambia.

---

## Documentación

- [docs/ARQUITECTURA.md](docs/ARQUITECTURA.md): controladores, modelos y configuración.
- [tests/README.md](tests/README.md): ejecución de la suite E2E.
- [database/INSTALACION.md](database/INSTALACION.md): importación de la base de datos.
- [PRODUCT.md](PRODUCT.md): definición del producto y alcance funcional.
- [DESIGN.md](DESIGN.md): sistema de diseño visual.
- [DEMO_GUIDE.md](DEMO_GUIDE.md): guion para una demostración de 5 minutos.
- [PROYECTO_COMPLETADO.md](PROYECTO_COMPLETADO.md): resumen de hitos del desarrollo.

---

## Créditos

Proyecto universitario de la Fundación de Estudios Superiores Comfanorte (FESC), desarrollado en el Semillero IDSE (Investigación y Desarrollo de Software). Noviembre de 2026.
