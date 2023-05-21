# Detalles de la entrega
## Integrantes
> Ricardo Vivas <br>
> Nicolás Rey <br>
> Fabian Orozco <br>

## Semana 7
Descripción de las estrategias usadas:

Se editaron los tests que se tenían con Kraken para que en vez de escribir los datos de entrada directamente en los tests, estos fueran inyectados de una manera más automatizada e incluso aleatoria. Para esto, se emplearon tres estragegias de entrada de datos para realizar 90 tests:
* Estrategia 'A priori': En el respositorio se incluyó un archivo con extensión `.json` que sirve como banco de datos y que contiene varios objetos, cada uno con, entre otros, nombre, correo, número, ubicación, lenguaje, etc. 
Con este banco de datos, en el archivo de `step.js`, se modificaron algunos "When" para que los datos de entrada que se usaran fueran traídos directamente del banco de datos estático, por lo que es igualmente predecible qué datos se pondrían en cada ejecución de los tests.
* Estrategia 'pseudo alteatoria - dinámica': Para esta estrategia se creó una función que inyecta los datos de entrada en los tests, también trayendo los datos del banco de datos, pero en este caso de manera aleatoria, por lo que no se podría predecir con certeza el dato que se inyectaría en cada ejecución de un test, sino que eso se degine únicamente en el momento en que es llamada la función durante la ejecución del test. Esto da pie para probar escenarios con más dinamismo y mayor aletoriedad de datos.
* Estrategia de 'escenario aleatorio':En esta estrategia se tomó el dinamismo y aletoriedad de la función explicada en el punto anterior, pero en este caso par inyectar datos de cualquier tipo en cualquier campo, por lo que no se tiene un oráculo o aserción como tal, sino que se los resultados son completamente aleatorios y dependen del dato de entrada que ocurra en el momento de ejecutar los tests. Esta estrategia sirve para probar posibles escenarios de datos inválidos, de los que no se tiene conocimiento o no se espera una respuesta concreta.

En conclusión, usando alguna o todas las estretagias mencionadas, se puede automatizar aún más los tests y tener más o menos control sobre los datos de entrada para así probar escenarios predecibles e impredecibles que pueden suceder teniendo en cuenta que un usuario final de la aplicación podría llegar a ingresar datos inválidos o inesperados en ciertos campos, por lo que estos tests pueden ayudar a encontrar esos escenarios y mejorar la cobertura y manejo de errores en general.
___
## Semana 6

### Video conclusiones semana 6
- [Video](https://vimeo.com/826769100?share=copy)

### Incidencias reportadas

- [VRT01 - Pantalla del change language difiere en las versiones v3.x y v5.x de ghost](https://github.com/DevForozco/PruebasE2E/issues/1)
- [VRT02 - Pantalla de crear post difiere en las versiones v3.x y v5.x de ghost](https://github.com/DevForozco/PruebasE2E/issues/2)
- [VRT03 - La pantalla de crear tag difiere en las versiones v3.x y v5.x de ghost](https://github.com/DevForozco/PruebasE2E/issues/3)
- [VRT04 - Direfencias en la pantalla de listar posts entre las versiones v3.x y v5.x de Ghost](https://github.com/DevForozco/PruebasE2E/issues/5)
- [VRT05 - La pantalla de listar tag difiere en las versiones v3.x y v5.x de ghost](https://github.com/DevForozco/PruebasE2E/issues/4)

### Pros y contras de BackstopJS
|  Pros | Contras |
|--------------------------------------------------|--------------------------------------------------------------------------|
| * Se puede integrar con herramientas de automatización de pruebas | * Configuración inicial de más bajo nivel (más compleja)   |
| * Detecta errores de superposición de elementos | * Costosa en cuanto a tiempo, sobretodo si se hace en más de un navegador / plataforma  |
| * Permite configurar muchos aspectos de las pruebas de regresión visual | * Dependencia de librerías de terceros para lost test automatizados  |     
| * Contempla tanto escenarios como generación de reporte, lo cual la hace mas integral  |     * Solo permite automatizar Chrome como navegador        |
| | * Unicamente está integrada con Puppeteer, lo cual restringe el uso de otras herramientas automatizadoras |

### Pros y contras de ResembleJS
|  Pros | Contras |
|--------------------------------------------------|--------------------------------------------------------------------------|
| * Permite conocer la diferencia entre dos imágenes mediante un script | * No ofrece herramientas para generar reportes o automatizacion de pruebas | 
| * Permite evaluar la diferencia de imágenes a medida que se toman pantallazos en los tests | * Alto consumo de recursos computacionales  |
| * Documentación clara y concisa, que facilita la implementación y uso | * Fuerte dependencia de otras librerías  | 
| * Brinda versatilidad para incorporar en cualquier herramienta de automatización |    |
| * Permite customizar los reportes acorde a las necesidades de la empresa con mayor facilidad |     | 

___
## Semana 5

### Pros y contras de Kraken
|  Pros | Contras |
|--------------------------------------------------|--------------------------------------------------------------------------|
| * Utiliza un lenguaje similar a lenguaje natural | * Requiere de Android Studio así se quiere usar solo para tests en web   |  
| * Es posible ver en tiempo real cada paso de la ejecución de cada test | * Las dependencias de la libreria suelen causar errores y conflictos   |
| * Crea una carpeta con los resultados cada vez que se corre un test | * No es fácil encontrar documentación / información en la web   |  

### Pros y contras de Playwright
|  Pros | Contras |
|---------------------------------------|--------------------------------------------------------------------------------------|
| * Soportado y mantenido por Microsoft | * Genera pantallazos, pero no se puede ver en tiempo real la ejecución de los tests  | 
| * Fácil de instalar y empezar a usar | * Toca poner tiempos de espera manuales lo que puede llevar a "flaky tests"  | 
| * Buena documentación oficial |    | 