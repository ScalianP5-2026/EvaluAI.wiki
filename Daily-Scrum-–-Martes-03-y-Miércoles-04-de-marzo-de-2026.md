# Daily Scrum – Martes 03 y Miércoles 04 de marzo de 2026

**Fecha:** 03/03/2026  y 04/03/2026
**Tipo:** Organización técnica + Base de datos + Infraestructura inicial  

---

## Tema principal

Diseño de arquitectura de datos e inicio de implementación técnica.

---

## Trabajo realizado

### 🗄️ Base de Datos (Supabase + PostgreSQL)

Se divide el equipo en dos líneas principales:

### 🔹 Línea 1 – Backend / Base de Datos

- Diseño del modelo inicial de base de datos conforme al dataset definitivo (100 empleados ficticios).
- Creación de primeras tablas en Supabase (PostgreSQL).
- Definición de estructura alineada con:
  - 24 ítems psicológicos.
  - Variables de uso IA.
  - Identificador anonimizado.
- Configuración de entorno Supabase.
- Gestión de accesos para el resto del equipo.
- Desarrollo inicial de scripts de carga.
- Contenerización básica del entorno mediante Docker.

Objetivo técnico:
Permitir que:
- El formulario añada automáticamente nuevas filas.
- Se puedan cargar nuevos empleados vía CSV.
- El sistema escale dinámicamente con nuevos datasets.

---

### 🔹 Línea 2 – Chatbot + Estrategia Analítica

- Análisis inicial de arquitectura para chatbot inteligente.
- Identificación preliminar de KPIs potenciales para:
  - Medición del impacto de la formación.
  - Estimación indirecta de ROI formativo.
- Trabajo conceptual sobre redefinición del problema central:

> Dificultad real de las empresas para medir el ROI en formación y falta de escucha activa del empleado.

Se empieza a estructurar la propuesta de valor:

- Los KPIs servirán como mecanismo de feedback continuo.
- Se busca conectar sentimiento + desempeño + uso de IA.
- Se orienta el sistema a facilitar la toma de decisiones estratégicas.

---

## Estado actual

- Base de datos operativa en entorno Supabase.
- Tablas iniciales creadas.
- Accesos configurados.
- Estructura lista para comenzar integración con dashboard.

---

## Próximos pasos

- Finalizar modelo de datos definitivo.
- Conectar dashboard a Supabase.
- Definir KPIs mínimos para MVP.
- Avanzar en arquitectura del chatbot.