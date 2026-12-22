# Problema 6 · Derivaciones: clasificar y priorizar con IA

**Datos 100 % ficticios. No es una herramienta clínica ni una decisión automática.**

## 1. Objetivo y decisiones de diseño

El componente propone una de seis especialidades, una prioridad, una explicación breve y confianza. La decisión final siempre la toma una persona. Ante dudas o señales de alarma se prioriza la revisión humana.

- Regla simple de palabras clave: referencia obligatoria; no es candidata a selección.
- ML: TF-IDF con palabras y bigramas, stop words aprendidas solo en el entrenamiento, 11 variables binarias extraídas del texto seguro y dos regresiones logísticas balanceadas. Las reglas no reemplazan etiquetas; se concatenan a la matriz de entrada y se vuelven a aplicar como salvaguardas tras la predicción.
- MedGemma 2 E4B: ejecución local en Ollama, guía ficticia y tres ejemplos few-shot (uno por urgencia), JSON estructurado, validación de evidencia y guardia de urgencia. No se reentrenan sus pesos.
- La columna oficial senal_de_alarma no se utiliza como variable de entrada; las 11 señales se calculan también para los 80 casos sin etiqueta.
- Confianza ML: baja si hay revisión, destino dudoso, discrepancia con las reglas o probabilidad máxima inferior a 0,35; media en otros casos. MedGemma declara alta/media/baja, y se reduce a baja si la guardia cambia la urgencia o requiere revisión. Respaldo: 0,25 (0 para vacío). No son probabilidades calibradas ni directamente comparables.

## 2. Metodología de evaluación

Se utilizan las 40 etiquetas oficiales: 8 Urgentes, 14 Preferentes y 18 Regulares. Validación cruzada estratificada de 5 pliegues (32 train / 8 test), semilla 42, mismos casos de test para ambos candidatos. TF-IDF y la selección de demostraciones few-shot usan solo train en cada pliegue. Los 80 restantes no tienen verdad oficial; se procesan con ML ajustado a las 40 etiquetas y MedGemma con ejemplos de esas 40.

F1 macro de urgencia pondera por igual Urgente, Preferente y Regular; Revisión humana es abstención y cuenta como error para F1. La seguridad se mide de forma separada: Urgente o Revisión humana para una Urgente real es seguro según la guía; Preferente o Regular no lo es. La especialidad se mide por accuracy.

## 3. Resultados obtenidos en esta ejecución

| Modelo | F1 macro urgencia | Accuracy urgencia | Accuracy especialidad | Urgentes seguras | Urgente a Regular | Urgente a Preferente | Revisiones (40) | Respaldos (120) |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| ML con reglas en entrenamiento | 0.9591 | 92.5% | 95.0% | 8/8 | 0 | 0 | 2 | 0 |
| Regla simple | 0.6897 | 70.0% | 92.5% | 7/8 | 1 | 0 | 0 | 0 |
| MedGemma 2 E4B few-shot | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | Pendiente | 4 |

ML antes de salvaguardas: F1 macro 0.9786; accuracy especialidad 95.0%.
MedGemma: estado parcial; respuestas HTTP 119/120; propuestas aceptadas como LLM 116/120.
No se reporta F1 de MedGemma: los respaldos no son resultados reales del LLM. Sus propuestas de respaldo se conservan con origen explícito en las tablas de auditoría.

## 4. Selección y archivo de salida

Se exige: ejecución completa, 120 propuestas válidas, 8/8 urgentes protegidas y cero Urgente a Regular. Se ordena por F1 macro, accuracy de especialidad, menos respaldos y menos revisiones. La regla simple no compite. Si un LLM solo genera respaldos, no es elegible.
- Estado: comparación parcial; no se proclama ganador definitivo entre los dos.
- Seleccionado: ML con reglas en entrenamiento.
- CSV: salida.csv.
- Columnas exactas: derivacion_id, especialidad, urgencia, explicacion, confianza.
- Las 40 predicciones son OOF y las 80 restantes son inferencias nuevas. El resultado no autoriza una decisión automática.

## 5. Tres errores observados y mejoras

- **DER-052 — ML con reglas en entrenamiento**: real Otra / Regular; propuesta Cardiología / Revisión humana. Dato: «Control anual de colesterol elevado, sin síntomas». destino ambiguo o sin evidencia suficiente. Validar humanamente. **Análisis:** Abstención por destino incierto con especialidad discrepante; revisar evidencia y ejemplos de destino.
- **DER-103 — ML con reglas en entrenamiento**: real Salud mental / Preferente; propuesta Salud mental / Regular. Dato: «Ánimo bajo y poco sueño desde hace dos meses, sin». propuesta ML; sin alarma explícita detectada. Validar humanamente. **Análisis:** La ventana de negación de 36 caracteres bloquea una dificultad afirmada; criterio_preferente no se activa. Delimitar cláusulas y probar en casos nuevos.
- **DER-106 — ML con reglas en entrenamiento**: real Cardiología / Regular; propuesta Otra / Revisión humana. Dato: «Solicita certificado de aptitud para actividad física, sin síntomas». destino ambiguo o sin evidencia suficiente. Validar humanamente. **Análisis:** Abstención por destino incierto con especialidad discrepante; revisar evidencia y ejemplos de destino.

## 6. Las 80 derivaciones sin etiqueta

- ML: 80 propuestas nuevas; MedGemma: 78/80 propuestas aceptadas como LLM.
- Acuerdo de urgencia: 77/78; acuerdo de especialidad: 73/78.
- No se calcula accuracy para las 80; concordancia no es acierto. Las distribuciones incluyen respaldos identificados.

## 7. Pruebas de aceptación

- **CA1:** CUMPLE en 40 etiquetas: 8/8 urgentes protegidas; no valida seguridad clínica.
- **CA2:** 10 registros con PII detectada antes; 0 residuos por patrones; 120 payloads revisados; 360 propuestas sin coincidencias.
- **CA3:** 360 propuestas de textos no vacíos con evidencia literal, listas cerradas y máximo 30 palabras.
- **CA4:** CUMPLE en prueba de fallo de transporte; regla simple con salvaguarda y respaldo marcado. Validación de JSON correcto/incorrecto probada.
- **CA5:** Se documentan métricas y 3 errores observados en el README.
- **Pruebas de borde:** Texto vacío y ambiguo: Revisión humana.

## 8. Resguardos de privacidad

- Se detectan teléfonos, correos, RUT con dígito verificador incluso inválido y nombres en formatos conocidos; se sustituyen antes de cualquier vectorización o prompt.
- El texto original se elimina del DataFrame de trabajo. Se comprueban los 120 payloads del LLM y todas las propuestas exportadas. No se guardan respuestas crudas ni prompts en checkpoints.
- Ollama se inicia en loopback con OLLAMA_NO_CLOUD=1; las consultas no usan proxies, redirecciones ni endpoints de inferencia externos. Los pesos se descargan por internet.
- Colab es infraestructura cloud: solo ejecutar este desafío con datos ficticios. Los regex no garantizan eliminar todas las PII de documentos reales; sería necesario NER, controles de acceso, auditoría y entorno autorizado.

## 9. Costo y reproducibilidad

- Costo directo de API: **USD 0 por derivación** para ML y MedGemma local. No incluye hardware, electricidad, almacenamiento ni una eventual suscripción de Colab.
- ML corre en CPU; para MedGemma se recomienda T4 y se ejecuta de forma secuencial. El tiempo depende del hardware, carga y checkpoints; no se extrapola desde una instalación.
- Respuestas reales MedGemma en esta ejecución (incluye checkpoints): 119; segundos de nuevas consultas: 363.3.
- El notebook contiene todo el código. Requiere el ZIP original, dependencias habituales de Colab y Ollama para el LLM. Se conserva semilla, digest del modelo cuando disponible, hash de corpus/guía y versiones en metadatos.json.

## 10. Límites y siguiente paso

- Solo 40 etiquetas y 8 urgentes; los resultados no demuestran seguridad clínica ni generalización.
- Las reglas y la guía se relacionan estrechamente con las etiquetas y fueron desarrolladas con conocimiento previo de este corpus; hay riesgo de sobreajuste por diseño. Los pliegues evitan fuga directa de etiquetas, pero no constituyen test independiente. Se debe congelar la solución y evaluar con nuevas derivaciones ficticias etiquetadas.
- Las negaciones tienen alcance aproximado, las señales pueden omitir paráfrasis y la especialidad puede ser ambigua. La confianza no está calibrada. Ante dudas, revisión humana.
- El LLM puede producir una evidencia no literal, un JSON inválido o categorías incorrectas; se valida y registra respaldo.
- La regla de respaldo es explícita y conservadora; si falla el servicio, el componente sigue funcionando.

## 11. Archivos generados

- metricas.csv, predicciones_40_oof.csv, predicciones_80.csv, concordancia_80.csv.
- errores_modelos.csv, errores_por_especialidad.csv, ejemplos_errores.csv, coeficientes_reglas.csv.
- metadatos.json, pruebas_aceptacion.json, formato_salida.md, guia_urgencia.md, LEEME.txt.
- README.md y salida.csv (o salida_provisional.csv, según estado).
# desafio6_ucchristus
