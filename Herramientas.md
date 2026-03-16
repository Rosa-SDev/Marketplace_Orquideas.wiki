# Herramientas de Desarrollo

---

## 1. Lenguajes de Programación

* **Java 21:**
  * *Descripción:* Lenguaje de programación orientado a objetos utilizado para desarrollar la lógica del servidor.
  * *Justificación:* Es el lenguaje base de Spring Boot, ampliamente usado en entornos empresariales. El equipo cuenta con experiencia previa gracias al plan de estudios de Ingeniería de Sistemas.

* **JavaScript (ES6+):**
  * *Descripción:* Lenguaje de programación para construir la interfaz interactiva del cliente.
  * *Justificación:* Es el lenguaje nativo de React, permite manejar la interacción del usuario, actualizar el carrito de compras y consumir la API REST sin recargar la página.

* **HTML5:**
  * *Descripción:* Lenguaje de marcado para estructurar el contenido de la plataforma web.
  * *Justificación:* Estándar en desarrollo web; React lo utiliza internamente a través de JSX para definir la estructura de cada componente (catálogo, carrito, guía de cuidado).

* **CSS3:**
  * *Descripción:* Lenguaje de estilos para definir la apariencia visual y la adaptabilidad de la plataforma.
  * *Justificación:* Permite mantener la identidad visual del emprendimiento y garantizar una experiencia responsiva tanto en dispositivos móviles como de escritorio.

---

## 2. Frameworks y Librerías

* **React.js:**
  * *Descripción:* Librería de JavaScript para construir interfaces de usuario basadas en componentes reutilizables.
  * *Justificación:* Facilita la construcción del catálogo dinámico, el carrito de compras y el panel de administración mediante componentes independientes. Mejora el rendimiento al actualizar solo las partes de la página que cambian, sin recargar todo el contenido.

* **Spring Boot:**
  * *Descripción:* Framework de Java para crear aplicaciones backend tipo API REST de forma rápida y con configuración mínima.
  * *Justificación:* Reduce significativamente el tiempo de configuración del servidor, gestiona la seguridad, las rutas y la conexión a la base de datos de forma integrada. Es el framework Java más utilizado en la industria y el equipo cuenta con bases en el lenguaje.

* **Spring Security + OAuth2:**
  * *Descripción:* Módulo de Spring Boot para gestionar la autenticación y autorización de usuarios.
  * *Justificación:* Permite implementar el inicio de sesión con Google (OAuth2) de forma segura y controlar el acceso diferenciado entre clientes y administradores sin desarrollar un sistema de autenticación desde cero.

---

## 3. Base de Datos

* **MySQL:**
  * *Descripción:* Sistema de gestión de bases de datos relacional para almacenar la información del sistema.
  * *Justificación:* Permite estructurar y relacionar los datos del catálogo de orquídeas, macetas, usuarios, órdenes e inventario. Es un motor ampliamente conocido por el equipo, con soporte nativo en Spring Boot mediante Spring Data JPA/Hibernate.

* **Aiven (MySQL en la nube):**
  * *Descripción:* Servicio de base de datos administrado en la nube que aloja la instancia MySQL del proyecto.
  * *Justificación:* Elimina la necesidad de configurar y mantener un servidor de base de datos local. Su capa gratuita es suficiente para el volumen de datos del proyecto académico.

---

## 4. Despliegue e Infraestructura

* **Railway:**
  * *Descripción:* Plataforma de despliegue en la nube para alojar la aplicación Spring Boot.
  * *Justificación:* Permite desplegar el backend fácilmente desde el repositorio de GitHub con integración continua. Su capa gratuita cubre las necesidades del proyecto durante el desarrollo académico.

* **Wompi:**
  * *Descripción:* Pasarela de pagos colombiana que soporta PSE y tarjetas débito/crédito.
  * *Justificación:* Es una solución nativa para Colombia, fácil de integrar mediante API REST con Spring Boot, sin costos de suscripción, solo comisión por transacción exitosa.

* **WhatsApp Business:**
  * *Descripción:* Canal de comunicación directa entre el cliente y el emprendimiento.
  * *Justificación:* Ofrece una alternativa de contacto familiar para los clientes que prefieren no pagar en línea, sin costo de implementación y ampliamente usado en Colombia.

---

## 5. Herramientas de Desarrollo

* **Git + GitHub (Plan gratuito):**
  * *Descripción:* Sistema de control de versiones distribuido y plataforma de alojamiento de repositorios.
  * *Justificación:* Permite que los cuatro integrantes trabajen en paralelo sobre el mismo código, gestionen ramas por funcionalidad y mantengan el historial completo del proyecto. También centraliza la documentación en el wiki.

* **Postman (Versión gratuita):**
  * *Descripción:* Herramienta para probar y documentar los endpoints de la API REST.
  * *Justificación:* Permite verificar que cada endpoint del backend (gestión de productos, órdenes, autenticación) responde correctamente antes de ser consumido por el frontend en React.

* **Visual Studio Code (Gratuito):**
  * *Descripción:* Editor de código liviano con soporte para JavaScript, React y extensiones útiles.
  * *Justificación:* Ideal para el desarrollo del frontend en React por su ecosistema de extensiones (ESLint, Prettier, React snippets). No requiere licencias de pago.

* **Mermaid (Plan Plus):**
  * *Descripción:* Herramienta para crear diagramas técnicos mediante sintaxis de texto (UML, flujos, entidad-relación).
  * *Justificación:* Facilita la documentación visual de la arquitectura del sistema, los flujos de usuario y el modelo de base de datos, integrándose directamente con el wiki de GitHub para mantener los diagramas actualizados.