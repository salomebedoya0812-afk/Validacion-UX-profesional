# Matriz de pruebas manuales

Completa esta tabla con tus resultados reales.

# Matriz de pruebas manuales

| ID  | Caso de prueba          | Datos usados                   | Resultado esperado                          | Resultado obtenido                                                                     | ¿Pasó? | Evidencia           |
| --- | ----------------------- | ------------------------------ | ------------------------------------------- | -------------------------------------------------------------------------------------- | ------ | ------------------- |
| P01 | Enviar formulario vacío | Sin datos                      | Debe mostrar errores en campos obligatorios | Se mostraron mensajes de error en todos los campos obligatorios y no permitió guardar. | Sí     | Captura 04          |
| P02 | Nombre inválido         | Ana 123                        | Debe rechazar números en el nombre          | Mostró el mensaje "El nombre no debe contener números".                                | Sí     | Captura 04          |
| P03 | Documento inválido      | 12A                            | Debe rechazar letras                        | Mostró el mensaje "El documento solo debe contener números".                           | Sí     | Captura 04          |
| P04 | Edad menor a 13         | 10                             | Debe rechazar por edad mínima               | Mostró el mensaje "La edad mínima permitida es 13 años".                               | Sí     | Captura 04          |
| P05 | Celular con letras      | 300abc                         | Debe rechazar letras                        | Mostró el mensaje "El celular no debe contener letras, espacios ni símbolos".          | Sí     | Captura 04          |
| P06 | Celular corto           | 300123                         | Debe pedir 10 dígitos                       | Mostró el mensaje "El celular debe tener exactamente 10 dígitos".                      | Sí     | Captura 04          |
| P07 | Correo inválido         | correo.com                     | Debe pedir formato válido                   | Mostró el mensaje "El correo debe tener un formato válido".                            | Sí     | Captura 04          |
| P08 | Municipio corto         | A                              | Debe pedir mínimo 3 caracteres              | Mostró el mensaje "El municipio o vereda debe tener mínimo 3 caracteres".              | Sí     | Captura 04          |
| P09 | Registro correcto       | Datos completos válidos        | Debe guardar en tabla                       | El registro fue almacenado correctamente y apareció en la tabla de registros.          | Sí     | Captura 05 y 06     |
| P10 | Registro duplicado      | Mismo documento/correo/celular | Debe rechazar duplicado                     | El sistema detectó el duplicado y mostró el mensaje correspondiente.                   | Sí     | Captura 07          |
| P11 | Exportar JSON           | Clic en exportar JSON          | Debe descargar archivo JSON                 | Se descargó correctamente el archivo registros_semana13.json.                          | Sí     | Captura de descarga |
| P12 | Exportar CSV            | Clic en exportar CSV           | Debe descargar archivo CSV                  | Se descargó correctamente el archivo registros_semana13.csv.                           | Sí     | Captura de descarga |

## Conclusión de pruebas

Durante las pruebas no se encontraron errores críticos en el funcionamiento del sistema. Todas las validaciones implementadas respondieron correctamente ante datos inválidos y permitieron el registro cuando la información era válida. También se comprobó el control de registros duplicados y la exportación de información en formatos JSON y CSV.

Como mejora, se fortaleció la validación del municipio para evitar caracteres especiales y se mejoró la visualización de los errores mediante cambios en los estilos CSS. Estas modificaciones ayudaron a mejorar la integridad de los datos y la experiencia de usuario.

A través de las pruebas aprendí la importancia de validar correctamente la información antes de almacenarla, evitar registros duplicados y proporcionar mensajes claros que ayuden al usuario a corregir los errores de manera sencilla.
