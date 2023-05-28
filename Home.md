# Detalles de la entrega
## Integrantes
> Ricardo Vivas <br>
> Nicolás Rey <br>
> Fabian Orozco <br>

## Semana 8

- [Estrategia de pruebas final](https://uniandes-my.sharepoint.com/:w:/g/personal/n_reyd_uniandes_edu_co/EedlZLQCMJdIrwZBS_WkGsgBIJVGA7Qglupy62yWrwwpEQ?e=fuMTNf)

- [Retrospectiva](Retrospectiva)
- [Pros y contras herramientas](pros-contras)

## Semana 7

### Incidencias reportadas

- [INC Data Pool 01 - Se permiten guardar caracteres especiales en campo language](https://github.com/DevForozco/PruebasE2E/issues/6)
- [INC Data Pool 02 - No se indica al usuario de errores en la url de un item de navegación](https://github.com/DevForozco/PruebasE2E/issues/7)
- [INC Data Pool 03 - No se indica al usuario que el título excede el límite de caracteres](https://github.com/DevForozco/PruebasE2E/issues/8)
- [INC Data Pool 04 - No hay límite de caracteres para el nombre de un item de navegació](https://github.com/DevForozco/PruebasE2E/issues/9)
- [INC Data Pool 05 - Se permiten publicaciones nulas](https://github.com/DevForozco/PruebasE2E/issues/10)
- [INC Data pool 06 - Se permiten páginas nulas nulas](https://github.com/DevForozco/PruebasE2E/issues/11)
- [INC Data Pool 07 - Se permiten datos nulos al editar publicación](https://github.com/DevForozco/PruebasE2E/issues/12)
- [INC Data pool 08 - Se permiten edicion de páginas con información nula](https://github.com/DevForozco/PruebasE2E/issues/13)
- [INC Data pool 09 - No se realiza la publicación de una página agendada](https://github.com/DevForozco/PruebasE2E/issues/14)
- [INC Data pool 10 - Nuevo internal tag no aparece en sección de internal tags](https://github.com/DevForozco/PruebasE2E/issues/15)
### Distribucion de las estrategias

| ID | Estrategia                                     | Herramienta       | Multiplicador                           | Escenario                | Descripcion                                                                 |
| -- | ---------------------------------------------- | ----------------- | --------------------------------------- | ------------------------ | --------------------------------------------------------------------------- |
| 1  | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | change website language  | con un dato correcto                                                        |
| 2  | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | change website language  | sin poner ningun dato sobre el campo                                        |
| 3  | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | change website language  | poner un valor aleatorio de 1000 caracteres                                 |
| 4  | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | change website language  | poner un valor aleatorio con caracteres especiales                          |
| 5  | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | create draft             | Se crea el draft de un post                                                 |
| 6  | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | create draft             | Se crea el draft de un post sin título                                      |
| 7  | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | create draft             | Se intenta crear draft con título de 1000 caracteres                        |
| 8  | (i) pool de datos a-priori                     | Kraken - Mockaroo | Otro                                    | create draft             | Se intenta crear draft con título con caracteres especiales                 |
| 9  | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | create internal tag      | crear un tag tipo internal con datos correctos                              |
| 10 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | create internal tag      | crear un tag tipo internal sin escribir un nombre                           |
| 11 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | create internal tag      | crear un tag tipo internal con una descripcion superior a 500 caracteres    |
| 12 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | create internal tag      | crear un tag tipo internal con un color hexadecimal no valido               |
| 13 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | create page              | Con todos sus datos dentro del limite                                       |
| 14 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | create page              | Campos vacios                                                               |
| 15 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | create page              | Con titulo                                                                  |
| 16 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | create page              | Con descripcion                                                             |
| 17 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | create page              | Con titulo                                                                  |
| 18 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | create page              | Con descripcion                                                             |
| 19 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | create post              | Con todos sus datos dentro del limite                                       |
| 20 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | create post              | Campos vacios                                                               |
| 21 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | create post              | Con titulo                                                                  |
| 22 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | create post              | Con descripcion                                                             |
| 23 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | create post              | Con titulo                                                                  |
| 24 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | create post              | Con descripcion                                                             |
| 25 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | create post              | Fecha de publicacion                                                        |
| 26 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | create tag               | crear un tag con todos los datos correctos                                  |
| 27 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | create tag               | crear un tag sin escribir un nombre                                         |
| 28 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | create tag               | crear un tag con el valor de slug demasiado grande                          |
| 29 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | create tag               | crear un tag con el valor de name mayor a 200 caracteres                    |
| 30 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | delete page              | Crear una página con datos a priori y luego eliminarla                      |
| 31 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | delete page              | Crear una página con descripción a priori y luego eliminarla                |
| 32 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | delete page              | Crear una página con titulo muy largo                                       |
| 33 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Otro                                    | delete page              | Crear una página con título caracteres esp y luego eliminarla               |
| 34 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | delete post              | Crear un post con datos a priori y luego eliminarlo                         |
| 35 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | delete post              | Crear un post con titulo muy largo                                          |
| 36 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | delete post              | Crear un post con descripción a priori y luego eliminarlo                   |
| 37 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Otro                                    | delete post              | Crear un post con título caracteres esp y luego eliminarlo                  |
| 38 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | delete tag               | crear tag con datos ok y luego eliminar                                     |
| 39 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | delete tag               | crear tag con datos numericos y luego eliminar                              |
| 40 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | delete tag               | crear tag con datos de caracteres especiales y luego eliminar               |
| 41 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | delete tag               | crear tag con datos nullos y luego eliminar                                 |
| 42 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | edit staff               | editar un staff con un dato dentro de los limites                           |
| 43 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | edit staff               | editar un staff con un dato demasiado grande                                |
| 44 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | edit staff               | editar un staff dejando el nombre vacío                                     |
| 45 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | edit staff               | editar un staff dejando el email vacio                                      |
| 46 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | edit navigation item     | Editar un item de la navegación                                             |
| 47 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | edit navigation item     | Editar un item de la navegación dejando el titulo vacío                     |
| 48 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | edit navigation item     | Editar un item de la navegación con URL de 1000 caracteres                  |
| 49 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | edit navigation item     | Editar un item de la navegación con URL con caracteres especiales           |
| 50 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | edit page                | Con todos sus datos dentro del limite                                       |
| 51 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | edit page                | Campos vacios                                                               |
| 52 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | edit page                | Con titulo                                                                  |
| 53 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | edit page                | Con descripcion                                                             |
| 54 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | edit page                | Con titulo                                                                  |
| 55 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | edit page                | Con descripcion                                                             |
| 56 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | edit website description | editar  el titulo del site correctamente con un dato aleatorio              |
| 57 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo | Cuando supera los limites               | edit website description | editar la descripcion del sitio web con un dato demasiado largo             |
| 58 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo | Cuando hay datos invalidos              | edit website description | editar la descripcion del sitio web con caracteres especiales               |
| 59 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | edit website description |                                                                             |
| 60 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | edit website tittle      | editar el titulo del sitio web con datos dentro de los parametros correctos |
| 61 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo | Cuando supera los limites               | edit website tittle      | editar el titutlo del sitio web con un valor demasiado largo                |
| 62 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo | Cuando hay datos invalidos              | edit website tittle      |                                                                             |
| 63 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | edit website tittle      | editar el titulo del sitio web con un valor numerico aleatorio              |
| 64 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | edit post                | Con todos sus datos dentro del limite                                       |
| 65 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | edit post                | Campos vacios                                                               |
| 66 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | edit post                | Con titulo                                                                  |
| 67 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | edit post                | Con descripcion                                                             |
| 68 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | edit post                | Con titulo                                                                  |
| 69 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | edit post                | Con descripcion                                                             |
| 70 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | schedule post            | Con todos sus datos dentro del limite                                       |
| 71 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo | Cuando supera los limites               | schedule post            | Campos vacios                                                               |
| 72 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo | Cuando hay datos invalidos              | schedule post            | Con titulo                                                                  |
| 73 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo | Cuando hay datos invalidos              | schedule post            | Con descripcion agregar solo datos numericos                                |
| 74 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo |                                         | schedule post            | Con titulo                                                                  |
| 75 | (ii) pool de datos (pseudo) aleatorio dinámico | Kraken - Mockaroo |                                         | schedule post            | Con descripcion                                                             |
| 76 | (iii) escenario aleatorio                      | Kraken - Mockaroo | Cuando hay datos invalidos              | Login                    | Se intenta hacer login con datos aleatorios                                 |
| 77 | (iii) escenario aleatorio                      | Kraken - Mockaroo | Otro                                    | Create post              | Crear post con datos aleatorios                                             |
| 78 | (iii) escenario aleatorio                      | Kraken - Mockaroo | Otro                                    | Create page              | Crear page con datos aleatorios                                             |
| 79 | (iii) escenario aleatorio                      | Kraken - Mockaroo | Otro                                    | edit navigation item     | Usar datos aleatorios para la navegación                                    |
| 80 | (iii) escenario aleatorio                      | Kraken - Mockaroo | Otro                                    | edit navigation item URL | Usar datos aleatorios para la URL de un item de navegación                  |
| 81 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | list post                | Crear un postcon datos a priori y listarlo                                  |
| 82 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | list post                | Crear un post sin título, datos a priori y listarlo                         |
| 83 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | list post                | Crear un post con título muy largo, datos a priori y no listarlo            |
| 84 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | list post                | Crear un post con título caracteres esp y listarlo                          |
| 85 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Pasa el escenario satisfactoriamente    | list pages               | Crear una página con datos a priori y listarla                              |
| 86 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando los campos obligatorios no estan | list pages               | Crear una página sin título, datos a priori y listarla                      |
| 87 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando supera los limites               | list pages               | Crear una página con título muy largo, datos a priori y no listarla         |
| 88 | (i) pool de datos a-priori                     | Kraken - Mockaroo | Cuando hay datos invalidos              | list pages               | Crear una página con título caracteres esp y listarla                       |
| 89 | (iii) escenario aleatorio                      | Kraken - Mockaroo | Otro                                    | edit staff               | Editar el nombre de un staff de forma aleatoria y dinámica                  |
| 90 | (iii) escenario aleatorio                      | Kraken - Mockaroo | Otro                                    | edit staff               | Editar la bio del staff con una longitud                  |

### Descripción de las estrategias usadas:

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