# flor-untargeted-lcmsms
Metabolómica no dirigida LC-MS/MS con diseño pareado, con xcms en R y GNPS

Una prueba para ver si había diferencias. Tres pacientes y de cada uno tres condiciones: control, inhibición de IKKβ e inhibición de NIK. Nueve muestras, cada paciente es su propio control. Orbitrap en positivo, runs de 20 min.

Se pincharon con 5 blancos, 4 QC para acondicionar la columna y 6 QC-pool repartidos. Ajusté centWave mirando tres QC-pool (picos de 2 a 13 s, error de masa mediano 1,39 ppm) y procesé con xcms. De 16.829 features me quedé con 2.130 después de filtrar por forma de pico, RSD en QC y D-ratio.

Con tres pacientes un test estadístico sirve de poco, así que el criterio fue que los tres cambien en el mismo sentido y con |log2FC| > 1. Salen 71. La más clara es m/z 320,2180, que cae unas 160 veces con el inhibidor de IKKβ en los tres. En el PCA los QC-pool quedan juntos y los pacientes separados.

Para anotar, de esas 71 solo 14 tenían MS2, porque el DDA se va a lo más intenso. Con una lista de inclusión de las candidatas y otra de exclusión con el fondo de los blancos llegué a 66. Antes de exportar a MGF quité el 202,0777 del EASY-IC, que salía de pico base en muchos espectros. GNPS devolvió arginina, indol-3-etanol y uracilo.

Son candidatos, n=3
