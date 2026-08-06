# Arquitectura Técnica: Sistema de Lectura de Medidores Analógicos

## 1. Pipeline de Procesamiento de Imagen y Visión Computacional

```
[Captura Cámara Fija]
         │
         ▼
[1. Preprocesamiento & Alineación ROI]
 ├── CLAHE (Mejora de Contraste Adaptativo para baja luz / humedad)
 ├── Inpainting / Reducción de Brillo (Filtro Anti-Specular Reflection)
 └── Crop Fijo de ROI (Aprovechando montaje rígido de la cámara)
         │
         ▼
[2. Clasificador / Detector Custom de Rodillos (Sin OCR)]
 ├── Opción A: Detección de Rodillos + Clasificación por Rodillo (MobileNetV3 / ResNet-18)
 └── Opción B: Modelo Multitarea (Predecir N dígitos simultáneamente + grado de transición)
         │
         ▼
[3. Postprocesamiento & Lógica de Negocio]
 ├── Resolución de Rodillos en Transición (Dígito entre dos números)
 └── Estimación de Score de Certeza y Diagnóstico de Estado de Lente
```

## 2. Estrategia de Modelado (Sin OCR Tradicional)

En lugar de utilizar motores de OCR estándar (deseñados para texto plano sobre fondos blancos), la lectura de rodillos analógicos requiere:

1. **Tratamiento del Rodillo como Estado Continuo/Discreto:**
   - Cada rodillo muestra un dígito principal $d \in \{0, 1, ..., 9\}$ o una posición intermedia durante el arrastre mecánico.
   - La red clasificará la clase discreta $0-9$ o una regresión angular $\theta \in [0, 2\pi)$ que represente el ángulo exacto de la rueda del medidor.

2. **Detección de Transición de Rodillos:**
   - Si el rodillo de unidades está entre el 9 y el 0, el rodillo de decenas estará girando parcialmente. El postprocesamiento aplicará la regla mecánica de acarreo para evitar lecturas inconsistentes (p. ej., leer `0199` en lugar de `0200`).

---

## 3. Estrategia de Cuantización y Benchmark Edge vs. Nube

### Etapa 1: Inferencia Nube (Modelo FP32 / FP16)
- **Framework:** PyTorch / ONNX Runtime.
- **Formato:** Servicio FastAPI / gRPC liviano desplegable en contenedor Docker.
- **Objetivo:** Garantizar máxima precisión inicial con consumo mínimo de RAM/CPU.

### Etapa 2: Cuantización (INT8)
- **Técnicas de Cuantización:**
  - *Post-Training Quantization (PTQ):* Conversión directa a INT8 usando un conjunto de calibración de imágenes.
  - *Quantization-Aware Training (QAT):* Si la pérdida de precisión en PTQ supera el $1\%$.
- **Motores de Inferencia Edge:** ONNX Runtime Mobile, TensorFlow Lite o TensorRT (según hardware de la cámara).

### Etapa 3: Benchmark Comparativo
Se evaluarán las siguientes métricas en un informe comparativo:

| Métrica | Nube (Cloud API) | Edge Cuantizado (INT8) |
|---|---|---|
| Latencia Total | Captura + Red (~300-800ms) | Local (<50ms) |
| Consumo de Ancho de Banda | ~100-300 KB / imagen | ~20 Bytes / lectura JSON |
| Uso de RAM / CPU | Servidor escalable | Recurso restringido en dispositivo |
| Precisión en Lectura | Baseline (100%) | Tolerancia $\ge 99\%$ del baseline |
