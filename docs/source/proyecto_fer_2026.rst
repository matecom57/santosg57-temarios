proyecto 
========


**Mis Actividades**

1. Colaborar con el DR. Barrios en el proyecto de investigación: "Estudio de la conectividad funcional cerebral 
dinámica durante 
procesos de atención controlada y auto-referencia". 

Mis actividades principales son:

a) Checar la integridad de los datos en los participantes: Verificar la correspondencia de identificadores de sujetos 
(IDs), sesiones y modalidades (estructural T1w, funcional en reposo rs-fMRI y puntajes cognitivos) entre la colección 
pre-analizada y las tablas clínicas/conductuales.

b) Revisión de métricas de QC: Generar reportes previos de calidad para identificar artefactos de movimiento, fallos 
de segmentación o normalización, etc.

c) Control de calidad morfométrico: Revisar valores atípicos (outliers) anatómicos, asimetrías extremas o errores de 
reconstrucción pial/white matter.

d) Modelado estadístico y covariables: Ajustar modelos lineales o mixtos para caracterizar la distribución del grosor 
cortical, controlando por variables confusoras típicas (edad, sexo, volumen intracraneal total o 
escolaridad, según disponibilidad).

e) Definición de nodos y series temporales: Extraer series temporales promedio (o componentes) de las regiones 
cerebrales seleccionadas y verificar el preprocesamiento de señales confusoras (nuisance regression, filtrado de 
frecuencias, scrubbing o interpolación si aplica).

f) Ventanas corredizas (sliding windows): Elegir y justificar parámetros clave —longitud de ventana, 
paso/desplazamiento (step) y forma de ventana (rectangular o tapered/Gaussiana)— para estimar matrices de conectividad 
en el tiempo por participante.

g) Pipelines documentados y versionados para extracción, cálculo de métricas dinámicas, k-means y análisis 
estadístico.

2. Continuar participando activamente en iniciativas, talleres y espacios académicos que fomenten la difusión y 
divulgación de la ciencia, con el 
propósito de acercar el conocimiento científico a diversos sectores de la sociedad, despertar vocaciones tempranas y contribuir al fortalecimiento de una 
cultura científica accesible, crítica y participativa.

3. Garantizar la alta disponibilidad, integridad y rendimiento óptimo de la base de datos XNAT, encargada de 
administrar las imágenes de resonancia 
magnética (estructural y funcional) de los proyectos de investigación de posgrado.

Actividades principales:

a) Supervisión en tiempo real: Vigilar CPU, memoria, espacio en disco, latencia, bloqueos (locks) y conexiones activas.

b) Atención de alertas: Responder a alarmas automáticas de caída de servicio, saturación o consultas lentas en cualquier turno (día, noche o fines de semana).

c) Gestión de copias de seguridad: Programar, verificar y probar respaldos completos, diferenciales e incrementales en sitios locales o en la nube.

d) Pruebas de restauración: Validar periódicamente que los respaldos realmente recuperan los datos en tiempos aceptables

e) Gestión de cambios y ventanas de mantenimiento: Aplicar actualizaciones, esquemas o parches coordinando ventanas de bajo tráfico o sin tiempo de inactividad

4. Mantener operativo y eficiente un clúster (equipo distribuido-paralelo) de computadoras de cómputo  dedicado al 
procesamiento de imágenes de 
resonancia magnética (como fMRI, DTI o morfometría), mis  actividades estan divididas en cuatro áreas principales: 
1) Incorporacion de computadoras al cluster, 2) Definición de usuarios al cluster, 3) Gestión de recursos y colas, 
4) Optimización de software científico, 
5) Administración de 
almacenamiento y mantenimiento de infraestructura.

Desglose de cada una de las actividades:

El procesamiento de neuroimágenes es altamente demandante en entrada/salida de datos (I/O), memoria RAM y procesamiento paralelo, por lo que las tareas 
clave incluyen:

1) Incorporacion de computadoras al cluster.

* Instalación y configuración del sistema operativo UBUNTU-Linux 
* Configuración de la red.
* Instalación y configuracion del software (FSL, afni, ANTs, dcmbids, freesurfer, itksnao, matlab,etc).
* Instalación y configuracion de SGE (Sun Grid Engine)  un gestor de recursos distribuidos  y planificador 
de trabajos por lotes utilizado en clústeres de 
cómputo (HPC) sobre sistemas como Ubuntu.

2) Definición de usuarios.

* Dedinir el usuario que tenga acceso en cualquier maquina que conforma el cluster.
* Definir el area de trabajo en disco y suficiente espacio para que guarde las imágenes de resonancia magnetica.

3) Gestión de recursos y colas

• Optimización de perfiles de recursos: Ajustar límites de memoria RAM, tiempos de ejecución 
 y asignación de núcleos (CPU/GPU) según el tipo de 
flujo de trabajo (por ejemplo, evitar que trabajos pesados de preprocesamiento colapsen nodos completos).
• Implementación de arreglos de tareas (Job Arrays): Ayudar a los investigadores a paralelizar el procesamiento de 
cientos de sujetos o sesiones de 
resonancia simultáneamente sin saturar el sistema.

4) Administración de Software Científico y Contenedores

• Mantenimiento de paquetes de neuroimagen: Instalar, actualizar y resolver conflictos de dependencias en herramientas estándar como FSL, FreeSurfer, SPM, 
AFNI, ANTs o MRtrix3.
• Gestión de entornos aislados: Configurar módulos de entorno (Lmod / Environment Modules) y contenedores (Singularity/Apptainer o Docker) para ejecutar 
pipelines complejos como fMRIPrep o QSIPrep de forma reproducible y sin conflictos entre versiones.
• Compilación optimizada: Compilar librerías matemáticas (BLAS, LAPACK, CUDA) aprovechando la arquitectura específica de los procesadores y tarjetas 
gráficas (GPU) del clúster.


5) Gestión de Almacenamiento de Alto Rendimiento (I/O)

• Mantenimiento de sistemas de archivos paralelos: Administrar almacenamiento como Lustre, BeeGFS, Ceph o GPFS, vitales para leer y escribir miles de 
archivos NIfTI o DICOM al mismo tiempo sin generar cuellos de botella.
• Políticas de retención y limpieza (Scratch): Gestionar el espacio temporal rápido (scratch) donde se escriben los archivos intermedios pesados, 
automatizando la limpieza de datos antiguos y migrando resultados finales a almacenamiento frío o respaldo.
• Integración con bases de datos: Asegurar la conexión rápida y segura entre los servidores PACS/XNAT (donde se guardan las resonancias crudas) y los 
nodos de cómputo.


6. Monitoreo, Hardware y Seguridad

• Monitoreo de rendimiento en tiempo real: Utilizar herramientas como Grafana, Prometheus, Ganglia o Nagios para detectar nodos caídos, fugas de memoria, 
sobrecalentamiento o saturación de red (InfiniBand o Ethernet de alta velocidad).
• Mantenimiento preventivo y correctivo: Actualizar el sistema operativo (generalmente distribuciones Linux como Rocky Linux, AlmaLinux o Ubuntu Server), 
aplicar parches de seguridad y gestionar el reemplazo de discos duros, fuentes de poder o módulos de RAM defectuosos.
• Soporte y capacitación a usuarios: Revisar los scripts de los investigadores para corregir malas prácticas (como escribir millones de archivos pequeños 
en discos lentos) y redactar documentación sobre cómo aprovechar mejor el clúster.
Si estás preparando una descripción de puesto, un plan de trabajo o buscando optimizar un problema específico, dime:
• El gestor de colas o sistema operativo que utilizan
• Los programas principales de resonancia magnética que corren (ej. FreeSurfer, fMRIPrep)
Con esto puedo detallar las tareas o comandos específicos que necesitas.




