# Decide-Single-Maroma

* Grupo 2
* Curso escolar: 2022/2023
* Asignatura: Evolución y gestión de la configuración

### Miembros del grupo

Miembro del equipo  | Implicación |
------------- | ------------- |
[Alcón Granado, Álvaro] |  |
[Muñiz Valverde, Isaac] |  |
[Quindós De la Rivas, Pablo] |  |
[Vicente Vázquez, Eugenio] |  |
[Viera Vázquez, Jesús] |   |

### Enlaces de interés

* [Repositorio]
* [Diario del equipo]

[Repositorio]:https://github.com/eugvicvaz/decide
[Diario del equipo]:https://github.com/eugvicvaz/decide/wiki/diario-del-grupo


[Viera Vázquez, Jesús]:https://github.com/jesvievaz
[Vicente Vázquez, Eugenio]:https://github.com/eugvicvaz
[Quindós De la Rivas, Pablo]:https://github.com/pabquide
[Muñiz Valverde, Isaac]:https://github.com/isamunval
[Alcón Granado, Álvaro]:https://github.com/AlvaroAg1995

# Gestión de Código Fuente

Dentro de la gestión del código fuente, describimos la estrategia de ramas y la política de commits.

### Estrategia de ramas

La estrategia de ramas que vamos a usar se basará en GitFlow, la cual indicará cómo se crearán , usarán y llamarán las propias ramas. Tendremos una rama central “develop” desde la cual partirán cada una de las ramas referentes a las issues.
   
Para estas ramas la nomenclatura a seguir será la siguiente:

[Tipo]-[Número]

Donde:

* Tipo es el tipo de rama, concretamente habrá dos tipos: feature o hotfix.
* Número es el número de la issue a implementar.


### Política de commits
Los commits a realizar en nuestro proyecto deben seguir la siguiente estructura:

[Tipo] [Fichero]

[Descripción]

Siendo:
* [Tipo] el tipo de cambio realizado, ya sea “Adición”, “Eliminación” y “Actualización”.
* [Fichero] el nombre del fichero que se ha modificado.
* [Descripción] una breve descripción de las modificaciones realizadas.

# Gestión de cambios
En el plan para la gestión de cambios se encuentra el procedimiento que se ha seguido para solicitar y realizar cambios en los distintos módulos que se implementan en el proyecto.

En caso de que alguno de los miembros que forman el equipo de desarrollo desee realizar algún cambio en alguno de los módulos del proyecto, el plan de gestión de cambios recoge una serie de pasos para la creación, gestión y la resolución de éste.
1. Avisar al coordinador del equipo de desarrollo de que se desea realizar un cambio que implica la modificación de algún módulo del proyecto.
2. Tras el paso anterior, se crea una ‘issue’ en el tablero de github. En dicha ‘issue’ se debe aportar un resumen claro del cambio a realizar, del problema que supone dicho cambio y de una posible solución.
3. Una vez que se ha recibido la solicitud de cambio, se debe llevar a cabo una reunión a la que asistirá todo el equipo de desarrollo para estudiar la situación en la que se encuentra el cambio a realizar. Una vez finalizada la reunión el equipo rellenará la siguiente plantilla:

| **Plantilla** | **Reunión de Cambio** |
| ---- | ---- |
| Fecha de la reunión | Fecha en la que se realiza |
| Cambio | Identificador del cambio que se trata en la reunión |
| Descripción del cambio | Breve descripción del cambio |
| Tiempo estimado de resolución | Estimación del tiempo que conlleva la implementación de dicho cambio |
| Asistentes | Listado de asistentes |
| Propuesta de solución | Solución propuesta por el equipo |
| Miembros propuestos para la resolución | Miembros del equipo que realizan el cambio |

4. Siguiendo la política establecida, los encargados de realizar el cambio crearán las ramas correspondientes en el repositorio.
5. Una vez realizado el cambio, se debe de rellenar la siguente plantilla cin la información necesaria.

| **Plantilla** | **Resolución de Cambio** |
| ---- | ---- |
| Fecha de resolución | Fecha en la que se realiza el cambio |
| Tiempo empleado | Tiempo que se ha tardado en realizar el cambio |
| Solución implementada | Breve descripción de la solución dada |

# Gestión de definición de integración continua

Dentro de este apartado vamos a hablar de las diferentes herramientas que hemos usado para la integración continua.

**Github**

En la plataforma de Github es donde se gestiona todo el código fuente del proyecto, creado a través de un fork al repositorio de asignatura. 

Hemos creado, además de la rama master, una rama develop para subir a esa rama los incrementos que se vayan haciendo y luego subirlos a la rama master. Además de que se ha usado para la creación y asignación de tareas. Todo esto se describe con más profundidad en el documento de gestión de código fuente.

**Codacy**

El control de la calidad del código generado, lo hacemos mediante Codacy, este se encuentra configurado, cuando se realizan commits o pulls request, tanto en la rama master, como en develop.

Tras cada subida al repositorio, se produce un análisis profundo del código sobre las ramas anteriormente dichas. De este análisis, se deben observar una serie de factores para que se considere como válida y cumpla con los criterios de calidad establecidos.

**Git