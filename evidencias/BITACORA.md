# Bitácora de aprendizaje

Completa esta bitácora mientras trabajas.

## Datos generales

- Nombre: SALOMÉ BEDOYA ARENAS
- Fecha: 4/6/2026
- Actividad: SEMANA 12 TALLER PRÁCTIVO VALIDACIÓN UX PROFESIONAL


## 1. Exploración inicial

¿Qué entendiste del propósito del proyecto?

Respuesta: Entendí que el proyecto consiste en un sistema de inscripción a talleres comunitarios que permite registrar participantes mediante un formulario web. Su objetivo principal es aplicar conceptos de validación de formularios, integridad de datos y experiencia de usuario (UX), garantizando que la información ingresada sea correcta, evitando registros duplicados y mostrando mensajes claros que ayuden al usuario a corregir errores.

## 2. Archivos revisados

Marca los archivos que abriste y escribe qué función cumplen.

| Archivo | Lo revisé | Qué entendí |
|----------|----------|-------------|
| `index.html` | Sí | Contiene la estructura completa de la página, el formulario, la tabla de registros y las diferentes secciones visibles para el usuario. |
| `css/styles.css` | Sí | Controla la apariencia visual del proyecto, incluyendo colores, tamaños, diseño responsive y estados de validación. |
| `js/data.js` | Sí | Contiene listas de talleres, horarios, municipios, mensajes y datos de ejemplo para realizar pruebas. |
| `js/validators.js` | Sí | Contiene todas las reglas de validación de los campos del formulario y la detección de registros duplicados. |
| `js/storage.js` | Sí | Administra el almacenamiento, lectura, eliminación y exportación de registros utilizando localStorage. |
| `js/ui.js` | Sí | Maneja la interfaz de usuario, los mensajes de error, las notificaciones, la tabla de registros y las estadísticas. |
| `js/app.js` | Sí | Coordina el funcionamiento general de la aplicación y conecta todos los archivos del proyecto. |

---

## 3. Cambios realizados

| Cambio | Archivo | Por qué lo hice | Cómo lo probé |
|----------|----------|----------|----------|
| Mejoré la validación del municipio para aceptar únicamente letras y espacios. | `js/validators.js` | Para aumentar la integridad de los datos y evitar registros con símbolos o caracteres inválidos. | Ingresé municipios con números y símbolos y comprobé que el sistema los rechazara. |
| Mejoré la apariencia visual de los campos con errores. | `css/styles.css` | Para que el usuario identifique más fácilmente los campos inválidos. | Probé enviando formularios incorrectos y verifiqué que los errores fueran más visibles. |
| Agregué una nueva opción de taller y una nueva sugerencia de municipio. | `js/data.js` | Para ampliar las opciones disponibles para el usuario. | Verifiqué que aparecieran correctamente en las listas desplegables y sugerencias. |

---

## 4. Errores encontrados

| Error | Posible causa | Solución aplicada |
|----------|----------|----------|
| El formulario no permitía guardar registros inválidos. | Las validaciones detectaban errores en varios campos. | Corregí los datos hasta cumplir todas las reglas de validación. |
| El sistema rechazaba registros repetidos. | Existían datos duplicados en documento, correo o celular. | Utilicé información diferente para cada registro de prueba. |
| Algunos mensajes de error no eran suficientemente visibles. | Contraste visual bajo en los estilos CSS. | Se mejoró el diseño visual de los estados de error. |

---

## 5. Reflexión final

¿Qué aprendiste sobre validación de formularios?

Respuesta: Aprendí que la validación permite verificar que los datos ingresados por el usuario cumplan determinadas reglas antes de ser almacenados. Esto ayuda a prevenir errores, mejorar la calidad de la información y ofrecer una mejor experiencia de uso.

¿Qué aprendiste sobre integridad de datos?

Respuesta: Aprendí que la integridad de datos garantiza que la información almacenada sea correcta, completa, coherente y útil. También comprendí la importancia de evitar registros duplicados y formatos incorrectos.

¿Qué aprendiste sobre experiencia de usuario UX?

Respuesta: Aprendí que una buena UX no depende únicamente del diseño visual. También implica ofrecer mensajes claros, facilitar la corrección de errores, mostrar información útil al usuario y hacer que la aplicación sea fácil de utilizar en diferentes dispositivos.
