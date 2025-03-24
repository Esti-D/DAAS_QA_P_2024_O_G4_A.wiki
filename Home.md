Welcome to the DAAS_QA_P_2024_O_G4_A wiki!

Participantes:

- Luis Ignacio de Luna
- Ahmad Mareie Pascual
- Adrian Zamora
- Estíbalitz Díez

PG03 **Proceso de medición. Métricas de código orientadas a objetos e intervalos de validación:**
- Crear un perfil de métricas
- Realizar la medición de sus entidades de código y exportar los datos en formato csv 
- Obtener intervalos recomendados:

1. Calcular Q1 (percentil 25 ó cuartil primero) y Q3 (percentil 75 o cuartil tercero) para cada métrica y para cada proyecto. 
2. Generar una tabla de análisis estadístico que relacione Q1 y Q3 de todos los proyectos.
3. Obtener el intervalo recomendado calculando la media ponderada respecto del valor NCLOC Ponderando por tamaño de proyecto (NCLOC) hará que los 
  proyecto más grandes influyan más en el calculo de los valores umbrales (Q1 y Q3) de las medidas.
4. Añadir una fila a la tabla con los valores recomendados por la herramienta de medición y comparar con los resultados obtenidos.

[análisis_completo](https://universidaddeburgos-my.sharepoint.com/:x:/r/personal/edr1006_alu_ubu_es/Documents/DASS_grupo/Practica_03/AnalisisCsvCompleto_P03.xlsx?d=w4dc476b11131432781979e56e3ffd4cc&csf=1&web=1&e=Ujy5CM)

PG02 **Evaluación de un conjunto de herramientas software** (*) para analizar la calidad de código fuente respecto a las siguientes características:

* Lenguaje de programación sobre los que trabajan
* Integración con repositorios de gestión de proyectos (Github, Bitbucket, GitLab)
* Herramienta independiente o sólo accesible desde servicio on cloud
* Número de métricas de código que calcula (Lines of Code, Bugs Vulnerabilities, Code Smell, Coverage, Duplications
* Número de características (Reliability, Security, Maintainability...)
* Configuración de reglas/issue/heurísticas de calidad
* Exportación de resultados (cvs/html/xml)
* Número de indicadores gráficos con los que trabaja
* Analiza la deuda técnica (sí|no)
* Gestiona las revisiones manuales y falsos positivos detectados por la aplicación (sí|no)
* Tipo de licencia tiene la aplicación

(*) las herramientas analizadas son:
* Codacy https://app.codacy.com/
* Codebeat https://codebeat.co/
* Code Climate https://codeclimate.com/
* Sonar Qube https://www.sonarqube.org/

**Análisis de la calidad del código **
* Partiendo de la herramienta seleccionada se llevará a cabo un análisis del código del repositorio https://github.com/Esti-D/DASS_GRUPO_LAAE 
