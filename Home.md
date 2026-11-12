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

## Instalación

```bash
git clone https://github.com/omarnieto2103/Proyecto-Finance.git
cd Proyecto-Finance
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
python main.py
```

## Guía de uso

1. Depositar efectivo en la pestaña **Cuenta**.
2. Abrir un CDT en la pestaña **CDT** con monto, plazo y tasa E.A.
3. Adquirir bonos o TES en las pestañas correspondientes.
4. Consultar y operar acciones en la pestaña **Acciones**.
5. Registrar dividendos en la pestaña **Dividendos**.
6. Revisar rentabilidad en la pestaña **Rendimiento**.
7. Simular inversiones históricas en la pestaña **Simulación**.

## Documentación adicional

- [README del repositorio](https://github.com/omarnieto2103/Proyecto-Finance)
- [Diagrama de clases](../docs/uml/diagrama_clases.puml)
