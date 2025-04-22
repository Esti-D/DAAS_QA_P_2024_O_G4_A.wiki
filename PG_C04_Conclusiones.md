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
<li> Requieren umbrales y combinaciones: Las métricas son indicativas cuando superan ciertos umbrales o se combinan de maneras específicas (WMC alto y LCOM bajo para God Class). A la hora de definir estos umbrales se requiere tener el conocimiento adecuado  y comprender su contexto.</li>
<li> No Capturan la semántica o la intención: Las métricas no entienden qué hace el código o por qué se escribió así por lo que pueden producir falsos positivos</li>
<li> Existen smells subjetivos o contextuales: Muchos defectos dependen del contexto, la intención, o son inherentemente difíciles de cuantificar con métricas simples por lo que requieren de la investigación manual.</li>
</ul>
</p>

<p>Ejemplos:</p>
<p>
<ul>
<li>
Speculative Generality: Este defecto se refiere a código (métodos, clases, etc.) añadido "por si acaso" se necesita en el futuro. Requirió revisión manual para identificarlo de manera fiable en la práctica
</li>
<li>
Incomplete Library Class: Este defecto surge de la falta de funcionalidad en una biblioteca externa. No hay una métrica sobre el código que directamente y por sí sola nos diga que la biblioteca en cuestión está incompleta. Se detecta infiriéndolo a partir de como duplicación o Feature Envy, que sí tienen métricas, pero la métrica solo señalo el síntoma, no la causa raíz externa por lo que requirió análisis manual y de contexto.
</li>
<li>Commentarios: Detectar excesivos comentarios es algo puramente cualitativo que ninguna métrica puede medir. Se detecta por inspección manual.</li>
<h2>• Respecto a la herramienta InCode ¿qué fortalezas y debilidades idénticas en su funcionalidad
relaciona con la detección de defectos de código?</h2>
<h3>Fortalezas:</h3>
<ul>
<li>Detección de design dmells complejos: Su mayor fortaleza es identificar y etiquetar directamente design smells de alto nivel como Data Class, God Class, Schizophrenic class, Feature Envy, Data Clumps y distintos tipos de Duplicación (Internal, External, Sibling).</li>
<li>Visión agregada: Proporciona una visión general numérica excelente (Overview Pyramid), útil para entender la prevalencia global de diferentes tipos de problemas en un sistema grande.</li>
<li>Justificación del smell: Para cada instancia, dauna explicación de por qué considera que es ese smell, refiriéndose a patrones estructurales.</li>
<li>Severidad: La severidad asociada a cada detección ayuda a priorizar la revisión </li>
</ul>
<h3>Debilidades:</h3>
<ul>
<li>Limitaciones en el detalle métrico: No suele mostrar los valores numéricos de las métricas que usó para la detección para cada instancia, haciendo difícil validarla puramente por métricas, para ello sería necesario usar SourceMeter/RefactorIT.</li>
<li> Las reglas son  menos transparentes o configurables: Comparandola con PMD, la forma que utiliza para llegar a sus conclusiones son menos transparentes o menos configurables.</li>
<li>Falsos positivos: Es una herramienta susceptible a mostrar falsos positivos debido a que no llega a comprender completamente el contexto o la intención arquitectónica.</li>
<li>Cobertura: No cubre tantos smells de código de bajo nivel o de buenas prácticas específicas como PMD </li>
<li>Limitaciones de Licencia: Como hemos experimentado, las limitaciones de licencia nos pueden impedir acceder a los detalles finos necesarios para documentar todas las instancias detectadas, lo que afecta a su utilidad práctica ya que hay que ir analizando pequeños trozos del código que vamos a analizar</li>
</ul>
<p>
<h2>• Respecto a la herramienta PMD ¿qué fortalezas y debilidades idénticas en su funcionalidad relaciona
con la detección de defectos de código?</h2>

<h3>Fortalezas:</h3>
<ul>
<li>Amplio catálogo de reglas: Tiene una gran colección de reglas configurables para detectar una enorme variedad de problemas/li>.
<li>Una herramienta excelente para defectos de tamaño, complejidad y estructurales: Muy potente y directo para identificar Long Method, Long Parameter List, High Cyclomatic Complexity, Switch Statements, código no usado y violaciones estructurales como LawOfDemeter </li>
<li>Personalización: Los rulesets son muy personalizables, permitiendo ajustar umbrales y activar/desactivar reglas específicas </li>
<li>Detección de duplicación: L herramienta complementaria CPD es eficaz para encontrar bloques de código duplicados </li>
<li>Integración en un IDE: El plugin de Eclipse proporciona retroalimentación instantánea y navegación fácil a las violaciones en el código fuente</li>
<li>Justificación con regla explícita: Suele indicar qué regla se violó , y el valor métrico que causó la violación </li>

<h3>Debilidades:
<li>Es menos directa para ciertos design smells complejos: No obstante, puede detectarlos indirectamente a través de métricas o reglas específicas</li>
<li>No etiqueta tantos design smells de alto nivel por su nombre como InCode.</li>
<li>Requiere que se configure: con el objetivo de obtener el máximo valor debemos de entender los diferentes rulesets y configurar los umbrales según el proyecto dado que su configuración por defecto es muy genérica</li>
<li>Dependencia de reglas definidas: Al final dado que las tiene preconfiguradas, solo detecta lo que sus reglas le dicen que busque, por lo un patrón de smell nuevo o no cubierto por sus reglas no será detectado.</li>
<li>Necesita ser interpratada cuando hay combinacioness: Si que es verdad que proporciona métricas individuales pero requiere más análisis manual para combinar varias métricas y detectar smells complejos  a diferencia de InCode </li>
<li>Fallo a la hora de mostrar resultados: No hemos conseguido que nos muestre los resultados a la primera como InCode sino que ha requerido de una navegación manual para encontrar los defectos</li> 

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