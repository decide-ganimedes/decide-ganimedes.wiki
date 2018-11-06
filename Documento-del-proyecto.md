# Documentación en común del grupo Ganímedes
Con el fin de lograr una mejor colaboración entre los distintos componentes del grupo de trabajo Ganímedes, se ha decidido que todos los integrantes seguirán una serie de indicaciones, aquí detalladas, a la hora de relacionarse con los miembros de otros sub-proyectos.
## Gestión del cambio, incidencias y depuración
Detallamos cómo deben de interactuar los varios colaboradores con este repositorio. Estas reglas se aplican exclusivamente al proyecto en cuestión, aunque se recomienda que los varios sub-proyectos se ajusten internamente lo máximo posible a las mismas, adecuándolas a las necesidades particulares de sus respectivos grupos de trabajo.
### Gestión del código fuente
* Un commit debe de contener tan solo cambios referentes a una única incidencia. Esto no quiere decir que solo pueda cambiarse una sola linea, ni nada por el estilo. Más bien, se tiene que intentar evitar abarcar más de una incidencia simultáneamente.
* Los mensajes de los commit deben de ser cortos y descriptivos al mismo tiempo. Se recomienda hacer uso de las herramientas de referencias que provee la plataforma Github. Por ejemplo, si el commit soluciona la incidencia número cinco, el mensaje puede contener algo como "Closes #5". Esto no solo permite directamente enlazar a la incidencia dentro de la plataforma, si no que automáticamente la marcará como cerrada, eliminado la necesidad de hacerlo manualmente.
* Los commits deben de realizarse siempre a una rama distinta a master. La configuración del repositorio es actualmente tal que intentar ir en contra de esto es sencillamente imposible, pero se menciona en caso de que diese lugar a confusión.
* Cuando se quieran incorporar cambios de otra rama a master, se debe de abrir un pull request. Una vez abierto, es necesario que los cambios pasen todos los tests dentro del proyecto y que alguien los revise manualmente. Si se encontrase algún problema con el código, se deben de solicitar las modificaciones necesarias al colaborador que intentó introducir los cambios.
### Gestión de la construcción e integración continua
Se usará un sistema de integración continua que construya el proyecto y ejecute los tests de todos los módulos cada vez que se realice un commit a este repositorio. Tal y como se mencionaba en el anterior apartado, será necesario que el proyecto se construya correctamente y que todos estos tests pasen antes de poderse incorporar los cambios a la rama master.
### Gestión de incidencias
* TODO: Etiquetas para prioridades y tipos de incidencia.
* TODO: Proyecto para gestionar el estado de las incidencias.
* TODO: Asignación de incidencias para gestionar roles.
* TODO: Explicación de la colaboración y comunicaciones a través de incidencias.