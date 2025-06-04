El diseño metodológico del sistema se fundamenta en la integración de componentes distribuidos y paralelos para maximizar la eficiencia del procesamiento de imágenes. La solución se ejecuta en un clúster de tres computadoras conectadas a través de una red local, configuradas bajo un esquema maestro-esclavo. Un nodo actúa como controlador central (master), mientras que los otros dos nodos (slaves) ejecutan tareas de procesamiento asignadas de forma remota.

## Diseño de la solución

El flujo operativo inicia con el usuario accediendo a la interfaz gráfica del sistema. Esta GUI, construida con PyQt5, permite seleccionar una carpeta de imágenes BMP y definir los efectos deseados. Al confirmar la configuración, se genera un archivo `config.txt` que contiene los parámetros de ejecución: cantidad de imágenes a procesar, tipo de efectos seleccionados y, en su caso, el tamaño del kernel de desenfoque.

A continuación, se lanza la ejecución del binario principal (`tester`), previamente compilado en lenguaje C y enlazado con MPI y OpenMP. Este programa lee la configuración, divide la lista de imágenes y asigna a cada uno de los tres procesos (un proceso por nodo) un subconjunto del total. La comunicación entre procesos se lleva a cabo mediante MPI, coordinando la asignación de tareas y el envío de resultados.

Dentro de cada nodo, se activa la paralelización interna a través de OpenMP, distribuyendo la carga de cada imagen entre múltiples hilos. Esta combinación de paralelismo a nivel de hilos (intra-nodo) y procesos (inter-nodo) permite maximizar el aprovechamiento de los recursos computacionales disponibles.

### Ejemplo de ejecución paralela

```c
omp_set_num_threads(18);
#pragma omp parallel
{
  #pragma omp sections
  {
    #pragma omp section
    if (cfg.gray_flip_h && myrank == 0) {
        for (int i = block1_start; i <= block1_end; i++) {
            ...
            inv_img_grey_horizontal(out_file, in_file);
        }
    }
    ...
  }
}
```

## Lectura de configuración

Esta función toma el archivo `config.txt` generado por la GUI y lo traduce a una estructura `Config` usada durante la ejecución.


```c
int parse_config(Config *cfg, const char *filename) {
    FILE *file = fopen(filename, "r");
    if (!file) return 0;
    ...
    else if (strcmp(key, "total_imgs") == 0) cfg->total_imgs = atoi(value);
    ...
}
```

## Entradas y condiciones de operación

Las entradas del sistema consisten en una carpeta con imágenes BMP y el archivo `config.txt`. Este archivo especifica:

- El número total de imágenes
- El tipo de transformaciones a aplicar (escala de grises, volteo, desenfoque)
- El tamaño del kernel de desenfoque (en caso de ser necesario)

El sistema asume que todos los nodos del clúster están conectados correctamente por red, que tienen montado el directorio compartido mediante NFS, y que las claves SSH permiten ejecución remota sin intervención del usuario. Asimismo, los nodos deben contar con las bibliotecas necesarias para ejecutar código OpenMP y MPI, así como con acceso de escritura al sistema de archivos compartido.

## Salidas esperadas

El sistema genera como salida las imágenes procesadas, que se almacenan en la carpeta `img_res/`, accesible por todos los nodos. Además, se produce un archivo de log `output_log.txt` que contiene información detallada sobre el rendimiento del procesamiento:

- Tiempo total de ejecución
- Número estimado de instrucciones ejecutadas
- MIPS alcanzados
- Tasa de procesamiento en bytes por segundo

Durante la ejecución, se generan también archivos de progreso por nodo (`progress0.txt`, `progress1.txt`, etc.) que permiten a la interfaz gráfica mostrar el estado del sistema en tiempo real.

La metodología propuesta garantiza la reproducibilidad, la distribución balanceada del trabajo y una mejora sustancial en los tiempos de procesamiento respecto a soluciones secuenciales.

