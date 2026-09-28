# MANUAL DE USUARIO Y GUÍA TÉCNICA CLÍNICA
## Sistema de Simulación Electrofisiológica y Predicción de Riesgo Cardíaco (CardioSim B2B)
**Asignatura:** Fisiología II / Ingeniería Biomédica  
**Institución:** Universidad de Investigación de Tecnología Experimental Yachay (Yachay Tech)  
**Fecha de Entrega:** 28 de septiembre de 2026  
**Versión del Sistema:** 1.0.0 Enterprise Medical Edition  

---

> ### 📋 Guía de Estilo y Exportación a PDF
> Para compilar este documento a un PDF formal de grado corporativo/universitario:
> 1. **Tipografía recomendada:** Inter / Arial para títulos y cuerpo (11 pt, interlineado 1.3), JetBrains Mono / Consolas (9.5 pt) para fragmentos técnicos y valores electrofisiológicos.
> 2. **Paleta de Colores de Impresión:**
>    - Encabezados principales: Azul Marino Clínico (`#0F172A`).
>    - Subtítulos: Azul Cobalto Hospitalario (`#1E3A8A` / `#0284C7`).
>    - Cuadros de Alerta / Parámetros: Fondo pizarra tenue (`#F8FAFC`), borde `#E2E8F0`.
> 3. **Herramientas de conversión directa a PDF recomendadas:**
>    - **VS Code Extension:** *Markdown PDF* (o *Eisvogel Pandoc Template*).
>    - **Navegador Web:** Abrir en navegador con vista previa de Markdown (ej. GitHub o Chrome extension) y presionar `Ctrl + P` (Guardar como PDF, Márgenes: Estándar, Gráficos de fondo: Activado).
>    - **Typora / Obsidian:** Archivo -> Exportar -> PDF.

---

## 1. Portada y Ficha Técnica Institucional

- **Título del Proyecto:** CardioSim B2B - Sistema Web Integral de Simulación y Análisis Electrofisiológico Lead II
- **Evaluación Académica:** Exam 01: Web Application - ECG Signal Simulation System
- **Área Temática:** Ingeniería Biomédica, Electrofisiología Cardíaca, Diagnóstico Asistido por Inteligencia Artificial
- **Plataforma Tecnológica:**
  - *Backend:* Python 3.12, FastAPI REST API, Scikit-Learn Machine Learning Classifier, NumPy, Pydantic.
  - *Frontend:* React 18, TypeScript, Tailwind CSS, Lucide Icons, Web Audio API, Canvas 2D 60 FPS Engine.
  - *Distribución:* Arquitectura desacoplada cliente-servidor + Módulo Standalone de contingencia portátil.

---

## 2. Resumen Ejecutivo (Executive Summary)

El presente sistema de software biomédico ha sido diseñado bajo los estándares de interoperabilidad y rigor analítico de la **American Heart Association (AHA)**, el **European Resuscitation Council (ERC)** y la **Sociedad Ecuatoriana de Cardiología**. Proporciona un entorno interactivo y visualmente sobrio (libre de estéticas neon gamer o saturadas, priorizando una interfaz clínica limpia en tonalidades blancas y grises pizarra) enfocado en tres núcleos funcionales:

1. **Window 1: LEARNING (Atlas Electrofisiológico Interactivo):** Permite explorar en derivación Lead II estándar (25 mm/s, 10 mm/mV) los 27 ritmos cardíacos clínicos más relevantes, con sonido acústico del monitor de telemetría hospitalaria sincronizado en tiempo real con el pico de la onda R, herramienta de calibrador electrónico (Caliper) para medir intervalos en milisegundos y voltaje en milivoltios, y un desglose sistemático de morfología de ondas (P, QRS, ST, T), fisiopatología, diagnóstico diferencial y tratamiento médico de urgencia.
2. **Window 2: HEART DISEASE PREDICTION (Algoritmo Clínico de Riesgo):** Integra un modelo de Machine Learning entrenado sobre el dataset clínico de Cleveland (UCI Machine Learning Repository) junto con algoritmos de Framingham y Diamond-Forrester, procesando 10 parámetros clínicos para calcular la probabilidad porcentual de enfermedad coronaria obstructiva, proyectando un gráfico radar de factores metabólicos e indicando esquemas preventivos no farmacológicos y terapéuticos con estatinas y antiagregantes.
3. **Window 3: GAME (SkillStat 6-Second ECG Challenge):** Simulador de alta fidelidad que replica la dinámica del clásico *Six Second ECG Simulator*, desafiando al evaluado a diagnosticar ritmos bajo presión cronometrada con retroalimentación formativa inmediata y enlace directo de estudio (Modo Prep).

---

## 3. Arquitectura del Sistema e Instalación

### 3.1 Requisitos Mínimos del Sistema
- **Sistema Operativo:** Windows 10/11, macOS 12+, o Linux Ubuntu 22.04 LTS.
- **Navegador Web:** Google Chrome (versión 100+), Microsoft Edge (versión 100+), Mozilla Firefox o Safari con soporte de HTML5 Canvas y Web Audio API.
- **Entorno de Ejecución (para modo cliente-servidor completo):**
  - Python 3.10 o superior (con `pip`).
  - Node.js 18 o superior (con `npm`).
- **Modo de Contingencia / Portátil:** No requiere instalación; basta con abrir el archivo local `standalone/index.html` en cualquier navegador moderno.

### 3.2 Instrucciones de Despliegue Rápido
1. **Ejecución Automatizada en Windows:**
   - Hacer doble clic en el archivo `run.bat` ubicado en la raíz del repositorio.
   - El script verificará las dependencias de Python y Node.js, iniciará el backend FastAPI en el puerto `8000` (`http://127.0.0.1:8000`) y el frontend Vite en el puerto `5173` (`http://localhost:5173`), abriendo automáticamente el navegador.
2. **Ejecución Manual:**
   - *Terminal 1 (Backend):*
     ```powershell
     cd backend
     pip install -r requirements.txt
     uvicorn app.main:app --host 127.0.0.1 --port 8000 --reload
     ```
   - *Terminal 2 (Frontend):*
     ```powershell
     cd frontend
     npm install
     npm run dev
     ```
3. **Pruebas Automatizadas:**
   - Para verificar la integridad de todos los endpoints de la API REST:
     ```powershell
     pytest backend/tests/test_api.py -v
     ```

---

## 4. Manual Operativo de Módulos

### 4.1 Ventana 1: Módulo de Aprendizaje (LEARNING)

#### Objetivos Pedagógicos
- Identificar y diferenciar los 27 ritmos cardíacos clasificados en 5 categorías anatómicas y electrofisiológicas.
- Medir con precisión instrumental los intervalos PR, duración QRS y voltaje de deflexión mediante calipers electrónicos.
- Correlacionar el sonido acústico del monitor cardíaco con el ciclo mecánico-eléctrico ventricular.

#### Elementos de la Interfaz
1. **Selector de Arritmias (Columna Izquierda):**
   - Buscador de texto reactivo para filtrar por nombre en español o inglés.
   - Pestañas de categoría: *Todos (27)*, *Ritmos Sinusales (6)*, *Arritmias Auriculares (5)*, *Bloqueos AV (5)*, *Arritmias de la Unión (5)* y *Arritmias Ventriculares (6)*.
   - Cada botón despliega el nombre oficial y la frecuencia cardíaca media en lpm.
2. **Barra de Telemetría Clínica (Superior del Trazado):**
   - **Indicador de FC:** Valor numérico en tiempo real en fuente monoespaciada con ícono de corazón que late visualmente al momento de la despolarización ventricular.
   - **Control de Audio QRS:** Botón de activación/silenciamiento y potenciómetro deslizante de volumen. El tono sintetizado emite una onda senoidal pura a 800 Hz con atenuación exponencial de 75 ms.
   - **Conmutador de Modo de Trazado:**
     - *Barrido Dinámico (Dynamic Sweep):* Emula el monitor de cabecera hospitalario con barrido a 25 mm/s y barra de fósforo que actualiza el trazo a 60 cuadros por segundo.
     - *Tira Diagnóstica (Static Strip):* Congela una tira estandarizada de 6.0 segundos con pulso de calibración (1 mV = 10 mm / 0.2 s) e hitos temporales a los 3 y 6 segundos.
   - **Selector de Cuadrícula:**
     - *Papel Milimetrado Médico:* Rejilla estándar en rosa/salmón (`#FFF5F5`, líneas menores de 1 mm a `#FECDD3`, mayores de 5 mm a `#FB7185`) con trazo en grafito oscuro (`#0F172A`).
     - *Telemetría Digital:* Fondo pizarra clínica tenue (`#F8FAFC`) con líneas tenues y trazo en azul cobalto (`#0284C7`).
   - **Herramienta Caliper (Medidor Electrónico):** Al activarse, proyecta sobre el ECG dos líneas verticales ajustables que calculan automáticamente:
     $$\Delta t \text{ (ms)} = |X_2 - X_1| \times \left(\frac{6000 \text{ ms}}{\text{ancho del canvas}}\right)$$
     $$\text{FC Calculada (lpm)} = \frac{60000}{\Delta t \text{ (ms)}}$$
     $$\Delta V \text{ (mV)} = |Y_2 - Y_1| \times \left(\frac{4.0 \text{ mV}}{\text{alto del canvas}}\right)$$
3. **Ficha Electrofisiológica Detallada (Pestañas Inferiores):**
   - *Pestaña 1 (Ondas & Parámetros):* Tablas con FC, regularidad, onda P, intervalo PR, complejo QRS, QT/QTc y alteraciones del ST y onda T.
   - *Pestaña 2 (Fisiopatología):* Explicación del circuito bioeléctrico de reentrada o foco ectópico, etiología médica, cuadro clínico habitual y diagnóstico diferencial.
   - *Pestaña 3 (Tratamiento AHA/ERC):* Protocolo terapéutico escalonado con fármacos antiarrítmicos (dosis precisas: Adenosina, Amiodarona, Atropina, Beta-bloqueantes), indicaciones de cardioversión sincronizada, desfibrilación precoz o colocación de marcapasos transcutáneo/definitivo.

---

### 4.2 Ventana 2: Módulo de Predicción de Riesgo Coronario (HEART DISEASE PREDICTION)

#### Fundamento Clínico y Algorítmico
El algoritmo predice la presencia o progresión de **Cardiopatía Isquémica Aterosclerótica** evaluando la probabilidad conjunta de estenosis coronaria crítica (≥ 70% en angiografía), con base en los modelos clásicos de Framingham, Diamond-Forrester y el clasificador supervisado del dataset Cleveland de la Universidad de California en Irvine (UCI).

#### Formulario de Entrada de 10 Parámetros
1. **Edad:** 20 a 85 años.
2. **Sexo Biológico:** Masculino (mayor riesgo basal temprano) / Femenino.
3. **Tipo de Dolor Torácico (Chest Pain - CP):**
   - *0: Asintomático* (ausencia de clínica anginosa).
   - *1: Angina Atípica* (cumple 2 de 3 criterios clásicos).
   - *2: Dolor No Anginoso* (carácter punzante o pleurítico no relacionado con esfuerzo).
   - *3: Angina Típica Opresiva* (dolor retroesternal opresivo, irradiado a mandíbula/brazo izquierdo, desencadenado por esfuerzo o estrés y aliviado por reposo o nitratos).
4. **Presión Arterial Sistólica en Reposo:** 90 a 200 mmHg.
5. **Colesterol Sérico Total:** 130 a 450 mg/dL.
6. **Glucemia en Ayunas:** Normal (≤ 120 mg/dL) o Elevada (> 120 mg/dL).
7. **ECG en Reposo:** Normal (0), Alteración de la onda ST-T (1), o Hipertrofia Ventricular Izquierda por Criterios de Estes/Sokolow-Lyon (2).
8. **Frecuencia Cardíaca Máxima Alcanzada:** Monitorizada durante prueba de esfuerzo (lpm). Se calcula el déficit respecto a la frecuencia máxima teórica ($220 - \text{edad}$).
9. **Angina Inducida por Esfuerzo (Exercise Induced Angina):** Presencia (1) o ausencia (0).
10. **Depresión del Segmento ST por Esfuerzo (Oldpeak):** Infradesnivel horizontal o descendente medido en mm (0.0 a 6.0 mm).
11. **Pendiente del Segmento ST (Slope):** Ascendente (buen pronóstico), Plana (isquemia probable), o Descendente (marcador de isquemia subendocárdica severa transmural).

#### Casos Clínicos Guía Preconfigurados (Presets de Evaluación)
- **Caso 1: Bajo Riesgo (Perfil Sano Joven):** Paciente femenina de 32 años, asintomática, PA 115 mmHg, colesterol 175 mg/dL, ECG normal, FC max 178 lpm, ST normal. Probabilidad resultante: `< 15%`.
- **Caso 2: Riesgo Moderado (Perfil Intermedio Aterogénico):** Paciente masculino de 54 años, dolor no anginoso, PA 142 mmHg, colesterol 245 mg/dL, glucemia alterada, FC max 142 lpm, depresión ST 1.4 mm plana. Probabilidad resultante: `40% - 50%`.
- **Caso 3: Riesgo Crítico / Urgencia Isquémica:** Paciente masculino de 67 años, angina típica opresiva de reposo, PA 168 mmHg, colesterol 295 mg/dL, HVI en ECG, FC max atenuada 108 lpm, depresión ST profunda 3.4 mm descendente. Probabilidad resultante: `> 85%`.

#### Salidas Diagnósticas y Gráficas
- **Medidor de Probabilidad y Estratificación:** Clasificación en 4 escalones: *Bajo Riesgo* (verde esmeralda), *Riesgo Moderado* (azul), *Alto Riesgo* (ámbar) y *Riesgo Crítico* (carmesí).
- **Gráfico de Radar Multivariable (Spider Plot):** Representación poligonal de 6 ejes normalizados comparando el estado actual del paciente frente al área de referencia fisiológica sana.
- **Definición de Patología Cardíaca con Código CIE-10:** Diagnóstico nosológico exacto (ej. *CIE-10: I25.1 Cardiopatía Isquémica Aterosclerótica* o *Z00.0 Examen Cardiovascular Normal*).
- **Indicaciones Médicas Estructuradas:** Medidas higiénico-dietéticas no farmacológicas (dieta mediterránea, ejercicio supervisado, cesación tabáquica), prescripción farmacológica orientativa (estatinas de alta intensidad como Atorvastatina 40-80 mg, Aspirina 100 mg, IECAs/ARA-II, Beta-bloqueantes) y protocolo de seguimiento con cateterismo o ecocardiograma de estrés.

---

### 4.3 Ventana 3: Simulador Clínico (GAME - SkillStat Challenge)

#### Dinámica de Simulación
Inspirado fielmente en el estándar de certificación *Six Second ECG Simulator*:
1. El usuario pulsa **"Iniciar Juego / Play"**.
2. Se activa una cuenta regresiva de 60 segundos y se presenta un trazado electrofisiológico aleatorio de los 27 ritmos sin revelar su identidad.
3. El usuario debe evaluar el trazado y seleccionar su diagnóstico en la botonera de 5 columnas:
   - *Columna 1:* Sinus Rhythms (Sinus Rhythm, Sinus Bradycardia, Sinus Tachycardia, Sinus Arrhythmia, Sinus Exit Block, Sinus Arrest).
   - *Columna 2:* Atrial Rhythms (NSR with PAC, SVT, Atrial Fibrillation, Atrial Flutter, Paced Atrial).
   - *Columna 3:* AV Blocks (NSR with 1° AVB, 2° AVB Type I, 2° AVB Type II, 2° AVB 2:1, 3° AV Block).
   - *Columna 4:* Junctional Rhythms (NSR with PJC, Junctional Rhythm, Accel Junctional, Junctional Tachy, Wandering Pacemaker).
   - *Columna 5:* Ventricular Rhythms (NSR with PVC, Idioventricular, Accelerated IVR, VTach, VFib, Paced Ventricular).
4. **Métricas en Vivo:**
   - `# Intentos:` Contador acumulado de respuestas emitidas.
   - `# Aciertos:` Respuestas correctas.
   - `% Precisión:` Ratio de acierto en porcentaje exacto.
   - `Racha / Máxima:` Cantidad de aciertos consecutivos sin fallas.
   - `Tiempo Restante:` Temporizador en cuenta regresiva.
5. **Retroalimentación Formativa Inmediata:**
   - Al pulsar un diagnóstico, el reloj se detiene y la interfaz se tiñe de verde (acierto) o rojo (error).
   - Se muestra un banner detallado con los criterios electrofisiológicos diferenciadores (morfología de P, duración de QRS, frecuencia y conducta terapéutica).
   - **Botón "Modo Prep / Estudiar este Ritmo":** Al hacer clic, el sistema conmuta automáticamente a la Ventana 1 (LEARNING) con este ritmo precargado para su estudio exhaustivo.
   - **Botón "Siguiente Ritmo":** Carga un nuevo desafío aleatorio y reanuda el cronómetro.

---

## 5. Catálogo Completo de los 27 Ritmos Cardíacos (Lead II)

A continuación se resume la ficha canónica de referencia para el estudio y evaluación clínica:

| # | Ritmo (Español / Inglés) | Frecuencia (lpm) | Regularidad | Onda P | Intervalo PR (ms) | Complejo QRS (ms) | Criterio Diagnóstico Clave |
|---|---|---|---|---|---|---|---|
| 1 | Ritmo Sinusal Normal (NSR) | 60 - 100 | Regular | Normal, positiva en II | 120 - 200 | 60 - 100 | Marcapasos fisiológico NSA, relación P:QRS 1:1. |
| 2 | Bradicardia Sinusal | < 60 | Regular | Normal, positiva en II | 120 - 200 | 60 - 100 | Enlentecimiento en fase 4 de despolarización sinusal. |
| 3 | Taquicardia Sinusal | 101 - 160 | Regular | Presente (puede solapar T) | 120 - 200 | 60 - 100 | Descarga acelerada por tono simpático o esfuerzo. |
| 4 | Arritmia Sinusal | 60 - 100 | Irregular fásica | Normal | 120 - 200 | 60 - 100 | Variación cíclica de intervalos R-R con la respiración. |
| 5 | Bloqueo Salida Sinusal | Variable (< 60) | Pausas exactas | Ausente en la pausa | 120 - 200 | 60 - 100 | La pausa es múltiplo entero exacto (2x) del ciclo P-P. |
| 6 | Paro Sinusal (Pausa Sinusal) | Variable (< 50) | Pausas súbitas | Ausente en la pausa | 120 - 200 | 60 - 100 | Pausa prolongada (> 2.0s) NO múltiplo del ciclo P-P. |
| 7 | NSR con Extrasístoles Auriculares (PAC) | 60 - 100 | Básicamente regular | Prematura, bífida/invertida | Variable | 60 - 100 | Latido prematuro con P ectópica y pausa no compensadora. |
| 8 | Taquicardia Supraventricular (SVT) | 150 - 250 | Estrictamente regular | Oculta o retrógrada | No medible | 60 - 100 | Reentrada nodal (TRNAV); complejo estrecho rápido. |
| 9 | Fibrilación Auricular (AFib) | 110 - 180 | Irregularmente irregular | Ausencia de P; ondas f | Inexistente | 60 - 100 | Caos auricular (350-600/min), pérdida de sístole auricular. |
| 10 | Flutter Auricular (AFlutter) | Aur: 300 / Vent: 150 | Regular (conducción 2:1) | Ondas F en diente de sierra | Inexistente | 60 - 100 | Macrorreentrada alrededor de anillo tricúspide (CTI). |
| 11 | Ritmo Marcapasos Auricular | 60 - 80 | Regular | Con espícula previa | 120 - 200 | 60 - 100 | Espícula artificial estrecha inmediatamente antes de P. |
| 12 | Bloqueo AV 1° Grado | 60 - 100 | Regular | 1:1 con QRS | > 200 (fijo) | 60 - 100 | Intervalo PR prolongado de forma constante y fija. |
| 13 | Bloqueo AV 2° Mobitz I (Wenckebach) | Variable | Agrupamiento latidos | Ondas P periódicas | Alargamiento progresivo | 60 - 100 | PR se alarga sucesivamente hasta que una P no conduce. |
| 14 | Bloqueo AV 2° Mobitz II | 40 - 60 | Periódico (ej. 3:2) | Ondas P bloqueadas | Constante y fijo | > 120 (frecuente) | Bloqueo súbito infranodal sin alargamiento previo de PR. |
| 15 | Bloqueo AV 2° con Conducción 2:1 | 35 - 45 | Regular | Dos P por un QRS | Fijo en conducido | 80 - 120 | Conducción alternada estricta: una P conduce y otra falla. |
| 16 | Bloqueo AV 3° Grado (Completo) | 20 - 45 | Regular independiente | P marchan independientes | Disociación total | > 120 (escape VD) | Aurículas y ventrículos laten completamente disociados. |
| 17 | NSR con Extrasístoles de la Unión (PJC) | 60 - 100 | Regular con prematuro | Invertida en II | < 120 ms | 60 - 100 | Despolarización prematura en nodo AV con QRS estrecho. |
| 18 | Ritmo de Escape de la Unión | 40 - 60 | Regular | Invertida u oculta | < 120 ms | 60 - 100 | Ritmo de escape protector tras falla del nodo sinusal. |
| 19 | Ritmo de la Unión Acelerado | 61 - 100 | Regular | Invertida retrógrada | < 120 ms | 60 - 100 | Automatismo aumentado unional (típico en digoxina). |
| 20 | Taquicardia de la Unión | 101 - 180 | Regular | Invertida retrógrada | < 120 ms | 60 - 100 | Automatismo o actividad gatillada rápida en nodo AV. |
| 21 | Marcapasos Auricular Errante (WAP) | 60 - 100 | Ligeramente irregular | ≥ 3 morfologías de P | Variable latido a latido | 60 - 100 | El marcapasos migra entre NSA, aurículas y unión. |
| 22 | NSR con Extrasístoles Ventriculares (PVC) | 60 - 100 | Con latido bizarro | Ausente en latido ectópico | Inexistente en PVC | > 120 (ancho) | Latido ventricular precoz ancho con pausa compensadora. |
| 23 | Ritmo Idioventricular (IVR) | 20 - 40 | Regular lento | Ausente | Inexistente | > 120 (deforme) | Escape ventricular terciario terminal en Purkinje. |
| 24 | Ritmo Idioventricular Acelerado (AIVR) | 41 - 100 | Regular | Ausente o disociada | Inexistente | > 120 (ancho) | Marcador clínico clásico de reperfusión miocárdica. |
| 25 | Taquicardia Ventricular (VTach) | 101 - 250 | Regular | Disociada (fusión/captura) | Inexistente | > 140 (muy ancho) | Reentrada sobre cicatriz de infarto previo; riesgo vital. |
| 26 | Fibrilación Ventricular (VFib) | 300 - 500 | Caótico total | Ausente | Inexistente | Inexistente | Despolarización caótica; paro cardíaco desfibrilable. |
| 27 | Ritmo con Marcapasos Ventricular | 60 - 80 | Regular | Ausente | Inexistente | > 120 (ancho) | Espícula artificial inmediata antes de un QRS ancho. |
| 28 | Asistolia Ventricular | 0 | Línea plana | Ausente | Inexistente | Ausente | Cese de actividad bioeléctrica; ritmo no desfibrilable. |

---

## 6. Referencias Clínicas y Bibliografía Oficial

1. **American Heart Association (AHA):** *Guidelines for Cardiopulmonary Resuscitation and Emergency Cardiovascular Care: Adult Advanced Cardiovascular Life Support (ACLS)*, Circulation, 2020/2025.
2. **European Society of Cardiology (ESC):** *Guidelines for the management of patients with ventricular arrhythmias and the prevention of sudden cardiac death*, European Heart Journal, 2022.
3. **Detrano, R., et al.:** *International application of a new probability algorithm for the diagnosis of coronary artery disease*, American Journal of Cardiology, 64(5):304-310, 1989 (UCI Cleveland Heart Disease Dataset).
4. **SkillStat Learning Systems:** *The Six Second ECG Simulator - Lead II Clinical Training Interface*, Vancouver, BC, 2024.
5. **Goldberger, A. L., et al.:** *Clinical Electrocardiography: A Simplified Approach*, 9th Edition, Elsevier, 2018.
6. **Guyton and Hall:** *Tratado de Fisiología Médica*, 14.ª Edición, Unidad III: El Corazón y la Circulación (Potenciales de acción cardíacos y electrocardiograma normal), Elsevier, 2021.
