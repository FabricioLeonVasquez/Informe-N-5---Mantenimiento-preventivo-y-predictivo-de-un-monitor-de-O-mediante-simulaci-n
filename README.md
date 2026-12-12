# Mantenimiento preventivo y predictivo de un monitor de O₂

Guía de replicación de una práctica académica de ingeniería biomédica mediante **LTspice**.

## Contenido

La práctica se divide en tres etapas:

1. **Etapa A — Mantenimiento preventivo:** comprobación de cuatro configuraciones del monitor, identificación de fallas y verificación de las acciones correctivas.
2. **Etapa B — Mantenimiento predictivo:** análisis de la pérdida de sensibilidad de la celda galvánica y estimación del límite de calibración.
3. **Etapa C — Intervalo de calibración:** simulación de un registro de FiO₂ intraoperatoria y evaluación de falsas alarmas por degradación de la celda.

## Resultados de referencia del informe

| Parámetro | Resultado |
|---|---:|
| Sensibilidad inicial | 10 mV |
| Pérdida estimada de sensibilidad | 0.1341 mV/mes |
| Ajuste lineal | R² = 0.9986 |
| Señal mínima calibrable (RF = 30 kΩ) | 6.7742 mV |
| Reemplazo proyectado | 24.1 meses |
| Umbral sin falsa alarma en el caso analizado | 8.60 mV |
| Primer valor con falsa alarma | 8.55 mV |
| Tiempo de alarma reportado para S = 8.55 mV | 909.85 s |
| Intervalo máximo entre calibraciones | 10.4 meses |

Estos son resultados consignados en el informe de laboratorio; no constituyen validación clínica de un equipo real.

## Archivos de simulación

Los esquemáticos originales de LTspice y el registro de FiO₂ se han recibido y están organizados en el paquete descargable de esta entrega. La carpeta incluye documentación paso a paso, esquemáticos, datos, script de regresión y notas de resultados.

**Descarga del paquete completo:** [monitor-o2-mantenimiento-actualizado.zip](https://github.com/FabricioLeonVasquez/Informe-N-5---Mantenimiento-preventivo-y-predictivo-de-un-monitor-de-O-mediante-simulaci-n/releases)

> Si el enlace de Releases todavía no muestra un archivo, descarga el ZIP adjunto a la conversación donde se preparó esta versión y descomprímelo localmente.

## Pendiente de completar

Falta incorporar los valores individuales de la **Tabla 6**, con las mediciones históricas bimestrales de sensibilidad de la celda (meses 0 a 12). Por eso `datos/historico-celda.csv` permanece como plantilla vacía. No se han inventado ni reconstruido datos.

También deben añadirse las capturas de las corridas y la hoja de cálculo original, si están disponibles.

## Observación sobre la Etapa B

El archivo `ETAPA B.asc` recibido contiene `S=6.4742mV`, `RF=30k` y `VOS=0`. La guía calcula un límite teórico de `6.7742mV` y reporta además una corrida de comprobación con `6.4742mV`. Se conserva el esquemático tal como fue entregado y se documenta la diferencia para evitar confundir ambas condiciones.

## Requisitos

- LTspice (el informe original indica la versión 24.0.12).
- Python 3 para ejecutar el script auxiliar de regresión (opcional).
- Una hoja de cálculo para revisar los datos y resultados.

## Alcance y seguridad

Este repositorio documenta una práctica de simulación académica con un modelo simplificado. No es un diseño validado para uso clínico ni reemplaza procedimientos de mantenimiento, calibración o seguridad establecidos por el fabricante de un monitor real.
