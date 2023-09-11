# Proyecto
## Equipo
- [MAZA BIANCHI, Lucas](https://github.com/punteroo)
- [MAIRONE, Nicolas Nahuel](https://github.com/NicolasMairone)
- [MARTINI, Leopoldo](https://github.com/yukaleo14)
- [PEDRAZA, Santiago](https://github.com/SantiagoPedraza)
- [PALACIOS, Lucas](https://github.com/LucasEP20)
- [SERNIOTTI, Guido](https://github.com/guidoserniotti)

## Comunicación
La aplicación para poder reunirnos con el equipo y comenzar las sesiones de desarrollo fue [Discord](https://discord.com) y para poder organizar y compartir el proyecto utilizamos la aplicación de **GitHub** (dentro de esta misma organización).

## Herramientas
Con la ayuda de la Stack Overflow, ChatGPT y diferentes videos de YouTube (aparte de nuestro propio conocimiento adquirido) pudimos solucionar problemas y darnos ideas para aplicar al proyecto. Dentro del mismo proyecto, en cada archivo, estará comentada la expliacion de que realiza cada uno de los métodos.

## Composición del Proyecto
Al no haber utilizado **Hibernate** o **Springboot**, ya que no disponíamos de tiempo suficiente, dentro del proyecto tuvimos que crear manualmente clases de análisis como entidades, y controladores para cada ABM. Esto para lograr una organización acorde y estar conectado a la base de datos, en la cual cargamos datos previos para verificar su correcto funcionamiento.

La organización de los ABM, la decidimos hacer en una sola ventana general. A través del uso de un `JPanel`, se pueden seleccionar uno de los distintos ítems de un principal `JComboBox` que tendrá todas las entidades que el ABM soporta y permitirá ir intercambiando cada vista individual con su funcionalidad conectada.

## Patrones de Diseño/Arquitectónicos Aplicados
- GRASP
- MVC
- Singleton
- Monolith

## Explicación de Decisiones Arquitectónicas
### MVC (Model-View-Controller)
Decidimos utilizar este patrón para simplificar y contextualizar mejor la comunicación entre las pantallas. Al utilizar un alcance **nativo** con Swing, ciertas formas de organizar los eventos que ocurren en varias vistas diferentes pero que comparten el mismo contexto a un alto nivel de diseño, es mucho más ordenado, menos acoplado y cohesivo tomar este patrón con tal de solucionar los problemas en mantenimiento o desorganización que podría llegar a producir obviar este patrón.

Este patrón se puede ver aplicado en las clases con la nominación `*Controller.java`, `*View.java` y `*Entity.java`.

### Singleton
Tanto las vistas como los controladores son **singleton**, pero únicamente para la `VistaGen.java`. No consideramos a nivel arquitectónico la necesidad de instanciar múltiples veces las vistas o los controladores cuando el contexto de la aplicación será compartido en todos los modelos.

Este patrón se puede ver aplicado en la clase `VistaGen.java`.

### Monolith
El proyecto es **monolítico**, ya que contiene toda la lógica de presentación, negocio y persistencia en un solo lugar. Se podría considerar en capas, pero no está explícitamente realizado de dicha forma ni pensado en aplicarlo.

### GRASP
Se intentó aplicar GRASP en la mayor cantidad de aspectos del proyecto, relevando responsabilidades únicas a cada una de las clases y solo dando esas responsabilidades. El hecho de que exista GRASP en el contexto de este proyecto también es en parte una influencia del patrón **MVC**, ya que obliga a en cierta forma relevar y asignar esa separación de responsabilidad.