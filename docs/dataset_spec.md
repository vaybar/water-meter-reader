# Especificación de Dataset: Clasificación por Carpetas (Fase 1)

## 1. Estructura de Clasificación por Carpetas (Fase 1)

Para mantener la simplicidad y acelerar la primera versión del prototipo, el dataset se estructurará organizando los recortes de los rodillos directamente en **carpetas etiquetadas por dígito** ($0$ al $9$).

```
data/
├── train/
│   ├── 0/                    # Fotografías de rodillos mostrando el dígito '0'
│   ├── 1/                    # Fotografías de rodillos mostrando el dígito '1'
│   ├── 2/
│   ├── ...
│   └── 9/                    # Fotografías de rodillos mostrando el dígito '9'
├── val/                      # Métrica de validación (misma estructura 0-9)
└── raw/                      # Fotografías completas de la cámara fija sin recortar
```

---

## 2. Definición del Alcance por Fases

- **Fase 1 (Actual):** 
  - Clasificación directa de 10 clases (Dígitos del $0$ al $9$).
  - Las imágenes son recortes de cada rueda/rodillo individual.
  - La organización por carpetas sustituye la necesidad de archivos de anotación complejos (JSON/XML).

- **Fase 2 (Diferida):**
  - Manejo de dígitos intermedios / transiciones complejas (rueda a mitad de giro entre dos números).
