En esta pagina se explica el diseño de los elementos principales del grafo 

## Navegación

La consulta del usuario llega directamente al nodo supervisor, que se encarga de la navegación dentro del grafo, mediante un output estructurado este nodo elige el siguiente nodo y redirige el flujo hacia el. Después de realizar la tarea especifica, el flujo retorna al nodo supervisor para determinar el próximo destino. Para evitar bucles, se limita la navegación a una única visita por cada nodo de tareas especifico, cuando el supervisor determina que se termino la tarea, se envía toda la información a un nodo unificador que genera la respuesta para el usuario


## Investigación  

Este nodo se ejecuta cuando la consulta del usuario requiere obtener información. Para ello, tiene acceso a dos herramientas:  

- Consulta a RAG  
- Consulta a un LLM 

## Diagramas  

<>  

## Creación  

<>  

## Evaluación  

Este nodo se ejecuta cuando el usuario plantea una propuesta y necesita verificar su validez. Para ello, cuenta con acceso a tres herramientas:  

- Análisis del punto de vista teórico 
- Análisis de viabilidad 
- Análisis de necesidades