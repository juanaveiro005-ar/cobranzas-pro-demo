# Cobranzas Pro — Sistema Web de Gestión de Cobranzas (Demo)

Aplicación web para administrar carteras de cobranzas, controlar cuotas e historial de ingresos por cliente, visualizar métricas en un dashboard interactivo y exportar reportes ejecutivos en **Excel (.xlsx)**, **PDF** e **imagen PNG**.

> **Nota sobre esta versión de portafolio:** El proyecto original fue desarrollado para uso interno en producción con sincronización multiusuario en tiempo real mediante **Firebase Realtime Database**. Para esta demostración pública se reemplazó la base de datos por persistencia local en el navegador (`localStorage`) y se cargaron datos 100 % ficticios para que cualquier persona pueda explorar todas las funciones de forma segura.

---

## Acceso rápido a la demostración

En la pantalla de inicio podés entrar en 1 clic o usar las siguientes credenciales de prueba:

| Rol | Usuario | Contraseña | Permisos |
| :--- | :--- | :--- | :--- |
| **Administrador (Editor)** | `admin` | `demo123` | Crear, editar y eliminar clientes, registrar ingresos y observaciones, administrar agentes/instituciones y restaurar datos demo. |
| **Supervisor (Solo lectura)** | `consulta` | `demo123` | Visualización de planillas, filtros, dashboard y exportación de reportes sin permisos de modificación. |

---

## Funcionalidades principales

* **Gestión de cartera (CRUD completo):** alta, edición, consulta detallada y eliminación de clientes, con configuración flexible de cuotas (`1/2`, `2/2`, `1/3`, `1/4`, `Pagado`).
* **Flujo de estados y auto-renovación:** seguimiento por estados (*Pendiente*, *En Análisis*, *Descuento Banco*, *Concretado*, *Cobrado*, *No Cesado*, *Judicializar*) con fecha automática de renovación a 25 días tras marcar un cobro.
* **Historial independiente por cliente:**
  * **Historial de ingresos:** registro de múltiples pagos por fecha, monto y tipo (`Cobrado` / `Concretado`), usado para calcular los ingresos reales por período.
  * **Bitácora de observaciones:** comentarios fechados con autor y orden cronológico.
* **Filtros combinados:** filtrado simultáneo por estado, agente, institución, búsqueda por nombre o documento, rango de fechas de gestión y rango de fechas de pago.
* **Dashboard analítico:** tarjetas KPI y gráficos dinámicos con **Apache ECharts** (ingresos vs. pendientes por institución y evolución mensual de cobros).
* **Reportes y exportación del lado del cliente:**
  * **Excel (.xlsx)** multi-hoja (*Detalle* con autofiltro + *Resumen* de métricas) con **SheetJS**.
  * **PDF** corporativo en formato apaisado con paginación y encabezado mediante **jsPDF + AutoTable**.
  * **Capturas PNG** de las tablas resumen con **html2canvas**.
* **Control de sesión:** cierre automático por inactividad o cierre de pestaña (30 minutos).

---

## Stack tecnológico

* **Interfaz y reactividad:** HTML5, JavaScript (ES6+), [Tailwind CSS](https://tailwindcss.com/), [Alpine.js](https://alpinejs.dev/)
* **Visualización de datos:** [Apache ECharts](https://echarts.apache.org/)
* **Exportación de reportes:** [SheetJS (xlsx)](https://sheetjs.com/), [jsPDF](https://github.com/parallax/jsPDF) + `jspdf-autotable`, [html2canvas](https://html2canvas.hertzen.com/)
* **Persistencia:** `localStorage` en esta demo (Firebase Realtime Database en la versión original de producción)

---

## Cómo ejecutarlo localmente

No requiere compilación ni instalación de dependencias:

1. Cloná o descargá este repositorio.
2. Abrí `index.html` directamente en tu navegador (o servilo con cualquier servidor estático como Live Server).

---

## Posibles mejoras técnicas futuras

* Migrar el control de acceso a **Firebase Authentication** con reglas de seguridad (`database.rules.json`) validadas en servidor.
* Modularizar la aplicación separando vistas, servicios de datos y helpers mediante **Vite** y **TypeScript**.
* Incorporar pruebas unitarias para los cálculos de ingresos por período y validaciones de estados.
