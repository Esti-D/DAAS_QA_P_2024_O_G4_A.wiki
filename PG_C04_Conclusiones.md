### ¿Es objetiva la identificación de defectos mediante reglas de detección? Es decir ¿la regla de detección puede identificar falsos positivos en las entidades de código?
La identificación de defectos mediante el uso de reglas de detección no es objetiva en su aplicación ya que las reglas pueden generar falsos positivos.  Es decir la herramienta inCode puede detectar un método “long method” y por tanto identificarlo como defecto, pero podría estar bien justificado su implementación y ser necesario. 
### ¿Ayudan las métricas a localizar defectos de código?
Claramente sí, tal y como hemos visto en la práctica, las métricas de código son de gran ayuda para localizar defectos de código. Las distintas métricas (NLOC, WMC, LCOM, NOA, NP, VG/CC, CBO, etc.) nos permiten cuantificar propiedades estructurales del código (tamaño, complejidad, cohesión, acoplamiento) pero deben ser interpretadas junto con un análisis más profundo. Aunque ayudan, no siempre detecta defectos lógicos ya que no pueden identificar errores de implementación o un mal diseño.
Las métricas con útiles, pero no tienen un 100% de efectividad, deben ser complementadas con una revisión manual.
### ¿Todos los defectos de código pueden ser localizados con métricas de código? Indica algún ejemplo de los obtenidos después de realizar la práctica.
No, lo cierto es que no todos los defectos de código pueden ser localizados o detectados de manera fiable utilizando únicamente las métricas. 
Requieren umbrales y combinaciones: Las métricas indican defectos cuando superan ciertos umbrales o se combinan de manera específica (por ejemplo, WMC alto y LCOM bajo para una God Class). Definir estos umbrales requiere conocimiento y comprensión del contexto.

No capturan semántica o intención: Las métricas no entienden qué hace el código ni por qué se escribió de una forma determinada, lo que puede generar falsos positivos.
Smells subjetivos o contextuales: Muchos defectos dependen del contexto o la intención del desarrollador, y son difíciles de cuantificar con métricas simples, por lo que requieren una revisión manual.

Ejemplos:
* Speculative Generality: Este defecto se refiere a código (métodos, clases, etc.) añadido "por si acaso" se necesita en el futuro. Requirió revisión manual para identificarlo de manera fiable en la práctica
* Incomplete Library Class: Este defecto surge de la falta de funcionalidad en una biblioteca externa. No hay una métrica sobre el código que directamente y por sí sola nos diga que la biblioteca en cuestión está incompleta. Se detecta infiriéndolo a partir de como duplicación o Feature Envy, que sí tienen métricas, pero la métrica solo señalo el síntoma, no la causa raíz externa por lo que requirió análisis manual y de contexto.
* Commentarios: Detectar excesivos comentarios es algo puramente cualitativo que ninguna métrica puede medir. Se detecta por inspección manual.

### Respecto a la herramienta InCode ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?

**Fortalezas:**

* Detección de design dmells complejos: Su mayor fortaleza es identificar y etiquetar directamente design smells de alto nivel como Data Class, God Class, Schizophrenic class, Feature Envy, Data Clumps y distintos tipos de Duplicación (Internal, External, Sibling).
* Visión agregada: Proporciona una visión general numérica excelente (Overview Pyramid), útil para entender la prevalencia global de diferentes tipos de problemas en un sistema grande.
* Justificación del smell: Para cada instancia, ofrece una justificación detallada de por qué considera que corresponde a un smell en particular.
*  Severidad: La severidad asociada a cada detección ayuda a priorizar la revisión.

**Debilidades:**

* Limitaciones en el detalle métrico: No muestra los valores numéricos de las métricas que usa para para la detección para cada instancia, haciendo que sea difícil validar puramente en función de las métricas, por ello se requiere el uso de herramientas como  SourceMeter/RefactorIT.
* Las reglas son menos transparentes o configurables: Comparativamente con PMD, la forma que utiliza las reglas para llegar a sus conclusiones son menos transparentes o menos configurables.
* Falsos positivos: Es una herramienta susceptible a mostrar falsos positivos debido a que su configuración no abarca excepciones o situaciones fuera de los parámetros.
* Cobertura: No cubre tantos smells de código de bajo nivel o de buenas prácticas específicas como PMD 
* Limitaciones de Licencia: Como hemos experimentado, las limitaciones de licencia nos pueden impedir acceder a los detalles finos necesarios para documentar todas las instancias detectadas, lo que afecta a su utilidad práctica ya que se deber ir analizando pequeños trozos del código de forma individual, lo que puede ser ineficiente.

### Respecto a la herramienta PMD ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona con la detección de defectos de código?
**Fortalezas:**
* Amplio catálogo de reglas: Tiene una gran colección de reglas configurables para detectar una enorme variedad de problemas.
* Excelente detección de defectos de tamaño, complejidad y estructurales: Muy potente y directo para identificar Long Method, Long Parameter List, High Cyclomatic Complexity, Switch Statements, código no usado y violaciones estructurales como LawOfDemeter.
* Personalización: Los “rule sets” son muy personalizables, permitiendo ajustar umbrales y activar/desactivar reglas específicas. 
* Detección de duplicación: La herramienta complementaria CPD es eficaz para encontrar bloques de código duplicados.
* Integración en un IDE: El plugin de Eclipse proporciona retroalimentación instantánea y navegación fácil a las violaciones en el código fuente.
* Justificación con regla explícita: ofrece información clara sobre qué regla se ha violado , y el valor métrico que causó la violación.
 
**Debilidades:**
* Es menos directa para ciertos design smells complejos: No obstante, puede detectarlos indirectamente a través de métricas o reglas específicas
* No etiqueta tantos design smells de alto nivel por su nombre como InCode.
* Requiere que se configure: con el objetivo de obtener el máximo valor debemos de entender los diferentes “rulesets” y configurar los umbrales según las características del proyecto ya que su configuración por defecto es muy genérica.
* Dependencia de reglas definidas: PMD identifica los defectos que sus reglas preconfiguradas detectan, por lo que un patrón nuevo o no cubierto por sus reglas no será detectado. 
* Necesita interpretación al combinar métricas: Cuando se trata de smells complejos requiere de un análisis mayor para combinar varias métricas y llegar a conclusiones sobre el defecto a diferencia de InCode. 
* Fallo a la hora de mostrar resultados: A diferencia de inCode, PDM requiere una mayor navegación manual para encontrar los defectos detectados, lo que puede resultar menos eficiente. 
 
## Conclusiones generales del grupo

Nuestra experiencia en la detección de defectos de diseño en el proyecto utilizado "BroadleafCommerce" modulo “common”, nos ha permitido extraer varias conclusiones que consideramos clave en relación con los resultados obtenidos en la evaluación, herramientas utilizadas, técnicas empleadas y la subjetividad inherente en todo el proceso.

**1.	Los resultados de la evaluación.**
La evaluación centrada en el módulo common, ha revelado una presencia significativa de defectos, tales como:
* Data Class mediante InCode. 
* God Class y Long Method marcados en PMD.
* Alta complejidad ciclomática CC, que han sido marcados con PMD.
* Problemas de duplicación, violación de Middle Man y Lazy Class identificados manualmente y con PMD.

Estos descubrimientos nos han indicado áreas concretas de deuda técnica en dicho proyecto que se relación con encapsulación, cohesión, complejidad y responsabilidad que podrían tener un impacto importante en la mantenibilidad del proyecto a largo plazo.

**2.	Herramientas utilizadas.**
Durante el proceso, empleamos varias herramientas:
* Incode, ha resultado eficaz en la detección de Data Class, God Class y Feature envy.
* PMD ha proporcionado información clave sobre Long Method, Long Parameteer List, alta complejidad ciclomática (CC), dead code y violaciones estructurales como Middle Man.
* SourceMeter/ RefactorIT herramientas fundamentales para entender muchas detecciones realizadas que hemos usado como base conceptual.

**3/4.	Técnicas de detección e instrumentación utilizada.**
En cuanto a las técnicas de detección, hemos aplicado un enfoque combinado:

* Incode para la detección directa de Smells.
* PMD para análisis estático basado en reglas con el plugin PMD de Eclipse
* SourceMeter para obtener métricas que apoyaron la identificación de defectos complejos.
* Inspección manual para validar resultados, filtrar falsos positivos y evaluar la severidad de los defectos.

A pesar de que las herramientas automatizadas ayudan en el análisis, la revisión manual sigue siendo esencial para una evaluación precisa de la calidad del diseño del software.

Las herramientas automatizadas como InCode y PMD son valiosas para identificar defectos y proporcionar análisis eficientes, pero la revisión manual sigue siendo esencial para garantizar una evaluación precisa de la calidad del diseño del software. Durante la práctica, hemos evidenciado que la subjetividad juega un papel importante en la detección de defectos, ya que las herramientas pueden generar falsos positivos y falsos negativos.

Un claro ejemplo ha sido la clase ContextVariablesNames, que fue marcada como defectuosa por InCode, pero fue descartada tras la revisión manual. Las revisiones manuales no solo ayudaron a filtrar falsos positivos, sino que también fueron fundamentales para evaluar la relevancia y severidad de los defectos en el contexto del proyecto.

En definitiva, las herramientas automatizadas son de una gran ayuda para el análisis de código, pero para obtener una evaluación precisa, es fundamental contar con una revisión manual que valide los resultados obtenidos.
