## Conclusiones SonarQube
Tras haber probado el SonarQube para analizar el proyecto Poolobject e inspeccionar otros proyectos que permiten visualizar los análisis realizados, me ha parecido una herramienta muy potente que ofrece diversos indicadores y métricas sobre el código analizado.
Una característica importante que destaco es que permite la instalación en nuestra infraestructura de desarrollo para no depender de conexión a internet para realizar el análisis de código.
Aspectos que destaco del SonarQube:
- Permite definir umbrales, tanto para el nuevo código analizado como para la totalidad del código del proyecto, para determinar si nuestro código debe ser "admitido" antes de poner el proyecto en producción, como son:
> * el porcentaje de cobertura, 
> * el porcentaje de líneas duplicadas,
> * el número correspondiente a las diferentes alertas (bloqueante, crítica, major, minor o info),
> * la deuda técnica (indicando el tiempo máximo aceptable),
> * el rating de mantenibilidad,
> * el rating de fiabilidad,
> * el rating de seguridad,
- Permite modificar o adaptar las diferentes reglas que tiene, pudiendo etiquetarlas (por ejemplo, code smell, unused, error-handling y así hasta 100 posibles etiquetas).
- Revisión de alertas: una vez detectadas las alertas, éstas se pueden aceptar y asignar para solucionaras, se pueden marcar como falso positivo
- Permite definir un perfil de calidad (Quality profile) a través del cual, el usuario puede establecer qué reglas son las que se van a utilizar para analizar el código.
- Ofrece de un primer vistazo la situación global del proyecto en cuanto a los diferentes características analizadas (grado de seguridad, grado de mantenibilidad, grado de fiabilidad, cobertura, duplicidad, etc.).
- Posibilidad de visualizar gráficamente la evolución de las diferentes indicadores como cobertura, duplicidad y número de alertas.

Es por todo ello que la flexibilidad y versatilidad que ofrece SonarQube, gracias a sus múltiples opciones, la convierten en una herramienta muy útil e idónea para una amplia variedad de proyectos y para cualquier tipo de usuario.


## Conclusiones Codebeat



## Conclusiones Codacy



## Conclusiones Code Climate



## Conclusión de general 