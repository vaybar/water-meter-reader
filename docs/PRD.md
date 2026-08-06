# Product Requirement Document (PRD)
## Sistema de Lectura Automática de Medidores de Agua Analógicos mediante Visión Computacional

**Versión:** 0.3 (Simplificación de Dataset por Carpetas - Fase 1)  
**Estado:** Aprobado Inicialmente  
**Fecha:** Agosto 2026  

---

## 1. Visión General del Producto
El objetivo del proyecto es desarrollar un sistema de **Visión Computacional y Clasificación por Deep Learning** (sin librerías de OCR tradicionales) para interpretar automáticamente el valor de **medidores de agua analógicos con rodillos giratorios**, utilizando imágenes capturadas por una **cámara fija (dispositivo Edge/IoT)**.

---

## 2. Alcance por Fases

### Fase 1: Prototipo Base & Clasificación Directa
- **Dataset por Carpetas:** Estructura simple organizada por dígitos (`0/`, `1/`, ..., `9/`) con imágenes recortadas de cada rodillo.
- **Modelo:** Red Neuronal Clasificadora de 10 clases (e.g. MobileNetV3 / ResNet-18).
- **Procesamiento:** Inferencia liviana en la Nube sobre el conjunto de recortes de rodillo.

### Fase 2: Cuantización & Casos Complejos (Diferida)
- **Casos Límite:** Tratamiento de dígitos intermedios / rodillos en transición parcial entre dos números.
- **Cuantización:** Conversión del modelo a formato INT8 / FP16 (ONNX / TFLite) para benchmark comparativo Nube vs. Edge.

---

## 3. Requisitos Funcionales (Fase 1)

- **RF-01 Recorte / ROI:** Selección de la franja de rodillos desde la imagen de la cámara fija.
- **RF-02 Clasificación de Dígito por Rodillo:** Clasificación de cada recuadro de rodillo dentro de las clases de carpeta $0-9$.
- **RF-03 Agregación de Lectura:** Concatenación de la predicción de cada rodillo para obtener el valor numérico total del medidor.

---

## 4. Requisitos No Funcionales

- **Consumo Mínimo de Cómputo:** Clasificador liviano de 10 clases con baja demanda de memoria y CPU.
- **Estructura Simple:** Ingesta directa sin necesidad de herramientas o archivos de etiquetado complejos.
