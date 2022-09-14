**Reporte Técnico**

**Taller de Clustering no supervisado: Información de instituciones de educación superior en U.S.**

**Integrantes**

Julian David Ruiz Herrera

Juan Felipe Usuga Villegas

Jonatan Urrego Zea

Johan Sebastian Cano Garcia

Raul vladimir Gaitan Vaca

1. **Introducción**

El siguiente reporte técnico trata la agrupación de universidades en Estados Unidos a partir de datos que se proporcionan a través de informes federales de instituciones, datos sobre ayuda financiera federal e información fiscal. Estos datos brindan información sobre el desempeño de las escuelas que reciben dólares de ayuda financiera federal y los resultados de los estudiantes de esas escuelas.

Para realizar agrupaciones se hizo usó una de una documentación para poder encontrar variables de interés que cumplan con los objetivos del proyecto,

los cuales son:

- Desarrollar un agrupamiento de instituciones de educación superior
- Caracterizar cada grupo
- Entender qué hace que un grupo sea una buena opción

Y se usaron métodos de aprendizaje no supervisado para entender qué porcentaje de la varianza en los datos explicaban estas variables.

1. **Desarrollo técnico**

**2.1 Selección de los datos a usar**

Para poder implementar cualquier modelo se necesita tener un set de datos completo e imputado con el cual se puedan hacer análisis y operaciones sin inconvenientes. Para poder seleccionar el mejor grupo de variables, nos basamos en la documentación y mediante un análisis de componentes principales que hicimos en paralelo.

**2.1.1 Análisis de componentes principales**

Haciendo el análisis de porcentaje de valores faltantes se tiene que 1249 descriptores de los 1725 que tienen los datos, tienen más del 60% de valores como faltantes, por lo tanto, se tiene que hacer uso de la documentación para tratar de eliminar todo este ruido. (Anexo 1)

Después de hacer la intercepción entre las variables de interés y los datos faltantes obtenemos las siguientes variables/columnas:

**INSTNM** ; Nombre de la institución

**CONTROL** ; Identifica si la estructura de gobierno de la institución es:

pública (1),

privada sin ánimo de lucro (2)

privada con ánimo de lucro (3).

**HCM2** ; Es el tipo de HCM que indica problemas financieros o de cumplimiento federal más graves, HCM2 indica un sistema de supervisión mayor dadas irregularidades en la institución y HCM un nivel de monitoreo menor.

(1) tiene problemas (mayor monitoreo)
 (0) No tiene problemas, menor monitoreo del dinero.

**COSTT4\_P** ; Es el costo de asistencia tomado del programa académico más cursado durante el año.

**COSTT4\_A** ; Costo de asistencia anual general para todos los estudiantes.

**TUITIONFEE\_IN** ; Costo y tasas de matrícula para estudiantes de dentro del estado

**TUITIONFEE\_OUT** ; Costo y tasas de matrícula para estudiantes de fuera del estado.

**TUITIONFEE\_PROG** ; Costo y tasas de matrícula general, tanto si es fuera o dentro del estado, esto son aquellas universidades que no cobran alguna diferencia por esto.

**STABBR** ; Estado (ubicación)

Porcentaje de estudiantes dados los ingresos familiares.

**INC\_PCT\_LO** , (0-$30,000)

**INC\_PCT\_M1** , (30,001-$48,000)

**INC\_PCT\_M2,**  (48,001-$75,000)

**INC\_PCT\_H1** , (75,001-$110,000)

**INC\_PCT\_H2** , ($110,001+)

De estas variables se puede agrupar a las instituciones universitarias por el perfil de estudiantes que tienen y sus costos

Se obtiene la siguiente matriz de datos:

![](RackMultipart20220914-1-p26fyz_html_b618a506c4a91222.png)

En donde blanco=Na, negro= hay dato

**2.1.1.1 Metodología**

Para realizar la agrupación se utilizaron dos métodos diferentes, la primera fue imputar los datos faltantes como la media de toda la columna y hacer un análisis de componentes principales y por otro lado se usó la función iteractiveimputer() de sklearn con la que se busca hacer imputación utilizando métodos estadísticos más robustos, claramente estos métodos usan medidas estandarizadas para tener una equivalencia entre variables.

**2.1.1.2 Agrupación con datos imputados por la media Y PCA**

Con los datos imputados por la media obtenemos la siguiente matriz de correlaciones:

![](RackMultipart20220914-1-p26fyz_html_9e76388b89673dd0.png)

De la cual se puede interpretar que existe una gran correlación entre todas las variables que hablan de costos mientras que para la variable COSTT4\_\* se tiene que entre la clase P y A no se encuentra correlación por lo que sí se pueden clasificar como variables diferentes e incorrelacionadas. Por otra parte, las variables TUITTIONFEE\_IN y TUITTIONFEE\_OUT presentan una gran correlación por lo que se elimina la que tenga menos información que es TUITTIONFEE\_OUT

2.1.1.3 Resultados

Cuando se hace el análisis de componentes principales se obtienen los siguientes resultados:

![](RackMultipart20220914-1-p26fyz_html_239ed554ae84f8ac.png)

![](RackMultipart20220914-1-p26fyz_html_e2daa1a3d4514352.png)

**2.1.1.4 Conclusión de la agrupación por medias**![](RackMultipart20220914-1-p26fyz_html_56202252659559dc.png)

Con las tres componentes principales conformadas se obtiene que las agrupaciones estiman el 64% de la varianza, lo cual no es muy eficiente. Pero si se fuera a dejar está agrupación se tendría tres agrupaciones con una base en los costos de las variables valor de universidad(TUITTIONFEE\_\*), los ingresos de la familia(INC\_PCT\_\*) y en menor medida para la tercera componente el tipo de estructura de gobierno que tiene la institución(CONTROL).

**2.1.14 Agrupación con datos imputados por ITERATIVEIMPUTER() Y Cluster**

Las únicas variables que no tienen datos faltantes son, INSTNM, CONTROL, HCM2 y STBBR, pero cuando se observan las variables INC\_PCT\_\* notamos que tienen una gran cantidad de filas únicamente con el valor "PrivacySupressed". Se asume esta notación como un valor faltante.

Se rellenará los datos faltantes de las variables INC\_PCT\_\* usando multiple imputation y basándose en la variable CONTROL.

![](RackMultipart20220914-1-p26fyz_html_2a1cb32b23c3128c.png)

Con las columnas INC\_PCT\_\* completas y sin ningún dato faltante, se puede pasar a imputar COSTT4\_\* y TUITTIONFEE\_\*.

Para la variable COSTT4\_\* leyendo la documentación se observa que aunque parezca que tienen muchos datos nulos, son complementarias, pues cada una se corresponde al costo de matrícula para un tipo específico de universidad entre dos posibles, es decir que para el manejo de datos faltantes en estas dos variables se combinan en una de las columnas los datos de ambas.

Entonces, cambiando los valores faltantes de uno por los complementarios del otro se obtiene que

![](RackMultipart20220914-1-p26fyz_html_77f653934857c814.png)

Respecto a las variables TUITIONFEE\_\* dado que TUITIONFEE\_IN y TUITIONFEE\_OUT son variables que nos hablan del costo de matrícula para estudiantes del mismo estado y fuera el estado, podemos tomar el TUITIONFEE\_PROG como un valor para llenar los elementos faltantes de TUITIONFEE\_IN tal como en el caso anterior.

**Datos a usar:**

Dado el análisis realizado de la documentación y de las PCA, decidimos usar en un principio las siguientes variables:

**INSTNM** ; Nombre de la institución

**CONTROL** ; Identifica si la estructura de gobierno de la institución es:

pública (1),

privada sin ánimo de lucro (2)

privada con ánimo de lucro (3).

**HCM2** ; Es el tipo de HCM que indica problemas financieros o de cumplimiento federal más graves, HCM2 indica un sistema de supervisión mayor dadas irregularidades en la institución y HCM un nivel de monitoreo menor.

(1) tiene problemas (mayor monitoreo)
 (0) No tiene problemas, menor monitoreo del dinero.

**COSTT4\_P** ; Es el costo de asistencia tomado del programa académico más cursado durante el año.

**COSTT4\_A** ; Costo de asistencia anual general para todos los estudiantes.

**TUITIONFEE\_IN** ; Costo y tasas de matrícula para estudiantes de dentro del estado

**TUITIONFEE\_OUT** ; Costo y tasas de matrícula para estudiantes de fuera del estado.

**TUITIONFEE\_PROG** ; Costo y tasas de matrícula general, tanto si es fuera o dentro del estado, esto son aquellas universidades que no cobran alguna diferencia por esto.

**STABBR** ; Estado (ubicación)

Porcentaje de estudiantes dados los ingresos familiares.

**INC\_PCT\_LO** , (0-$30,000)

**INC\_PCT\_M1** , (30,001-$48,000)

**INC\_PCT\_M2,**  (48,001-$75,000)

**INC\_PCT\_H1** , (75,001-$110,000)

**INC\_PCT\_H2** , ($110,001+)

**2.2 Manejo de los datos faltantes**

Para poder realizar nuestro análisis adecuadamente debemos verificar y arreglar si es el caso los datos faltantes.

En nuestro proceso nos encontramos con 3 conjuntos de variables relacionadas a los cuales les faltaban valores y estos eran posibles completar. estos serían: **INC\_PCT\_\*, COSTT4\_\*, TUITIONFEE\_\*.**

**2.2.1 Para INC\_PCT\_\***

Para estas variables llenaremos los datos faltantes usando multiple imputation y basándose en la variable CONTROL, además aprovechamos y cambiamos el formato.

**Antes**

![](RackMultipart20220914-1-p26fyz_html_502ab0d1623a79b1.png)

**Después:**

![](RackMultipart20220914-1-p26fyz_html_5e0e7616127085d3.png)

**2.2.2 Para**  **COSTT4\_\***

Dado que cuando se tenía un costo anual general para los estudiantes no se suele tener un costo por programa anual de los mismos, pero si se tiene cuando falta, podemos decir que estas 2 variables se auto complementan, por eso decidimos combinarlas para reducir la cantidad de nulos. (Esta combinación la hacemos en la variable **COSTT4\_A** ).

**Antes:**

![](RackMultipart20220914-1-p26fyz_html_1b3706f7f0176748.png)

**Después:**

![](RackMultipart20220914-1-p26fyz_html_7a31ab078a7ceb2b.png)

**2.2.3 Para**  **TUITIONFEE\_\***

Para este caso hacemos algo similar al anterior, pero esta vez combinamos en **TUITIONFEE\_IN** y **TUITIONFEE\_OUT** la variable **TUITION FEE PROG.**

**Antes**

![](RackMultipart20220914-1-p26fyz_html_9de8d9d67e37fb5d.png)

**Después**

![](RackMultipart20220914-1-p26fyz_html_cc951114fd5ff53e.png)

**2.3 Análisis de nuestras variables**

Antes de continuar analizamos cómo se correlacionan estas variables, para así poder descartar aquellas que no nos sirvan. Además hacemos unos cambios en el nombre de las variables para poder entenderlas más fácilmente.

![](RackMultipart20220914-1-p26fyz_html_47ba1fd7c6372655.png)

Descartamos aquellas variables con mucha correlación y dejamos las que consideramos nos pueden ayudar más en nuestro análisis.

![](RackMultipart20220914-1-p26fyz_html_83ee5107b0e0d2c1.png)

![](RackMultipart20220914-1-p26fyz_html_195a74e3570e18e0.png)

**2.4 Cantidad óptima de clusters**

Encontramos que el número óptimo de clusters para nuestro conjunto de datos es de 3, este valor se encontró mediante los siguientes análisis.

**2.4.1 Dendograma**

Mediante este método encontramos que el óptimo de clusters podría ser de 2, 3 y hasta 4 grupos.

![](RackMultipart20220914-1-p26fyz_html_ce4c9d1c5c3705ad.png)

**2.4.2 Elbow Curve**

De este método podemos concluir que el número óptimo de clusters está entre 3 o 4 clusters.

![](RackMultipart20220914-1-p26fyz_html_418b9d0fd488a127.png)

**2.4.3 Estadístico de Gap**

Para este caso el método no nos arroja información clara sobre el número óptimo de clusters, se podría decir que en 3 clusters hay un pequeño cambio que podría ser tomado en cuenta, aun así no lo consideramos como una señal clara.

![](RackMultipart20220914-1-p26fyz_html_2ce415164b84d05.png)

**2.4.4 Coeficiente de Silueta**

Para este método vemos que 3 es el número óptimo de clusters.

![](RackMultipart20220914-1-p26fyz_html_75c1fff62a06568a.png)

![](RackMultipart20220914-1-p26fyz_html_833001c9a335736f.png)

![](RackMultipart20220914-1-p26fyz_html_834919e440aa98a3.png)

![](RackMultipart20220914-1-p26fyz_html_33049511d53f6d59.png)

**2.5 Clustering - Jerárquico**

Ya teniendo el número de clusters más óptimo, realizamos el agrupamiento.

![](RackMultipart20220914-1-p26fyz_html_8b8476650c2a8028.png)

![](RackMultipart20220914-1-p26fyz_html_fa627a7185415436.png)

![](RackMultipart20220914-1-p26fyz_html_a10bd478b71bb06b.png)

1. **Caracterización**

**Grupo 0:**![](RackMultipart20220914-1-p26fyz_html_893a56899bc5ce64.png)

![](RackMultipart20220914-1-p26fyz_html_5ddb0d54ac6c50e5.png)

**Grupo 1:**

![](RackMultipart20220914-1-p26fyz_html_a7df28a751c6ca05.png)

![](RackMultipart20220914-1-p26fyz_html_e4d46dd3b1ec2be1.png)

**Grupo 2:**

![](RackMultipart20220914-1-p26fyz_html_6ffdc7c996c9dbe4.png)

![](RackMultipart20220914-1-p26fyz_html_b578d1aa12be93b3.png)

1. **Conclusiones del agrupamiento**

1. **Cómo implementar esto en Colombia**

Para generar un conjunto de datos que nos permita hacer esto en Colombia necesitamos al menos recopilar variables que funjan como equivalentes a las variables que utilizamos para el contexto colombiano. En general los valores de matrícula y los costos anuales o semestrales están aproximadamente bien cubiertos considerando una clasificación de las universidades por ciudad o por departamento. Solo quedaría evaluar un equivalente a las variables HCM\_PCT\_\*; para el contexto colombiano el dato más descriptivo y de fácil acceso es el porcentaje de estudiantes por estrato socioeconómico por universidad. En general no es bien conocido el porcentaje actualizado de estudiantes por estrato socioeconómico en todas las universidades del país y se tendría que empezar a hacer encuestas demográficas para obtener esta información. Los demás datos necesarios en general son conocidos o de acceso relativamente fácil, por lo que una vez obtenido el porcentaje de estudiantes por estrato socioeconómico este análisis realizado se puede replicar para Colombia.

Es posible hacer un análisis similar sin clasificar las universidades geográficamente dado que en general en todo el territorio nacional los costos son similares en comparación con las diferencias que hay entre estados de Estados Unidos, de manera que se consideren todas las universidades del país y se haga todo el análisis directamente.

**Referencias:**

planteamiento para el enfoque de los datos: https://www.cbsnews.com/news/the-biggest-problems-with-americas-colleges/