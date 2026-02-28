# Manejo Git

# Manejo de Teams

Nuestro organization de GitHub está estructurado en equipos para facilitar la colaboración y gestión de permisos. A continuación, se describen las mejores prácticas:

- **Estructura de equipos:** Los equipos están separados en dos: equipo de producción y equipo de investigación y desarrollo.
- **Permisos:** Los equipos tienen permisos específicos asignados a repositorios relevantes. Solo los administradores pueden modificar la estructura de equipos.
- **Comunicación:** Utiliza las menciones de equipo (@equipo) en issues y PRs para notificar a todos los miembros relevantes.

# Equipos

Los equipos en nuestro organization están organizados de la siguiente manera:

- **Equipo de Producción:** Responsable de la finalización del primer release.
- **Equipo de Desarrollo e Investigación:** Encargado de la investigación y desarrollo de nuevas features.

Se pueden formar nuevos equipos si se llegan a necesitar, pero debe ser comunicado con antelación.

# PRs (Pull Requests)

El proceso de Pull Requests es fundamental para mantener la calidad del código. Sigue estas directrices:

- **Creación de PRs:** Siempre crea un PR desde una rama feature hacia la rama prod. Nunca hagas commits directos a main.
- **Descripción:** Incluye una descripción clara del cambio, el problema que resuelve y cualquier contexto relevante.
- **Revisión de código:** Todos los PRs requieren al menos 2 aprobaciones antes de merge. Asigna reviewers apropiados del equipo correspondiente.
- **Checks automatizados:** Asegúrate de que todos los tests pasen y no haya conflictos antes de solicitar review.
- **Comentarios:** Responde a todos los comentarios de revisión antes del merge. Si no estás de acuerdo, explica tu razonamiento.

# Documentación

La documentación es esencial para el éxito del proyecto. Sigue estos estándares:

- **README.md:** Cada repositorio debe tener un README actualizado con instrucciones de instalación, configuración y uso básico.
- **Wiki del repositorio:** Utiliza la wiki para documentación más extensa, guías de arquitectura y decisiones técnicas.
- **Comentarios en código:** Documenta funciones complejas y decisiones de diseño no obvias directamente en el código.
- **CHANGELOG:** Mantén un archivo [CHANGELOG.md](http://CHANGELOG.md) actualizado con los cambios importantes en cada versión (esto se debe hacer cada vez que se haga un merge hacia main, es decir, al finalizar cada sprint).
- **Issues y PRs:** Documenta las discusiones importantes en issues y PRs para referencia futura.
- **Actualización continua:** La documentación debe actualizarse junto con el código. Si cambias funcionalidad, actualiza la documentación correspondiente en el mismo PR.

# Manejo de Branches

El buen manejo de las ramas depende del seguimiento de los siguientes lineamientos:

- **Main:** La única rama que puede hacer merge hacia main es prod. Siguiendo la misma lógica, prod es la única rama que puede salir de main.
- **Prod:** Todas las ramas de features deben salir de prod. Sirve como buffer para main y es la zona donde se realizan sanity checks antes de mergear con main al finalizar un sprint. Cuando finalice un sprint, prod se mergea con main y luego vuelve a salir de main para continuar el siguiente sprint.
- **Features:** Estas son las ramas donde realmente se trabaja. Cada rama tiene un nombre relacionado con lo que se está implementando. Idealmente, al finalizar cada micro-sprint, las features del equipo se deben mergear en prod para ir haciendo sanity checks.
- **Ejemplo:**

<img width="203" height="685" alt="image" src="https://github.com/user-attachments/assets/c12c356d-340e-41e2-85ab-e0ef27b81da8" />


La barra gris seria la rama main, la rama naranja prod, y la verde y amarilla son dos ramas de features. Al finalizar el sprint, las features hacen merge con prod y luego de revisarse, la rama prod hace merge con la rama main.

# Conventional Commits:

- fix:
- feat:
- milestone: