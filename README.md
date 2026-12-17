# Minería de Datos: predicción de hospitalización por síntomas respiratorios

Proyecto de la asignatura Minería de Datos (ciclo 2026B, sección D09, NRC 227395) del Centro Universitario de Ciencias Exactas e Ingenierías (CUCEI), Universidad de Guadalajara. El trabajo sigue la metodología CRISP-DM.

El caso es el área de urgencias de un hospital público que atiende pacientes con enfermedades respiratorias (COVID-19, influenza y otros virus). Con los datos abiertos de la Dirección General de Epidemiología (corte del 16 de noviembre de 2026) se predice, a partir de lo que se conoce cuando la persona llega, si quedará hospitalizada o será dada de alta como ambulatoria. La variable objetivo del conjunto preparado es `HOSPITALIZADO`. El modelado compara regresión logística y árbol de decisión; el informe final se queda con un árbol de decisión (`max_depth=20`, `min_samples_leaf=20`, umbral 0.40).

**Equipo**

- Ríos Ávalos Héctor Manuel (código 220813857)
- Martínez Cortés Gustavo (código 224778924)

**Profesor:** Israel Román Godínez

**Fuente de los datos:** [Datos abiertos de la Dirección General de Epidemiología](https://www.gob.mx/salud/documentos/datos-abiertos-152127) (Secretaría de Salud).

## Estructura

### `instrucciones/`

- `Act_2.1_Instrucciones_Entendimiento_del_negocio.pdf` — Instrucciones de la Actividad 2.1 (entendimiento del negocio).
- `Act_4.1_Instrucciones_Entendimiento_de_los_datos.pdf` — Instrucciones de la Actividad 4.1 (entendimiento de los datos).
- `proyecto_final.pdf` — Instrucciones del proyecto final CRISP-DM.

### `reportes/`

- `Act_3.1_Entendimiento_del_negocio.pdf` — Actividad 3.1: explicación de la fase de entendimiento del negocio, con un caso de ejemplo de abandono de clientes en telecomunicaciones.
- `A03_2_Rios_Avalos_Hector_Manuel_&_Martinez_Cortes_Gustavo.pdf` — Entendimiento del negocio del proyecto: predicción de hospitalización.
- `Actividad_5_2_Procesamiento_de_datos.pdf` — Procesamiento de los datos del proyecto.

### `codigo/`

- `Actividad_4_1_Entendimiento_de_los_datos.ipynb` — Notebook de entendimiento de los datos (recolección, descripción, exploración y calidad).
- `A5_1_Preparacion_de_los_datos_Rios_Avalos_Hector_Manuel_Martinez_Cortes_Gustavo.ipynb` — Notebook de preparación de los datos. Genera `dataset_covid_preparado.csv`.

### `entregables_finales/`

- `Modelado_4_Rios_Avalos_Hector_Manuel_&_Martinez_Cortes_Gustavo.ipynb` — Código final de modelado: regresión logística y árbol de decisión sobre `dataset_covid_preparado.csv`.
- `ProyectoFinal_Gustavo_Martínez_Cortés.pdf` — Informe final del proyecto (30 de noviembre de 2026).

### Datos en la raíz

Los notebooks leen estos archivos desde la raíz del repositorio:

- `COVID19MEXICO.csv` — Base de casos del corte del 16 de noviembre de 2026 (117,102 registros, 42 columnas).
- `240708 Descriptores_.xlsx` — Diccionario de columnas de la Dirección General de Epidemiología.
- `240708 Catalogos.xlsx` — Catálogos de códigos de la misma fuente.
- `dataset_covid_preparado.csv` — Conjunto preparado que usa el informe final y el notebook de modelado (117,089 registros, 58 columnas; la clase es `HOSPITALIZADO`).
