# Conclusiones

## Conclusiones y recomendaciones

### Sprint 1 – Landing Page y documentación del proyecto

- **Sobre el análisis del problema y la investigación del usuario:** Se concluye que el análisis realizado sobre propietarios y administradores de minimarkets y bodegas de barrio permitió identificar problemas recurrentes relacionados con el control manual del inventario, las diferencias entre el stock registrado y las existencias físicas, la detección tardía de productos con bajo stock y el tiempo invertido en verificaciones manuales. Esta etapa permitió comprender las necesidades de ambos segmentos y orientar la propuesta de SmartStock hacia una gestión de inventario más automatizada mediante tecnologías web e IoT.

- **Sobre la propuesta de valor y validación inicial:** La elaboración e implementación del Landing Page permitió comunicar de manera clara la propuesta de valor de SmartStock, presentando el problema que busca resolver, los casos de uso para bodegas y minimarkets, los planes y precios, testimonios, preguntas frecuentes, comparación con otras soluciones y el formulario para solicitar una demostración. De esta manera, el Landing Page funciona como un primer medio de presentación de la solución propuesta para los potenciales usuarios.

- **Sobre la documentación y modelado del proyecto:** La elaboración del reporte permitió consolidar los resultados obtenidos mediante herramientas y técnicas como Lean UX, User Personas, User Task Matrix, User Journey Mapping, Empathy Mapping, Big Picture Event Storming y Ubiquitous Language. Asimismo, el modelado realizado permitió estructurar de manera progresiva el dominio de SmartStock y definir una base para el diseño de la arquitectura, la interfaz y las funcionalidades desarrolladas durante los siguientes sprints.

- **Sobre la definición de las necesidades del producto:** La definición de Epics, User Stories, criterios de aceptación y Product Backlog permitió transformar las necesidades identificadas en funcionalidades concretas y organizadas. Asimismo, la priorización de las historias correspondientes al Landing Page permitió establecer un alcance claro para el Sprint 1, concentrando el desarrollo en las User Stories US16 hasta US24.

- **Sobre la gestión y colaboración del equipo:** El uso de Trello, GitHub, GitFlow y Conventional Commits permitió organizar las tareas del Sprint, mantener un control de los cambios realizados y registrar la participación de los integrantes del equipo. La utilización de ramas feature, develop y main permitió mantener un flujo de trabajo estructurado y evidenciar los aportes realizados durante el desarrollo del Landing Page.

### Sprint 2 – Frontend Web Application e integración con la Fake API

- **Sobre la implementación del frontend:** El desarrollo de la aplicación web en Angular permitió convertir los diseños del proyecto en pantallas funcionales para los seis bounded contexts. Se implementaron flujos de autenticación, productos, sensores, alertas, inventario y reportes, con soporte para español e inglés y datos proporcionados por la Fake API.

- **Sobre la integración de Compras y Ventas:** La incorporación de ventas, compras y proveedores permitió representar las causas de las entradas y salidas del inventario. Las ventas descuentan el stock registrado y las compras lo incrementan al confirmar su recepción. Asimismo, iniciar una compra desde una alerta conecta la detección de stock bajo con la gestión de reposición.

- **Sobre la verificación de los flujos:** Las pruebas con datos simulados permitieron comprobar la navegación, el registro de operaciones y las respuestas ante situaciones como credenciales incorrectas, productos con stock insuficiente y sensores ya vinculados. Estas evidencias permitieron evaluar el funcionamiento del frontend y establecer una base para su posterior integración con los Web Services.

- **Sobre la arquitectura y documentación:** La actualización de los diagramas C4, el diseño de base de datos y los contratos OpenAPI permitió precisar las responsabilidades de cada contexto y sus relaciones. La Fake API facilitó el desarrollo del frontend mientras se preparaba la implementación del backend real con Spring Boot para el Sprint 3.

- **Sobre el despliegue:** La publicación del frontend en GitHub Pages y de la Fake API en Render permitió acceder a la aplicación mediante una URL pública y comprobar sus flujos fuera del entorno local. El despliegue también permitió identificar condiciones de demostración, como el tiempo de reactivación y el reinicio de los datos de la Fake API en el plan gratuito.

- **Sobre la gestión y colaboración del equipo:** La distribución de tareas por contexto, el seguimiento mediante Trello y el uso de ramas, Conventional Commits y pull requests permitieron organizar el desarrollo y registrar los aportes de los integrantes. La integración progresiva mediante develop y la preparación de la versión publicada facilitaron la coordinación de los cambios del Sprint 2.

### Sprint 3 – Web Services e integración con la Frontend Web Application

- **Sobre la implementación de los Web Services:** El desarrollo del backend con Spring Boot, Spring Data JPA y MySQL permitió reemplazar la Fake API por servicios reales y persistentes. Se organizó el código en un paquete por bounded context, con las capas domain, infrastructure, application e interfaces, manteniendo la distribución de responsabilidades establecida durante el desarrollo del frontend.

- **Sobre la integración entre contextos:** Las ventas y las compras actualizan el stock mediante fachadas de anticorrupción y eventos de Spring, y el contexto de reportes consulta los datos de los demás mediante un modelo de lectura. Esto permitió mantener la separación entre contextos sin duplicar la lógica de inventario.

- **Sobre la seguridad:** Se incorporaron el registro de negocios, el inicio de sesión con token JWT, la recuperación de contraseña y el aislamiento de datos por negocio, con el propósito de proteger la información correspondiente a cada usuario y establecimiento.

- **Sobre la documentación y el despliegue:** Los endpoints se documentaron con OpenAPI mediante Swagger, y el backend se empaquetó con Docker, se verificó mediante integración continua en GitHub Actions y se desplegó en Railway. Las versiones v1.0.0, v1.1.0 y el hotfix v1.1.1 permitieron incorporar progresivamente funcionalidades y correcciones, estableciendo una base para la preparación de la versión final del producto.

- **Sobre la integración del frontend con el backend:** La conexión de la aplicación web con los Web Services permitió reemplazar los datos simulados por operaciones respaldadas por una base de datos MySQL, consolidando los principales flujos de negocio de SmartStock.

- **Sobre la gestión y colaboración del equipo:** El uso de GitFlow, ramas feature, fix, release y hotfix, Conventional Commits y pull requests permitió integrar el trabajo de los cinco integrantes y registrar sus aportes por bounded context.

### Sprint 4 – Estabilización, validación y despliegue final de SmartStock

- **Sobre la consolidación de los productos de software:** Durante el Sprint 4 y su cierre técnico se consolidó la integración del Landing Page, la Frontend Web Application y los Web Services de SmartStock. Las actividades se concentraron en corregir funcionalidades, verificar los principales flujos de negocio, actualizar la configuración de producción y preparar la versión final del producto.

- **Sobre la gestión de productos, compras y ventas:** Se incorporaron correcciones relacionadas con la gestión del catálogo de productos, proveedores, detalles de compras, movimientos de inventario y comprobantes de ventas. Estas mejoras permitieron fortalecer la consistencia de la información presentada en la aplicación web y su comunicación con los Web Services.

- **Sobre la integración de dispositivos IoT:** Se incorporó el endpoint de consulta del estado de conexión de sensores, correspondiente a la Technical Story TS05, y se realizaron verificaciones de las operaciones relacionadas con el registro, consulta, vinculación y recepción de lecturas de dispositivos. Asimismo, se documentó el mecanismo de autenticación mediante X-Device-Key. Estas actividades permitieron fortalecer la integración lógica entre los dispositivos IoT y la plataforma, aunque permanece pendiente la validación física de los sensores en un establecimiento comercial real.

- **Sobre la recuperación de contraseña y las notificaciones:** Se realizaron ajustes en la configuración de los servicios de correo electrónico mediante Mailtrap y en la integración de notificaciones mediante Twilio WhatsApp. Las pruebas de recuperación de contraseña y la preparación de los mecanismos de notificación permitieron avanzar en la validación de estas funcionalidades. Sin embargo, la entrega efectiva de notificaciones a los usuarios finales mediante todos los canales configurados requiere verificaciones adicionales.

- **Sobre la documentación de los Web Services:** La habilitación de Swagger UI y OpenAPI en producción permitió disponer de documentación accesible mediante HTTPS. Se documentaron 45 operaciones distribuidas en 13 grupos funcionales y se verificaron mecanismos de acceso mediante JWT y la configuración de autenticación para dispositivos IoT.

- **Sobre la infraestructura y el despliegue final:** La publicación del release v1.2.0 de los Web Services, la ejecución exitosa de los workflows de GitHub Actions y el despliegue en Railway permitieron consolidar el entorno de producción del backend. Asimismo, se verificó la disponibilidad de la base de datos MySQL, con 15 tablas identificadas, y la publicación de la Frontend Web Application y el Landing Page mediante GitHub Pages.

- **Sobre la validación con usuarios:** Se registraron seis entrevistas de validación, tres correspondientes a propietarios y administradores de minimarkets y tres a propietarios y administradores de bodegas de barrio. Los resultados permitieron identificar una percepción favorable de SmartStock como herramienta de control de inventario y reposición de productos. Asimismo, se identificaron dificultades relacionadas con la comprensión de los estados de los sensores, la identificación de la acción de registro de ventas, la instalación de dispositivos y la digitación manual de productos.

- **Sobre la evaluación de usabilidad:** La evaluación según heurísticas permitió identificar cinco problemas de usabilidad y establecer recomendaciones de mejora según su nivel de severidad. Estas observaciones constituyen una base para optimizar la experiencia de usuario en futuras versiones de SmartStock.

- **Sobre la gestión y colaboración del equipo:** La auditoría del historial de Git, realizada desde el 25 de noviembre hasta el 1 de diciembre de 2026, permitió identificar 64 commits sin incluir merge commits: 13 correspondientes a los Web Services, 10 a la Frontend Web Application, 2 al Landing Page y 39 al repositorio de documentación. Estos resultados, complementados con las herramientas Contributors, Pulse y Network graph de GitHub Insights, permitieron evidenciar la participación de los cinco integrantes en la estabilización, integración y documentación del producto.

- **Sobre la consolidación de la documentación final:** La actualización del informe, las evidencias de implementación, los registros de despliegue, las entrevistas de validación, los videos del proyecto y el análisis de colaboración permitieron consolidar los resultados obtenidos durante los cuatro sprints y documentar la evolución de SmartStock desde su conceptualización hasta su publicación.

### Contraste con el Problem Statement y las hipótesis de Lean UX

- **Sobre el Problem Statement:** SmartStock responde al problema de la gestión manual del inventario mediante una aplicación web que registra productos, ventas y compras, genera alertas de stock bajo y permite contrastar el stock físico con el registrado a partir de las lecturas de sensores, respaldada por Web Services desplegados. Las entrevistas de validación mostraron una comprensión favorable de su propósito. Sin embargo, la reducción del tiempo de conteo y de las diferencias de inventario en un negocio real aún no se ha medido.

- **Sobre las alertas de stock bajo:** La hipótesis planteaba que al menos el 80 % de los usuarios considere que las alertas permiten reponer oportunamente. En la validación, los tres participantes del segmento de minimarkets afirmaron que confiarían en las alertas para decidir cuándo reponer productos. Asimismo, se identificaron opiniones favorables sobre la utilidad de las alertas en el segmento de bodegas. Estos resultados constituyen una señal favorable, pero no permiten confirmar el cumplimiento del umbral del 80 % en ambos segmentos.

- **Sobre los sensores y la comparación de stock:** Las hipótesis sobre la consistencia entre las existencias físicas y las registradas, establecida en el 80 % de los productos monitoreados, y sobre la identificación de diferencias de inventario, establecida en el 75 % de los usuarios, requieren pruebas con sensores físicos instalados en un negocio. Estas pruebas no se realizaron en condiciones reales de operación comercial, por lo que dichas hipótesis permanecen pendientes de validación.

- **Sobre los niveles mínimos y la reposición:** La aplicación permite configurar el umbral mínimo de cada producto e iniciar una compra desde una alerta de stock bajo. Estos flujos fueron comprobados mediante pruebas funcionales con servicios desplegados. Sin embargo, la tasa de usuarios que completan correctamente estas actividades, fijada en el 75 %, todavía no se ha medido mediante pruebas de usabilidad autónomas.

- **Sobre la aceptación de la solución:** Las seis entrevistas permitieron identificar percepciones favorables sobre la utilidad de SmartStock y oportunidades de mejora relacionadas con la facilidad de uso, los sensores y los costos de adopción. Debido al tamaño de la muestra y al carácter guiado de las sesiones, los resultados no permiten generalizar la aceptación del producto a la totalidad de los segmentos objetivo.

- **Sobre los próximos pasos:** Los resultados obtenidos permiten priorizar la corrección de los problemas de usabilidad identificados, la validación de los sensores físicos en establecimientos comerciales reales, la comprobación de los canales de notificación y la medición de los criterios de éxito mediante una muestra mayor de usuarios.

### Conclusión general del proyecto

El desarrollo de SmartStock durante los cuatro sprints permitió transformar una problemática identificada en propietarios y administradores de minimarkets y bodegas de barrio en una propuesta tecnológica respaldada por una aplicación web, servicios backend, una base de datos persistente y mecanismos de integración con dispositivos IoT.

La implementación progresiva del Landing Page, la Frontend Web Application y los Web Services permitió consolidar una solución orientada al control de inventario, la gestión de productos y proveedores, el registro de compras y ventas, la consulta de reportes y la generación de alertas de reposición.

La aplicación de prácticas de Domain-Driven Design, Lean UX, GitFlow, Conventional Commits, integración continua y documentación mediante OpenAPI permitió estructurar el desarrollo del producto, mantener la trazabilidad de los cambios y facilitar la colaboración de los integrantes del equipo NexoStock.

La publicación de la versión v1.2.0 de los Web Services y la disponibilidad de los componentes desplegados constituyen resultados técnicos del proyecto. Asimismo, las entrevistas de validación permitieron identificar una percepción favorable de la propuesta de valor y establecer oportunidades concretas de mejora.

Si bien SmartStock dispone de funcionalidades implementadas y verificadas mediante pruebas técnicas y demostraciones guiadas, todavía es necesario validar su funcionamiento en condiciones reales de operación comercial, comprobar el comportamiento de los sensores físicos y medir el cumplimiento de las hipótesis de Lean UX.

En conclusión, SmartStock constituye una solución tecnológica funcional y desplegada, con una arquitectura modular que proporciona una base para futuras mejoras y para la incorporación progresiva de nuevas funcionalidades orientadas a las necesidades de los segmentos objetivo.

### Recomendaciones

- **Sobre la usabilidad de la aplicación:** Se recomienda aplicar las mejoras identificadas en la evaluación según heurísticas, presentada en la Tabla 77, incorporando una leyenda explicativa para los estados de los sensores, destacando el botón Nueva venta, mejorando la denominación de la opción Comprobante y manteniendo visible la acción de registrar una compra desde las alertas de stock bajo.

- **Sobre el registro ágil de ventas y compras:** Se recomienda incorporar la lectura de códigos de barras y optimizar la búsqueda de productos por nombre, con el propósito de reducir la digitación manual de productos y agilizar el registro de operaciones comerciales.

- **Sobre los sensores IoT:** Se recomienda validar la comunicación con sensores físicos instalados en un negocio real, evaluar su comportamiento ante desconexiones o lecturas no disponibles y proporcionar información accesible sobre su instalación, funcionamiento, mantenimiento y costo.

- **Sobre la precisión del inventario:** Se recomienda realizar pruebas controladas que permitan comparar las lecturas obtenidas mediante sensores con las existencias físicas y los registros almacenados en la aplicación. Estas pruebas permitirán medir la precisión de las lecturas y validar las hipótesis relacionadas con las diferencias de inventario.

- **Sobre las notificaciones:** Se recomienda verificar la entrega efectiva de las notificaciones por correo electrónico y WhatsApp en el entorno desplegado, incluyendo la configuración de las plantillas, el tratamiento de errores de envío y la recepción por parte de los destinatarios autorizados. Durante las pruebas de desarrollo, se recomienda mantener el uso de entornos controlados como Mailtrap Sandbox para evitar el envío involuntario de mensajes a usuarios reales.

- **Sobre la seguridad:** Se recomienda mantener las credenciales de la base de datos, claves JWT, credenciales SMTP, claves de dispositivos y credenciales de servicios externos mediante variables de entorno protegidas. Asimismo, se recomienda revisar periódicamente los mecanismos de autenticación, autorización y aislamiento de datos por negocio, así como evitar la exposición de credenciales en los repositorios y las evidencias del informe.

- **Sobre la calidad del software:** Se recomienda ampliar las pruebas automatizadas de los Web Services y la Frontend Web Application, incorporando pruebas unitarias, de integración y de extremo a extremo para los principales flujos de negocio.

- **Sobre la infraestructura y operación:** Se recomienda mantener actualizados los workflows de integración continua y despliegue, monitorear la disponibilidad de los servicios publicados en Railway y GitHub Pages, realizar respaldos periódicos de la base de datos MySQL y revisar los límites de los planes de alojamiento utilizados.

- **Sobre la documentación técnica:** Se recomienda mantener actualizada la documentación OpenAPI y registrar los cambios introducidos en cada nueva versión del producto, incluyendo los contratos de los endpoints, los mecanismos de autenticación y las instrucciones de configuración y despliegue.

- **Sobre reportes y toma de decisiones:** Se recomienda ampliar los reportes de consumo, rotación e historial de inventario, de modo que complementen el dashboard y el reporte por período disponibles en la aplicación.

- **Sobre la accesibilidad:** Se recomienda realizar pruebas de navegación mediante teclado, lectores de pantalla, contraste de colores y comprensión de los elementos de la interfaz, con el propósito de mejorar la accesibilidad del Landing Page y la Frontend Web Application.

- **Sobre la validación con usuarios:** Se recomienda realizar nuevas pruebas de usabilidad con una muestra mayor de propietarios y administradores de minimarkets y bodegas de barrio, permitiendo que los participantes completen las tareas de manera autónoma. Esto facilitará la medición de los criterios de éxito establecidos en las hipótesis de Lean UX.

- **Sobre la escalabilidad del proyecto:** Se recomienda mantener una arquitectura modular que permita ampliar SmartStock con nuevos tipos de sensores, funcionalidades de análisis y canales de notificación sin afectar innecesariamente los módulos existentes.

- **Sobre la gestión y colaboración del equipo:** Se recomienda mantener el uso de GitFlow, Conventional Commits, pull requests y revisiones de código, así como registrar oportunamente las evidencias de colaboración, pruebas y despliegues correspondientes a cada sprint.

## Video About-the-Team

El video About-the-Team resume el proceso de trabajo del equipo NexoStock durante el desarrollo de SmartStock a lo largo de los cuatro sprints. Presenta la organización por bounded context, las sesiones de trabajo, la distribución de responsabilidades y la colaboración mediante GitFlow.

Incluye escenas reales del trabajo del equipo, una retrospectiva narrada del proyecto y el testimonio ante cámara de cada integrante, en el que describe las actividades que realizó, el logro del Student Outcome y las competencias que desarrolló durante el curso.

El video se encuentra publicado en YouTube e incrustado en la sección de videos del Landing Page. Tiene una duración de 7 minutos y 30 segundos.

Las secuencias del video son:

- 00:00:00 Presentación del equipo.
- 00:03:10 Testimonio de Candy Vizcarra.
- 00:03:50 Testimonio de Angel Crispin.
- 00:04:38 Testimonio de Lorena Montañez.
- 00:05:28 Testimonio de Sebastián López.
- 00:06:28 Testimonio de Kiara Tuesta.
- 00:07:08 Cierre.

**Figura 295**

*Video About-the-Team publicado en YouTube*

![Video About-the-Team publicado en YouTube](../assets/chapter-5/sourceteam.png)

*Nota.* Elaboración propia.

**Link de YouTube:** <https://youtu.be/QxwsvZKVQao>

**Duración:** 07:30