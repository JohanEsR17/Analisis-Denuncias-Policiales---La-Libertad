# Análisis de Denuncias Policiales - La Libertad (2018-2024)

## Descripción del Proyecto

Análisis de **más de 7 años de datos** de denuncias policiales en el departamento de La Libertad, Perú. Este proyecto utiliza técnicas de **análisis geoespacial** y **visualización de datos** para identificar patrones temporales y espaciales en la criminalidad, revelando tendencias críticas en delitos de **extorsión** y **estafas**.

---

## Visualizaciones Geoespaciales Interactivas

### Evolución Temporal de Denuncias por Distrito

Las siguientes animaciones muestran la **distribución geográfica y evolución temporal** de las denuncias en los 83 distritos de La Libertad. Cada frame representa un período temporal, permitiendo identificar zonas críticas y patrones de migración delictiva.

<br>

### Panorama General: Todas las Denuncias

![Evolución de denuncias totales](gif/Evolución%20de%20denuncias%20totales%20-%20La%20Libertad.gif)

> **Análisis**: Visualización completa de la criminalidad en La Libertad. Los colores más intensos indican mayor concentración de denuncias. Se observa claramente cómo **Trujillo y su área metropolitana** concentran la mayor parte de la actividad delictiva, con patrones que varían significativamente a lo largo del tiempo.

<br>

### Extorsión: Delito en Crecimiento

![Evolución de extorsión](gif/Evolución%20de%20denuncias%20de%20Extorsión%20-%20La%20Libertad.gif)

> **Hallazgo Crítico**: La extorsión muestra un **patrón de expansión geográfica** preocupante. Inicialmente concentrada en zonas urbanas, el delito se ha dispersado hacia distritos periféricos. Los datos revelan picos estacionales y zonas de alta incidencia que requieren intervención focalizada.

<br>

### Estafas: Evolución del Fraude

![Evolución de estafas](gif/Evolución%20de%20denuncias%20de%20Estafas%20-%20La%20Libertad.gif)

> **Tendencia Identificada**: Las estafas presentan un **crecimiento sostenido** en el período analizado, con particular intensidad en zonas urbanas y comerciales. La distribución espacial sugiere correlación con áreas de mayor actividad económica y acceso a servicios financieros.

---

## Análisis Temporal: Tendencias y Patrones

### Metodología de Análisis

El proyecto implementa un **pipeline completo de análisis de datos**:

1. **Procesamiento de 25.5 MB de datos** (2018-2024)
2. **Geocodificación** de denuncias a nivel distrital
3. **Análisis de series temporales** para identificar tendencias
4. **Análisis espacial** con autocorrelación y detección de hotspots
5. **Visualización dinámica** mediante mapas coropléticos animados

### Técnicas Aplicadas

- **Análisis Geoespacial**: Integración de datos con shapefiles del INEI (83 distritos)
- **Agregación Temporal**: Análisis mensual y anual de tendencias
- **Mapas de Calor**: Identificación de zonas de alta concentración delictiva
- **Visualización Animada**: 3 GIFs que muestran evolución temporal

---

## Síntesis del análisis delictivo

La actividad delictiva se concentra principalmente en el área metropolitana de Trujillo, aunque el análisis evidencia una expansión progresiva hacia distritos periféricos. Algunos territorios mantienen niveles persistentemente altos de denuncias, configurándose como zonas críticas. En 2024, Ascope destaca en extorsión con 69.5 denuncias por cada 10,000 habitantes, mientras que Trujillo lidera las estafas con 37.7 denuncias por cada 10,000 habitantes.

Desde una perspectiva temporal, el período 2018–2024 muestra cambios estructurales en la composición del delito. Mientras varias modalidades permanecen relativamente estables, la extorsión y la estafa presentan un crecimiento marcadamente superior. La extorsión se incrementó en 426%, convirtiéndose en el delito de mayor expansión, y la estafa creció en 362%, manteniendo una tendencia sostenida. Estos aumentos se acompañan de picos atípicos que refuerzan la idea de dinámicas emergentes más que fluctuaciones transitorias.

El análisis por tipo de delito revela comportamientos diferenciados. La extorsión combina crecimiento acelerado con expansión territorial, mientras que la estafa se concentra en entornos urbanos, posiblemente asociada a cambios en los mecanismos de comisión. En conjunto, los resultados sugieren que el problema no radica en un aumento generalizado del delito, sino en la consolidación de modalidades específicas, lo que plantea interrogantes sobre el rol de la digitalización, el subregistro previo y la aparición de nuevas estrategias criminales.

---

## Tecnologías Utilizadas

- **Python**: Lenguaje base para el análisis y procesamiento.
- **Pandas y NumPy**: Manipulación de datos y cálculos numéricos.
- **GeoPandas y Shapely**: Análisis espacial y gestión de mapas.
- **Matplotlib y Seaborn**: Creación de gráficos y mapas estadísticos.
- **Visualización Animada**: Generación de GIFs para mostrar la evolución temporal.

---

## Fuente de Datos

### Dataset Principal: SIDPOL (Sistema Informático de Denuncias Policiales)

Los datos provienen del **Sistema Informático de Denuncias Policiales (SIDPOL)** de la Policía Nacional del Perú, disponibles en la plataforma de **Datos Abiertos del Gobierno Peruano** como parte del **Datatón 2025** en la categoría de Gobernabilidad.

**Características del dataset:**

- **Archivo**: Denuncias Policiales (2018-2024).csv
- **Tamaño**: 25.5 MB
- **Período**: 7 años (2018-2024)
- **Cobertura**: Departamento de La Libertad (filtrado del dataset nacional)
- **Granularidad**: Nivel distrital, mensual
- **Fuente oficial**: Dirección de Tecnologías de Información (DIRTIC) - PNP
- **Acceso**: [Plataforma de Datos Abiertos del Perú](https://www.datosabiertos.gob.pe/dataset/denuncias-policiales-1)

**Valor del dataset:**  
Esta base de datos ofrece una visión integral y desagregada de la ocurrencia de hechos punibles, permitiendo analizar tendencias, focalizar intervenciones preventivas y fortalecer la toma de decisiones en materia de seguridad ciudadana y política criminal. Constituye un insumo esencial para entidades del Estado, organismos de cooperación y la sociedad civil en la reducción de la violencia y el delito.

### Datos Geoespaciales

- **Fuente**: INEI (Instituto Nacional de Estadística e Informática)
- **Formato**: Shapefiles oficiales
- **Nivel**: 83 distritos de La Libertad
- **Sistema de coordenadas**: WGS 84 / UTM Zone 17S

---

## Valor del Análisis

Este proyecto demuestra cómo el **análisis de datos geoespaciales** puede:

✅ **Identificar patrones ocultos** en grandes volúmenes de datos  
✅ **Visualizar tendencias complejas** de manera comprensible  
✅ **Detectar zonas críticas** que requieren atención prioritaria  
✅ **Revelar evolución temporal** de fenómenos delictivos  
✅ **Generar insights accionables** para toma de decisiones

---

## Estructura del Proyecto

```
📂 Analisis Denuncias Policiales - La Libertad/
│
├── 📓 Análisis denuncias policiales - La Libertad.ipynb  # Notebook con análisis completo
├── 📊 Denuncias Policiales (2018-2025).csv              # Dataset (25.5 MB)
├── 📂 shapefile/                                         # Datos geoespaciales INEI
├── 📂 gif/                                               # Visualizaciones animadas
│   ├── Evolución de denuncias totales - La Libertad.gif
│   ├── Evolución de denuncias de Extorsión - La Libertad.gif
│   └── Evolución de denuncias de Estafas - La Libertad.gif
└── 📋 requirements.txt                                   # Dependencias Python
```

---

**Proyecto de Análisis de Datos** | Johan Escobar | La Libertad, Perú | 2018-2025
