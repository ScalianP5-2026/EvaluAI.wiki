# 🟦 Sprint 3 – Integración Total, Coherencia Estratégica y Demo Ready

**Periodo:** 13/03/2026 – 20/03/2026  
**Objetivo:** Integración completa del sistema + coherencia matemática de KPIs + narrativa estratégica sólida para demo final  

---

# 🧠 Contexto

Tras la validación positiva del MVP, entramos en fase crítica.

Ya no se trata de añadir funcionalidades aisladas, sino de:

- Consolidar el sistema como producto coherente.
- Asegurar consistencia matemática de indicadores.
- Garantizar que la información mostrada no sea contradictoria.
- Integrar completamente ML + NLP + Chatbot + Backend + Frontend.
- Preparar una versión robusta para la entrega final.

El foco ahora es:

- Integración real entre capas.
- Coherencia matemática de índices.
- Consistencia entre módulos.
- Claridad estratégica en narrativa.
- Evitar contradicciones o interpretaciones erróneas.

---

# 🎯 Objetivos Estratégicos del Sprint 3

---

## 1️⃣ Integración Completa del Sistema

Unificar definitivamente:

- Autenticación
- Backend API
- ML Layer
- NLP Layer
- Chatbot + RAG
- Dashboard
- Frontend (i18n + visualización)

El sistema debe comportarse como una única plataforma integrada, no como módulos independientes.

---

## 2️⃣ Auditoría de Índices y KPIs (Prioridad Absoluta)

Revisión exhaustiva de:

- Fórmulas de cálculo en backend
- Fórmulas utilizadas en notebooks
- Cálculos mostrados en dashboard
- Normalizaciones aplicadas
- Umbrales (thresholds)
- Escalas (0–1 vs 1–7 vs porcentajes)
- Inversiones de ítems

Validar que:

- Un mismo índice tenga exactamente la misma fórmula en todos los módulos.
- No existan dobles cálculos inconsistentes.
- No se mezclen escalas sin normalización previa.
- No haya KPIs derivados de datos sintéticos sin indicarlo.
- Los valores mostrados sean interpretables y defendibles.

Objetivo clave:  
Evitar dar información incorrecta o mal interpretada.

---

## 3️⃣ Rediseño Estratégico del Módulo NLP

Convertir NLP en módulo analítico real.

### Implementar:

- KPI Cards estratégicas (High Risk %, Avg Score, Top Topic, etc.)
- Conexión ML ↔ NLP
- Radar organizacional
- Tabla ejecutiva de temas
- Insight estructurado en:
  - Estado actual
  - Riesgos detectados
  - Oportunidades
  - Recomendaciones estratégicas

### Revisar:

- Nomenclatura de índices (evitar términos clínicos ambiguos).
- Coherencia entre gráficos y narrativa textual.
- Interpretación organizacional (no clínica).

---

## 4️⃣ Coherencia ML ↔ NLP

Verificar que:

- El riesgo de dropout y el riesgo conductual NLP no se contradigan.
- Las correlaciones mostradas tengan sentido estadístico.
- El radar organizacional represente métricas comparables.
- No se mezclen indicadores de distinta naturaleza sin aclaración.

Objetivo:
Que el sistema cuente una historia coherente.

---

## 5️⃣ Validación del Dataset y Columnas

Confirmar que las columnas coincidan en:

- Base de datos
- Dataset original
- Dataset enriquecido
- Scripts ML
- Endpoints backend

Evitar:

- Dependencia de columnas sintéticas no presentes en producción.
- Inconsistencias de naming.
- Cálculos distintos según fuente.

La base de datos debe ser la fuente de verdad.

---

## 6️⃣ Estado del Chatbot + RAG

Actualmente el sistema implementa un **RAG avanzado estructurado**, no un Agentic RAG completo.

### Características actuales:

- Recuperación basada en catálogo de cursos y mentores.
- Recomendaciones personalizadas.
- Integración con resultados ML.
- Generación condicionada por perfil.

No existe todavía:

- Orquestación multi-agente.
- Planificación autónoma de tareas.
- Razonamiento iterativo multi-step.
- Herramientas encadenadas con memoria estructural compleja.

Conclusión:
Estamos en un **RAG avanzado contextual**, no en un Agentic RAG.

Para este proyecto y el alcance actual, es suficiente y coherente.

---

## 7️⃣ Evaluación de Temporalidad (si el tiempo lo permite)

Diseñar propuesta conceptual:

- Modelo T0 / T1 / T2
- Medición de impacto longitudinal
- Simulación con dataset sintético
- Diseño de indicadores de mejora

No es obligatorio implementarlo completamente en Sprint 3,
pero sí dejar diseño sólido documentado.

---

# 📦 Entregables Esperados al Final del Sprint 3

- Sistema completamente integrado.
- KPIs auditados y validados matemáticamente.
- Fórmulas documentadas.
- Dashboard coherente.
- NLP convertido en módulo estratégico real.
- Chatbot alineado con ML y NLP.
- Lista clara de tareas para Sprint 4.

---

# 🚧 Riesgos Actuales

- Dataset pequeño limita robustez estadística.
- Modelos pueden requerir reentrenamiento con mayor muestra.
- Notebook NLP aún pendiente de convertir a pipeline productivo.
- Posibles inconsistencias detectables en auditoría de índices.

---

# 🔥 Prioridad Absoluta del Sprint 3

No añadir funcionalidades complejas nuevas.

Prioridad:

1. Coherencia matemática.
2. Integración total.
3. Claridad estratégica.
4. Robustez en demo final.

---

# 📌 Transición a Sprint 4

Sprint 4 será exclusivamente:

- Corrección de bugs.
- UX refinado.
- Tests completos.
- Ensayo de demo.
- Preparación de storytelling final.

No se añadirán nuevas funcionalidades estructurales.