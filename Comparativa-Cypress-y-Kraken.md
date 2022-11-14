# Comparativa Cypress y Kraken

## Cypress

### Pros
 - Javascript friendly: ya que se ejecuta 100% en javascript con NodeJS es facil de entender cuando se tiene dominio del lenguaje
 - Comunidad y Soporte: altamente soportado por la comunidad con un amplio ecosistema de [plugins](https://docs.cypress.io/plugins/directory), [npmtrends](https://npmtrends.com/cypress-vs-kraken-node)
 - Interfaz gráfica: Cypress ofrece adicionalmente una interfaz gráfica para interactuar con las test suites programadas, permitiendo ver la ejeución de las pruebas paso a paso, devolverse a un paso especifico y ver lo que sucede en el sistema (snapshots) y revisar los ouputs de cada paso.
- CLI: Adicional a la interfaz se puede ejecutar todo desde linea de comandos, incluso en modo headless con lo cual se reduce el costo computacional de ejecutar una suite.
- Selectores: la interacción con el DOM se hace mediante query selectors faciles de entender ya que se inspiran en JQuery
- Timeouts: Cada instrucción de cypress espera automáticamente a que un elemento esté en pantalla por lo cual no es necesario agregar lógica compleja de renderizado, adicionalmente se le puede indicar que espere por tiempos determinados

### Contras
 - la utilización de selectores para identificar elementos puede ocasionar que las suites sean flaky, ya que existen herramientas y frameworks que no sólo generan identificadores aleatorios sino también clases. Para el caso de ghost no existe este problema con algunos de los selectores utilizados
 - Sólo soporta JS ( o TS), no hay soporte de otras sintaxis como Gherkin
 - Soporte limitado en Iframes, existe un plugin para dar un soporte parcial pero aún existe problemas para interactuar con los mismos
 - Sólo se puede emular una vista a la vez, por lo cual simular interacciones multiusuarios se hace más complejo


## Kraken

### Pros
- Javascript friendly: ya que se ejecuta 100% en javascript con NodeJS es facil de entender cuando se tiene dominio del lenguaje.
- Soporta Gherkin con lo cual es facilmente migrable (parcialmente) a otras herramientas como Cucumber.
- Selectores: la interacción con el DOM se hace mediante query selectors faciles de entender ya que se inspiran en JQuery
- Page objects: Mediante el uso de page-objects se puede separar y organizar los métodos usados en los steps.
### Contras
- Alta dependencia de paquetes: es necesario adicional a la NodeJS (para su versión `kraken-node`) tener instalados Java, y Appium, adicional a las configuraciones a ADB (Android Debug Bridge) para las pruebas E2E en android ( A pesar de que para este caso no se utilizan ).
- Poca Documentación: No existe claridad en las versiones que Java y Appium deben ser instaladas. Además apesar de seguir las instrucciones, existen problemas para ejecutarlo en versiones resientes de macOS (Monterrey). Por otro lado las caracteristicas de la herramienta tampoco tienen explicaciones profundas para entender facilmente su uso.
- Carece de una función similar a las "Suite" de tests (ejecución de un conjunto de tests) ya que aunque se ejecutan todos los features, el output y los resultados se presentan por cada ejecución de los feature, no una ejecución general tipo: 19 Features ejecutados, 17 Success, 2 Failures.
 

