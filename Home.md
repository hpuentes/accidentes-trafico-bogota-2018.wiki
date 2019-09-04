# Accidentes de tráfico según su gravedad en las diferentes localidades de Bogotá - 2018

### Fuente: Datos Abiertos Bogotá </br> Accidentes de Tránsito en la ciudad de Bogotá - 2018 y diccionario de datos. 
http://datosabiertos.bogota.gov.co/dataset/9af693ae-7051-43a3-90fa-1717a15c4890?_external=True

La fuente de información contiene información detallada acerca de los accidentes de transito que se presentaron en la ciudad de Bogotá a lo largo del año 2018, dentro de la información de cada evento se encuentra ubicación, localidad, fecha, coordenadas, cantidad de heridos, cantidad de muertos, entre otros. (Se cuenta con ficha técnica dentro del enlace de la fuente)

### Herramienta de apoyo a la toma de desiciones operativas de las patrullas de policia de transito en Bogotá.

El principal objetivo de esta herramienta es servir de apoyo logístico a las patrullas de policia de tránsito que operan en cuadrantes por localidad en la ciudad de Bogotá, para que logren optimizar sus recursos en los operativos de control de accidentalidad de tránsito.

Esta herramienta entrega información valiosa sobre la distribución de accidentalidad, generando como principal valor el entender el comportamiento estacional y causal a nivel de Ciudad y de sus localidades, ayudando a los policias de tránsito a organizar el operativo de control de tránsito más apropiado dada las principales causas de accidentalidad a lo largo del año.

Esta visualización corresponde a una presentación interactiva de la accidentalidad en vehículos automotores en la ciudad de Bogotá durante el año 2018. Se cuenta con tres categorías de accidentes de tráfico (Accidentes de tráfico, Accidentes de tráfico con heridos y Accidentes de tráfico con muertos) por medio de los cuales se puede entender como fue el comportamiento por localidad, incidentes mensuales y causa del siniestro. Adicional se puede seleccionar una localidad (Dar click sobre la barra) y de forma interactiva se visualiza la cantidad de siniestros a lo largo del año y la cantidad de sinisestros por causa, enfocado exclusivamente en la localidad seleccionada. La visual de causa del accidente presenta el top 10 de principales causas y excluye las causas registradas como "OTRA" y como " ".

## Main Task
1. LOOKUP, on the different type of traffic accidents, the DISTRIBUTION of the quantity of incidents by month, cause and Bogotá location. 

### Secondary Task´s
1. COMPARE the quantity of montly traffic accidents during the 2018 TREND, for each Bogotá location.
2. COMPARE the quantity of traffic accidents by causes DISTRIBUTION, for each Bogotá location.

## WHAT?

### Attributes: 
* mes: Ordinal.
* localidad: Categorical.
* causa: Categorical.
* muertos: Quantitative, Sequential.
* heridos: Quantitative, Sequential.

### Dataset:
* Table (Temporal) with static availability

## WHY?
1. LOOKUP, on the different type of traffic accidents, the DISTRIBUTION of the quantity of incidents by month, cause and Bogotá location. 
1. COMPARE the quantity of montly traffic accidents during the 2018 TREND, for each Bogotá location.
2. COMPARE the quantity of traffic accidents by causes DISTRIBUTION, for each Bogotá location.

## HOW?
* FILTER the month and cause distribution with the subset of traffic accidents of the selected Bogotá location. 
* HUE with the colors orange, red and salmon depending the accident type, Red is accident with murder, Salmon for accidents with injured, and orange for all accidents.
* ORDER the traffic accidents distribution by quantity of incidents by location, month and cause.
* ALIGN the traffic accident bars at left for the location and cause visualization.
* SELECT the bar of Bogotá location to get the month and cause distribution for that location.

### Ejercicio de consumo y preparación de datos. 

En la preparación de los datos requerida para las visualizaciones se incluye diferentes tareas de agrupamiento, filtrado y ordenamiento, en donde se dejan lista los datos para que pueda responder a las vistas interactivas.

### Selecciona la categoría de accidente de tráfico.

![Tipo de accidente](https://github.com/hpuentes/accidentes-trafico-bogota-2018/blob/master/tipo2.png)

- La categoría "Accidentes de tráfico" corresponde a todos los accidentes de tránsito.
- La categoría "Accidentes de tráfico con heridos" corresponde a los accidentes donde hubo al menos un herido.
- La categoría "Accidentes de tráfico con muertos" corresponde a todos los accidentes de tránsito donde hubo al menos un muerto.

Selecciona (Click) una barra para enfocar, la visual de comportamiento mensual y de causa de siniestro, a la localidad seleccionada. 

![Localidades](https://github.com/hpuentes/accidentes-trafico-bogota-2018/blob/master/localidad5.png)
![Meses 2018](https://github.com/hpuentes/accidentes-trafico-bogota-2018/blob/master/mes2.png)
![Causa Accidentalidad](https://github.com/hpuentes/accidentes-trafico-bogota-2018/blob/master/causa2.png)

## Tecnologías usadas

* D3@5
* Javascript

## Visualización 

https://observablehq.com/@hpuentes/accidentes-de-trafico-segun-su-gravedad-en-las-diferentes-l

## Autor
Hermes Puentes Navarro https://www.linkedin.com/in/hermes-puentes-navarro-1898b2b3/

## Conclusiones

La incidencia de accidentes de tráfico en la ciudad de 2018 tiene como localidad donde se presenta mayor cantidad de siniestros es Kennedy y Engativa, tanto para accidentes con heridos y con muertos. Las muertes por accidente de tráfico tiene como principales causas Desobedecer las señales de tránsito y el exceso de velocidad. La cantidad de accidentes de tránsito se comporta de forma uniforme a excepción del mes de Enero, puede ser porque la ciudad se encuentra con menor cantidad de vehículos por temporada de vacaciones.
