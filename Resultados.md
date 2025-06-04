Para validar la efectividad del sistema distribuido desarrollado, se llevaron a cabo múltiples ejecuciones aplicando distintos efectos sobre un conjunto de imágenes en formato BMP de alta resolución. Durante las pruebas se recopilaron métricas cuantitativas de rendimiento, se analizaron las condiciones de operación del sistema y se identificaron posibles fuentes de error o limitaciones en la medición.

## Comparación con resultados esperados

El sistema fue probado con imágenes de resolución 4928x3264 píxeles en formato RGB, lo que representa aproximadamente 48 MB por imagen. En pruebas realizadas con la aplicación de efectos múltiples, incluyendo desenfoque con kernels de gran tamaño, se observaron los siguientes resultados:

- **Tiempo total de ejecución:** 81.37 segundos
- **Número estimado de instrucciones ejecutadas:** 9,651,006,000
- **MIPS alcanzados:** 118.92
- **Tasa de procesamiento:** 43.72 MB/s

Estos valores son consistentes con los estimados teóricos esperados para una carga distribuida entre tres nodos con cuatro núcleos por máquina, confirmando que el sistema aprovecha adecuadamente los recursos disponibles tanto a nivel de hardware como de software.

## Estimación de métricas y calibración

Para calcular el número total de instrucciones, se estimó un promedio de 20 instrucciones de bajo nivel por operación aritmética básica (como suma, multiplicación, acceso a memoria), lo cual es una práctica común cuando no se dispone de herramientas precisas de conteo de instrucciones. Aunque se trata de una estimación, el enfoque permite comparar consistentemente distintos escenarios bajo las mismas condiciones.

La tasa de procesamiento se calcula en función del número total de bytes procesados (basado en las dimensiones y profundidad de color de las imágenes) dividido entre el tiempo total de ejecución. Esta métrica permite identificar cuellos de botella y medir la eficiencia del sistema al aplicar transformaciones costosas, como desenfoques con convolución.

## Condiciones del experimento

Las pruebas se realizaron en un entorno de red controlado, con tres nodos conectados mediante red Wifi local, compartiendo un mismo sistema de archivos vía NFS. Todos los nodos ejecutaban el mismo sistema operativo (Ubuntu 22.04), con configuraciones equivalentes de hardware (CPU de cuatro núcleos y 8GB de RAM por nodo).

La ejecución fue completamente autónoma desde la interfaz gráfica del sistema. Durante la prueba, el clúster se mantuvo exclusivamente dedicado al procesamiento, sin procesos externos que pudieran alterar las métricas recolectadas.

Estos resultados respaldan la viabilidad del enfoque propuesto para tareas intensivas de procesamiento gráfico en entornos distribuidos, con tiempos de respuesta significativamente menores frente a implementaciones secuenciales o centralizadas.

## Comparativa de consumos AWS vs Cluster local

### Equipos computacionales

### Especificaciones técnicas de los equipos comparados

| Modelo                          | Procesador              | Memoria RAM | Almacenamiento | GPU         | Sistema Operativo |
|---------------------------------|--------------------------|-------------|----------------|-------------|--------------------|
| Lenovo ThinkStation P3 Tiny     | Intel Core i7-14700     | 16 GB       | 512 GB SSD     | NVIDIA T400 | Windows 11 Pro     |
| Mini PC Lanix Titan Mini        | Intel Core i3-1215U     | 16 GB       | 512 GB SSD     | Integrada   | Sin SO             |
| Xtreme PC Gaming Dragonfly      | AMD Ryzen 5 8500G       | 32 GB       | 1 TB SSD       | Integrada   | Windows 11 Prueba  |

> *La GPU NVIDIA T400 en la ThinkStation permite aceleración por hardware para tareas gráficas y procesamiento paralelo.*

### Consumo energético estimado para 3 computadoras

| Modelo                           | Consumo anual total (kWh) | Costo anual estimado (MXN) |
|----------------------------------|----------------------------|-----------------------------|
| Lenovo ThinkStation P3 Tiny     | 1036.8                     | $574.01                     |
| Mini PC Lanix Titan Mini        | 345.6                      | $186.94                     |
| Xtreme PC Gaming Dragonfly      | 1152.0                     | $638.52                     |

> *Notas*:
> - Se asume un uso de 8 horas diarias, 5 días a la semana, durante 12 meses.
> - El costo se calculó con base en tarifas residenciales: $0.472 MXN por kWh (consumo básico).

---

### Comparación de costos totales: Equipos Locales vs AWS

**Periodo de referencia:** 1 año (8 horas/día, 5 días a la semana ≈ 2080 h/año)

#### Lenovo ThinkStation P3 Tiny
- **Precio unitario:** $22,899 MXN  
- **Total (3 equipos):** $68,697 MXN  
- **Costo eléctrico anual:** $574.01 MXN  
- **Costo total estimado (a 1 año):** $69,271 MXN

#### Mini PC Lanix Titan Mini
- **Precio unitario:** $7,899 MXN  
- **Total (3 equipos):** $23,697 MXN  
- **Costo eléctrico anual:** $186.94 MXN  
- **Costo total estimado (a 1 año):** $23,884 MXN

#### Xtreme PC Gaming Dragonfly
- **Precio unitario:** $17,799 MXN  
- **Total (3 equipos):** $53,397 MXN  
- **Costo eléctrico anual:** $638.52 MXN  
- **Costo total estimado (a 1 año):** $54,036 MXN

---

### AWS EC2 m6a.xlarge (x3 instancias)

- **CPU:** 4 vCPUs (AMD EPYC)  
- **RAM:** 16 GiB  
- **Precio por hora (on-demand):** $0.0816 USD ≈ $1.47 MXN  
- **Horas anuales estimadas:** 2080  
- **Costo anual por instancia:** $3,057.60 MXN  
- **Costo anual total (3 instancias):** **$9,172.80 MXN**

> *La instancia m6a.xlarge fue seleccionada por su equilibrio en cómputo y memoria, similar al rendimiento promedio de las tres computadoras físicas analizadas (4 vCPUs, 16GB RAM), siendo ideal para tareas CPU-bound sin GPU.*

---

### Comparación final

| Plataforma                      | Costo inicial (MXN) | Costo eléctrico anual (MXN) | Costo total estimado (1 año) |
|--------------------------------|----------------------|------------------------------|-------------------------------|
| Lenovo ThinkStation P3 Tiny    | $68,697              | $574.01                      | $69,271                       |
| Mini PC Lanix Titan Mini       | $23,697              | $186.94                      | $23,884                       |
| Xtreme PC Gaming Dragonfly     | $53,397              | $638.52                      | $54,036                       |
| AWS EC2 m6a.xlarge (x3 inst.)  | $0                   | $0                           | **$9,172.80**                 |

> 💡 **Conclusión**: AWS resulta más barato en el corto plazo (1 año), especialmente sin inversión inicial. Sin embargo, a mediano-largo plazo, el uso de hardware propio puede ser más rentable, siempre que el equipo se mantenga en condiciones operativas y con tareas constantes.
