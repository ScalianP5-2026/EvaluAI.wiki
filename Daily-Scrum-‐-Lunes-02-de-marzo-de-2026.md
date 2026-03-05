# Daily Scrum 

**Fecha:** Lunes 02 de marzo de 2026
**Tipo:** Seguimiento técnico – Definición final del instrumento y dataset  

---

## Contexto

Tras la sesión inicial del 27/02/2026, el equipo de desarrollo envía el sábado 28/02 un correo con dudas técnicas relativas a:

- Cálculo de índices compuestos.
- Estructura definitiva del cuestionario.
- Escalas y codificación de variables.
- Identificador de empleado y protección de datos.

Se recibe respuesta formal con:

- Enlace al cuestionario definitivo.
- Dataset Excel actualizado (estructura final).
- Definición completa del instrumento.
- Confirmación de estabilidad metodológica.

---

## 1️⃣ Cuestionario Definitivo

Enlace oficial:

https://forms.office.com/Pages/ResponsePage.aspx?id=LddEgxviWki5oVIHjnkBDog7Y7_D3QlAg5gidoXNFWpUNVlXRTlNRVNNUERYTTZYV1A2UzVMS1E1My4u

Confirmaciones clave:

- Número definitivo de ítems: **24**
- Escalas definitivas: **6**
- No habrá modificaciones durante la recogida real de datos.
- Estructura estable para desarrollo.

---

## 2️⃣ Estructura del Instrumento

El instrumento consta de **24 ítems psicológicos**, distribuidos en 6 escalas:

### 🔹 Aceptación Tecnológica
- Ítems: AT1–AT4
- Cálculo: media de los 4 ítems
- Rango: 1–7

### 🔹 Autoeficacia Digital
- Ítems: AE1–AE4
- Cálculo: media de los 4 ítems

### 🔹 Motivación hacia la Formación
- Ítems: M1–M4
- Cálculo: media de los 4 ítems

### 🔹 Experiencia de Aprendizaje
- Ítems: E1–E4
- Cálculo: media de los 4 ítems

### 🔹 Desarrollo del Talento Percibido
- Ítems: D1–D4
- Cálculo: media de los 4 ítems

### 🔹 Uso Crítico vs Dependencia Tecnológica
- Ítems: C1–C4
- Los ítems **C3 y C4 son invertidos**.

### 🔹Fórmula de inversión:
- valor_invertido = 8 - valor_original

### 🔹Cálculo final de la escala:
- Media (C1 + C2 + C3 invertido + C4 invertido)

Una puntuación alta indica mayor dependencia tecnológica.

---

## 3️⃣ Índices Globales

### 🔸 Índice Impacto Psicológico IA
Media de:

- Aceptación
- Autoeficacia
- Motivación
- Experiencia
- Desarrollo

(No incluye la escala de Dependencia)

### 🔸 Índice Riesgo Dependencia
Corresponde directamente a la puntuación de la escala Dependencia.

---

## 4️⃣ Requisitos del Dataset Definitivo

El dataset final debe:

- Incluir los 24 ítems individuales (escala 1–7).
- Incluir variables sociodemográficas y de uso de IA.
- No contener índices precalculados.
- Permitir que los índices se generen automáticamente en backend.

Se recibe Excel de referencia con 100 registros ficticios para modelado y pruebas.

---

## 5️⃣ Escalas y Codificación Confirmadas

### Escala Likert psicológica (1–7)
1 = Totalmente en desacuerdo  
7 = Totalmente de acuerdo  

### Frecuencia de uso IA (1–5)
1 = Nunca  
2 = Rara vez  
3 = A veces  
4 = Frecuentemente  
5 = Muy frecuentemente  

### Nivel de integración IA (1–5)
1 = No integrada  
2 = Uso puntual  
3 = Uso complementario  
4 = Uso frecuente estructural  
5 = Totalmente integrada en la formación  

Se confirma que el sistema debe trabajar exclusivamente con **valores numéricos**.

---

## 6️⃣ Protección de Datos

- Datos anonimizados desde origen.
- Identificador alfanumérico sin vínculo directo a datos personales.
- Cumplimiento RGPD desde el diseño.

---

## 7️⃣ Impacto Técnico para el Proyecto

- Confirmado que los índices se calcularán en backend.
- Se elimina cualquier lógica basada en índices precalculados.
- Se diseñará pipeline automático para:
  - Inversión de ítems C3 y C4.
  - Cálculo de escalas.
  - Cálculo de índices globales.
- Dataset queda metodológicamente validado para Sprint 1.

---

## Próximos pasos

- Validación técnica del Excel recibido.
- Diseño definitivo del modelo de datos.
- Implementación del motor de cálculo automático.
- Inicio del Sprint 1 (Dashboard + analítica descriptiva).

