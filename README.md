# Segmentación de Clientes con K-Means (RFM)

De Literatura a Ciencia de Datos.  
Trabajo donde la estrategia, la creatividad y la analítica convergen.

---

## Descripción

Este proyecto realiza una segmentación de clientes utilizando el enfoque RFM (Recency, Frequency, Monetary) y el algoritmo K-Means.

El objetivo es identificar distintos perfiles de clientes en función de su comportamiento de compra, para apoyar estrategias de negocio como retención, fidelización y crecimiento.

---

## Dataset
https://drive.google.com/drive/folders/1lyyw7cvpYxAelUkgN5qTJgK6R-NP_yXB?usp=sharing

Se utilizó el dataset **Online Retail**, con información de transacciones comerciales.

- 541,909 registros  
- 8 variables  
- Variables clave: InvoiceNo, InvoiceDate, CustomerID, Quantity, UnitPrice, Country  

Se detectaron:

- 135,080 registros sin CustomerID (no útiles para segmentación)  
- Valores nulos en Description (no críticos)  
- Necesidad de filtrar valores negativos (devoluciones o errores)  

---

## Metodología

### 1. Limpieza de datos

- Eliminación de registros sin CustomerID  
- Filtrado de Quantity y UnitPrice positivos  
- Preparación de datos para análisis RFM  

---

### 2. Construcción de métricas RFM

Se calcularon tres indicadores clave:

- **Recency**: días desde la última compra  
- **Frequency**: número de compras por cliente  
- **Monetary**: gasto total por cliente  

Ejemplo:

- Recency promedio: ~91 días  
- Frequency promedio: ~5 compras  
- Monetary promedio: ~$1,898  

---

### 3. Análisis exploratorio

- Distribución de Recency: la mayoría de clientes compró recientemente  
- Distribución de Frequency: la mayoría compra pocas veces  
- Distribución de Monetary: altamente sesgada (pocos clientes gastan mucho)  

---

### 4. Modelado con K-Means

- Aplicación de K-Means con **4 clusters**  
- Uso del método del codo (Elbow Method) para validación  
- Clustering independiente para:
  - Recency  
  - Frequency  
  - Monetary  

Los clusters se ordenaron para mantener coherencia interpretativa.

---

### 5. Score de segmentación

Se construyó un score combinando:
SCORE = Recency_cluster + Frequency_cluster + Monetary_cluster


Con base en este score, se definieron segmentos:

- Low-Value  
- Average  
- Potential  
- High-Value  

---

## Resultados

Distribución de clientes:

- Average: ~72%  
- Low-Value: ~26%  
- Potential: ~1.1%  
- High-Value: ~0.18%  

---

## Interpretación de negocio

### Low-Value
- Baja frecuencia, bajo gasto, alta recencia  
- Clientes inactivos  
- Estrategia: reactivación o depuración  

### Average
- Comportamiento intermedio  
- Estrategia: incentivar mayor frecuencia y gasto  

### Potential
- Clientes recientes con buen gasto  
- Estrategia: fidelización y crecimiento  

### High-Value
- Alta frecuencia y alto gasto  
- Clientes más valiosos  
- Estrategia: retención, programas VIP  

---

## Hallazgos clave

- Existe relación inversa entre recencia y gasto  
- Clientes frecuentes tienden a gastar más  
- Pocos clientes generan gran parte de los ingresos  
- La segmentación RFM permite diferenciar claramente perfiles de valor  

---

## Visualizaciones

- Histogramas de Recency, Frequency y Monetary  
- Gráficos de dispersión:
  - Monetary vs Recency  
  - Monetary vs Frequency  

---

## Tecnologías utilizadas

- Python (Pandas, NumPy, Scikit-learn)  
- Visualización (Matplotlib, Seaborn)  

---

## Contenido del proyecto

En este repositorio encontrarás:

- Notebook principal con todo el análisis  
- Visualizaciones de distribución y segmentación  
- Implementación de K-Means  
- Resultados de segmentación  

---

## Autor

Emmanuel Mata  
📩 emmanuelmata111@gmail.com
