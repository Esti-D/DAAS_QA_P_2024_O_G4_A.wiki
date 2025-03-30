Analizar los valores de las medidas (umbrales y anómalos)  desglosando por autor/tipo de entidad y por tipo de característica de la entidad de código (tamaño complejidad, herencia...)

## Conclusiones intervalos de medidas y valores anómalos del grupo 1 - P01 - SPRING  PETCLINIC



## Conclusiones intervalos de medidas y valores anómalos del grupo 2 - P02 - URLSHORTHENER



## Conclusiones intervalos de medidas y valores anómalos del grupo 3 - P03 - BROADLEAF



## Conclusiones intervalos de medidas y valores anómalos del grupo 4 - P04 - APLICACION DE ENCUESTAS
* Detección de valores fuera de los umbrales en las siguientes métricas:

clase: CBO, DIT, LCOM5, NLM, NLPM, NM, NOC, NPM, RFC,WNC; método: McCC; package: TLLOC
* Recuento de componentes fuera del rango, dividimos entre el total de componentes para representar el porcentaje:

métrica | CBO | DIT | LCOM5 | NLM | NLPM | NM | NOC | NPM | RFC |  WMC | McCC | TLLOC | 
--------|-----|-----|-------|-----|------|----|-----|-----|-----|------|------|-------|
fuera rango | 64% | 10% | 7%| 38% | 43%  |31% | 5%  | 38% | 43% | 17%  | 6%   | 100%  |

* TLLOC: El 100% de los componentes tienen líneas de código fuera de los umbrales. Lo que puede indicar que todos los componentes son excesivamente grandes.
* CBO: El 64% de los componentes tienen un acoplamiento entre objetos (CBO) fuera del umbral. Esto significa que una gran parte del proyecto tiene clases fuertemente acopladas, lo que puede dificultar la reutilización y el mantenimiento.
* RFC: El 43% de los componentes tienen un RFC fuera de rango, lo que indica que una parte significativa del sistema tiene clases con demasiadas responsabilidades.
* NLPM: Un 43% de los componentes tienen un número elevado de parámetros en sus métodos (NLPM), lo cual podría dificultar la comprensión y reutilización del código.   
* NLM / NPM: Un 38% de los componentes tienen un número excesivo de métodos (NLM) o parámetros (NPM). Esto podría sugerir que las clases están demasiado cargadas de funcionalidad o que los métodos son demasiado complejos.
* NM: El 31% de los componentes tienen un número elevado de métodos (NM), lo que podría indicar que las clases están asumiendo más responsabilidades de las que deberían.

Y sin entrar en más detalles de un  modo general se puede concluir que las clases y componentes del sistema son demasiado complejos y acoplados. Estas áreas deben ser una prioridad en el proceso de refactorización para mejorar la calidad y mantenibilidad del sistema.

[enlace excel](https://universidaddeburgos-my.sharepoint.com/:x:/r/personal/edr1006_alu_ubu_es/Documents/DASS_grupo/Practica_03/AnalisisCsvCompleto_P03.xlsx?d=w4dc476b11131432781979e56e3ffd4cc&csf=1&web=1&e=Bsblfm)

## Conclusión de general convergencia


Analizar los datos en común 