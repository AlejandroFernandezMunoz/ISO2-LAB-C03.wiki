# GESTIÓN DE CALIDAD

## 2.1 FIABILIDAD

La fiabilidad es la capacidad del software para realizar sus funciones de forma precisa y constante, reduciendo al mínimo la ocurrencia de errores o interrupciones. Este atributo es fundamental, ya que permite garantizar una experiencia de usuario estable y confiable, lo cual es clave en la gestión de datos y metadatos críticos para la organización. La fiabilidad se construye y evalúa a través de varios atributos clave:

- **Robustez**  
  El sistema debe ser capaz de manejar condiciones de carga y uso normales sin degradarse. Esto implica un diseño que anticipe y gestione posibles errores o fallos de manera controlada, manteniendo siempre la integridad de los datos y la estabilidad de la aplicación.

- **Resiliencia**  
  Debe contar con la capacidad de recuperarse rápidamente ante fallos menores o errores en la operación, asegurando que los datos y permisos se mantengan disponibles para los usuarios con el mínimo tiempo de inactividad.

- **Redundancia de datos**  
  Para proteger la información en caso de fallos, debe contar con mecanismos de respaldo y sincronización que mantengan la consistencia de los datos. Esto reduce el riesgo de pérdida de datos y garantiza la continuidad del servicio.

- **Capacidad de respuesta**  
  El sistema debe operar de manera estable y responder eficazmente a las solicitudes de los usuarios, independientemente de la carga o del tipo de dispositivo empleado. Este atributo es especialmente importante en la estructura multidispositivo.

### ESTRATEGIAS PARA ALCANZAR LA FIABILIDAD

Para asegurar la fiabilidad, se implementan prácticas clave en el proceso de desarrollo:

1. **Definición clara de requisitos**  
   Documentar y comunicar claramente todos los requisitos de fiabilidad con los equipos de trabajo, asegurando que las expectativas de consistencia y disponibilidad sean alcanzables y adecuadamente priorizadas.

2. **Estrategias de mitigación de riesgos**  
   Planificar la gestión de riesgos desde la fase inicial del proyecto, contemplando posibles escenarios que puedan afectar la fiabilidad, y diseñando medidas de mitigación como protocolos de control de errores o estrategias de redundancia.

3. **Estructura modular y escalable**  
   Diseñar la aplicación en módulos separados permite un mayor control y manejo de los componentes, facilitando tanto la actualización de funcionalidades como el diagnóstico y resolución de problemas sin afectar el sistema completo.

4. **Pruebas de carga y de resistencia**  
   Implementar pruebas que simulen diversas condiciones de uso, anticipando cómo reaccionará la herramienta ante picos de carga o situaciones límite. Automatizar estas pruebas facilita una evaluación continua de la fiabilidad.

5. **Mantenimiento de registros de errores y auditoría**  
   Implementar un sistema de registro de errores y eventos ayuda a diagnosticar problemas de manera eficiente y permite a los desarrolladores hacer ajustes o mejoras sin afectar el servicio.

---

## 2.2 SEGURIDAD

La seguridad es una característica fundamental en el desarrollo de cualquier sistema software, especialmente en aquellos que gestionan mucha cantidad de información y acceden a datos de múltiples usuarios. En el contexto de nuestro proyecto, asegurar la confidencialidad, integridad y disponibilidad de los datos no solo protege a los usuarios y su información, sino que también fortalece la confianza en el proyecto, garantizando su sostenibilidad y aceptación en el tiempo. Las características de seguridad son:

- **Confidencialidad**  
  Capacidad del sistema para proteger los datos de acceso no autorizado. Esto asegura que solo las personas autorizadas pueden acceder a cierta información.

- **Integridad**  
  Capacidad del sistema para prevenir la modificación no autorizada de datos. La integridad garantiza que los datos almacenados y transmitidos permanecen consistentes y precisos.

- **Disponibilidad**  
  Capacidad del sistema para estar accesible y operativo cuando los usuarios lo requieran. La disponibilidad garantiza que los datos y funcionalidades del sistema están listos para ser utilizados en cualquier momento.

- **Autenticación y Autorización**  
  La autenticación permite verificar la identidad de los usuarios, mientras que la autorización garantiza que cada usuario accede únicamente a las funciones y datos para los que tiene permiso.

### ¿CÓMO SE LOGRA LA SEGURIDAD A LO LARGO DEL PROYECTO?

Para implementar la seguridad de manera eficaz, es necesario incorporar ciertas prácticas de desarrollo que aseguren cada aspecto de esta característica de calidad. Algunas de las acciones clave para alcanzar la seguridad en el proyecto son:

1. **Encriptación de datos**  
   La encriptación de datos asegura que la información transmitida entre el cliente y el servidor esté protegida cuando se transfiere información entre uno y otro, y también protege los datos almacenados en la base de datos del sistema.  
   Tiene como beneficio proteger la confidencialidad de los datos, evitando que terceros puedan acceder a información sensible.

2. **Control de acceso basado en roles**  
   Es una estrategia de seguridad que define permisos específicos para cada rol de usuario. De esta forma, se garantiza que solo los usuarios autorizados pueden realizar acciones específicas dentro del sistema.  
   Al aplicar este tipo de control se aumenta la protección de la información y permite que cada usuario acceda únicamente a la funcionalidad y datos que necesita, reduciendo el riesgo de accesos no autorizados.

3. **Backups**  
   Este aspecto de seguridad asegura que los datos y configuraciones del sistema puedan ser restaurados en caso de pérdida, fallo o ataque que afecte la disponibilidad.  
   Usar GitHub como herramienta para gestionar el proyecto ofrece una ventaja significativa en este aspecto, ya que todas las modificaciones y configuraciones del código deben ser almacenadas allí. Esto no solo facilita el control de versiones, sino que también puede formar parte de la estrategia de backups.  
   Incluir commits regulares y el uso de ramas para controlar las versiones del código, asegura que, en caso de cualquier incidente, el código puede ser restaurado fácilmente desde el repositorio.  
   El principal beneficio de contar con una estrategia de backups es la capacidad de restaurar el sistema en caso de incidentes graves, lo que aumenta la disponibilidad y fiabilidad del proyecto.

4. **Evaluaciones de pruebas**  
   Las evaluaciones de pruebas son una parte esencial de la gestión de calidad, ya que permiten validar que un sistema sea resistente frente a posibles amenazas y vulnerabilidades. En el contexto de la seguridad, estas pruebas simulan ataques o situaciones que podrían poner en riesgo el sistema, con el objetivo de identificar y corregir vulnerabilidades antes de que sean explotadas.  
   Integrar pruebas de seguridad de forma continua dentro del ciclo de desarrollo incluye:
   - Revisiones de código regulares.
   - Análisis estáticos y dinámicos de seguridad (evaluar el código sin ejecutar y mientras se ejecuta).
   - Uso de herramientas automatizadas para detectar posibles fallos de seguridad a tiempo.  
   La implementación de evaluaciones de seguridad durante el ciclo de desarrollo no solo mejora la robustez del sistema, sino que también reduce significativamente el riesgo de ataques.  
   Al realizar estas evaluaciones periódicas, se asegura que el sistema cumple con los estándares de seguridad y que está preparado para resistir posibles amenazas.

---

## 2.3 MANTENIBILIDAD

La mantenibilidad es una característica clave en el desarrollo de software, especialmente en proyectos que requieren adaptaciones frecuentes, correcciones y actualizaciones para mantenerse eficientes y relevantes. Asegurar la mantenibilidad garantiza que el software pueda evolucionar con facilidad y modificarse para corregir fallas, mejorar el rendimiento u otros atributos, o adaptarse a un entorno modificado. Lo cual no solo simplifica el trabajo de los desarrolladores, sino que también contribuye a la sostenibilidad y continuidad del proyecto en el tiempo. Las principales características que refuerzan la mantenibilidad son:

- **Modularidad**  
  Un sistema bien estructurado en módulos facilita la localización y modificación de componentes específicos sin afectar al resto del software. La modularidad es esencial para realizar actualizaciones o correcciones de forma más eficiente, reduciendo la complejidad general del mantenimiento.

- **Legibilidad del código**  
  La claridad y la organización del código fuente son fundamentales. Un código bien documentado y estructurado permite que otros desarrolladores lo comprendan rápidamente, haciendo que las modificaciones y mejoras se puedan realizar sin grandes dificultades.

- **Facilidad de diagnóstico**  
  Contar con mecanismos que permitan identificar y analizar problemas de manera efectiva es vital. Esto incluye la implementación de registros detallados y herramientas de monitoreo que ayuden en la detección y corrección de errores.

- **Consistencia de la arquitectura**  
  El uso de patrones y principios arquitectónicos coherentes en todo el sistema hace que las modificaciones sean más predecibles y manejables. Una arquitectura uniforme reduce los riesgos asociados a cambios imprevistos y facilita el mantenimiento continuo.

- **Actualizaciones ágiles**  
  La capacidad de actualizar el sistema con mínimas interrupciones es fundamental. Esto implica procesos de despliegue automatizados y una estrategia de integración continua que minimice el tiempo de inactividad.

### MANTENIBILIDAD DURANTE EL PROYECTO

Implementar prácticas específicas de desarrollo garantiza que el software se mantenga ágil y adaptable a lo largo de su ciclo de vida. A continuación, se describen algunas acciones clave para alcanzar la mantenibilidad:

1. **Estándares de Codificación y Buenas Prácticas**  
   La adopción de estándares de codificación asegura que el código sea uniforme y fácil de leer por cualquier miembro del equipo de desarrollo. La consistencia en la forma de escribir el código simplifica la comprensión y mantenimiento del software, reduciendo errores al modificarlo.

2. **Documentación Exhaustiva**  
   Mantener una documentación completa y actualizada es esencial para la mantenibilidad. Incluir detalles sobre la arquitectura, funciones y flujos de trabajo permite que cualquier desarrollador pueda realizar cambios y actualizaciones con un entendimiento sólido del sistema. La documentación sirve como una guía que reduce la curva de aprendizaje y acelera el proceso de mantenimiento.

3. **Pruebas Automatizadas y Revisiones de Código**  
   Integrar pruebas automatizadas en el desarrollo ayuda a identificar errores de manera temprana y asegura que las modificaciones no introduzcan nuevas fallas en el sistema. Complementar esto con revisiones de código regulares mejora la calidad del software y asegura que se cumplan los estándares de codificación establecidos.

4. **Refactorización Periódica**  
   La práctica de refactorizar el código de manera continua permite optimizar la estructura del software y eliminar complejidades innecesarias. Esto previene la acumulación de “deuda técnica”, asegurando que el software se mantenga ágil y fácil de modificar a lo largo del tiempo.

5. **Estrategias de Control de Versiones y Backups**  
   Utilizar herramientas como GitHub para gestionar el control de versiones asegura que cada cambio en el código esté registrado y pueda revertirse en caso de necesidad. Implementar commits regulares y trabajar con ramas para las actualizaciones permite un mejor control sobre el estado del código y mejora la capacidad de restaurar el sistema en caso de problemas, aumentando la confianza en el mantenimiento y la estabilidad del proyecto.

6. **Evaluaciones Continuas**  
   Realizar evaluaciones periódicas del estado del software ayuda a identificar áreas que necesitan mejoras antes de que se conviertan en problemas significativos. Estas evaluaciones pueden incluir análisis de la estructura de código, revisiones de arquitectura y pruebas de rendimiento que aseguren que el software siga siendo mantenible y eficiente.

### BENEFICIOS DE LA MANTENIBILIDAD

Aplicar estas estrategias de mantenibilidad no solo facilita la labor de los desarrolladores, sino que también contribuye a que el software sea más adaptable y resistente a cambios futuros. Al asegurar que la herramienta sea fácilmente modificable y comprensible, se fortalece la sostenibilidad del proyecto, lo que resulta en una mayor vida útil y una mejor alineación con las necesidades de los usuarios.
