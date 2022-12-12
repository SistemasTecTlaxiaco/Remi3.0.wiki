Para la codificación de Contrato se utilizó el lenguaje: AssemblyScript, la cual es un lenguaje de programación (a modo de “script”) que puede verse como un superconjunto de Javascript o una variante de Typescript, con tipos de datos estrictos y es útil para generar WebAssembly (wasm).
WebAssembly es un nuevo tipo de código que puede ser ejecutado en navegadores modernos, y provee nuevas funcionalidades y mejoras en rendimiento. No está pensado para ser ser escrito a mano, si no que está diseñado par ser un objeto final de compilación para lenguajes de bajo nivel como C, C++, Rust, etc.
Esto tiene enormes implicaciones para la plataforma web -- presenta un medio para ejecutar código escrito en múltiples lenguajes en la web, haciendo que una aplicación web, se ejecute casi a la misma velocidad de código nativo, algo que previamente se podía hacer. 
Lo que es más, no es necesario conocer como se crea código WebAssembly para usar sus ventajas. Los módulos de WebAssembly pueden importase en una aplicación web (o Node.js), exponiendo funciones de WebAssembly para ser usadas mediante Javascript. Los entornos de Javascript pueden usar WebAssembly para obtener grandes mejoras de rendimiento y nuevas funcionalidades y ser fácilmente disponibles por los desarrolladores Web.  

![Ilustración 38. Código del Index (parte1)](https://github.com/SistemasTecTlaxiaco/Remi3.0/blob/main/img/INDEX1.png)

_Ilustración 39. Código del Index (parte1)_

![Ilustración 40. Código del Index (parte2)](https://github.com/SistemasTecTlaxiaco/Remi3.0/blob/main/img/INDEX2.png)

_Ilustración 41. Código del Index (parte2)_

![Ilustración 42. Código de la clase Reseña](https://github.com/SistemasTecTlaxiaco/Remi3.0/blob/main/img/CLASERESE%C3%91A.png)

_Ilustración 43. Código de la clase Reseña_

![Ilustración 44. Código de la clase Usuario](https://github.com/SistemasTecTlaxiaco/Remi3.0/blob/main/img/CLASEUSUARIO.png)

_Ilustración 45. Código de la clase Usuario_

![Ilustración 46. Código de la clase Prestador](https://github.com/SistemasTecTlaxiaco/Remi3.0/blob/main/img/CLASEPRESTADOR.png)

_Ilustración 47. Código de la clase Prestador_

![Ilustración 48. Última parte del código:Models](https://github.com/SistemasTecTlaxiaco/Remi3.0/blob/main/img/MODEL3.png)

_Ilustración 49. Última parte del código:Models_

