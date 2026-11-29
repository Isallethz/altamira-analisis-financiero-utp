# Altamira Análisis Financiero — Examen Parcial N° 3

Aplicación web interactiva en **Flask** para el análisis financiero de **Industrias Plásticas Altamira, S.A.** (2024–2025), desarrollada para la asignatura **8402 - Administración Financiera** (UTP · FISC).

![Menú y Dashboard](<img width="1852" height="906" alt="image" src="https://github.com/user-attachments/assets/de73dfac-69c8-4b41-bea3-955e40864436" />
)

## Arquitectura y Módulos
- **Dashboard (`/`):** Resumen ejecutivo 2025, semáforo de las 13 razones, KPIs y validación contra 2024.
- **1. Captura de datos (`/captura`):** Edición en vivo de las 50 cuentas de 2025, estados 2023–2024 y parámetros, con validación de cuadre (`Activos = Pasivos + Capital`) y botón **Restablecer datos del parcial** (`POST /restablecer`).
- **2. Estado de resultados (`/resultados`):** Ventas netas, costo de ventas, utilidad bruta, UAII, ISR (25%), utilidad neta y UPA.
- **3. Balance general (`/balance`):** Comparativo 2024–2025 con conciliación automática de utilidades retenidas.
- **4. Flujo de efectivo (`/flujo`):** Método indirecto y cálculo de flujo de efectivo libre.
- **5. Razones financieras (`/razones`):** 13 razones filtrables por categoría (`Rentabilidad`, `Utilización de activos`, `Liquidez`, `Utilización de deudas`, `Sistema Du Pont` y `Ver todas`).
- **6. Análisis horizontal y vertical (`/analisis`):** Filtros por Tipo (`Horizontal`, `Vertical`, `Ambos`) y Estado (`Estado de Resultados`, `Balance General`, `Ambos`) + gráficos Chart.js.
- **7. Indicadores complementarios (`/complementarios`):** Los 7 sub-puntos del Punto 7 del parcial.
- **Presentación institucional (`/institucional`)** y **Manual de uso (`/manual`)**.

## Instalación y Ejecución
```bash
pip install -r requirements.txt
python app.py
```
Abrir en el navegador: `http://127.0.0.1:5000`

## Documentos Generados
- `docs/Informe_Ejecutivo_Altamira.docx` — Diagnóstico integral 2024–2025 y respuestas detalladas.
- `Manual_Uso_Altamira.docx` — Guía rápida de uso.
- `Pruebas_Modulos_Altamira.pdf` — Reporte consolidado de pruebas.
