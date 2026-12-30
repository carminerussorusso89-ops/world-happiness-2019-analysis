# 🌍 Análisis del Informe Mundial de la Felicidad (2019)
### *¿Qué factores socioeconómicos impulsan realmente el bienestar de un país?*

📄 **[Descargar o ver la Presentación Ejecutiva Completa (PDF)](./presentacion_felicidad_2019.pdf)**

---

## 📌 1. Contexto y Tarea Empresarial
Medir el progreso de una nación únicamente a través de su crecimiento económico ofrece una visión incompleta del bienestar humano. El objetivo de este proyecto es analizar los datos globales del **Informe Mundial de la Felicidad 2019** (156 países) para responder a una pregunta clave: **¿Qué variables socioeconómicas tienen mayor peso real en la felicidad de una población?**

Los hallazgos de este análisis permiten identificar patrones de desarrollo sostenible y ofrecer recomendaciones basadas en datos para orientar políticas públicas enfocadas en mejorar la calidad de vida.

---

## 📂 2. Metodología, Datos y Procesamiento (Google Sheets)
* **Fuente de datos:** Conjunto de datos público *World Happiness Report 2019*, publicados por la *Red de Soluciones para el Desarrollo Sostenible (SDSN)* bajo licencia abierta **CC0**.
* **Variables evaluadas:** Puntuación general de felicidad (`puntaje_felicidad`) junto con 6 indicadores clave: PIB per cápita, apoyo social, esperanza de vida saludable, libertad para tomar decisiones vitales, generosidad y percepción de corrupción.
* **Limpieza y transformación:**
  * Estandarización de formatos numéricos y decimales en los 156 registros.
  * Creación de una variable categórica **`nivel_felicidad`** para segmentar los países en tres grupos: **Alta** (≥ 6,50 puntos), **Media** (5,00 – 6,49 puntos) y **Baja** (< 5,00 puntos).
  * Aplicación de funciones estadísticas (`CORREL`, `AVERAGEIF`, `COUNTIF`) para medir relaciones lineales y comparar segmentos.

---

## 📊 3. Análisis Visual y Hallazgos Clave

### 3.1. Panorama Global: Una marcada brecha geográfica
El puntaje promedio mundial en 2019 se situó en **`5,407`** (con una mediana de **`5,380`**). Al observar la distribución geográfica, se evidencia una fuerte concentración del bienestar en regiones específicas: Europa Occidental y Nórdica, Norteamérica y Oceanía lideran los índices más altos, seguidos de gran parte de Latinoamérica. Por el contrario, los niveles más bajos se concentran en África Subsahariana y zonas afectadas por conflictos prolongados.

![Mapa Global de la Felicidad](./mapa_felicidad.png)

---

### 3.2. Los Extremos del Bienestar: Top 10 vs. Bottom 10 Países
Al comparar ambos extremos de la tabla global, la diferencia es abismal: los países líderes superan más del doble la puntuación de los países situados al final del ranking.

* **El liderazgo nórdico:** **Finlandia (`7,769`)**, **Dinamarca (`7,600`)** y **Noruega (`7,554`)** encabezan el ranking mundial, impulsados por altos niveles de estabilidad económica, confianza institucional y cohesión social. Todo el Top 10 supera los `7,24` puntos.

![Top 10 Países Más Felices](./top10_paises.png)

* **El extremo inferior:** **Sudán del Sur (`2,853`)**, **República Centroafricana (`3,083`)** y **Afganistán (`3,203`)** registran los índices más críticos, reflejando el impacto directo de la inestabilidad política, la precariedad económica y la falta de servicios básicos de salud.

![Top 10 Países Menos Felices](./bottom10_paises.png)

---

### 3.3. ¿Qué impulsa realmente la felicidad? Análisis de Correlaciones
Para determinar qué factores tienen mayor influencia estadística sobre el puntaje de felicidad, se calculó el coeficiente de correlación de Pearson (r) para cada indicador:

| Factor Socioeconómico | Correlación (r) | Nivel de Impacto |
| :--- | :---: | :--- |
| **PIB per cápita** | **`0,79`** | Positiva Fuerte |
| **Esperanza de vida saludable** | **`0,78`** | Positiva Fuerte |
| **Apoyo social** | **`0,78`** | Positiva Fuerte |
| **Libertad de elección** | **`0,57`** | Positiva Moderada |
| **Percepción de corrupción** | **`0,39`** | Positiva Débil |
| **Generosidad** | **`0,08`** | Casi Nula |

Como muestra el gráfico inferior, **la economía, la salud y el respaldo comunitario forman el triángulo fundamental del bienestar**, mientras que la generosidad individual (`r = 0,08`) apenas tiene efecto estadístico por sí sola.

![Correlación de factores con la felicidad](./correlaciones.png)

---

### 3.4. La relación entre Riqueza y Felicidad (y sus excepciones)
El **PIB per cápita (`r = 0,79`)** es el predictor individual más fuerte: a medida que aumentan los ingresos de un país, tiende a aumentar su puntuación de felicidad, tal como confirma la línea de tendencia ascendente.

Sin embargo, el análisis de dispersión revela **casos atípicos (*outliers*) muy reveladores**:
* **Bienestar más allá del dinero:** Países como **Costa Rica** (puesto 12, `7,167`) alcanzan niveles de felicidad propios de las economías más ricas pese a tener un PIB per cápita moderado (`1,034`), gracias a sus extraordinarios índices de **apoyo social (`1,441`)** y **libertad (`0,558`)**.
* **El límite del ingreso:** Por el contrario, países con altísimo PIB per cápita como **Qatar** (`1,684`, puesto 29) o **Singapur** (`1,572`, puesto 34) obtienen puntuaciones menores a lo esperado por su riqueza debido a menores índices de libertad percibida o cohesión social.

![Relación entre PIB per cápita y felicidad](./dispersion_pib.png)

---

### 3.5. Segmentación por Nivel de Felicidad (Alta, Media y Baja)
Al agrupar los 156 países según su nivel de bienestar, se observa que **solo el 15,4% de los países (24 naciones)** alcanza un nivel de felicidad **Alta**, mientras que el **37,8% (59 naciones)** permanece en el nivel **Baja**.

| Nivel de Felicidad | Cantidad de Países | Puntaje Promedio | PIB per Cápita Prom. | Apoyo Social Prom. |
| :--- | :---: | :---: | :---: | :---: |
| **Alta** | 24 | **7,152** | **1,359** | **1,499** |
| **Media** | 73 | **5,764** | **1,054** | **1,334** |
| **Baja** | 59 | **4,256** | **0,537** | **0,936** |

La comparativa demuestra que dar el salto de un nivel **Bajo** a uno **Alto** requiere multiplicar por **2,5 veces** el rendimiento económico promedio (`0,537` a `1,359`) y elevar en un **60%** el soporte social comunitario (`0,936` a `1,499`).

![Comparativa por nivel de felicidad](./comparativa_niveles.png)

---

## 💡 4. Conclusiones y Recomendaciones Estratégicas
1. **Superar el enfoque exclusivamente económico:** Si bien el PIB per cápita es clave, los datos demuestran que no basta por sí solo. Las políticas de desarrollo deben equilibrar el crecimiento económico con el fortalecimiento de redes de apoyo social y comunitario.
2. **Invertir en salud pública como motor de bienestar:** Con una correlación prácticamente idéntica a la del PIB (`r = 0,78`), garantizar el acceso a la salud y aumentar la esperanza de vida saludable genera un impacto directo y sostenido en la felicidad nacional.
3. **Impulsar reformas institucionales en países de nivel Medio:** Para los 73 países situados en el segmento intermedio (promedio `5,764`), mejorar la transparencia institucional (combate a la corrupción, `r = 0,39`) y garantizar las libertades individuales (`r = 0,57`) representa una palanca más rápida para acercarse al grupo de mayor bienestar.
