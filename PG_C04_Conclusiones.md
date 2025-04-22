<h1> ¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir ¿la regla de
detección puede identificar falsos positivos en las entidades de código?</h1>
<p>• ¿Ayudan las métricas a localizar defectos de código?</p>
<p>• ¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo
de los obtenidos después de realizar la práctica.</p>
<p>• Respecto a la herramienta InCode ¿qué fortalezas y debilidades idénticas en su funcionalidad
relaciona con la detección de defectos de código?</p>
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