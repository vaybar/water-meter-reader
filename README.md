# Water Meter Reader under Challenging Conditions

Sistema Inteligente de Lectura Automática de Medidores de Agua Analógicos mediante **Visión Computacional y Deep Learning (sin OCR tradicional)**.

Diseñado para procesar imágenes de **cámara fija (Edge/IoT)** enfocando medidores de rodillos giratorios bajo condiciones ambientales complejas (poca luz, humedad, reflejos, suciedad).

---

## 🛠️ Estructura del Proyecto

```
water-meter-reader/
├── docs/                      # Documentación del proyecto
│   ├── PRD.md                 # Product Requirement Document (PRD v0.3)
│   ├── architecture.md        # Arquitectura del modelo y cuantización
│   └── dataset_spec.md        # Especificación del dataset por carpetas
├── data/                      # Dataset de imágenes (Ignorado en Git salvo estructura)
│   ├── train/                 # Carpetas por dígito (0 a 9)
│   └── val/                   # Carpetas de validación (0 a 9)
├── src/                       # Código fuente
│   ├── preprocessing/         # Recorte ROI de rodillos y filtros de contraste
│   ├── models/                # Clasificador de rodillos (PyTorch)
│   └── api/                   # API liviana para inferencia en Nube
├── .gitignore                 # Archivos e imágenes excluidos del control de versiones
├── requirements.txt           # Dependencias del proyecto
└── README.md
```

---

## 🚀 Inicio Rápido

### 1. Clonar el repositorio
```bash
git clone https://github.com/TU_USUARIO/water-meter-reader.git
cd water-meter-reader
```

### 2. Crear entorno virtual e instalar dependencias
```bash
python -m venv .venv
# En Windows (PowerShell):
.venv\Scripts\Activate.ps1
# En Linux/macOS:
source .venv/bin/activate

pip install -r requirements.txt
```

---

## 📄 Documentación
Toda la documentación técnica se encuentra en la carpeta [`docs/`](docs/):
- [PRD (Especificaciones de Producto)](docs/PRD.md)
- [Arquitectura Técnica](docs/architecture.md)
- [Especificación del Dataset](docs/dataset_spec.md)
