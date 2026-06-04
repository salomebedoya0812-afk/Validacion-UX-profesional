# Investigación guiada

Responde con tus propias palabras. Puedes consultar documentación, videos o tutoriales confiables.

## Preguntas técnicas

1. ¿Qué diferencia hay entre validación del lado del cliente y validación del lado del servidor?
    La validación del lado del cliente se realiza en el navegador utilizando HTML, CSS y JavaScript antes de enviar los datos. Su objetivo es ofrecer una respuesta rápida al usuario y mejorar la experiencia de uso.
    La validación del lado del servidor se realiza cuando los datos llegan al servidor. Es más segura porque no puede ser modificada fácilmente por el usuario. En aplicaciones reales se recomienda utilizar ambas.

2. ¿Por qué no es suficiente validar solo con HTML?
    Porque las validaciones HTML pueden ser desactivadas o modificadas por un usuario. Además, HTML tiene limitaciones para validar reglas más complejas como evitar registros duplicados o realizar comparaciones entre datos.

3. ¿Para qué sirve `localStorage`?
    localStorage permite almacenar información en el navegador de forma permanente. Los datos permanecen guardados incluso si se cierra la página o el navegador.
    n el proyecto de la Semana 13 se utiliza para guardar los registros de participantes sin necesidad de una base de datos.

4. ¿Qué riesgos tiene guardar información sensible en `localStorage`?
    Los datos almacenados pueden ser visibles para cualquier persona que tenga acceso al navegador. Además, scripts maliciosos podrían intentar acceder a esa información.
    Por esta razón no es recomendable almacenar contraseñas, datos bancarios o información confidencial en localStorage.

5. ¿Qué es una expresión regular?
    Una expresión regular es un patrón utilizado para buscar, validar o reemplazar texto.
    Por ejemplo, en el proyecto se utiliza una expresión regular para verificar que un correo electrónico tenga un formato válido.

6. ¿Qué significa UX?
    UX significa User Experience o Experiencia de Usuario.
    Hace referencia a la facilidad, comodidad y satisfacción que siente una persona al utilizar una aplicación, página web o sistema digital.

7. ¿Qué es accesibilidad web?
    La accesibilidad web consiste en diseñar sitios y aplicaciones que puedan ser utilizados por todas las personas, incluyendo aquellas con discapacidades visuales, auditivas, motoras o cognitivas.
    Ejemplos de accesibilidad son el uso correcto de etiquetas, contraste adecuado y navegación mediante teclado.

8. ¿Por qué los mensajes de error deben ser claros?
    Porque ayudan al usuario a comprender qué ocurrió y cómo corregir el problema.
    Un mensaje como "Error" no explica nada, mientras que un mensaje como "El celular debe tener exactamente 10 dígitos" permite corregir el dato fácilmente.

9. ¿Qué es una prueba manual de software?
    Es una verificación realizada por una persona que interactúa con el sistema para comprobar si funciona correctamente.
    En el proyecto se realizaron pruebas manuales ingresando datos válidos e inválidos para verificar las validaciones.

10. ¿Qué significa depurar código?
    Depurar código es el proceso de identificar, analizar y corregir errores en un programa.
    Los desarrolladores utilizan herramientas como la consola del navegador, registros de eventos y mensajes de error para encontrar problemas en el código.

## Mini investigación aplicada

Formulario analizado

Formulario de creación de cuenta de Google.

Campos solicitados
Nombre
Apellido
Nombre de usuario
Contraseña
Confirmación de contraseña
Número de teléfono (opcional)
Correo de recuperación (opcional)
Validaciones observadas
Campos obligatorios.
Longitud mínima de contraseña.
Confirmación de contraseña coincidente.
Verificación de formato de correo.
Disponibilidad del nombre de usuario.
Mensajes de error observados
"Introduce tu nombre".
"Elige una contraseña más segura".
"Las contraseñas no coinciden".
"Este nombre de usuario ya está en uso".
Aspectos que mejoran la UX
Mensajes claros y específicos.
Indicadores visuales de error.
Ayuda contextual durante el registro.
Validación inmediata mientras el usuario escribe.
Qué podría salir mal sin validaciones
Correos electrónicos inválidos.
Contraseñas inseguras.
Usuarios duplicados.
Información incompleta.
Problemas de seguridad y acceso.
Conclusión

La validación, la integridad de datos y la experiencia de usuario son elementos fundamentales en el desarrollo de aplicaciones web. Las validaciones ayudan a garantizar información correcta, la integridad asegura que los datos sean útiles y confiables, y la UX facilita que los usuarios interactúen de manera eficiente con el sistema. El proyecto de la Semana 13 permitió aplicar estos conceptos mediante formularios, pruebas y mejoras en el código.