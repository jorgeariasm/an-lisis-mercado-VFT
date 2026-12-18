
# Análisis del mercado inmobiliario para viviendas de uso turístico

Proyecto de Business Analytics orientado a la identificación de oportunidades de inversión inmobiliaria en viviendas destinadas al alquiler turístico en la ciudad de Madrid.

El análisis combina información del mercado de alquiler turístico y del mercado inmobiliario residencial, con el objetivo de generar insights que faciliten la toma de decisiones.

## 1. Contexto de negocio

La empresa ha seleccionado Madrid como ciudad candidata para localizar activos inmobiliarios destinados a la explotación mediante alquiler turístico.

Antes de iniciar la búsqueda y valoración de inmuebles concretos, se plantea un análisis exploratorio de negocio (Discovery) que permita identificar oportunidades y definir las principales líneas de actuación del equipo de valoraciones.

## 2. Objetivos del proyecto

- Identificar las zonas con mayor potencial según la relación entre el coste de adquisición y los ingresos potenciales por alquiler.
- Analizar los niveles de precios y ocupación del mercado turístico.
- Determinar las características de los inmuebles más interesantes para el caso de negocio.
- Evaluar la influencia de la ubicación y la proximidad a puntos de interés.
- Detectar oportunidades asociadas a eventos y patrones de demanda específicos.

## 3. Fuentes de datos

El proyecto integra información procedente de dos fuentes:

| Fuente | Información |
|---|---|
| Inside Airbnb | Alojamientos turísticos, precios, disponibilidad, ubicación y características de los inmuebles |
| Idealista | Información sobre precios del mercado inmobiliario residencial |

Los datos de Inside Airbnb corresponden a la ciudad de Madrid en septiembre de 2021.

La combinación de ambas fuentes permite enriquecer el análisis y generar nuevas variables orientadas a relacionar el coste de adquisición de los inmuebles con su potencial de explotación turística.

## 4. Metodología

El proceso analítico se estructura en las siguientes fases:

1. Recopilación e integración de diferentes fuentes de datos.
2. Análisis de calidad y tratamiento de los datos.
3. Generación de nuevas variables (Feature Engineering).
4. Análisis exploratorio de precios, ocupación y características de los alojamientos.
5. Análisis geográfico y segmentación del mercado inmobiliario.
6. Identificación de oportunidades y elaboración de recomendaciones de negocio.

## 5. Principales resultados

### Identificación de zonas con potencial de inversión

El análisis permite identificar diez barrios que, según los datos y criterios utilizados en el estudio original, presentan una relación favorable entre el coste de adquisición y los ingresos potenciales.

Los barrios se agrupan en cuatro niveles de inversión:

| Nivel de inversión | Barrios |
|---|---|
| Bajo | Simancas, Ambroz, Marroquina y San Juan Bautista |
| Medio | El Plantío, Valdemarín y Valdefuentes |
| Medio-alto | Jerónimos y Fuentelarreina |
| Alto | Recoletos |

![Identificación de oportunidades por barrios](https://user-images.githubusercontent.com/79086731/144589449-904e421a-fabb-4488-a8b0-a84384ea6adf.png)

### Características del inmueble

El análisis original identifica los inmuebles de una habitación con capacidad para tres huéspedes como una tipología de especial interés para el caso de negocio.

![Análisis de capacidad de los alojamientos](https://user-images.githubusercontent.com/79086731/144591199-c78e0ac9-2036-4d18-a9fe-72667278f608.png)

### Influencia de la proximidad a puntos de interés

En los datos analizados, la proximidad a puntos de interés turístico no parece tener un impacto especialmente significativo sobre el precio del alquiler.

Este resultado permite ampliar las zonas de búsqueda dentro de los barrios seleccionados, considerando inmuebles potencialmente más económicos en términos de adquisición.

![Relación entre ubicación y precio del alquiler](https://user-images.githubusercontent.com/79086731/144591343-71092900-443f-4949-b996-ccc2dc6bf910.png)

### Oportunidades asociadas a eventos

El análisis identifica la posibilidad de explorar nuevas estrategias de explotación turística vinculadas a eventos deportivos y culturales, especialmente en la zona de San Blas.

![Análisis de oportunidades asociadas a eventos](https://user-images.githubusercontent.com/79086731/144591373-b74f37a4-009f-4f57-abbc-35dad9fb9835.png)

![Distribución geográfica de oportunidades](https://user-images.githubusercontent.com/79086731/144591394-0639b82a-387c-4eb6-807b-48dac4ef407d.png)

## 6. Conclusiones ejecutivas

El análisis permite definir cuatro líneas de actuación para el equipo de valoraciones:

- Priorizar la búsqueda de inmuebles en los diez barrios identificados.
- Evaluar especialmente viviendas de una habitación con capacidad para tres huéspedes.
- Ampliar la búsqueda a ubicaciones que no se encuentren necesariamente próximas a puntos de interés turístico.
- Explorar modelos de explotación vinculados a eventos deportivos y culturales.

Estas conclusiones proporcionan un punto de partida para la búsqueda y evaluación individualizada de activos inmobiliarios, sin sustituir el posterior análisis de viabilidad económica de cada inmueble.

## 7. Competencias aplicadas

- Business Analytics.
- Integración y transformación de datos.
- Análisis exploratorio de datos (EDA).
- Feature Engineering.
- Análisis geoespacial.
- Visualización de datos.
- Identificación de oportunidades de negocio.
- Comunicación ejecutiva de resultados.

## 8. Alcance y disponibilidad

Este repositorio presenta la documentación, metodología, visualizaciones y principales resultados del caso de estudio. El código fuente y los materiales de desarrollo se mantienen en un repositorio privado.

El proyecto se desarrolló utilizando datos históricos de 2021. Sus resultados y conclusiones deben interpretarse dentro de ese contexto temporal y no constituyen una evaluación actual del mercado inmobiliario.
