## Conclusiones SonarQube
Tras haber probado el SonarQube para analizar el proyecto Poolobject e inspeccionar otros proyectos que permiten visualizar los análisis realizados, la impresión que causa es que estamos ante una herramienta muy potente que ofrece diversos indicadores y métricas sobre el código analizado.
Una característica importante que destaca es que permite la instalación dentro de nuestra propia infraestructura de desarrollo y así no tener que depender de conexión a internet para realizar el análisis de código.
Aspectos que destacan del SonarQube:
- Permite definir umbrales, tanto para el nuevo código analizado como para la totalidad del código del proyecto, para que de este modo determinar si nuestro código debe ser "admitido" antes de poner el proyecto en producción, como son:
> * el porcentaje de cobertura, 
> * el porcentaje de líneas duplicadas,
> * el número correspondiente al grado de las alertas (bloqueante, alta, media, baja o informativa),
> * la deuda técnica (indicando el tiempo máximo aceptable),
> * el rating de mantenibilidad,
> * el rating de fiabilidad,
> * el rating de seguridad,
- Permite modificar o adaptar las diferentes reglas que tiene, pudiendo etiquetarlas (por ejemplo, code smell, unused, error-handling y así hasta 100 posibles etiquetas).
- Revisión de alertas: una vez detectadas las alertas, éstas o bien se pueden aceptar y asignar para solucionaras, o bien se pueden marcar como falso positivo.
- Permite definir un perfil de calidad (Quality profile) a través del cual, el usuario puede establecer qué reglas son las que se van a utilizar para analizar el código.
- Ofrece de un primer vistazo la situación global del proyecto en cuanto a los diferentes características analizadas (grado de seguridad, grado de mantenibilidad, grado de fiabilidad, cobertura, duplicidad, etc.).
- Posibilidad de visualizar gráficamente la evolución de las diferentes indicadores como cobertura, duplicidad y número de alertas.

Es por todo ello que la flexibilidad y versatilidad que ofrece SonarQube, gracias a sus múltiples opciones, la convierten en una herramienta muy útil e idónea para una amplia variedad de proyectos y para cualquier tipo de usuario.

[enlace video SonarQube](https://universidaddeburgos-my.sharepoint.com/:v:/r/personal/edr1006_alu_ubu_es/Documents/DASS_grupo/sonarQube.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=Zz7Qgq)

## Conclusiones Codebeat
Analisis comparativo de Codebeat VS Resto de herramientas ( [tabla de métricas](https://github.com/Esti-D/DAAS_QA_P_2024_O_G4_A/wiki/PG_C02_Evaluaci%C3%B3n_herramientas))

- Con SonarQube sale por **debajo en 9** de las 11 métricas y empata en 2 ("Configuración de reglas" y "Tipo de licencia").
- Con Code climate sale por **debajo en 4** de las 11 métricas, empata en 5 y **supera en 2** ("Lenguajes de programación" e "Integración repositorios").
- Con Codacy sale por **debajo en 4** de las 11 métricas y empata en 6 y **supera en 1** ("indicadores gráficos").

Es significativo que no haya una métrica en particular en la que sea superior **Codebeat** sobre todas las demás herramientas y otro punto a destacar es que **Codebeat** no supera en ninguna métrica a SonarQube.

Tal y como indican en la documentación de propia herramienta en el apartado "[Qué nos diferencia](https://hub.codebeat.co/docs/how-is-codebeat-different)", explican _"Nuestro enfoque es único en el sentido de que no le damos demasiada importancia a las puntuaciones y los gráficos, sino que nos centramos en una búsqueda constante de la excelencia"_. Su enfoque es brindar ayuda a los desarrolladores a mejorar, aportando una excelente revisión automatizada de código (según expresan).  No conciben Codebeat como herramienta única sino complementaria a otras.

[enlace video Codebeat](https://universidaddeburgos-my.sharepoint.com/:v:/r/personal/edr1006_alu_ubu_es/Documents/DASS_grupo/codebeat.webm?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=q799cL)

## Conclusiones Codacy
Codacy es una herramienta de análisis estático de código diseñada para mejorar la calidad del software mediante la detección automatizada de bugs y vulnerabilidades. A continuación, se destacan sus características principales en comparación con herramientas como SonarQube, Code Climate y Codebeat:

* **Lenguajes soportados**: Compatible con 17 lenguajes de programación, superando a Codebeat y Code Climate, pero por debajo de los 36 de SonarQube.
* **Integración con repositorios**: Se conecta con GitHub, GitLab y Bitbucket (3 plataformas), igualando a Codebeat, aunque SonarQube lidera con 5.
* **Despliegue**: Funciona exclusivamente en la nube, a diferencia de SonarQube, que permite instalación local o en la nube.
* **Métricas evaluadas**: Analiza 6 métricas clave, mientras que SonarQube ofrece 15, Code Climate 9 y Codebeat 4.
* **Evaluación de calidad del código**: Evalúa una métrica de calidad (Mantenibilidad), igual que Codebeat y Code Climate, sin embargo, SonarQube ofrece 4 métricas diferenciadas.
* **Personalización**: Permite ajustar reglas de análisis, una funcionalidad compartida con las demás herramientas.
* **Exportación**: No ofrece exportación de resultados a CSV o XML, una funcionalidad disponible en SonarQube.
* **Indicadores gráficos**: Proporciona 3 tipos de visualización, por debajo de Codebeat y Code Climate (4), y muy lejos de SonarQube (8).
* **Análisis de deuda técnica**: Sí incluye esta funcionalidad.
* **Gestión de revisiones**: Soporta revisiones manuales
* **Licencia**: Limitada, al igual que las demás herramientas comparadas.

**Codacy** destaca por su fácil integración con repositorios y su automatización, lo que la hace una opción atractiva para equipos de desarrollo ágil que necesitan mantener estándares de calidad sin configuraciones complicadas. Su interfaz intuitiva y su flujo automatizado la convierten en una alternativa eficiente para proyectos pequeños o medianos con un enfoque en la detección temprana de errores.

Sin embargo, tiene limitaciones importantes. No profundiza en **fiabilidad, eficiencia de rendimiento ni portabilidad**, aspectos cruciales en proyectos con altos requisitos de calidad y optimización del código. Además, **la ausencia de exportación de resultados** dificulta la generación de informes detallados para auditorías o cumplimiento de estándares corporativos.

Comparada con **Code Climate**, Codacy es más sencilla de usar, pero no ofrece la **flexibilidad de plugins personalizados** que permiten ampliar funcionalidades. Frente a **SonarQube**, Codacy queda muy por detrás en **cobertura de seguridad y métricas avanzadas**, lo que la hace menos adecuada para entornos donde la calidad del software es una prioridad estratégica.

Codacy es una buena opción para desarrolladores que buscamos una herramienta liviana y fácil de integrar. No obstante, para proyectos con necesidades de análisis avanzadas, auditoría de código o gestión de deuda técnica detallada, **SonarQube** es una opción claramente superior. Nuestra recomendación es complementar Codacy con otras  herramientas especializadas si se requiere un análisis más profundo del código.

[enlace video Codacy](https://universidaddeburgos-my.sharepoint.com/:v:/r/personal/edr1006_alu_ubu_es/Documents/DASS_grupo/Codacy.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=x2qBua)

## Conclusiones Code Climate

Code Climate es una herramienta bastante flexible, capaz de realizar un análisis de calidad de código para proyectos de diferentes lenguajes de programación. Sin embargo, esta herramienta está diseñada y enfocada entorno al análisis de código destinado al **desarrollo web**, principalmente con Ruby (y su framwork Ruby on Rails), JavaScript (y su entorno NodeJS) y otros lenguajes como PHP, Pyhton o Java.

Una gran parte del potencial de esta herramienta reside en su capacidad para ser **ampliable, mediante el uso de plugins**, los cuales pueden ser de la selección de Code Climate o hechos por terceros. Los plugins ofrecen desde ampliación de los lenguajes de programación que se pueden analizar (el lenguaje [Elixir](https://docs.codeclimate.com/docs/credo) obtiene soporte gracias a un plugin), hasta la adición de otras medidas como las de seguridad ([brakerman](https://docs.codeclimate.com/docs/brakeman) es un plugin de seguridad para aplicaciones con Ruby on Rails) e incluso análisis más ampliados con más métricas para algunos lenguajes (análisis en profundidad de código [Java](https://docs.codeclimate.com/docs/sonar-java) por el plugin SonarJava).

A modo de resumen, algunas de sus principales características son:
- Análisis de mantenibilidad de hasta 14 lenguajes, métrica en la que queda algo por detrás de Codacy y SonarQube
- Se puede utilizar para analizar código de GitHub y Bitbuckets, en lo que es peor que las demás herramientas que ofrecen también integración con Gitlab y otras plataformas.
- Es una herramienta de tipo Cloud, que puede gestionarse mediante su web y su API utilizando comandos.
- Calcula hasta 9 métricas de análisis (algunas solo para los lenguajes soportados por los plugins de dichas métricas)
- No es capaz de exportar los resultados directamente desde su aplicación.
- Tiene soporte para configurar las reglas de análisis, mostrar deuda técnica y gestionar revisiones.

Finalmente, en cuanto a su licencia, podemos utilizar la herramienta de forma **gratuita, aunque limitada**, para uso personal en repositorios de GitHub y en caso de querer comercializar nuestro software necesitaremos adquirir alguna de sus licencias de pago. 

[enlace video Code Climate](https://universidaddeburgos-my.sharepoint.com/:v:/r/personal/edr1006_alu_ubu_es/Documents/DASS_grupo/CodeClimate.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=JToV49)

## Conclusión general 
[enlace video métricas proyecto PoolObject](https://universidaddeburgos-my.sharepoint.com/:v:/r/personal/edr1006_alu_ubu_es/Documents/DASS_grupo/Video_Final_completo_VF.mp4?csf=1&web=1&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJPbmVEcml2ZUZvckJ1c2luZXNzIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXciLCJyZWZlcnJhbFZpZXciOiJNeUZpbGVzTGlua0NvcHkifX0&e=57jamV)

Tras llevar a  cabo una evaluación de las herramientas anteriores en base a métricas de calidad del software tales como **personalización, integración, análisis de deuda técnica y visualización de resultados**, se confirma, por nuestra parte, que cada herramienta responde a necesidades específicas. Sin embargo, **SonarQube** se posiciona como la opción más completa y versátil para la mayoría de los escenarios, especialmente en proyectos con altos requerimientos de calidad y control y en base a los siguientes parámetros:

* **Adecuación funcional**: Evalúa más métricas de calidad (15), incluyendo mantenibilidad, fiabilidad y seguridad, cumpliendo con los estándares ISO.
* **Fiabilidad y seguridad**: Su análisis detallado previene vulnerabilidades y detecta problemas críticos antes de la implementación.
* **Escalabilidad**: Permite instalación en la nube o en servidores locales, algo esencial para entornos empresariales y proyectos de gran envergadura.
* **Visualización avanzada**: Sus 8 indicadores gráficos facilitan el seguimiento de tendencias, permitiendo una gestión efectiva de la calidad del software.
* **Gestión de deuda técnica**: Única herramienta con control detallado sobre la deuda técnica, esencial en mantenibilidad y refactorización de código.

Si bien otras herramientas ofrecen ventajas en automatización y personalización vía plugins, respectivamente, ninguna de ellas iguala la profundidad de **SonarQube** en términos de calidad del software y gestión de métricas avanzadas. 

## Resumen comparativo de las herramientas de análisis de código analizadas según la ISO/IEC 25000

| **Característica ISO/IEC 25000** | **SonarQube** | **Codebeat** | **Codacy** | **Code Climate** |
|-------------------------------|-------------|----------|--------|-------------|
| **Adecuación Funcional**      | ✔✔✔        | ✔        | ✔✔     | ✔✔          |
| **Fiabilidad**                | ✔✔✔        | ✔        | ✔✔     | ✔           |
| **Seguridad**                 | ✔✔✔        | ❌       | ✔      | ✔           |
| **Mantenibilidad**            | ✔✔✔        | ✔        | ✔✔     | ✔           |
| **Portabilidad**              | ✔✔         | ✔✔       | ✔✔✔    | ❌          |
| **Eficiencia de Rendimiento** | ✔✔         | ✔✔       | ✔✔     | ✔✔          |
| **Compatibilidad**            | ✔✔✔        | ✔✔       | ✔✔     | ✔✔          |

✔✔✔ = Muy Alto | ✔✔ = Medio | ✔ = Bajo | ❌ = No Disponible

**Codacy y Code Climate** pueden ser alternativas viables para entornos ágiles con menor necesidad de análisis exhaustivo. Mientras que Codacy es ideal para equipos con flujos de trabajo CI/CD, Code Climate se adapta mejor a proyectos web que requieren personalización.

**Codebeat**, por su parte, la recomendaríamos únicamente como apoyo complementario, ya que no destaca en ningún aspecto crítico.

**SonarQube** sobresale como el estándar de referencia en análisis de calidad del código, alineándose con los principios de ISO/IEC 25000, tal y como se ha reflejado en la tabla comparativa anterior, y es por ella la herramienta seleccionada por nuestra parte para proyectos en los que necesitamos llevar a cabo un análisis profundo, escalable y alineado con los estándares de calidad del software.
