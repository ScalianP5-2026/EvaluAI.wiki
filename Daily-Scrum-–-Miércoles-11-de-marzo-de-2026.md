# 📅 Daily Scrum – Reorganización del Proyecto

**Fecha:** 11/03/2026  
**Asistentes:** Ignacio, Bunty, Kiru y Alfonso  
**Tipo:** Reorganización estratégica interna  

---

## 🧩 Contexto

Se decide dividir el proyecto por bloques funcionales para:

- Trabajar en paralelo  
- Reducir dependencias cruzadas  
- Aumentar velocidad de desarrollo  
- Clarificar responsabilidades  

---

## 👥 Distribución de Responsabilidades

### 👤 Bunty — Validación y Calidad de Datos

- Validación en la carga de datos.  
- Control de formato y consistencia del dataset.  
- Limpieza y normalización de ficheros.  
- Conversión de catálogo de cursos y mentores de PDF a XLSX (realizado).  
- Garantizar integridad antes de persistir en BD.  

---

### 👤 Kiru — Chatbot Inteligente + RAG

- Implementación del chatbot.  
- Diseño del sistema RAG.  
- Integración con catálogo de cursos y mentores.  
- Recomendaciones personalizadas.  

---

### 👤 Ignacio — Autenticación y Seguridad

- Sistema de autenticación.  
- Gestión de sesiones.  
- Protección de endpoints.  
- Control de acceso por roles.  

---

### 👤 Alfonso — ML & NLP

- Desarrollo modelos ML:
  - Dependency Risk  
  - Dropout Risk  
  - Motivation Score  
  - Composite ROI  

- Desarrollo módulo NLP:
  - Sentiment analysis  
  - Topic modeling  
  - Executive insights  

- Integración backend + dashboard.  

---

## 🎯 Objetivo acordado

Construir arquitectura modular clara:

- Data Layer  
- ML Layer  
- NLP Analyzer  
- Chatbot Inteligente  
- Seguridad y roles  