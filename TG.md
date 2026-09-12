**1. Lenguajes de Programación:**

- **HTML5:** Descripción: Lenguaje de marcado para estructurar el contenido de la página. Justificación: Es el estándar en desarrollo web y permite crear la base de todas las secciones (registro, listado de ofertas, perfiles, postulaciones).
- **CSS3:** Descripción: Lenguaje de estilos para dar diseño y adaptabilidad. Justificación: Permite personalizar la apariencia de la plataforma y mantener una identidad visual institucional coherente.
- **JavaScript (ES6+):** Descripción: Lenguaje de programación para añadir interactividad. Justificación: Necesario para filtrar ofertas y actualizar el estado de una postulación sin recargar la página.

**2. Frameworks y Librerías**

- **React.js:** Descripción: Librería de JavaScript para construir interfaces de usuario dinámicas. Justificación: Es en el que ya parte del equipo de desarrollo tiene experiencia, facilita el desarrollo con componentes reutilizables (tarjeta de oferta, tarjeta de candidato), mejorando la experiencia de usuario y el rendimiento de la aplicación.
- **Tailwind CSS:** Descripción: Framework de CSS basado en utilidades para diseño responsivo. Justificación: Permite crear interfaces adaptables de manera rápida sin escribir CSS desde cero, y da más control sobre el diseño personalizado que un framework de componentes predefinidos.

**3. Plataforma y Backend**

- **Node.js + Express:** Descripción: Entorno de ejecución y framework para crear aplicaciones del lado del servidor. Justificación: Permiten manejar la lógica de negocio (publicar ofertas, gestionar postulaciones) en JavaScript, el mismo lenguaje del frontend, reduciendo la curva de aprendizaje del equipo.
- **PostgreSQL:** Descripción: Motor de base de datos relacional. Justificación: Se ajusta a las relaciones del proyecto (estudiante–oferta–postulación), garantizando integridad entre los datos a medida que la plataforma crece a nivel nacional.
- **Vercel (frontend) + Render (backend y base de datos):** Descripción: Servicios de hosting en la nube. Justificación: A diferencia de un servidor local, permiten que estudiantes y empresas de todo el país accedan a la plataforma de forma constante, con planes gratuitos suficientes para el alcance académico del proyecto.

**4. Herramientas de Desarrollo**

- **Git + GitHub (plan gratuito):** Descripción: Sistema de control de versiones y repositorio en la nube. Justificación: Permite colaborar en el proyecto y mantener el historial de cambios y la documentación (wiki de historias de usuario y requerimientos) sin ningún costo.
- **Postman (versión gratuita):** Descripción: Herramienta para probar APIs y endpoints del backend. Justificación: Permite verificar que las funciones de publicación de ofertas y envío de postulaciones funcionen correctamente antes de integrarlas al frontend.
- **Visual Studio Code:** Descripción: Editor de código gratuito con extensiones útiles para desarrollo web. Justificación: No requiere licencias de pago y facilita la escritura, depuración y mantenimiento del código.