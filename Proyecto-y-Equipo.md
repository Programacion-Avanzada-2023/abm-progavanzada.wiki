# Integrantes
- [MAZA BIANCHI, Lucas](https://github.com/punteroo)
- [MAIRONE, Nicolas Nahuel](https://github.com/NicolasMairone)
- [MARTINI, Leopoldo](https://github.com/yukaleo14)
- [PEDRAZA, Santiago](https://github.com/SantiagoPedraza)
- [PALACIOS, Lucas](https://github.com/LucasEP20)
- [SERNIOTTI, Guido](https://github.com/guidoserniotti)

# Comunicación
La aplicación para poder reunirnos con el equipo y comenzar las sesiones de desarrollo fue [Discord](https://discord.com) y para poder organizar y compartir el proyecto utilizamos la aplicación de **GitHub** (dentro de esta misma organización).

# Herramientas
Con la ayuda de la Stack Overflow, ChatGPT y diferentes videos de YouTube, aparte de nuestro propio conocimiento adquirido, pudimos solucionar problemas y darnos ideas para aplicar al proyecto. Dentro del mismo proyecto, en cada archivo, estará comentada la expliacion de que realiza cada uno de los métodos.

# Composición del Proyecto
Al no haber utilizado **Hibernate** o **Springboot**, ya que no disponíamos de tiempo suficiente, dentro del proyecto tuvimos que crear manualmente clases de análisis como entidades, y controladores para cada ABM. Esto para lograr una organización acorde y estar conectado a la base de datos, en la cual cargamos datos previos para verificar su correcto funcionamiento.

La organización de los ABM, la decidimos hacer en una sola ventana general. A través del uso de un `JPanel`, se pueden seleccionar uno de los distintos ítems de un principal `JComboBox` que tendrá todas las entidades que el ABM soporta y permitirá ir intercambiando cada vista individual con su funcionalidad conectada.

# Patrones de Diseño/Arquitectónicos Aplicados
- GRASP
- MVC
- Singleton
- Monolith