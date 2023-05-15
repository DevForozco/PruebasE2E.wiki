# Detalles de la entrega
## Integrantes
> Ricardo Vivas <br>
> Nicolás Rey <br>
> Fabian Orozco <br>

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