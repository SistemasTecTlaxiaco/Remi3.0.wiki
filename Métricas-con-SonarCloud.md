Para comprobar que el código del contrato cumpla con los estandares de calidad deseados, nosotros como equipo de desarrollo utilizamos SonarCloud, que es un servicio de análisis estático de código basado en la nube, uno de los servicios on-premise más conocidos y utilizados para realizar SAST, diseñado para detectar problemas de calidad de código en 25 lenguajes de programación diferentes.

Lo primero que se debe hacer es asociar el repositorio a analizar con el servicio y posteriormente realizar un commit al código para que comience a analizar.
![SonarCloud](https://github.com/SistemasTecTlaxiaco/Remi3.0/blob/main/img/SonarCloud%201.png)
_Ilustración 21. Commit realizado._
‎ 
‎ 

SonarCloud comenzará a analizar el código fuente en el repositorio asociado y se indicara esto por medio de una leyenda en la parte superior de la Web
![SonarCloud2](https://github.com/SistemasTecTlaxiaco/Remi3.0/blob/main/img/SonarCloud%202.png)
_Ilustración 22. Análisis en marcha._

Al termino del análisis se mostrara un pequeño cuadro de texto en donde se indicará si existen errores o sugerencias al código examinado.‎  
![SonarCloud](https://github.com/SistemasTecTlaxiaco/Remi3.0/blob/main/img/SonarCloud%203.png)‎
 
_Ilustración 23. Resultado del análisis._


Al dar clic sobre este resumen se detallará este analisis brindando información mas precisa acerca de la calidad del codigo analizado asi como las posibles sugerencias que existen en caso de que existieran errores.
![SonarCloud](https://github.com/SistemasTecTlaxiaco/Remi3.0/blob/main/img/SonarCloud%204.png)
_Ilustración 24. Información detallada._
 
