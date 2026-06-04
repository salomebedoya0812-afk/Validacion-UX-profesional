# Informe final de entrega

## 1. Descripción del proyecto

Explica brevemente qué hace el proyecto.

Respuesta: El proyecto consiste en una aplicación web para la inscripción de participantes a talleres comunitarios. Su función principal es recopilar información mediante un formulario, validar los datos ingresados, evitar registros duplicados y almacenar la información localmente utilizando `localStorage`. Además, permite visualizar los registros en una tabla, realizar búsquedas, consultar estadísticas y exportar la información en formatos JSON y CSV.


## 2. Cambios realizados

Describe mínimo tres cambios realizados en el código.

| Cambio | Archivo modificado | Explicación técnica |
|----------|----------|----------|
| Mejora de la validación del municipio | `js/validators.js` | Se agregó una validación para impedir el ingreso de símbolos y caracteres especiales, permitiendo únicamente letras y espacios. |
| Mejora visual de los campos con error | `css/styles.css` | Se modificaron los estilos de los campos inválidos para aumentar el contraste visual y facilitar la identificación de errores. |
| Adición de una nueva opción de taller y una nueva sugerencia de municipio | `js/data.js` | Se ampliaron las opciones disponibles para el usuario agregando nuevos datos a las listas utilizadas por el formulario. |

---

## 3. Validaciones revisadas o mejoradas

Explica qué validaciones probaste o modificaste.

Respuesta: Se revisaron las validaciones de nombre, documento, edad, celular, correo electrónico, municipio, taller, modalidad, horario y aceptación de términos. También se verificó el control de registros duplicados mediante documento, correo electrónico y número celular.

Como mejora, se fortaleció la validación del municipio para evitar el ingreso de símbolos o caracteres no válidos, aumentando la calidad e integridad de la información almacenada.


## 4. Mejoras de UX

Explica qué elemento visual, mensaje o interacción mejoraste.

Respuesta: Respuesta:

Se mejoró la experiencia de usuario aumentando la visibilidad de los campos inválidos mediante cambios en los estilos CSS. Esto permite que los usuarios identifiquen más fácilmente los errores y puedan corregirlos rápidamente.

También se revisaron los mensajes de validación para asegurar que fueran claros y comprensibles, indicando exactamente qué debe corregirse en cada caso.


## 5. Pruebas realizadas

Resume las pruebas más importantes.

Respuesta: Se realizaron pruebas con diferentes escenarios para verificar el funcionamiento del sistema:

- Envío del formulario completamente vacío.
- Ingreso de edad menor al valor permitido.
- Ingreso de celular con letras y caracteres inválidos.
- Ingreso de correo electrónico sin formato válido.
- Registro exitoso con datos correctos.
- Intento de registro duplicado utilizando el mismo documento, correo o celular.
- Verificación de almacenamiento en localStorage.
- Prueba de búsqueda de registros.
- Prueba de exportación en formatos JSON y CSV.
- Verificación de eliminación individual y total de registros.

Todas las pruebas fueron exitosas y permitieron comprobar el correcto funcionamiento de las validaciones y controles de integridad.


## 6. Evidencias anexas

Lista las capturas entregadas.

1. Código modificado
2. Cons0la sin errores
3. Fomulario ejecutado
4. Formulario con el registro correcto
5. Proyecto abierto
6. Tabla de registros funcionando

## 7. Reflexión final

¿Qué harías para convertir este proyecto en una aplicación profesional con backend y base de datos?

Respuesta: Para convertir este proyecto en una aplicación profesional sería necesario implementar un backend utilizando tecnologías como Node.js, Java, Python o PHP, junto con una base de datos como MySQL, PostgreSQL o MongoDB.

También sería importante realizar validaciones tanto en el frontend como en el backend para aumentar la seguridad. Se podrían implementar sistemas de autenticación de usuarios, control de permisos, cifrado de información sensible, generación de reportes avanzados y almacenamiento permanente en servidores.

Además, se podrían desarrollar interfaces más modernas y responsivas, incorporar pruebas automatizadas y desplegar la aplicación en servicios en la nube para permitir el acceso desde cualquier dispositivo con conexión a internet.
