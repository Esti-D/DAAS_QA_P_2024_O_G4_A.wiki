Analizar los valores de las medidas (umbrales y anómalos)  desglosando por autor/tipo de entidad y por tipo de característica de la entidad de código (tamaño complejidad, herencia...)

## Conclusiones intervalos de medidas y valores anómalos del grupo 1 - P01 - SPRING  PETCLINIC

La tabla de resumen de los valores detectados para las diferentes métricas, combinando las de método, clase y paquete:

métrica | CBO | DIT | LCOM5 | NLM | NLPM | NM | NOC | NPM | RFC |  WMC | McCC | TLLOC | 
--------|-----|-----|-------|-----|------|----|-----|-----|-----|------|------|-------|
fuera rango | 33% | 20% | 33%| 26% | 15%  |42% | 9%  | 13% | 35% | 33%  | 12%   | 60%  |

* TLLOC: El 60% de los componentes del sistema tienen extensiones fuera de los umbrales, lo que indica un problema de modularidad en los paquetes.
* CBO: El acoplamiento entre clases es excesivo, superando el umbral en un 33%. Esto puede dificultar la reutilización y el mantenimiento de las clases.
* LCOM5: Esta métrica indica una baja cohesión entre los métodos de los diferentes componentes, con un 33% de los métodos fuera de rango. Estos métodos apenas comparten atributos, lo que impide la compartición de funcionalidades entre clases y dificulta el mantenimiento.
* NLM: El número de parámetros con el que cuentan los métodos excede los umbrales en un 26% de las clases. Esto dificulta el entendimiento y análisis de los métodos.
* NM: Un 42% de las clases tiene un número de métodos que excede el recomendado, lo que indica que se podrían crear más clases para reducir la carga de métodos por clase.
* RFC: Las responsabilidades por clase exceden los umbrales en un 35%. Es decir, hay clases que se responsabilizan de una gran cantidad de funcionalidades o, por el contrario, apenas interactúan con el sistema.
* WMC: La complejidad estructural es excesiva en el 33% de las clases del sistema, lo que hace más probable la ocurrencia de errores difíciles de detectar y solucionar.

El resto de las métricas no se encuentran fuera de los rangos críticos, sin embargo, las métricas enumeradas anteriormente sí lo están. Es necesario refactorizar las clases y métodos para evitar que las altas complejidades de estos puedan afectar la calidad del sistema a medida que crezca.

## Conclusiones intervalos de medidas y valores anómalos del grupo 2 - P02 - URLSHORTHENER
En el análisis realizado se han detectado los siguientes valores fuera de umbrales en el análisis de clases aplican  a las siguientes:
clase: CBO, DIT, LCOM5, NLM, NLPM, NM, NOC, NPM, RFC,WNC; método: McCC; package: TLLOC

métrica | CBO | DIT | LCOM5 | NLM | NLPM | NM | NOC | NPM | RFC |  WMC | McCC | TLLOC | 
--------|-----|-----|-------|-----|------|----|-----|-----|-----|------|------|-------|
fuera rango | 14% | 19% | 19%| 19% | 24%  |24% | 5%  | 24% | 19% | 19%  | 11%   | 100%  |

* TLLOC:  Este es un hallazgo crítico. Indica que todos los paquetes o componentes principales del sistema exceden el tamaño recomendado. Esto sugiere una falta generalizada de modularidad a nivel de paquete/componente. Componentes tan grandes son difíciles de entender, probar de forma aislada, desplegar independientemente y mantener. Es un indicador fuerte de baja cohesión a gran escala
* CBO: : El 14% de las clases tienen un acoplamiento excesivo con otras. Si bien no es la mayoría, es una proporción significativa. Señala que el alto acoplamiento no es solo un problema de unas pocas clases extremas, sino un patrón presente en una parte notable del sistema, dificultando la reutilización y aumentando el riesgo de efectos dominó en los cambios. 
* RFC: Casi una quinta parte de las clases tienen un RFC demasiado alto. Esto significa que interactúan con, o pueden llamar a, un número excesivo de otros métodos. Estas clases son complejas de entender en términos de su comportamiento e interacciones, y especialmente difíciles de probar unitariamente, ya que sus "respuestas" dependen de muchas otras partes del sistema. Refuerza el problema del acoplamiento y sugiere complejidad en las interacciones.
* NLPM: Casi una cuarta parte de los componentes, probablemente clases que contienen estos métodos, tienen métodos con demasiados parámetros. Esto dificulta la llamada a estos métodos, los hace menos legibles y a menudo indica que el método está haciendo demasiado o que falta una abstracción).
* NPM: Coincidente con NPM, un 24% de las clases tienen un número total de métodos, públicos + privados o protegidos excesivo. Esto refuerza la idea de que estas clases son demasiado grandes y complejas, asumiendo demasiadas responsabilidades, una baja cohesión.
* NM: Número total de métodos elevado. Indica posible mala división de responsabilidades
* NLM: : Similar a NM, esto indica que casi una quinta parte de las clases definen demasiados métodos internamente, reforzando la idea de clases sobrecargadas y con baja cohesión.
* DIT: El 19% de las clases pertenecen a jerarquías de herencia que superan la profundidad recomendada. Una proporción significativa del sistema podría estar sufriendo de los problemas asociados a jerarquías profundas: complejidad, rigidez, fragilidad, es decir, un efecto dominó en cambios de clases base.
* LCOM5:  El 19% de las clases muestran una falta de cohesión significativa, un valor LCOM5 alto indica baja cohesión. Esto significa que sus métodos tienden a operar sobre conjuntos distintos de variables de instancia. Es una señal clara de que estas clases agrupan funcionalidades no relacionadas y deberían dividirse siguiendo el Principio de Responsabilidad Única. Correlaciona fuertemente con NM y NPM altos. 
* WMC: El 19% de las clases son excesivamente complejas en su conjunto, la suma de la complejidad ciclomática de todos sus métodos es muy alta. Estas clases son focos de riesgo: difíciles de entender, modificar sin errores y probar exhaustivamente. Se correlaciona con alta McCC, NM y LCOM5
* NOC: Un 5% de las clases tienen demasiadas subclases directas. Aunque es el porcentaje más bajo entre las métricas de clase, indica que existen algunos puntos en las jerarquías donde una clase base es extendida por muchas otras. Modificar estas clases base es particularmente arriesgado debido al alto impacto potencial.

* McCC: El 11% de los métodos individuales tienen una complejidad ciclomática por encima del umbral. Esto confirma cuantitativamente el problema detectado con el promedio (15) y el máximo (40). Aunque no es el porcentaje más alto, afecta a la unidad fundamental del código, el método y estos métodos complejos son puntos calientes para errores y dificultad de mantenimiento.

Del análisis anterior se desprenden las siguientes conclusiones:
* Problema estructural generalizado: El hallazgo más alarmante es el 100% de TLLOC fuera de rango. Indica un problema fundamental en la descomposición del sistema en componentes/paquetes manejables. Todos son demasiado grandes, lo que inevitablemente lleva a problemas de cohesión, acoplamiento y complejidad.

* Clases demasiado grandes y falta de cohesión: Los altos porcentajes para NM (24%), NPM (24%), LCOM5 (19%) y WMC (19%) pintan un cuadro claro: una proporción significativa (alrededor del 20-25%) de las clases son demasiado grandes, hacen demasiadas cosas  y son internamente complejas.
* Complejidad y Acoplamiento Interconectados: La complejidad (McCC 11%, WMC 19%) y el acoplamiento (CBO 14%, RFC 19%) son problemas significativos y a menudo relacionados. Las clases complejas tienden a necesitar interactuar con muchas otras, y viceversa.
* Uso Problemático de la Herencia: El 19% de clases con DIT alto sugiere que la herencia se usa extensivamente y, en muchos casos, creando jerarquías demasiado profundas, lo que añade rigidez y complejidad.
* Interfaces de Método Complicadas: El 24% de NLPM fuera de rango  apunta a problemas en las signaturas de los métodos, dificultando su uso y comprensión.

Este perfil de métricas sugiere un sistema con:
* Alto coste de mantenimiento y evolución.
* Riesgo elevado de introducir defectos al modificar código.
* Dificultad para que nuevos desarrolladores se incorporen y entiendan la base de código.
* Problemas de testeabilidad, especialmente para las clases/métodos más complejos y acoplados.

## Conclusiones intervalos de medidas y valores anómalos del grupo 3 - P03 - BROADLEAF
En lo que respecta al proyecto BroalLeaf, a continuación se muestra el porcentaje de componentes anómalos detectados:
métrica     | CBO | DIT | LCOM5 | NLM | NLPM | NM | NOC | NPM | RFC |  WMC | McCC | TLLOC | 
------------|-----|-----|-------|-----|------|----|-----|-----|-----|------|------|-------|
fuera rango | 21% | 19% | 22%   | 33% | 33%  |33% | 6%  | 35% | 33% | 35%  | 35%  | 50%   |

Como consecuencia del análisis realizado, se obtienen los siguientes componentes anómalos de mayor a menor desviación:
* TLLOC: El 50% de los componentes presenta una desviación respecto a los umbrales, lo que significa que esas clases tienen una cantidad de líneas de código fuera de los umbrales, y ello puede dificultar su comprensión y mantenimiento.
* McCC: El 35% de los componentes presenta una complejidad ciclomática fuera de los umbrales, lo que supone que pueden ser más difíciles de probar y de mantener.
* WMC: El 35% de los componentes presenta una complejidad de clase elevado lo que podría indicar que esas clases tienen una cantidad significativa de métodos con alta complejidad, lo que podría dificultar su mantenimiento.
* NPM: El 35% de los componentes presenta una elevado número de métodos por clase lo que indica que hay clases con muchos métodos y ello también dificulta el mantenimiento.
* RFC: El 33% de los componentes presenta una alta complejidad en términos de llamadas a otros métodos aumentando con ello el grado de acoplamiento, lo que indica que hay muchas dependencias entre clases y ello también dificulta su mantenimiento.
* NM / NLPM / NLM: las 3 medidas presentan 33% de componentes fuera de los umbrales revelando un elevado número de métodos que puede ser un indicador de una elevada complejidad en la clase.
* LCOM5: El 22% de los componentes presenta una baja cohesión lo que significa que sus métodos no están bien relacionados entre sí.
* CBO: El 21% de los componentes presenta un acoplamiento mayor que el umbral, lo que indica que estas clases están más interconectadas con otras clases y ello puede dificultar el mantenimiento.
* DIT: El 19% de los componentes presenta una profundidad de herencia mayor que el umbral, lo que puede indicar una jerarquía de herencia más compleja debido a jerarquías profundas dificultando la reutilización y las pruebas.
* NOC: El 6% de los componentes presenta un número elevado de subclases, pero la desviación resulta pequeña, lo que sugiere que la mayoría de las clases no tienen un número excesivo de subclases. Esto es generalmente positivo, ya que indica que la jerarquía de clases no está excesivamente ramificada.

A la vista de los diferentes medidas, se puede concluir que Los altos porcentajes en métricas como WMC (35%), RFC (33%), LCOM5 (22%) y McCC (20%) indican problemas relacionados con la complejidad, cohesión y tamaño del código. Y justamente estas anomalías pueden dificultar la mantenibilidad del proyecto. Por otro lado, el alto porcentaje en TLLLOC (50%) muestra que muchas entidades son demasiado grandes y ello puede ser indicativo de un código monolítico o mal estructurado. Mientras que métricas como CBO (21%) y DIT (19%) sugieren problemas relacionados con el acoplamiento y la herencia y ello podría requerir una revisión del diseño para reducir dependencias y simplificar la jerarquía.
Y en lo que respecta a las métricas relativas a los casos anómalos relativos al número de métodos, sugieren que hay clases con un número elevado de atributos y métodos públicos, lo que puede indicar problemas de encapsulamiento.


## Conclusiones intervalos de medidas y valores anómalos del grupo 4 - P04 - APLICACION DE ENCUESTAS
* Detección de valores fuera de los umbrales en las siguientes métricas:

clase: CBO, DIT, LCOM5, NLM, NLPM, NM, NOC, NPM, RFC,WNC; método: McCC; package: TLLOC
* Recuento de componentes fuera del rango, dividimos entre el total de componentes para representar el porcentaje:

métrica | CBO | DIT | LCOM5 | NLM | NLPM | NM | NOC | NPM | RFC |  WMC | McCC | TLLOC | 
--------|-----|-----|-------|-----|------|----|-----|-----|-----|------|------|-------|
fuera rango | 64% | 10% | 7%| 38% | 43%  |31% | 5%  | 38% | 43% | 17%  | 6%   | 30%  |

* TLLOC: El 30% de los componentes tienen líneas de código fuera de los umbrales. Lo que puede indicar que todos los componentes son excesivamente grandes.
* CBO: El 64% de los componentes tienen un acoplamiento entre objetos (CBO) fuera del umbral. Esto significa que una gran parte del proyecto tiene clases fuertemente acopladas, lo que puede dificultar la reutilización y el mantenimiento.
* RFC: El 43% de los componentes tienen un RFC fuera de rango, lo que indica que una parte significativa del sistema tiene clases con demasiadas responsabilidades.
* NLPM: Un 43% de los componentes tienen un número elevado de parámetros en sus métodos (NLPM), lo cual podría dificultar la comprensión y reutilización del código.   
* NLM / NPM: Un 38% de los componentes tienen un número excesivo de métodos (NLM) o parámetros (NPM). Esto podría sugerir que las clases están demasiado cargadas de funcionalidad o que los métodos son demasiado complejos.
* NM: El 31% de los componentes tienen un número elevado de métodos (NM), lo que podría indicar que las clases están asumiendo más responsabilidades de las que deberían.

Y sin entrar en más detalles de un  modo general se puede concluir que las clases y componentes del sistema son demasiado complejos y acoplados. Estas áreas deben ser una prioridad en el proceso de refactorización para mejorar la calidad y mantenibilidad del sistema.

[enlace excel](https://universidaddeburgos-my.sharepoint.com/:x:/r/personal/edr1006_alu_ubu_es/Documents/DASS_grupo/Practica_03/AnalisisCsvCompleto_P03.xlsx?d=w4dc476b11131432781979e56e3ffd4cc&csf=1&web=1&e=Bsblfm)

## Conclusión de general convergencia

En los proyectos analizados, se ha observado que los estadísticos Q1 y Q3 no siempre convergen entre los diferentes proyectos seleccionados. Por ejemplo, en el proyecto P01 - Spring PetClinic, las métricas como CBO (Coupling Between Objects) muestran una mayor dispersión, mientras que en P04 - Aplicación de Encuestas, Q1 y Q3 están más cerca, lo que sugiere una distribución más homogénea. Esta variabilidad refleja las diferencias de complejidad y diseño entre los proyectos. Además, hemos observado que la media aritmética es mayor que la mediana en varios casos, como en el proyecto P02 - URLShortener, lo que indica que existen métricas extremas, especialmente en CBO o RFC, que afectan los promedios. 

La evaluación automatizada de los proyectos utilizando valores estadísticos es viable y útil, como hemos podido apreciar en los proyectos P03 - Broadleaf y P01 - Spring PetClinic, donde hemos podido identificar componentes con métricas fuera del umbral recomendado, como WMC y McCabe V(G). Sin embargo, la evaluación automatizada no debería reemplazar un análisis cualitativo completo. Los resultados obtenidos, como las métricas de acoplamiento en P02 - URLShortener, indican que si bien la herramienta puede identificar áreas problemáticas, la interpretación del contexto y la lógica del sistema forman parte del juego en la toma de decisiones informadas sobre posibles refactorizaciones.

Respecto a la influencia del tipo de software, hemos comprobado que los valores de las métricas pueden depender en gran parte de la naturaleza del proyecto. En P04 - Aplicación de Encuestas, con un diseño más modular y desacoplado, las métricas de CBO y WMC son más equilibradas. En cambio, en P01 - Spring PetClinic, que maneja una mayor cantidad de funcionalidades relacionadas entre sí, las métricas como RFC y DIT, muestran valores más altos, lo que sugiere un mayor acoplamiento y una jerarquía de clases más profunda.

Finalmente, el proceso de medición tiene un impacto directo en la calidad del producto, ya que permite identificar áreas de mejora, como en P02 - URLShortener, donde se han detectado altos valores de NPM y WMC que podrían dificultar el mantenimiento del código a largo plazo.  A pesar de los beneficios del análisis de métricas, también sería valioso añadir métricas de proceso al estudio. Métricas como el tiempo de desarrollo, la frecuencia de integración y la cobertura de pruebas proporcionarían una visión más completa de la calidad del software, complementando la evaluación de las métricas de código con un análisis del rendimiento del proceso de desarrollo y la efectividad de las pruebas.