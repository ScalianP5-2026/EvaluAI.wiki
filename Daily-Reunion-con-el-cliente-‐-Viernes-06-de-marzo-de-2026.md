# 📅 Daily / Reunión Cliente  

**Fecha:** 06/03/2026  
**Proyecto:** EvaluAI – IA y ROI en Formación  
**Tipo:** Reunión seguimiento cliente (SCALIAN)  

---

## 👥 Asistentes

**SCALIAN:**
- Sofía  
- Rafa  

**Factoría F5:**
- Nacho  
- Kiru  
- Bunty  
- Alfonso  

---

# 🧭 Resumen de la Reunión

## 1️⃣ Presentación del Dashboard (POC)

Se mostró el **Dashboard inicial como Prueba de Concepto (POC)**.

Se explicó que actualmente:

- Refleja **información estática**
- Está basado exclusivamente en los datos del dataset de encuestas
- No incluye aún:
  - Visualizaciones avanzadas
  - Gráficos dinámicos
  - Estética final ni colores corporativos

### 📊 Información mostrada actualmente

- Total empleados: 100
- Promedio motivación (M1–M4)
- Promedio autoeficacia (AE1–AE4)
- Promedio frecuencia uso IA
- Promedio edad
- Nivel integración IA
- Preferencia humano vs IA
- Distribuciones:
  - Frecuencia uso IA
  - Uso herramientas IA
  - Género
  - Departamento
  - Herramienta principal
- Correlaciones simples entre:
  - Uso IA vs motivación
  - Uso IA vs desarrollo talento
  - Uso IA vs autoeficacia
  - Uso IA vs antigüedad
  - Uso IA vs aceptación
- Insights automáticos basados en reglas

Se reforzó que el objetivo era **validar dirección**, no diseño final.

---

## 2️⃣ Validación y Control de Datos

Se comentó la necesidad de:

> Controlar / validar que los datos estén correctamente formateados antes de cargarlos en base de datos.

### 🔎 Nota técnica interna

Esto puede abordarse en dos niveles:

- **Antes de persistir en BD → Validación con Pydantic**
- Validación adicional en backend antes de insertar en Supabase

Recomendación:
✔ Validación con Pydantic en capa API  
✔ Validación estructural en carga CSV  

---

## 3️⃣ Temporalidad y ROI

Respecto a datos históricos / temporalidad:

- SCALIAN nos da **libertad total para proponer**
- No disponen (o no nos han compartido) datos antes/después
- Podemos diseñar nuestra propia propuesta de medición

### 🧠 Implicación estratégica

Tenemos margen para:

- Diseñar modelo T0 / T1 / T2
- Proponer sistema de medición ROI
- Incluir simulaciones predictivas
- Plantearlo incluso en formato consultoría

---

## 4️⃣ KPIs

- Podemos proponer KPIs adicionales
- No estamos limitados a los del dataset
- Libertad para diseñar modelo de impacto

---

## 5️⃣ Próximos inputs del cliente

SCALIAN enviará:

- 📚 Catálogo interno de cursos / módulos formativos
- 👩‍🏫 Catálogo o listado de mentores internos

Esto permitirá:

- Implementar RAG real en el chatbot
- Recomendaciones basadas en catálogo real
- Matching mentor–empleado
- Motor de recomendación más sólido

---

# 🎯 Próximo Objetivo (13/03/2026)

### Mostrar MVP con los 3 componentes conectados:

---

## 1️⃣ Dashboard

Objetivo:
- Dashboard dinámico
- Visualmente atractivo
- Gráficos reales
- Colores corporativos SCALIAN
- Métricas claras
- Visualización beneficio vs riesgo
- KPIs destacados

---

## 2️⃣ Chatbot Inteligente

Objetivo:
- Integrado con RAG (catálogo cursos + mentores)
- Recomendación personalizada real
- Plan de aprendizaje
- Estimación mejora basada en perfiles similares
- Estructura lista para métricas de impacto

---

## 3️⃣ NLP Opinion Analyzer

Objetivo:
- Análisis sentimiento
- Detección temas recurrentes
- Recomendaciones grupales, personales y generales
- Insights accionables
- Base para cálculo de impacto organizacional

---

# 🧠 Estrategia Acordada

- Centrarnos primero en MVP sólido
- Posteriormente ser ambiciosos (predictivo, ROI real, simulaciones)
- Libertad creativa con responsabilidad técnica
- Mantener foco en los 3 componentes del briefing

---

# 📌 Acciones Internas

- [ ] Implementar validación estructural de datos
- [ ] Definir modelo temporalidad (propuesta propia)
- [ ] Diseñar modelo ROI conceptual
- [ ] Integrar RAG con catálogos reales
- [ ] Mejorar dashboard visual
- [ ] Conectar componentes backend + frontend

---

# 🚀 Conclusión

La reunión ha sido positiva.

- Libertad total de propuesta
- Sin restricciones técnicas impuestas
- Cliente abierto a que diseñemos modelo ROI
- Próxima entrega más integrada y visual

Tenemos margen para elevar el proyecto a nivel profesional real.