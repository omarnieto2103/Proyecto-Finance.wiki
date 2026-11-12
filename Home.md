# Terminal Financiera Pro

Sistema de escritorio para el seguimiento y auditoría de un portafolio de inversión multiactivo, con conversión automática a pesos colombianos (COP).

## Descripción general

La aplicación permite registrar operaciones de compra y venta de acciones, CDT, bonos y TES, incorporando comisiones del bróker, dividendos con retención en la fuente e intereses de renta fija. Calcula la rentabilidad acumulada y la rentabilidad efectiva anual (E.A.) por activo y del portafolio completo.

## Módulos del sistema

| Módulo | Responsabilidad |
|--------|-----------------|
| `api/cliente_api.py` | Consulta precios de acciones con `yfinance`, tasas de cambio con `open.er-api` y TRM histórica aproximada. |
| `models/accion.py` | Entidad que representa una tenencia de acciones con costo promedio ponderado. |
| `services/gestor_portafolio.py` | Persistencia atómica en JSON y registro validado de operaciones. |
| `services/auditoria_financiera.py` | Cálculo de rentabilidad acumulada, rentabilidad E.A. y valoración de instrumentos. |
| `ui/ventana_principal.py` | Interfaz gráfica en Tkinter con once pestañas navegables. |
| `ui/componentes_graficos.py` | Paletas de color y estilos visuales. |
| `ui/notificaciones.py` | Toasts flotantes para feedback al usuario. |

## Metodología de cálculo

- **Rentabilidad acumulada:** `(Valor_actual + Ingresos − Costos − Valor_invertido) / Valor_invertido × 100`
- **Rentabilidad E.A.:** `((1 + r)^(365/días) − 1) × 100`
- **Valoración de CDT:** `Monto × (1 + Tasa_EA)^(Días/360)` con retención del 7% sobre intereses.
- **Dividendos netos:** `Cantidad × Dividendo_por_acción × (1 − 0.04)`.
- **Costo promedio ponderado:** `(Costo_previo + Compra_nueva) / (Cantidad_previa + Cantidad_nueva)`.

## Instalación

```bash
git clone https://github.com/omarnieto2103/Proyecto-Finance.git
cd Proyecto-Finance
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python main.py
