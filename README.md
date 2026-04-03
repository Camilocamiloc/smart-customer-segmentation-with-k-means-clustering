# Segmentación Inteligente de Clientes (RFM-E + K-Means)

## Descripción

Este proyecto desarrolla un modelo de segmentación de clientes basado en comportamiento transaccional, utilizando un enfoque **RFM extendido (RFM-E)** y clustering no supervisado.

El objetivo es identificar perfiles de clientes que permitan optimizar:

* Estrategias comerciales
* Retención (churn)
* Estabilidad operativa del sistema

---

## Problema de negocio

Las entidades financieras suelen perder clientes sin entender claramente la causa:

* ¿Falta de interés?
* ¿Problemas técnicos en la plataforma?

Este modelo permite diferenciar entre:

* Clientes que **no quieren usar el servicio**
* Clientes que **quieren usarlo pero fallan en el intento**

---

## Metodología

### 1. Ingeniería de variables (RFM-E)

Se construyeron las siguientes métricas:

* **Recencia**: Días desde la última transacción
* **Frecuencia**: Número promedio de transacciones
* **Monto**: Valor promedio mensual transaccionado
* **Errores (E)**: Tasa de fallos en transacciones

Además:

* Distribución de uso por canal
* Intensidad transaccional mensual

---

### 2. Modelado

* Escalamiento con StandardScaler
* Clustering con K-Means
* Evaluación con:

  * Método del codo (Inertia)
  * Silhouette Score

---

### 3. Selección de modelo

Se evaluaron múltiples valores de K:

| K | Silhouette Score |
| - | ---------------- |
| 2 | 0.38             |
| 3 | 0.40             |
| 4 | 0.40             |
| 8 | 0.44        |

Se selecciona **K=3** por interpretabilidad de negocio.

---

## Resultados

Se identificaron los siguientes perfiles:

### 🏢 Cuenta Corporativa

* Alto volumen y frecuencia
* Bajo nivel de errores
  👉 Clientes estratégicos (B2B)

### 💳 Cliente Fiel

* Uso recurrente
* Baja fricción
  👉 Objetivo: fidelización

### ⚠️ Fuga Crítica

* Alta recencia (inactividad)
* Alta tasa de errores
  👉 Riesgo por fallos técnicos


---

## Impacto de negocio

Este modelo permite:

* Detectar churn por fallas del sistema (no por desinterés)
* Priorizar mejoras tecnológicas
* Diseñar estrategias diferenciadas por segmento

---

## Visualización

Se utilizó PCA para visualizar los clusters en 2D.

---

## Stack Tecnológico

* Python
* Pandas
* Scikit-learn
* Matplotlib

---

## Nota sobre los datos

La información utilizada ha sido anonimizada debido a su naturaleza confidencial.
