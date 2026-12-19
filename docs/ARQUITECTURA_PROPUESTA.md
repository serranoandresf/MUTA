# Arquitectura propuesta — decisiones por validar

## 1. Objetivo arquitectónico

La arquitectura debe privilegiar grabación fiable, edición por segmentos, procesamiento de audio, almacenamiento privado, biblioteca offline y reproducción móvil en segundo plano. La decisión final de stack se tomará después de una prueba técnica de audio y de reproducción en iOS/Android.

## 2. Principios

- Separar interfaz, lógica de negocio, persistencia y procesamiento multimedia.
- Mantener un dominio metodológico independiente del proveedor de IA.
- No depender de un único proveedor externo para funciones básicas.
- Preferir procesamiento local cuando sea viable y seguro.
- Utilizar procesamiento backend para trabajos pesados o incompatibles con dispositivos.
- Conservar originales y procesados como activos distintos.
- Diseñar tareas de audio como trabajos recuperables y observables.
- Diseñar offline-first para archivos descargados y biblioteca local.

## 3. Superficies de producto previstas

1. **Web/PWA:** catálogo, personalización, administración, revisión de guiones y biblioteca.
2. **Aplicación móvil:** grabación, importación, biblioteca local, descargas, reproductor y capacidades nativas de audio en segundo plano.
3. **Backend/API:** usuarios, programas, mapas, guiones, historial, sincronización, autorizaciones y administración.
4. **Worker de audio:** limpieza, nivelación, mezcla, ensamblaje, exportación y miniaturas/visualizadores.
5. **Adaptador IA:** generación estructurada, validación, versionado y trazabilidad de modelos.

## 4. Decisión móvil crítica

Una PWA puede cubrir parte de la experiencia, pero no debe asumirse que garantiza reproducción consistente en segundo plano, controles de pantalla bloqueada y ciclo de vida multimedia en todas las versiones de iOS y Android.

Antes de elegir la tecnología, realizar una prueba comparativa de:

- PWA instalada.
- Aplicación híbrida con integración nativa de audio.
- Aplicación nativa o multiplataforma con módulos nativos.

La opción elegida debe demostrar background playback, MediaSession/controles del sistema, interrupciones de audio, auriculares, temporizador, offline y recuperación tras suspensión en dispositivos reales.

## 5. Pipeline de audio

Pipeline lógico propuesto:

1. Captura/importación.
2. Validación de formato y duración.
3. Análisis de ruido, nivel y saturación.
4. Preprocesamiento conservador.
5. Edición de silencios y pausas aprobadas.
6. Procesamiento vocal.
7. Mezcla con música/ambiente autorizado.
8. Normalización y control de picos.
9. Renderizado del archivo final.
10. Verificación técnica y reproducción de vista previa.
11. Exportación y almacenamiento.

El motor debe conservar una configuración reproducible por versión para poder volver a generar una sesión.

## 6. Dominio de datos inicial

Entidades previstas:

- User, Profile, Preference, Consent.
- Program, Category, ProgramVersion.
- PersonalizationResponse, TransformationMap.
- Script, ScriptVersion, ScriptBlock.
- Recording, RecordingTake, AudioAsset.
- ProductionProfile, AudioJob, AudioRender.
- Trigger, TriggerResponse.
- ListeningSession, PracticeLog, ProgressMetric.
- Backup, SyncState, AuditEvent.

Cada activo de voz debe tener propietario, origen, consentimiento, política de retención y estado de procesamiento.

## 7. Integración de IA

La IA recibe datos estructurados aprobados por el usuario y devuelve objetos validados: mapa, guion, bloques, señales y sugerencias de revisión. La generación nunca debe escribir directamente en el catálogo publicado ni reemplazar guiones aprobados sin confirmación.

Los prompts, plantillas, versión del modelo y validadores deben estar versionados. El sistema debe poder funcionar con plantillas locales si el proveedor no está disponible.

## 8. Preguntas técnicas pendientes

- ¿Qué stack ofrece el mejor equilibrio entre iOS/Android y web?
- ¿Qué motor de grabación permite recuperación robusta en cada plataforma?
- ¿Qué operaciones de audio pueden realizarse localmente sin degradar calidad?
- ¿Qué trabajos deben pasar a una cola backend?
- ¿Qué proveedor de almacenamiento permite cifrado, descargas y políticas de retención adecuadas?
- ¿Qué base de datos conviene según sincronización, costos y aislamiento por usuario?
- ¿Qué proveedores de IA son adecuados en costo, privacidad y salida estructurada?

Las decisiones se registrarán como ADR una vez que exista una prueba técnica comparativa. Esta propuesta no es todavía una selección de tecnologías definitiva.
