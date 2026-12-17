# Test 10 · Experimento controlado en PyTorch

Jeffry Aburto Monja · Universidad de Santiago de Chile · Herramientas Computacionales para Ingeniería II · U4

Commit de la entrega — `$Format:%H$`. Git sustituye este campo y el del informe al ejecutar `git archive`. En un clon directo se consulta con `git rev-parse HEAD`.

## Qué se compara

Se estima la flecha de voladizos rectangulares con carga puntual extrema. Se cambia únicamente la tasa de Adam de 0,001 (A) a 0,004 (B). Las dos redes 5–16–16–1 tienen ReLU en las capas ocultas y salida lineal. Se copian los mismos pesos, se mantienen el orden del CSV, el lote completo de 70, las 500 épocas y la semilla 2026 en CPU. Las mejores copias se guardan en memoria y se restauran antes de predecir.

## Archivos

- datos_experimento_test10.csv y README_ESTUDIANTES.md son los originales del curso. Hay 20 vigas y cinco cargas por viga. El origen es sintético analítico con cortante. No se ejecutaron ensayos ni ANSYS.
- inicio_experimento_test10.ipynb completa el cuaderno del profesor. Contiene código, salidas, comprobaciones e interpretación.
- historial.csv registra MSE adimensional por época. predicciones.csv contiene los 100 casos, errores absolutos en mm y variables fuera del intervalo de entrenamiento. La columna fila comienza en cero.
- metricas.json registra versiones, parámetros de escalado, particiones, hiperparámetros, selección, errores y escenarios.
- curvas compara las tasas por conjunto. por_modelo compara conjuntos por red. predicciones contrasta estimaciones y etiquetas. errores compara MAE y RMSE. Cada figura está en PNG y PDF vectorial.
- T10_AburtoJeffry.tex, main_sections.tex y referencias.bib permiten compilar el informe junto con curvas.pdf.

## Ejecución desde cero

1. Descomprimir el ZIP. En Colab abrir Archivo → Subir notebook y elegir el IPYNB. Elegir CPU y subir datos_experimento_test10.csv al directorio actual desde el panel Archivos, conservando el nombre. Localmente abrir Jupyter en esta carpeta.
2. Reiniciar la sesión y ejecutar todas las celdas en orden. Solo se necesitan Python, NumPy, pandas, PyTorch, Matplotlib e IPython. En la ejecución de referencia se usaron Python 3.12.16, NumPy 2.3.5, pandas 2.2.3, PyTorch 2.16.0+cpu y Matplotlib 3.10.8. Versiones o procesadores distintos pueden producir pequeñas diferencias. Las salidas se sobrescriben en el directorio actual. En Colab descargarlas antes de cerrar.
3. Verificar las intersecciones vacías, la selección de B por validación y ambas mejores épocas (500). En prueba B debe dar aproximadamente 0,3813 mm de MAE y 0,6481 mm de RMSE. EB da 0,0228 y 0,0265 mm. Comparar con las columnas abs_B y abs_EB. Para el RMSE elevar al cuadrado, promediar y extraer raíz.
4. Desde el ZIP ejecutar `tectonic T10_AburtoJeffry.tex` con acceso al paquete de TeX o usar Overleaf con XeLaTeX y BibTeX. En local también sirven xelatex, bibtex sin extensión y dos pasadas más de xelatex. Se adaptó el borrador de la asignatura en tamaño carta con biblatex autor-año y motor BibTeX en lugar de Biber. El informe contiene los valores redondeados de la ejecución de referencia.

## Protocolo y alcance

NumPy default_rng(2026) permuta las vigas en orden de primera aparición. Las primeras 14 forman train (70 filas), las siguientes tres validation (V029, V031 y V045) y las últimas tres test (V033, V030 y V036). Los parámetros de z = (x − media)/sigma se calculan en train con ddof=0. La inversa es y = z sigma + media. Se toma el primer mínimo de MSE en validation y se elige la red con menor mínimo. Solo entonces se evalúa test una vez por método. Reejecutar reproduce el mismo protocolo sin cambiar decisiones.

Los escenarios usan mediana de L y cuartiles 1 y 3 de P en train, con límites exactos en el JSON. Se registra el peor caso de cada método por grupo. Para comparar geometrías se eligen los dos máximos de B en vigas distintas. Los grupos pueden solaparse. Las cargas repetidas no son geometrías independientes. La muestra pequeña, una única partición y la extrapolación impiden asegurar el resultado en otras vigas o condiciones de borde.

## Versión publicada

Repositorio público en [GitHub](https://github.com/jeffryx-hub/Test10_U4_AburtoJeffry). Para conocer el hash publicado, abrir el historial de commits de la rama main.

Para generar los archivos con el identificador correcto desde un clon, ejecutar `git archive --format=zip -o ../T10_AburtoJeffry.zip HEAD`, extraer en otra carpeta y compilar allí. El comentario del ZIP identifica el commit. No compilar la plantilla sin exportar.
