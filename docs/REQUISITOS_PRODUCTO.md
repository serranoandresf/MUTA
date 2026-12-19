# Requisitos iniciales del producto

Este documento recoge requisitos funcionales y no funcionales de alto nivel. Los criterios detallados y casos de prueba se definirán durante el diseño del MVP.

## 1. Catálogo y programas

- Categorías, subcategorías y búsqueda.
- Ficha de cada programa: objetivo, descripción, duración orientativa, bloques, evidencia, limitaciones y precauciones.
- Versionado de plantillas y guiones.
- Administración de programas y contenidos.
- Separación entre programas publicados, borradores y contenido de demostración.

Categorías iniciales: desarrollo personal, concentración y aprendizaje, rendimiento laboral, emprendimiento y finanzas personales, hábitos, comunicación, relajación y bienestar general.

## 2. Personalización

- Cuestionarios adaptativos según programa.
- Objetivos generales y específicos.
- Situaciones, señales y respuestas elegidas.
- Preferencias de lenguaje, tono, duración e inducción.
- Detección de objetivos contradictorios.
- Vista previa y aprobación del Mapa MUTA.
- Edición y eliminación de respuestas personales.

## 3. Generación y edición de guiones

- Generación de secciones estructuradas.
- Separación inequívoca entre texto hablado e instrucciones NO LEER.
- Edición manual.
- Historial de versiones.
- Aprobación explícita antes de grabar.
- Validación de coherencia y seguridad.
- Generación de alternativas de redacción sin sustituir el consentimiento del usuario.

## 4. Grabación y archivos de voz

- Grabación desde micrófono móvil y escritorio cuando sea compatible.
- Importación desde almacenamiento del dispositivo.
- Prueba de micrófono y nivel de señal.
- Grabación por segmentos.
- Pausa, continuación, reproducción y regrabación individual.
- Guardado automático y recuperación ante interrupciones.
- Conservación del archivo original hasta que el usuario decida eliminarlo.

## 5. Producción de audio

- Reducción de ruido conservadora.
- Ecualización y nivelación.
- Compresión y limitación moderadas.
- Control de picos y detección de clipping.
- Pausas, fundidos y transiciones.
- Mezcla de música/ambiente autorizado.
- Automatización del volumen de fondo bajo la voz.
- Comparación antes/después.
- Vista previa antes de exportar.
- Procesamiento asíncrono con progreso y recuperación de errores.

El procesamiento debe preservar la identidad vocal y evitar transformaciones de voz no solicitadas.

## 6. Formatos y exportación

MVP: M4A/AAC y MP3.  
Etapa posterior: WAV y MP4 audiovisual.

Metadatos mínimos: título, fecha, duración, versión y formato. El usuario puede elegir nombre, portada y calidad cuando proceda.

## 7. Reproductor y biblioteca

- Reproducción, pausa, búsqueda temporal y control de volumen.
- Posición de escucha guardada.
- Favoritos y listas.
- Temporizador de apagado y fundido final.
- Controles del sistema y pantalla bloqueada.
- Reproducción en segundo plano.
- Descarga y reproducción offline.
- Importación y organización de archivos.
- Eliminación y exportación de datos.

El soporte de background audio debe probarse en dispositivos físicos y no inferirse de que funcione en navegador de escritorio.

## 8. Señales, seguimiento y refuerzo

- Registro de señales posthipnóticas voluntarias.
- Asociación de señal, contexto, respuesta y acción inicial.
- Sesiones completas y breves de refuerzo.
- Notas personales y registro de experiencia.
- Indicadores conductuales elegidos por el usuario.
- Revisión periódica configurable.
- Actualización de sugestiones con aprobación.
- Posibilidad de pausar, modificar o eliminar programas.

## 9. IA y servicios externos

- Capa de abstracción para proveedores de modelos.
- Plantillas locales como alternativa cuando no haya API.
- Variables de entorno y secretos fuera del repositorio.
- Registro de proveedor/modelo y versión para trazabilidad.
- Tratamiento de errores, límites de uso y costos.
- No usar voz o textos personales para entrenar modelos sin consentimiento separado y explícito.

## 10. Seguridad y datos

- Autenticación y control de acceso.
- Separación estricta entre usuarios.
- Cifrado en tránsito y protección del almacenamiento.
- Gestión de consentimientos.
- Eliminación de grabaciones y datos.
- Exportación de información.
- Política de retención transparente.
- Copias de seguridad y recuperación.
- Registro de eventos de seguridad sin guardar innecesariamente contenido íntimo.

## 11. Requisitos no funcionales

- Accesibilidad y diseño móvil primero.
- Rendimiento razonable en teléfonos de gama media.
- Procesamiento que no bloquee la interfaz.
- Manejo de mala conectividad.
- Guardado robusto de grabaciones.
- Compatibilidad documentada por plataforma.
- Pruebas unitarias, integración y extremo a extremo.
- Observabilidad y errores comprensibles.
- Arquitectura modular y mantenible.

## 12. Criterio transversal de aceptación

Ninguna función se considerará lista por tener únicamente una pantalla o botón. Debe ejecutar su operación real, manejar errores, persistir correctamente cuando corresponda y contar con pruebas adecuadas.
