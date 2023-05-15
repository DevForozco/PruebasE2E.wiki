# Detalles de la entrega
## Integrantes
> Ricardo Vivas <br>
> Anderson Aguiar <br>
> Nicolás Rey <br>
> Fabián Orozco

### Pros y contras de BackstopJS
|  Pros | Contras |
|--------------------------------------------------|--------------------------------------------------------------------------|
| * Se puede integrar con herramientas de automatización de pruebas | * Configuración inicial de más bajo nivel (más compleja)   |
| * Detecta errores de superposición de elementos | * Costosa en cuanto a tiempo, sobretodo si se hace en más de un navegador / plataforma  |
| * Permite configurar muchos aspectos de las pruebas de regresión visual | * Dependencia de librerías de terceros para lost test automatizados  |     

### Pros y contras de ResembleJS
|  Pros | Contras |
|--------------------------------------------------|--------------------------------------------------------------------------|
| * Permite conocer la diferencia entre dos imágenes mediante un script | * Solo permite automatizar Chrome como navegador  | 
| * Permite evaluar la diferencia de imágenes a medida que se toman pantallazos en los tests | * Alto consumo de recursos computacionales  |
| * Documentación clara y concisa, que facilita la implementación y uso | * Fuerte dependencia de otras librerías  | 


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