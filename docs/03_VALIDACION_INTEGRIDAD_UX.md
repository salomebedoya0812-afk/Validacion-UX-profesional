# Validación, integridad de datos y experiencia de usuario (UX)

## 1. Validación

La validación consiste en comprobar que los datos ingresados por el usuario cumplan determinadas reglas antes de ser almacenados o procesados.

En el proyecto de registro de talleres comunitarios se aplican las siguientes validaciones:

| Campo              | Regla                                                                |
| ------------------ | -------------------------------------------------------------------- |
| Nombre completo    | Obligatorio, mínimo 6 caracteres, mínimo dos palabras y sin números. |
| Documento          | Obligatorio, solo números y entre 6 y 12 dígitos.                    |
| Edad               | Número entero entre 13 y 80 años.                                    |
| Celular            | Exactamente 10 dígitos e inicia por 3.                               |
| Correo electrónico | Debe tener formato válido con @ y dominio.                           |
| Municipio          | Mínimo 3 caracteres.                                                 |
| Taller             | Selección obligatoria.                                               |
| Modalidad          | Selección obligatoria.                                               |
| Horario            | Selección obligatoria.                                               |
| Términos           | Deben ser aceptados para continuar.                                  |

Estas validaciones se encuentran en el archivo `js/validators.js`.

---

## 2. Integridad de datos

La integridad de datos busca garantizar que la información almacenada sea correcta, completa y útil.

En este proyecto se protege la integridad de varias formas:

* Se impide registrar campos obligatorios vacíos.
* Se valida que los formatos sean correctos.
* Se evita registrar edades fuera del rango permitido.
* Se verifica que el documento tenga una longitud válida.
* Se detectan registros duplicados mediante documento, correo y celular.
* Se normalizan los datos antes de guardarlos.

Ejemplo de baja integridad:

Nombre: a

Celular: 123

Correo: hola

Edad: diez

Ejemplo de buena integridad:

Nombre: Ana María Pérez Gómez

Celular: 3001234567

Correo: [ana.perez@example.com](mailto:ana.perez@example.com)

Edad: 16

Gracias a estas validaciones, los datos almacenados son más confiables para consultas, estadísticas y reportes.

---

## 3. Experiencia de Usuario (UX)

La experiencia de usuario busca que la interacción con el sistema sea sencilla, clara y agradable.

En el proyecto se observan varias características de UX:

* Mensajes de error específicos para cada campo.
* Textos de ayuda debajo de los controles.
* Barra de progreso que indica el avance del formulario.
* Resumen en vivo de la información ingresada.
* Enfoque automático sobre el primer campo con error.
* Notificaciones de éxito o error.
* Diseño adaptable a diferentes dispositivos.

Ejemplo de mala UX:

Error.

Ejemplo de buena UX:

El celular debe tener exactamente 10 dígitos y no debe contener letras.

El segundo mensaje ayuda al usuario a comprender el problema y corregirlo rápidamente.

---

## 4. Validación en Frontend y Backend

Este proyecto realiza validaciones en el frontend mediante HTML, CSS y JavaScript, ejecutándose directamente en el navegador del usuario.

Las validaciones frontend permiten:

* Detectar errores rápidamente.
* Mejorar la experiencia de usuario.
* Reducir información incorrecta.

Sin embargo, en sistemas reales también es necesario validar en el backend porque un usuario podría modificar el navegador o enviar datos de forma maliciosa.

Por esta razón, la validación más segura es combinar frontend y backend.

---

## 5. Observaciones realizadas en el proyecto

Durante la exploración del proyecto se observó que:

* JavaScript detecta errores mediante funciones ubicadas en `validators.js`.
* CSS utiliza clases como `.is-valid` e `.is-invalid` para mostrar el estado de los campos.
* Los registros duplicados se detectan comparando documento, correo y celular.
* Los textos de ayuda orientan al usuario sobre qué debe ingresar.
* Las pruebas realizadas permiten comprobar el correcto funcionamiento del sistema y documentar los resultados en la matriz de pruebas y la bitácora.

## Conclusión

El proyecto permite comprender la importancia de la validación de formularios, la integridad de los datos y la experiencia de usuario. Estas tres áreas trabajan conjuntamente para garantizar que la información almacenada sea confiable y que el usuario pueda interactuar con el sistema de manera clara y eficiente.
