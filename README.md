# Mantenimiento preventivo y predictivo de un monitor de O₂ mediante LTspice

Guía de reproducción de la práctica de laboratorio desarrollada para el curso **Taller de Equipos Biomédicos II** de la Escuela Profesional de Ingeniería Biomédica de la Universidad Nacional Mayor de San Marcos.

El proyecto utiliza un modelo simplificado de un monitor de oxígeno para estudiar tres aspectos del mantenimiento: la verificación de desempeño y diagnóstico de fallas, la estimación de la vida útil de una celda galvánica y el efecto de la deriva de sensibilidad sobre las alarmas durante un registro de FiO₂ intraoperatoria.

---

## Contenido

- [1. Objetivo de la práctica](#1-objetivo-de-la-práctica)
- [2. Descripción del modelo](#2-descripción-del-modelo)
- [3. Requisitos y archivos](#3-requisitos-y-archivos)
- [4. Preparación del entorno](#4-preparación-del-entorno)
- [5. Cómo ejecutar las simulaciones](#5-cómo-ejecutar-las-simulaciones)
- [6. Etapa A: verificación de desempeño](#6-etapa-a-verificación-de-desempeño)
- [7. Etapa B: tendencia y vida útil de la celda](#7-etapa-b-tendencia-y-vida-útil-de-la-celda)
- [8. Etapa C: intervalo entre calibraciones](#8-etapa-c-intervalo-entre-calibraciones)
- [9. Resultados de referencia](#9-resultados-de-referencia)
- [10. Problemas frecuentes](#10-problemas-frecuentes)
- [11. Limitaciones y reproducibilidad](#11-limitaciones-y-reproducibilidad)
- [12. Referencias](#12-referencias)

## 1. Objetivo de la práctica

Aplicar, mediante LTspice, un protocolo de verificación de desempeño y un análisis de mantenimiento predictivo a un modelo simplificado de monitor de O₂.

Los objetivos específicos son:

1. Ejecutar una verificación funcional, identificar el bloque asociado a cada no conformidad y comprobar el efecto de la acción correctiva dentro del modelo.
2. Estimar, a partir de la tendencia histórica de sensibilidad de la celda galvánica, cuándo se alcanza el límite de calibración.
3. Estimar el intervalo máximo entre calibraciones que evita falsas alarmas de FiO₂ baja durante el registro quirúrgico utilizado en el estudio.

## 2. Descripción del modelo

El circuito representa el recorrido de la señal desde la concentración de oxígeno hasta la indicación y las alarmas:

1. **FiO₂ de referencia (`fio2`):** fuente que representa la concentración de oxígeno aplicada al modelo. En la simulación, cada voltio equivale numéricamente a un punto porcentual de FiO₂; por ejemplo, 21 V representa 21 %.
2. **Celda galvánica:** se representa mediante la fuente de comportamiento arbitrario `B1`, definida por la expresión:

   ```text
   V = V(fio2)*{S}/21
   ```

   `S` representa la sensibilidad de la celda en aire (21 % de O₂), expresada en mV en los parámetros del experimento. El modelo es linealizado y no representa todos los fenómenos electroquímicos de una celda real.

3. **Acondicionamiento de señal:** el amplificador operacional `U1` está configurado como amplificador no inversor. La ganancia se determina mediante:

   \[
   G=1+\frac{R_F}{R_g}, \qquad R_g=1\;k\Omega
   \]

   `RF` es la resistencia de realimentación ajustable. El parámetro `VOS` introduce un offset en la entrada no inversora para estudiar errores aditivos.
4. **Punto de prueba `TP2`:** la salida acondicionada representa la lectura del monitor. La conversión usada en el informe es:

   ```text
   Lectura (%) = V(TP2) × 100
   ```

5. **Comparadores:** `U2` implementa la alarma de FiO₂ baja, con umbral nominal de 30 % (0.300 V en el punto de comparación). `U3` representa la alarma técnica, cuyo umbral nominal corresponde a 109 %.
6. **Alimentación:** el modelo utiliza `VCC = 12 V` y `VEE = −12 V`. Las salidas de los comparadores se interpretan cerca de los rieles: aproximadamente +12 V cuando la salida está activa y −12 V cuando está inactiva.

Los tres amplificadores operacionales se modelan con `UniversalOpAmp2`, con parámetros por defecto y offset interno nulo. El offset analizado se introduce mediante la fuente controlada `V3` y el parámetro `VOS`.

### Parámetros principales

| Parámetro | Significado | Condición nominal / rango estudiado |
|---|---|---|
| `S` | Sensibilidad de la celda en aire | 10 mV como referencia inicial |
| `VOS` | Offset introducido en la entrada de U1 | 0 mV nominal; 20 mV en el caso de falla del Equipo 4 |
| `RF` | Resistencia de realimentación | 15–30 kΩ; 20 kΩ en condición inicial |
| `Rg` | Resistencia de referencia del amplificador | 1 kΩ |
| `VCC` | Alimentación positiva | 12 V nominal |
| `VEE` | Alimentación negativa | −12 V nominal |

## 3. Requisitos y archivos

### Software

- **LTspice 24.0.12** o una versión compatible con los esquemáticos suministrados. El informe de laboratorio utilizó LTspice 24.0.12.
- **Microsoft Excel** (el informe utilizó Office 2016) u otra hoja de cálculo que permita realizar regresión lineal por mínimos cuadrados.
- **Python 3** es opcional si se utiliza el script auxiliar incluido en `scripts/` para analizar los datos históricos.

### Archivos de simulación

| Archivo | Uso |
|---|---|
| `simulaciones/etapa-a/ETAPA A.asc` | Verificación de los cuatro escenarios de la Etapa A. |
| `simulaciones/etapa-b/ETAPA B.asc` | Evaluación del límite de calibración de la celda. |
| `simulaciones/etapa-c/ETAPA C.asc` | Simulación transitoria del registro quirúrgico. |
| `datos/caso95_fio2.txt` | Serie temporal de FiO₂ utilizada como entrada PWL en la Etapa C. |
| `datos/historico-celda.csv` | Plantilla para registrar las mediciones históricas de sensibilidad. |

Mantén los archivos `.asc` y el archivo `caso95_fio2.txt` en las rutas indicadas. En particular, el esquemático de la Etapa C hace referencia al archivo PWL por su nombre; si LTspice no lo encuentra, revisa la ubicación del archivo y la ruta configurada en la fuente V1.

## 4. Preparación del entorno

1. Descarga o clona el repositorio y conserva su estructura de carpetas.
2. Instala y abre LTspice.
3. Comprueba que los cuatro archivos de datos y simulación indicados en la sección anterior estén presentes.
4. Abre primero uno de los archivos `.asc` desde LTspice. No es necesario reconstruir el circuito desde cero: los esquemáticos contienen el modelo y las directivas de simulación.
5. Antes de ejecutar, revisa las directivas SPICE y los parámetros visibles en el esquema. Las etapas A y B utilizan análisis de punto de operación `.op`; la Etapa C utiliza análisis transitorio `.tran`.

### Variables y nodos que se deben observar

Las directivas `.save` de los esquemáticos registran, entre otros, los siguientes nodos:

- `V(fio2)`: FiO₂ aplicada al modelo.
- `V(tp2)`: salida del acondicionamiento, usada para calcular la lectura porcentual.
- `V(alarma_baja)`: salida del comparador de FiO₂ baja.
- `V(alarma_tec)`: salida del comparador de alarma técnica.
- `V(vcc)` y `V(vee)`: tensiones de alimentación.

En las etapas A y B, consulta los valores del punto de operación. En la etapa C, representa las señales en el visor de formas de onda y consulta el registro **SPICE Error Log** para los resultados de las mediciones `.meas`.

## 5. Cómo ejecutar las simulaciones

### Análisis de punto de operación (`.op`)

Se utiliza en las etapas A y B porque se comparan valores estacionarios para concentraciones de oxígeno específicas.

1. Abre el archivo `.asc` correspondiente.
2. Verifica el valor de la fuente `V1` y los parámetros `.param` del escenario que se desea evaluar.
3. Ejecuta **Run**.
4. Consulta el punto de operación y registra `V(tp2)`, las salidas de alarma y las tensiones de alimentación.
5. Convierte la salida a lectura porcentual con `V(tp2) × 100`.

### Análisis transitorio (`.tran`)

Se utiliza en la Etapa C para reproducir la evolución de FiO₂ durante una hora.

1. Abre `ETAPA C.asc`.
2. Comprueba que la fuente V1 esté configurada como **PWL File** y que apunte a `caso95_fio2.txt`.
3. Comprueba que la directiva de análisis sea:

   ```text
   .tran 0 3600 0 1
   ```

4. Ejecuta la simulación durante 3600 s, con paso máximo de integración de 1 s.
5. Grafica `V(fio2)`, `V(tp2)` y `V(alarma_baja)` en paneles separados para facilitar la interpretación.
6. Abre **View → SPICE Error Log** (o la opción equivalente de tu versión) y localiza el resultado de `t_alarma`.

La directiva de medición utilizada es:

```text
.meas TRAN t_alarma INTEG V(alarma_baja)>0
```

La integración contabiliza el tiempo durante el cual la salida de alarma baja es positiva, es decir, cuando el comparador está activo en el modelo.

## 6. Etapa A: verificación de desempeño

### 6.1. Criterios del protocolo

La Etapa A compara cuatro configuraciones de circuito mediante cinco verificaciones. En el informe se emplean los siguientes criterios:

| Ítem | Verificación | Condición / criterio usado en el informe |
|---|---|---|
| P1 | Alimentaciones | `VCC` y `VEE` nominales; para `VCC = 12 V`, el rango de ±2 % es 11.76–12.24 V. |
| P2 | Lectura en aire | Aplicar 21 % de O₂. Lectura aceptable: 20–22 %. |
| P3 | Lectura en oxígeno puro | Aplicar 100 % de O₂. Lectura aceptable: 97–103 %. |
| P4 | Alarma de FiO₂ baja | Con 25 % debe estar activa; con 35 % debe estar inactiva. Umbral nominal: 30 %. |
| P5 | Alarma técnica | Con 100 % debe permanecer inactiva; el umbral técnico del modelo es 109 %. |

En el esquemático, la fuente V1 se cambia a 21 V para P2, 100 V para P3 y P5, y 25 V o 35 V para P4. Recuerda que el valor en voltios de esta fuente representa numéricamente el porcentaje de FiO₂ en el modelo.

### 6.2. Escenarios iniciales

Modifica los parámetros del esquemático para evaluar las siguientes condiciones:

| Escenario | `S` | `VOS` | `VCC` | `RF` inicial | Condición representada |
|---|---:|---:|---:|---:|---|
| Equipo 1 | 10 mV | 0 mV | 12 V | 20 kΩ | Equipo de referencia. |
| Equipo 2 | 8.4 mV | 0 mV | 12 V | 20 kΩ | Pérdida de sensibilidad de la celda. |
| Equipo 3 | 10 mV | 0 mV | 11.4 V | 20 kΩ | Alimentación positiva fuera de rango. |
| Equipo 4 | 10 mV | 20 mV | 12 V | 20 kΩ | Offset en el amplificador U1. |

Para cada escenario, ejecuta los puntos de operación necesarios para completar P1–P5. Registra la lectura calculada y el estado de cada salida de alarma. Clasifica cada resultado como **C** (conforme) o **NC** (no conforme), de acuerdo con los límites de la tabla anterior.

### 6.3. Diagnóstico y comprobación de las acciones

**Equipo 1 — referencia.** El modelo presenta 20.9 % en aire y 99.9 % en oxígeno puro. Las alarmas responden correctamente a las condiciones de prueba. Se utiliza como referencia de funcionamiento.

**Equipo 2 — sensibilidad reducida.** Con `S = 8.4 mV`, las lecturas iniciales son 17.6 % en aire y 83.9 % en oxígeno puro. La lectura reducida en todo el rango indica un error de ganancia asociado a la sensibilidad de la celda. El informe evalúa la compensación ajustando `RF` a 24 kΩ, que corresponde a una ganancia de 25 para `Rg = 1 kΩ`. Después del ajuste, se reportan 20.6 % en aire y 98.0 % en oxígeno puro; las pruebas de alarma también resultan conformes.

**Equipo 3 — alimentación fuera de rango.** Con `VCC = 11.4 V`, P1 no cumple el rango de 11.76–12.24 V. Aunque las lecturas de P2 y P3 pueden parecer correctas, la referencia de los comparadores depende de `VCC`: el umbral de alarma baja se desplaza de 30 % a 28.5 %. La acción evaluada en el modelo es restituir `VCC = 12 V`. Ajustar `RF` no resuelve este problema porque la ganancia y los umbrales de comparación son aspectos distintos.

**Equipo 4 — offset en U1.** Con `VOS = 20 mV`, las lecturas reportadas son 62.9 % en aire y 141.9 % en oxígeno puro. El offset se suma a la señal antes de amplificarse y produce un desplazamiento aditivo. No se corrige adecuadamente ajustando la ganancia en un único punto. La acción evaluada es reemplazar U1, representándolo en el modelo al restituir `VOS = 0`.

### 6.4. Qué registrar

Para cada escenario, conserva una tabla con:

- Valores de `S`, `VOS`, `VCC` y `RF`.
- Tensión de alimentación medida.
- `V(tp2)` y lectura porcentual para 21 % y 100 %.
- Estado de la alarma baja a 25 % y 35 %.
- Estado de la alarma técnica a 100 %.
- Dictamen Pasa/No pasa y diagnóstico del bloque asociado.
- Parámetro modificado en la corrección y resultados posteriores.

En el modelo del informe, las correcciones de los equipos 3 y 4 restituyen los parámetros nominales (`VCC = 12 V` y `VOS = 0`). Al ser componentes ideales en esta simulación, sus resultados corregidos coinciden con los del Equipo 1. Esto no representa la variabilidad que tendría el reemplazo de componentes físicos.

## 7. Etapa B: tendencia y vida útil de la celda

La Etapa B estima cuándo la sensibilidad de la celda deja de poder compensarse con el ajuste máximo de ganancia disponible.

### 7.1. Registro histórico y regresión

Utiliza las mediciones bimestrales de sensibilidad en aire desde el mes 0 hasta el mes 12 consignadas en la Tabla 6 del informe de laboratorio. Organiza los datos en dos columnas: tiempo de operación (meses) y sensibilidad `S` (mV).

En Excel:

1. Introduce el tiempo en una columna y la sensibilidad medida en otra.
2. Inserta un gráfico de dispersión (XY).
3. Añade una línea de tendencia lineal.
4. Activa las opciones para mostrar la ecuación y el coeficiente de determinación `R²`.
5. Registra la pendiente, la ordenada al origen y `R²`.

El ajuste reportado en el informe es:

\[
S(t)=-0.1341t+10.0046, \qquad R^2=0.9986
\]

La pendiente representa una disminución estimada de 0.1341 mV por mes dentro del periodo analizado.

> **Importante sobre los datos:** el resultado de regresión anterior se transcribe del informe. Si el repositorio no contiene los valores individuales originales de la Tabla 6, no es posible reconstruir honestamente la serie de mediciones a partir de la ecuación y de `R²` solamente. En ese caso, completa `datos/historico-celda.csv` con los valores originales antes de intentar reproducir independientemente la regresión. No rellenes los puntos faltantes con valores inventados.

### 7.2. Cálculo de la sensibilidad mínima calibrable

La ganancia máxima del amplificador se obtiene con `RF = 30 kΩ` y `Rg = 1 kΩ`:

\[
G_{max}=1+\frac{30\;k\Omega}{1\;k\Omega}=31
\]

Para calibrar en aire (21 %), la salida objetivo es `TP2 = 0.21 V`. Por tanto, la sensibilidad mínima de entrada calculada en el informe es:

\[
S_{min}=\frac{0.21\;V}{31}\approx 6.7742\;mV
\]

Este valor es el límite teórico del modelo para el ajuste máximo de ganancia.

### 7.3. Proyección del reemplazo

Sustituye `Smin` en la recta de tendencia y despeja el tiempo:

\[
t_{reemplazo}=\frac{6.7742-10.0046}{-0.1341}\approx24.09\;meses
\]

El resultado proyecta que la celda alcanza el límite de calibración aproximadamente a los 24.1 meses, bajo el supuesto de que la tasa lineal observada se mantiene.

### 7.4. Comprobación en LTspice

1. Abre `ETAPA B.asc`.
2. Configura `VCC = 12 V`, `VEE = −12 V`, `VOS = 0`, `V1 = 21 V` y `RF = 30 kΩ`.
3. Ejecuta una simulación con `S = 6.7742 mV` y registra `V(tp2)`.
4. Repite con `S = 6.4742 mV` (0.3 mV por debajo del límite).
5. Convierte cada tensión de salida a porcentaje multiplicándola por 100 y compara los resultados con el objetivo de 21 %.

El informe reporta aproximadamente 21.0 % para `S = 6.7742 mV` y 20.07 % para `S = 6.4742 mV`. El esquemático entregado utiliza este último valor como condición de comprobación por debajo del límite; no debe confundirse con `Smin`.

## 8. Etapa C: intervalo entre calibraciones

Esta etapa estudia cómo la disminución de sensibilidad, sin una recalibración intermedia, afecta la lectura del monitor y puede provocar falsas alarmas durante un registro quirúrgico.

### 8.1. Preparar la entrada de FiO₂

1. Abre `ETAPA C.asc`.
2. Comprueba que V1 esté configurada como fuente **PWL File**.
3. Selecciona el archivo `caso95_fio2.txt` ubicado en `datos/` (o ajusta la ruta relativa si tu organización de carpetas es diferente).
4. El registro contiene 504 muestras de FiO₂, separadas por 7 s, correspondientes al caso 95 de VitalDB utilizado en el informe. La simulación se extiende hasta 3600 s; el último valor se mantiene hasta completar la hora.
5. Comprueba que la directiva de transitorio sea `.tran 0 3600 0 1`.

### 8.2. Condición inicial calibrada

La condición inicial representa una celda nueva calibrada en aire:

```text
RF = 20 kΩ
VOS = 0 mV
VCC = 12 V
VEE = −12 V
S = 10 mV
```

Mantén `RF`, `VOS`, `VCC` y `VEE` constantes durante las corridas. El parámetro que se modifica entre simulaciones es `S`, para representar la degradación de sensibilidad sin recalibrar el equipo.

### 8.3. Barrido de sensibilidad

Ejecuta primero las simulaciones de exploración con:

```text
S = 10 mV, 9.5 mV, 9 mV, 8.5 mV y 8 mV
```

Después realiza un barrido fino entre 9.00 mV y 8.50 mV, con pasos de 0.05 mV, para localizar el cambio entre la última condición sin alarma y la primera con alarma.

En cada corrida:

1. Cambia únicamente el parámetro `S`.
2. Ejecuta el análisis transitorio de 3600 s.
3. Grafica `V(fio2)`, `V(tp2)` y `V(alarma_baja)` en paneles separados.
4. Observa la fase de mantenimiento, en la que el registro presenta una meseta de aproximadamente 35 % de FiO₂.
5. Consulta `t_alarma` en **SPICE Error Log** y registra el tiempo acumulado de activación.

### 8.4. Interpretación

El umbral teórico se calcula considerando la meseta mínima de 35 % de FiO₂ y el umbral de alarma de 30 %. El informe obtiene un valor crítico aproximado de 8.57 mV. La simulación de barrido fino identifica 8.60 mV como el último valor sin falsa alarma y 8.55 mV como el primer valor con activación.

El informe reporta para `S = 8.60 mV` una lectura mínima de 30.1 % y 0 s en alarma. Para `S = 8.55 mV`, reporta una activación acumulada de aproximadamente 909.85 s durante la meseta de mantenimiento.

La pérdida relativa tolerada se calcula respecto a la sensibilidad inicial de 10 mV:

\[
\Delta S_{tolerada}=\frac{10.00-8.60}{10.00}\times100=14.0\%
\]

La caída absoluta tolerada es 1.40 mV. Al dividirla entre la tasa de degradación de la Etapa B:

\[
T_{cal,max}=\frac{1.40\;mV}{0.1341\;mV/mes}\approx10.44\;meses
\]

El resultado corresponde a un límite teórico derivado de este modelo y de este registro quirúrgico específico; no debe generalizarse automáticamente a todos los monitores, pacientes o procedimientos.

## 9. Resultados de referencia

Los siguientes valores son los reportados en el informe de laboratorio y sirven para comprobar si la reproducción sigue la misma tendencia:

| Etapa | Parámetro | Resultado reportado |
|---|---|---:|
| A | Equipo 1: lectura en aire | 20.9 % |
| A | Equipo 1: lectura en O₂ puro | 99.9 % |
| A | Equipo 2 corregido: `RF` | 24 kΩ |
| A | Equipo 2 corregido: lectura en aire / O₂ puro | 20.6 % / 98.0 % |
| A | Equipo 3: `VCC` inicial | 11.4 V |
| A | Equipo 3: umbral de alarma baja con alimentación reducida | 28.5 % |
| A | Equipo 4: `VOS` inicial | 20 mV |
| B | Tasa de pérdida de sensibilidad | 0.1341 mV/mes |
| B | Coeficiente de determinación | 0.9986 |
| B | Sensibilidad mínima calibrable | 6.7742 mV |
| B | Reemplazo proyectado | 24.09 meses |
| C | Última sensibilidad sin falsa alarma | 8.60 mV |
| C | Primera sensibilidad con falsa alarma | 8.55 mV |
| C | Tiempo acumulado reportado en alarma para 8.55 mV | 909.85 s |
| C | Intervalo máximo teórico entre calibraciones | 10.44 meses |

El informe propone, a partir de estos resultados, una verificación bimestral, una calibración semestral y un reemplazo preventivo programado antes del límite proyectado. Estas frecuencias son una propuesta académica derivada del caso analizado, no una recomendación universal para equipos clínicos.

## 10. Problemas frecuentes

### LTspice no encuentra `caso95_fio2.txt`

- Comprueba que el archivo esté en la carpeta `datos/`.
- Revisa la ruta indicada en la fuente V1 del archivo `ETAPA C.asc`.
- Si mueves el esquemático a otra carpeta, actualiza la ruta del archivo PWL para que apunte a la ubicación correcta.

### La simulación no muestra los nodos esperados

- Comprueba que estás ejecutando el archivo de la etapa correspondiente.
- Revisa que las etiquetas de nodo estén escritas como en el esquema: `fio2`, `tp2`, `alarma_baja`, `alarma_tec`, `vcc` y `vee`.
- En A y B utiliza el resultado de punto de operación; en C utiliza el visor transitorio.

### La alarma parece estar invertida

En este modelo, la salida del comparador se interpreta cerca de +12 V cuando está activa y cerca de −12 V cuando está inactiva. No interpretes únicamente el nombre de la señal: verifica el nivel de tensión y la condición aplicada.

### Los resultados no coinciden exactamente

- Comprueba que los parámetros `S`, `VOS`, `RF`, `VCC` y `VEE` correspondan al escenario.
- Verifica que V1 represente el valor correcto de FiO₂.
- En la Etapa C, comprueba el archivo PWL, el tiempo total de 3600 s y el paso máximo de 1 s.
- Ten presente que el paso de integración, la versión del simulador y las tolerancias numéricas pueden producir pequeñas diferencias.

### No puedo reproducir la regresión de la Etapa B

Se necesitan las mediciones individuales de la Tabla 6. La ecuación ajustada y el valor de `R²` permiten consultar el resultado reportado, pero no reconstruyen los datos originales. Introduce los valores medidos reales en `datos/historico-celda.csv` antes de volver a calcular la recta.

## 11. Limitaciones y reproducibilidad

- El circuito es un modelo simplificado y linealizado. No incluye todos los mecanismos físicos, electroquímicos, térmicos, mecánicos ni de envejecimiento de una celda real.
- La proyección de vida útil supone que la tasa de pérdida de sensibilidad permanece aproximadamente lineal después del último punto medido. Una degradación acelerada, cambios de uso o condiciones ambientales pueden modificar el resultado.
- La Etapa C utiliza un registro quirúrgico concreto (caso 95 de VitalDB). La conclusión sobre el umbral de falsa alarma depende de la forma temporal y de los valores de FiO₂ de ese registro.
- La simulación de alarmas no evalúa alarmas sonoras, interfaz de usuario, latencia completa del sistema, sensores reales ni desempeño clínico.
- Los resultados de corrección de los equipos 3 y 4 se obtienen al restituir parámetros ideales en el modelo; no reproducen tolerancias de componentes físicos.
- La reproducción completa de la regresión requiere los valores individuales originales de la Tabla 6. Si esos valores no están incluidos en el repositorio, esa parte queda documentada con los resultados del informe, pero no puede recalcularse de forma independiente.
- Las referencias normativas incluidas en el informe sirven como marco documental. La simulación no equivale a una prueba de conformidad con ISO 80601-2-55 ni IEC 60601-1.
