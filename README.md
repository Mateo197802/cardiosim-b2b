# CardioSim B2B: Sistema de Simulación Electrofisiológica ECG & Predicción Cardíaca

[![Universidad](https://img.shields.io/badge/Universidad-Yachay%20Tech-blue.svg)](https://yachaytech.edu.ec/)
[![Asignatura](https://img.shields.io/badge/Asignatura-Fisiolog%C3%ADa%20II%20%2F%20Ing.%20Biom%C3%A9dica-0284C7.svg)](#)
[![Evaluación](https://img.shields.io/badge/Evaluaci%C3%B3n-Exam%2001-emerald.svg)](#)
[![Estándar](https://img.shields.io/badge/Norma-AHA%20ACLS%20%2F%20ERC%202025-slate.svg)](#)

> **CardioSim B2B** es una plataforma web integral de grado médico empresarial desarrollada para la asignatura de **Fisiología II / Ingeniería Biomédica (Yachay Tech)**, diseñada bajo una estética clínica sobria, moderna y profesional (Light & Clean Clinical, con blancos puros, grises pizarra y azul marino, sin estéticas de videojuegos ni colores neón saturados).

---

## 🌟 Módulos del Sistema (Requerimientos Examen 01)

### 1. Ventana 1: LEARNING (Atlas Electrofisiológico Interactivo)
- **Biblioteca Completa de 27 Ritmos Cardíacos (Lead II):**
  - *Ritmos Sinusales (6):* Sinusal Normal (NSR), Bradicardia Sinusal, Taquicardia Sinusal, Arritmia Sinusal, Bloqueo de Salida Sinusal, Paro Sinusal.
  - *Arritmias Auriculares (5):* Extrasístoles Auriculares (PAC), Taquicardia Supraventricular (SVT), Fibrilación Auricular (AFib), Flutter Auricular (AFlutter), Ritmo Marcapasos Auricular.
  - *Bloqueos Auriculoventriculares (5):* Bloqueo AV 1° Grado, Bloqueo AV 2° Mobitz I (Wenckebach), Bloqueo AV 2° Mobitz II, Bloqueo AV 2° 2:1, Bloqueo AV 3° Completo.
  - *Arritmias de la Unión (5):* Extrasístoles de la Unión (PJC), Ritmo de la Unión, Unión Acelerada, Taquicardia de la Unión, Marcapasos Errante.
  - *Arritmias Ventriculares (6):* Extrasístoles Ventriculares (PVC), Idioventricular (IVR), IVR Acelerado, Taquicardia Ventricular (VTach), Fibrilación Ventricular (VFib), Marcapasos Ventricular (+ Asistolia).
- **Doble Modalidad de Visualización:**
  - *Barrido Dinámico (Dynamic Sweep):* Emulación de monitor hospitalario de telemetría a 25 mm/s y 60 FPS con barra de barrido y efecto de desvanecimiento de fósforo.
  - *Tira Diagnóstica de 6 Segundos (Static Strip):* Registro completo con marcas a los 3 y 6 segundos para cálculo de frecuencia por la regla de los 6 segundos y pulso de calibración estándar (1 mV = 10 mm / 0.20 s).
- **Audio Fisiológico Real:**
  - Sintetizador con Web Audio API de tono senoidal hospitalario puro a 800 Hz sincronizado con el pico de la onda R, con control de volumen y silenciamiento.
- **Herramienta Caliper Electrónica:**
  - Calibradores interactivos en pantalla para medir intervalos en milisegundos ($\Delta t$, con cálculo de FC instantánea $60000 / \Delta t$) y amplitud en milivoltios ($\Delta V$).
- **Ficha Electrofisiológica Integral:**
  - Morfología de ondas (P, QRS, ST, T), intervalos PR, QRS y QTc.
  - Fisiopatología, etiología y diagnóstico diferencial.
  - Guías de tratamiento médico basadas en protocolos ACLS de la American Heart Association (AHA) y European Resuscitation Council (ERC).

---

### 2. Ventana 2: HEART DISEASE PREDICTION (Algoritmo de Riesgo Coronario)
- **Formulario de 10 Parámetros Clínicos Validados (Dataset Cleveland / UCI):**
  1. Edad (Años)
  2. Sexo Biológico (Masculino / Femenino)
  3. Tipo de Dolor Torácico (Asintomático, Angina Atípica, Dolor No Anginoso, Angina Típica)
  4. Presión Arterial Sistólica en Reposo (mmHg)
  5. Colesterol Sérico Total (mg/dL)
  6. Glucemia en Ayunas (> 120 mg/dL: Sí / No)
  7. ECG en Reposo (Normal, Alteración ST-T, Hipertrofia Ventricular Izquierda)
  8. Frecuencia Cardíaca Máxima Alcanzada en Esfuerzo (lpm)
  9. Angina Inducida por Esfuerzo (Sí / No)
  10. Depresión del Segmento ST por Ejercicio (Oldpeak en mm) y Pendiente del ST (Slope)
- **Estratificación y Gráficos Multivariables:**
  - Probabilidad de riesgo en porcentaje y categoría clínica (Bajo, Moderado, Alto, Crítico).
  - **Gráfico Radar / Spider Plot:** 6 ejes normalizados comparando el perfil del paciente con los umbrales de referencia fisiológica.
  - **Definición Estructurada de Patología:** Código CIE-10 (ej. *I25.1 Cardiopatía Isquémica Crónica*).
  - **Recomendaciones Médicas AHA/ACC:** Medidas no farmacológicas de estilo de vida, prescripción sugerida de estatinas, antiagregantes e inhibidores del SRAA, y protocolos de seguimiento.
  - **Presets Clínicos Rápidos:** Casos representativos de bajo riesgo, riesgo moderado y riesgo crítico para demostración ágil.

---

### 3. Ventana 3: GAME (Simulador Clínico SkillStat 6-Second Challenge)
- **Réplica Fiel del Formato SkillStat:**
  - Botón "Iniciar Juego / Play" con temporizador de cuenta regresiva de 60 segundos.
  - Presentación aleatoria y anónima de ritmos de la biblioteca de 27 trazados.
  - Panel interactivo de diagnóstico clasificado en 5 columnas por familias electrofisiológicas.
  - Métricas en tiempo real: `# Intentos`, `# Aciertos`, `% Precisión`, `Racha Actual` y `Mejor Racha`.
  - **Retroalimentación Pedagógica Inmediata:** Validación positiva o alerta correctiva explicando el criterio diagnóstico clave.
  - **Modo Prep Integrado:** Un botón directo permite saltar a la Ventana 1 con el ritmo actual preseleccionado para estudio y medición con calipers.

---

## 📁 Estructura del Repositorio

```text
webpage/
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                    # Entrypoint FastAPI con CORS
│   │   ├── api/
│   │   │   ├── routes_rhythms.py      # Catálogo de arritmias y síntesis bioeléctrica
│   │   │   ├── routes_prediction.py   # Algoritmo ML y log-odds clínico de riesgo
│   │   │   └── routes_game.py         # Desafíos SkillStat y verificación
│   │   ├── core/
│   │   │   ├── ecg_synthesizer.py     # Generador paramétrico P-QRS-T Gaussiano
│   │   │   └── ml_classifier.py       # Modelo supervisado Scikit-Learn
│   │   └── data/
│   │       ├── rhythms_catalog.json   # Base de conocimiento electrofisiológico
│   │       └── cleveland_heart.csv    # Dataset UCI de referencia
│   ├── requirements.txt
│   └── tests/
│       └── test_api.py                # Suite de pruebas automatizadas
├── frontend/
│   ├── index.html
│   ├── package.json
│   ├── vite.config.ts
│   ├── tailwind.config.js
│   └── src/
│       ├── main.tsx
│       ├── App.tsx
│       ├── types/ecg.ts
│       ├── data/rhythmsData.ts        # Catálogo cliente de 27 ritmos
│       ├── services/
│       │   ├── api.ts                 # Cliente API con tolerancia a fallos
│       │   ├── soundService.ts        # Web Audio API con oscilador senoidal
│       │   └── ecgSynthesizerClient.ts# Síntesis local a 60 FPS
│       ├── components/
│       │   ├── layout/Header.tsx
│       │   ├── layout/TelemetryBar.tsx
│       │   ├── ecg/DynamicECGCanvas.tsx
│       │   ├── ecg/StaticECGCanvas.tsx
│       │   └── ecg/CaliperTool.tsx    # Caliper para medir ms y mV
│       └── views/
│           ├── LearningView.tsx       # Ventana 1
│           ├── PredictionView.tsx     # Ventana 2
│           └── GameView.tsx           # Ventana 3
├── standalone/
│   └── index.html                     # Distribución portable cero dependencias
├── docs/
│   ├── DOCUMENTO_MAESTRO_INSTRUCCIONES_Y_CONTENIDO_COMPLETO.md # Manual maestro con todo el texto, tablas y guía de estilo
│   ├── Manual_Usuario_ECG_Sim.md      # Manual completo listo para exportar a PDF
│   └── Presentacion_Defensa_ECG.md    # Estructura diapositiva a diapositiva para PPT
├── build_and_test.bat                 # Script de compilacion frontend y pruebas unitarias (CMD)
├── build_and_test.ps1                 # Script de compilacion frontend y pruebas unitarias (PowerShell)
├── run.bat                            # Iniciador en un solo clic para Windows
├── setup_git_github.bat               # Script para subir a GitHub privado (CMD)
├── setup_git_github.ps1               # Script para subir a GitHub privado (PowerShell)
├── .gitignore
└── README.md
```

---

## 🚀 Puesta en Marcha Rápida

### Opción 1: Lanzador Automático Windows (Recomendado)
Hacer doble clic en `run.bat` en la raíz del proyecto. El script verificará los entornos, levantará el backend en el puerto `8000`, el frontend en el puerto `5173` y abrirá la aplicación en el navegador.

### Opción 2: Modo Portable Autónomo (Offline sin dependencias)
Si se requiere hacer una demostración inmediata en una máquina sin Node.js o Python:
- Abrir directamente con doble clic el archivo `standalone/index.html` en Chrome, Edge o Firefox.

### Opción 3: Verificación y Pruebas Unitarias
- Ejecutar con doble clic `build_and_test.bat` (o en PowerShell: `.\build_and_test.ps1`) para verificar que la compilación de TypeScript pase con 0 errores y que las pruebas de pytest del backend se ejecuten.

### Opción 4: Manual por Terminal
1. **Backend:**
   ```powershell
   cd backend
   pip install -r requirements.txt
   python -m uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
   ```
2. **Frontend:**
   ```powershell
   cd frontend
   npm install
   npm run dev
   ```

---

## 🔒 Instrucciones para Subir a Repositorio Privado de GitHub

Para subir el proyecto a su cuenta de GitHub de manera privada:

1. **Método Automático con Script:**
   - Ejecutar con doble clic `setup_git_github.bat` y seguir las instrucciones en pantalla.

2. **Método Manual por Terminal:**
   ```powershell
   # Inicializar git y añadir archivos
   git init
   git add .
   git commit -m "feat: initial release of CardioSim B2B system"
   git branch -M main

   # Conectar con su repositorio privado creado en GitHub
   git remote add origin https://github.com/<SU_USUARIO>/<SU_REPOSITORIO_PRIVADO>.git
   git push -u origin main
   ```

---

## 📄 Entregables Académicos de Examen

- **Documento Maestro con Contenido Íntegro y Guía de Estilo:** [`docs/DOCUMENTO_MAESTRO_INSTRUCCIONES_Y_CONTENIDO_COMPLETO.md`](file:///c:/Users/Pc/Desktop/FISIOLOGIA%20II/webpage/docs/DOCUMENTO_MAESTRO_INSTRUCCIONES_Y_CONTENIDO_COMPLETO.md) con el 100% del texto, tablas de los 27 ritmos, biofísica del dipolo y pautas para generar en Word/Docs/PDF/Gamma.
- **Manual de Usuario de la Aplicación Web:** Formato Markdown detallado en [`docs/Manual_Usuario_ECG_Sim.md`](file:///c:/Users/Pc/Desktop/FISIOLOGIA%20II/webpage/docs/Manual_Usuario_ECG_Sim.md) para exportación a PDF.
- **Presentación para la Defensa Oral:** Guión diapositiva por diapositiva en [`docs/Presentacion_Defensa_ECG.md`](file:///c:/Users/Pc/Desktop/FISIOLOGIA%20II/webpage/docs/Presentacion_Defensa_ECG.md) con notas del orador y preguntas anticipadas del jurado docente.
