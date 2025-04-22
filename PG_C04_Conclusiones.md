<h1> ¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir ¿la regla de
detección puede identificar falsos positivos en las entidades de código?</h1>
<p>Sí que es objetiva, la identificación de defectos mediante el uso de reglas de detección es objetiva en su aplicación. La regla es, por lo tanto,  un algoritmo predefinido que se ejecuta de manera imparcial sobre el código buscando patrones específicos o comparando valores métricos con límites establecidos (como NLOC > 100, WMC > 40, baja cohesión, etc.). Si el código coincide con ese patrón o umbral, la regla lo marca. La herramienta no tiene opinión, simplemente aplica la lógica programada existiendo la posibilidad de detectar falsos positivos debido a dicha objetividad y a la falta de comprensión semántica o contextual. Bajo el punto de vista del algoritmo, el código puede cumplir formalmente el criterio de la regla, pero en su contexto particular puede que no represente un problema de diseño real, o incluso ser una solución aceptada idiomáticamente que depende de la interpretación manual.</p>
<h2>• ¿Ayudan las métricas a localizar defectos de código?</h2>

<p>Claramente sí, tal y como hemos visto en la práctica, las métricas de código son de gran ayuda para localizar defectos de código. Las distintas métricas (NLOC, WMC, LCOM, NOA, NP, VG/CC, CBO, etc.) nos permiten cuantificar propiedades estructurales del código (tamaño, complejidad, cohesión, acoplamiento).

Al llevar cabo el análisis de métodos o clases con valores métricos anómalos (NLOC muy alto en un método, LCOM bajo en una clase, CBO alto en una clase), las métricas actúan como indicadores y nos dan pistas. Estas métricas nos señalan las partes del código que, por su estructura, tienen una mayor probabilidad de contener defectos de diseño o de ser difíciles de mantener. La Tabla 1 del Anexo PDF confirma explícitamente esta relación para muchos de los smells de Fowler (corr = 1 o 2 para muchos defectos Medibles, de Datos o Responsabilidad). Las métricas no son el defecto en sí, pero dirigen nuestra atención a las zonas donde es más probable que encontremos, tras una revisión más profunda, un Long Method, una God Class, una Data Class, Feature Envy, etc tal y como hemos procedido en la práctica realizada.</p>
<h2>• ¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo
de los obtenidos después de realizar la práctica.</h2>
<p>No, lo cierto es que no todos los defectos de código pueden ser localizados o detectados de manera fiable utilizando únicamente las métricas. Es indudablemente cierto que las métricas son una herramienta poderosa pero tienen limitaciones:
<ul>
<li> Requieren Umbrales y Combinaciones: Las métricas son indicativas cuando superan ciertos umbrales o se combinan de maneras específicas (como WMC alto y LCOM bajo para God Class). Definir estos umbrales adecuados requiere conocimiento y contexto.</li>
<li> No Capturan la Semántica o la Intención: Las métricas no entienden qué hace el código o por qué se escribió así.</li>
<li> Existen Smells Subjetivos o Contextuales: Muchos defectos dependen del contexto, la intención, o son inherentemente difíciles de cuantificar con métricas simples.</li>
</ul></p>
<p>• Respecto a la herramienta InCode ¿qué fortalezas y debilidades idénticas en su funcionalidad
relaciona con la detección de defectos de código?</p>
<p></p>
<p>• Respecto a la herramienta PMD ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona
con la detección de defectos de código?</p>
## Conclusiones aplicaciones de identificación de defectos del grupo 4

Nuestra experiencia en la detección de defectos de diseño en el proyecto utilizado "BroadleafCommerce", nos ha permitido extraer varias conclusiones que consideramos clave en relación con los resultados obtenidos en la evaluación, herramientas utilizadas, técnicas empleadas y la subjetividad inherente en todo el proceso.

Los resultados de la evaluación, centrada principalmente en el módulo common, ha revelado una presencia notable de defectos, identificando una cantidad significattiva de Data CLass mediante InCode. También se ha detectado God Class.

Existen Long Method y otros con alta complejidad ciclomática CC, que han sido marcados con PMD. Se detectan problemas de duplicación, violación de Middle Man y casos de Lazy Class identificados manualmente y con PMD.

Estos descubrimientos nos han indicado áreas concretas de deuda técnica en dicho proyecto que se relación con encapsulación, cohesión, complejidad y responsabilidad que podrían tener un impacto importante en la mantenibilidad del proyecto a largo plazo.

Para llevar a cabo el trabajo se han utilizado diferentes herramientas InCode, que ha demostrado ser eficaz para detectar Data Class, God Class y Feature Entry. PMD (Eclipse Plugin) nos ha dado información sobre Long Method, Long Parameter List, CC, código muerto y violaciones estructurales (Middle Man).

SoruceMeter / RefactorIT ha sido un componente conceptual aprendido en la práctica anterior que ha servido de base para entender muchas detecciones.

En cuanto a las técnicas de detección, hemos aplicado un enfoque combinado:

* Detección directa con Incode (Smells)
* Análisis estático basado en reglas con el plugin PMD de Eclipse
* Análisis indirecto basado en métricas y umbrales.
* Inspección manual.

Se ha evidenciado en la realización de dicha práctica lo importante que es la subjetividad en la detección de defectos.
Las herramientas utilizadas, pueden generar lo que se conoce como "falsos positivos" en el caso de la clase ContextVariablesNames que salía marcada en InCode pero que no se ha reflejado en el resultado una vez llevada a cabo la revisión manual por lo que fue descartada.

Las revisiones manuales realizadas han sido fundamental para el filtrado tanto de falsos positivos como para evaluar la relevancia y severidad de los defectos encontrados en el contexto del trabajo así como para identificar falsos negativos que no son detectados por la herrameitnas.

En definitiva, aunque las herramientas nos facilitan la labor de análisis, la evaluación manual de los resultados obtenidos sigue siendo esencial para llevar a cabo una correcta y precisa evaluación de la calidad del diseño del software

## Conclusión de general convergencia

Analizar los datos en común 