## Conclusiones SonarQube
Tras haber probado el SonarQube para analizar el proyecto Poolobject e inspeccionar otros proyectos que permiten visualizar los análisis realizados, la impresión que causa es que estamos ante una herramienta muy potente que ofrece diversos indicadores y métricas sobre el código analizado.
Una característica importante que destaca es que permite la instalación dentro de nuestra propia infraestructura de desarrollo y así no tener que depender de conexión a internet para realizar el análisis de código.
Aspectos que destacan del SonarQube:
- Permite definir umbrales, tanto para el nuevo código analizado como para la totalidad del código del proyecto, para que de este modo determinar si nuestro código debe ser "admitido" antes de poner el proyecto en producción, como son:
> * el porcentaje de cobertura, 
> * el porcentaje de líneas duplicadas,
> * el número correspondiente a las diferentes alertas (bloqueante, crítica, major, minor o info),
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


## Conclusiones Codebeat
Analisis comparativo de Codebeat VS Resto de herramientas ( [tabla de métricas](https://github.com/Esti-D/DAAS_QA_P_2024_O_G4_A/wiki/PG_C02_Evaluaci%C3%B3n_herramientas))

- Con SonarQube sale por **debajo en 9** de las 11 métricas y empata en 2 ("Configuración de reglas" y "Tipo de licencia").
- Con Code climate sale por **debajo en 4** de las 11 métricas, empata en 5 y **supera en 2** ("Lenguajes de programación" e "Integración repositorios").
- Con Codacy sale por **debajo en 4** de las 11 métricas y empata en 6 y **supera en 1** ("indicadores gráficos").

Es significativo que no haya una métrica en particular en la que sea superior **Codebeat** sobre todas las demás herramientas y otro punto a destacar es que **Codebeat** no supera en ninguna métrica a SonarQube.

Tal y como indican en la documentación de propia herramienta en el apartado "[Qué nos diferencia](https://hub.codebeat.co/docs/how-is-codebeat-different)", explican _"Nuestro enfoque es único en el sentido de que no le damos demasiada importancia a las puntuaciones y los gráficos, sino que nos centramos en una búsqueda constante de la excelencia"_. Su enfoque es brindar ayuda a los desarrolladores a mejorar, aportando una excelente revisión automatizada de código (según expresan).  No conciben Codebeat como herramienta única sino complementaria a otras.


## Conclusiones Codacy

Codacy es una herramienta de análisis estático de código que permite mejorar la calidad del software mediante la detección automatizada de bugs y vulnerabilidades y contempla las siguientes características que permiten su comparación con otras herramientas:

* Lenguajes de Programación Soportados: Codacy admite 17 lenguajes, lo que lo coloca por encima de Codebeat y Code Climate, pero significativamente por debajo de SonarQube (36).
* Integración con Repositorios: Compatible con GitHub, GitLab y Bitbucket (3 plataformas), en línea con Codebeat pero por debajo de SonarQube (5).
* Tipo de Herramienta: Codacy es una herramienta basada en Cloud, a diferencia de SonarQube, que permite instalación tanto en la nube como en infraestructura local.
* Número de Métricas Calculadas: Codacy evalúa 6 métricas, por debajo de SonarQube (15), Code Climate (9) y Codebeat (4).
* Evaluación de Calidad: Se encuentra en el mismo nivel que Codebeat y Code Climate con 1 métrica, mientras que SonarQube es superior con 4 métricas.
* Configuración de Reglas: Codacy permite personalizar reglas de análisis, al igual que las otras herramientas.
* Exportación de Resultados: No permite exportar resultados en formatos como CSV o XML, a diferencia de SonarQube que sí lo hace.
* Indicadores Gráficos: Codacy ofrece 3 indicadores gráficos, lo que lo coloca por debajo de Codebeat y Code Climate (4), y muy lejos de SonarQube (8).
* Análisis de Deuda Técnica: Sí disponible en Codacy, al igual que Code Climate y SonarQube, mientras que Codebeat no lo soporta.
* Gestión de Revisiones: Codacy permite gestionar revisiones manuales, una funcionalidad que no está disponible en Codebeat.
* Tipo de Licencia: Limitada, similar a Codebeat, Code Climate y SonarQube.

Su integración con múltiples repositorios y su capacidad para ofrecer revisiones automáticas lo convierten en una solución eficiente para equipos de desarrollo que buscan mantener estándares de calidad de código sin necesidad de configuraciones complejas.

La herramienta presenta limitaciones en la evaluación de fiabilidad, eficiencia de rendimiento, compatibilidad, usabilidad y portabilidad, ya que no proporciona análisis detallados sobre estos aspectos, es una solución más orientada a una integración sencilla y rápida dentro del flujo de trabajo del desarrollo.

En comparación con Code Climate, ofrece una interfaz más intuitiva y un enfoque más automatizado para la detección de problemas de calidad, aunque Code Climate permite una mayor expansión mediante plugins personalizados. En términos de métricas y cobertura de seguridad, Codacy se encuentra por detrás de herramientas como SonarQube, que proporcionan análisis más exhaustivos.

Codacy, sería una herramienta recomendable para aquellos proyectos que buscan una solución ligera y de fácil integración, pero en proyectos que requieran un análisis más profundo de métricas avanzadas de calidad, es recomendable complementarlo con herramientas más especializadas del tipo de SonarQube.

## Conclusiones Code Climate
Code Climate es una herramienta bastante flexible, capaz de realizar un análisis de calidad de código para proyectos de diferentes lenguajes de programación. Sin embargo, esta herramienta está diseñada y enfocada entorno al análisis de código destinado al **desarrollo web**, principalmente con Ruby (y su framwork Ruby on Rails), JavaScript (y su entorno NodeJS) y otros lenguajes como PHP, Pyhton o Java.

Una gran parte del potencial de esta herramienta reside en su capacidad para ser **ampliable, mediante el uso de plugins**, los cuales pueden ser de la selección de Code Climate o hechos por terceros. Los plugins ofrecen desde ampliación de los lenguajes de programación que se pueden analizar (el lenguaje [Elixir](https://docs.codeclimate.com/docs/credo) obtiene soporte gracias a un plugin), hasta la adición de otras medidas como las de seguridad ([brakerman](https://docs.codeclimate.com/docs/brakeman) es un plugin de seguridad para aplicaciones con Ruby on Rails) e incluso análisis más ampliados con más métricas para algunos lenguajes (análisis en profundidad de código [Java](https://docs.codeclimate.com/docs/sonar-java) por el plugin SonarJava).

A modo de resumen, algunas de sus principales características son:
- Análisis de mantenibilidad de hasta 14 lenguajes, métrica en la que queda algo por detras de Codacy y SonarQube
- Se puede utilizar para analizar código de GitHub y Bitbuckets, en lo que es peor que las demás herramientas que ofrecen también integración con Gitlab y otras plataformas.
- Es una herramienta de tipo Cloud, que puede gestionarse mediante su web y su API utilizando comandos.
- Calcula hasta 9 métricas de análisis (algunas solo para los lenguajes soportados por los plugins de dichas métricas)
- No es capaz de exportar los resultados directamente desde su aplicación.
- Tiene soporte para configurar las reglas de análisis, mostrar deuda técnica y gestionar revisiones.


Finalmente, en cuanto a su licencia, podemos utilizar la herramienta de forma **gratuita, aunque limitada**, para uso personal en repositorios de GitHub y en caso de querer comercialiar nuestro software necesitaremos adquirir alguna de sus licencias de pago. 

## Conclusión de general 