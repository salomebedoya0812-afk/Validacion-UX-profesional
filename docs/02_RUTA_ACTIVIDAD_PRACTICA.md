# Ruta de la actividad práctica

## Momento 1: reconocimiento

Abre el proyecto y responde en tu cuaderno o bitácora:

1. ¿Cuál es el propósito del formulario?
    El propósito del formulario es registrar participantes en talleres comunitarios, validando la información ingresada para garantizar la integridad de los datos y mejorar la experiencia de usuario antes de almacenar los registros en el navegador.

2. ¿Qué campos son obligatorios?
    Los campos obligatorios son:
        Nombre completo
        Documento
        Edad
        Celular
        Correo electrónico
        Municipio o vereda
        Taller de interés
        Modalidad
        Horario preferido
        Confirmación de términos y condiciones

3. ¿Qué archivo contiene las reglas de validación?
    El archivo que contiene las reglas de validación es:
        js/validators.js

4. ¿Qué archivo controla los estilos visuales?
    El archivo que controla los estilos visuales es:
        css/styles.css

5. ¿Dónde se guardan los registros?
    Los registros se guardan en el navegador utilizando localStorage, administrado mediante el archivo js/storage.js.

## Momento 2: pruebas iniciales

Ejecuta el formulario sin modificar código y prueba:

# Momento 2: Pruebas iniciales

| Prueba             | Dato de entrada                   | Resultado observado                                                                                          |
| ------------------ | --------------------------------- | ------------------------------------------------------------------------------------------------------------ |
| Formulario vacío   | Clic en validar sin escribir      | El sistema muestra errores en todos los campos obligatorios y dirige al primer campo inválido.               |
| Edad inválida      | 10                                | El sistema rechaza el dato y muestra el mensaje: "La edad mínima permitida es 13 años".                      |
| Celular inválido   | 300abc                            | El sistema rechaza el dato y muestra el mensaje: "El celular no debe contener letras, espacios ni símbolos". |
| Correo inválido    | prueba.com                        | El sistema rechaza el dato y muestra el mensaje: "El correo debe tener un formato válido".                   |
| Registro válido    | Datos completos y correctos       | El registro se almacena en localStorage y aparece en la tabla de registros.                                  |
| Registro duplicado | Mismo documento, correo o celular | El sistema rechaza el registro y muestra mensajes de duplicidad según el campo afectado.                     |


## Momento 3: intervención del código

Realiza mínimo tres cambios:

### Cambio obligatorio 1: validación

Modifica `js/validators.js`.

Ejemplos:

- Hacer más claro el mensaje de error del documento.
- Impedir símbolos en municipio.
- Cambiar la edad máxima.
- Exigir que el nombre tenga al menos dos palabras.

### Cambio obligatorio 2: UX visual

Modifica `css/styles.css`.

Ejemplos:

- Mejorar contraste de errores.
- Ajustar tamaño de botones.
- Cambiar estilos de `.is-valid` o `.is-invalid`.
- Mejorar diseño en celular.

### Cambio obligatorio 3: datos o estructura

Modifica `index.html` o `js/data.js`.

Ejemplos:

- Agregar una opción de taller.
- Agregar una sugerencia de municipio.
- Mejorar un texto de ayuda.
- Agregar una sección informativa.

## Momento 4: pruebas después de modificar

Después de modificar, repite pruebas y completa `evidencias/MATRIZ_PRUEBAS.md`.

## Momento 5: entrega

Entrega:

- Proyecto modificado en ZIP.
- Capturas en la carpeta `capturas/`.
- Matriz de pruebas diligenciada.
- Bitácora diligenciada.
- Informe final.
