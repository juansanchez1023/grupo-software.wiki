# Requerimientos Funcionales

- Registro y Autenticacion de usuarios:
Esto lo que permite que los usuarios se puedan registrar y poder identificarse en la app para poder realizar pedidos.

- Busquedad y Seleccion de restaurantes:
Es lo que hace es que los usuarios puedan buscar y seleccionar dentro de una lista de restaurantes que esten disponibles para poder realizar pedidos.

- Visualización de menús y Productos: 
esto permite que los menús y productos disponibles en cada restaurante, con sus descripciones, precios y ciertas opciones de personalización.

- Pago en línea o en efectivo: busca ofrecer opciones de pago en línea (tarjeta de crédito, PayPal, etc.) o en efectivo al momento de la entrega.

- Seguimiento del pedido: permite que los usuarios sigan el estado de su pedido en tiempo real, desde la preparación hasta la entrega.

- Gestión de direcciones y ubicaciones: permitir que los usuarios guarden sus direcciones y ubicaciones favoritas para una entrega más rápida.

- Notificaciones y alertas: se enviara notificaciones y alertas a los usuarios sobre el estado de su pedido, ciertas promociones y ofertas especiales.

- Calificación y revisión de restaurantes y productos: esto permite  que los usuarios califiquen y revisen los restaurantes y productos que han probado.

- Soporte al cliente: ofrecer un sistema de soporte al cliente para resolver problemas y responder a preguntas frecuentes.


# Requerimientos No Funcionales

- Rendimiento y velocidad: la app debe cargar rápidamente y responder de manera eficiente a las acciones del usuario.
- Seguridad y privacidad: la app debe proteger la información personal y financiera de los usuarios, utilizando protocolos de seguridad y cifrado adecuados.

- Compatibilidad con dispositivos y plataformas: la app debe ser compatible con diferentes dispositivos móviles (Android, iOS) y plataformas (tabletas, smartphones).

- Diseño y experiencia del usuario: la app debe tener un diseño atractivo y fácil de usar, con una experiencia de usuario fluida y intuitiva.

- Escalabilidad y flexibilidad: la app debe ser capaz de manejar un gran volumen de pedidos y usuarios, y adaptarse a cambios en la demanda y las necesidades del negocio.

- Integración con terceros: la app debe integrarse con servicios de terceros, como sistemas de pago y servicios de entrega.

- Mantenimiento y actualizaciones: la app deberia ser fácil de mantener y actualizar, con un sistema de versiones y pruebas adecuado.

- Accesibilidad: la app deberia ser accesible para usuarios con discapacidades, siguiendo las pautas de accesibilidad web y móvil.


# ASR’s (Requisitos Arquitectónicos Significativos)

ASR | Descripción | Relación con Requisitos | Justificación Arquitectónica
-- | -- | -- | --
Seguridad y Autenticación | Autenticación robusta y gestión segura de sesiones. | Funcional 1, No funcional 2 | Se requiere OAuth 2.0 con JWT, cifrado de contraseñas con bcrypt y HTTPS para proteger datos personales y de pago.
Escalabilidad Horizontal | Capacidad para manejar crecimiento en usuarios y pedidos. | Funcionales 2, 4, 6, No funcional 5 | Arquitectura basada en microservicios, contenedores Docker y orquestación con Kubernetes.
Alta Disponibilidad | El sistema debe estar disponible 24/7. | Funcional 6, No funcional 1 | Uso de balanceadores de carga, réplicas de base de datos y recuperación ante fallos.
Integración con Terceros | Interoperabilidad con sistemas de pago y servicios externos. | Funcional 5, 8, No funcional 6 | APIs RESTful y SDKs para integrar PayPal, Stripe, Google Maps, FCM, etc.
Comunicación en Tiempo Real | Seguimiento en tiempo real del pedido. | Funcional 6 | Uso de WebSockets o Firebase para actualizaciones en tiempo real.
Multiplataforma | App accesible desde diferentes dispositivos. | No funcional 3, 4, 8 | Desarrollo con Flutter para una única base de código multiplataforma.
Seguridad de Datos | Protección de información financiera y personal. | Funcionales 1, 5, No funcional 2 | Implementación de cifrado, firewalls, validación de entrada y control de acceso.
Accesibilidad y UX | App usable por personas con discapacidades. | No funcional 4, 8 | Implementación de estándares WCAG 2.1, alto contraste, navegación con teclado y screen readers.

