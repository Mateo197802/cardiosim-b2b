# GUIÓN Y ESTRUCTURA DE DIAPOSITIVAS (.PPT) PARA DEFENSA ORAL
## Examen 01: Sistema de Simulación Electrofisiológica de Señales ECG y Predicción Clínica (CardioSim B2B)
**Asignatura:** Fisiología II / Ingeniería Biomédica  
**Institución:** Universidad de Investigación de Tecnología Experimental Yachay (Yachay Tech)  
**Fecha de Presentación Oral:** 28 de septiembre de 2026  
**Duración Sugerida:** 10 - 15 minutos de exposición + 5 minutos de preguntas  

---

### Diapositiva 1: Portada Institucional
- **Título de la Diapositiva:** CardioSim B2B: Sistema Web Integral de Simulación Electrofisiológica Lead II y Predicción de Riesgo Cardíaco
- **Subtítulo:** Diseño, Desarrollo y Despliegue de una Plataforma Biomédica Interactiva
- **Datos:**
  - *Asignatura:* Fisiología II (Ingeniería Biomédica)
  - *Universidad:* Yachay Tech University
  - *Fecha:* 28 de septiembre de 2026
- **Notas del Orador:**
  > "Buenos días, estimado docente y compañeros. Hoy tengo el honor de presentar 'CardioSim B2B', una plataforma integral de grado biomédico desarrollada para la simulación precisa de señales de electrocardiografía (ECG) en derivación estándar Lead II, el análisis de arritmias según protocolos de la AHA/ERC y la predicción de riesgo coronario mediante modelos supervisados de Machine Learning."

---

### Diapositiva 2: Introducción y Planteamiento del Problema
- **Título:** El Reto de la Interpretación Electrofisiológica en Ingeniería Biomédica
- **Puntos Clave:**
  - La interpretación del electrocardiograma es una competencia cardinal que vincula la biofísica de membranas con la clínica diagnóstica.
  - La mayoría de simuladores existentes son arcaicos, carecen de parámetros matemáticos calibrados o adoptan estéticas tipo videojuego con contrastes neón saturados poco realistas.
  - **Objetivo General:** Crear una plataforma web profesional, moderna, sobria y robusta que cumpla con los 3 módulos evaluados:
    1. *Window 1: Learning* (Atlas de 27 ritmos con audio y calipers).
    2. *Window 2: Heart Disease Prediction* (Modelo ML Cleveland con 10 factores).
    3. *Window 3: Game* (Simulador 6-Second Challenge con feedback pedagógico).
- **Notas del Orador:**
  > "Nuestro enfoque rechazó desde el inicio las interfaces oscuras o de colores neón fosforescentes. Optamos por una filosofía corporativa médica 'Light & Clean' similar a los monitores Philips IntelliVue y Siemens Healthineers, asegurando rigor bioeléctrico y ergonomía visual."

---

### Diapositiva 3: Arquitectura Tecnológica del Sistema
- **Título:** Arquitectura Full-Stack y Principios de Diseño
- **Diagrama de Componentes:**
  - **Backend (Python 3.12 / FastAPI):**
    - Router REST modular (`/rhythms`, `/simulate`, `/predict`, `/game`).
    - Motor de síntesis paramétrica Gaussiana P-QRS-T calibrado a 250 Hz.
    - Modelo ML de clasificación entrenado sobre el dataset UCI Cleveland.
  - **Frontend (React 18 / TypeScript / Tailwind CSS):**
    - Renderizador Canvas 2D a 60 FPS con barrido de fósforo y tira estática de 6s.
    - Sintetizador Web Audio API para beeps QRS a 800 Hz.
    - Caliper interactivo SVG para medición en pantalla de milisegundos y milivoltios.
  - **Resiliencia Operativa:** Funcionamiento híbrido (API Backend + Contingencia Standalone de cero dependencias en un solo archivo).
- **Notas del Orador:**
  > "La arquitectura desacoplada garantiza que la simulación funcione en cualquier entorno. Si el servidor backend está activo, el sistema procesa los datos mediante FastAPI; si el usuario se encuentra sin conexión, el motor del cliente ejecuta la síntesis paramétrica localmente sin pérdida de funcionalidad."

---

### Diapositiva 4: Window 1 - Atlas Electrofisiológico (LEARNING)
- **Título:** Ventana 1: Dinámica de Trazado y Calibración Médica
- **Puntos Clave:**
  - **Doble Modalidad de Visualización:**
    1. *Barrido Dinámico (Dynamic Sweep):* Emulación de monitor de telemetría a 25 mm/s continuo con barra de barrido.
    2. *Tira Diagnóstica (Static Strip):* Registro completo de 6.0 segundos con pulso de calibración internacional (1 mV = 10 mm / 0.20 s) y marcas a los 3 y 6 segundos.
  - **Doble Cuadrícula Conmutable:** Papel milimetrado hospitalario (rosa marfil con rejilla de 1 mm y 5 mm) vs. Telemetría digital moderna.
  - **Herramienta Caliper Electrónica:** Medición en vivo de intervalos de tiempo ($\Delta t$, con cálculo de $FC = 60000 / \Delta t$) y amplitud de voltaje ($\Delta V$).
- **Notas del Orador:**
  > "Como podemos observar en la Ventana 1, el estudiante puede utilizar los calipers electrónicos para medir con precisión micrométrica el intervalo PR o la duración del QRS, verificando si se encuentra dentro de los 120-200 ms o si supera los 120 ms indicando conducción aberrante o bloqueo de rama."

---

### Diapositiva 5: Sincronización Acústica y Catálogo de 27 Ritmos
- **Título:** Bioacústica y Clasificación Electrofisiológica
- **Puntos Clave:**
  - **Web Audio API:** Síntesis de tono senoidal a 800 Hz con envolvente ADSR corta (75 ms), disparado exactamente al cruzar el umbral del pico R.
  - **27 Ritmos Organizados en 5 Categorías Anatómicas:**
    - *Ritmos Sinusales (6):* Sinusal Normal, Bradicardia, Taquicardia, Arritmia Sinusal, Bloqueo de Salida y Paro Sinusal.
    - *Arritmias Auriculares (5):* PAC, SVT, AFib, AFlutter, Marcapasos Auricular.
    - *Bloqueos AV (5):* Bloqueo 1°, 2° Mobitz I (Wenckebach), 2° Mobitz II, 2° con 2:1, Bloqueo 3° Completo.
    - *Arritmias de la Unión (5):* PJC, Ritmo de la Unión, Unión Acelerada, Taquicardia de la Unión, Marcapasos Errante.
    - *Arritmias Ventriculares (6):* PVC, Idioventricular (IVR), AIVR, VTach, VFib, Marcapasos Ventricular (+ Asistolia).
- **Notas del Orador:**
  > "Cada ritmo incluye no solo el trazado, sino una ficha electrofisiológica exhaustiva con tres niveles de profundidad: morfología de ondas, fisiopatología con diagnóstico diferencial y protocolos de manejo según guías ACLS de la AHA 2025."

---

### Diapositiva 6: Window 2 - Algoritmo Predictivo de Riesgo Cardíaco
- **Título:** Ventana 2: Heart Disease Prediction & Machine Learning
- **Puntos Clave:**
  - **Dataset Clínico de Referencia:** UCI Cleveland Heart Disease Dataset (Detrano et al., 1989).
  - **10 Parámetros Clínicos Validados:** Edad, sexo, tipo de dolor torácico (CP), presión sistólica, colesterol total, glucemia en ayunas, ECG reposo, FC máxima alcanzada, angina de esfuerzo, depresión ST (Oldpeak) y pendiente ST (Slope).
  - **Casos Preconfigurados (Presets):**
    - *Caso 1 (Bajo Riesgo):* Paciente joven asintomático (< 15%).
    - *Caso 2 (Moderado):* Paciente hipertenso con dislipidemia (40 - 50%).
    - *Caso 3 (Crítico):* Paciente mayor con angina típica y depresión ST descendente (> 85%).
- **Notas del Orador:**
  > "El módulo de predicción no es una simple calculadora empírica; combina regresión logística entrenada con el modelo log-odds de Framingham y Diamond-Forrester, permitiendo evaluar la reserva coronaria y estratificar el riesgo en Bajo, Moderado, Alto o Crítico."

---

### Diapositiva 7: Visualización Multivariable y Prescripción Médica
- **Título:** Gráfico Radar de Factores e Indicaciones Clínicas
- **Puntos Clave:**
  - **Gráfico Spider/Radar de 6 Dimensiones:** Proyección poligonal que compara simultáneamente los 6 factores cardinales del paciente frente al polígono de referencia normal de seguridad biológica.
  - **Definición de Enfermedad Cardíaca con Código CIE-10:** Diagnóstico estructurado (*I25.1 Cardiopatía Isquémica Aterosclerótica* / *Z00.0 Examen Normal*).
  - **Recomendaciones Basadas en Guías ACC/AHA:**
    - *No Farmacológicas:* Dieta mediterránea, 150-300 min/sem de ejercicio aeróbico, cesación tabáquica estricta, IMC 18.5-24.9.
    - *Farmacológicas:* Estatinas de alta intensidad (Atorvastatina 40-80 mg), Aspirina 100 mg, IECAs/ARA-II, Beta-bloqueantes cardioselectivos.
    - *Seguimiento:* Derivación a cateterismo / angiotac coronario según estrato de riesgo.
- **Notas del Orador:**
  > "El gráfico radar permite que el médico o el estudiante identifique de un solo vistazo cuál es el factor limitante en el paciente: si es la dislipidemia, la isquemia inducible en la prueba de esfuerzo o el déficit cronótropo de frecuencia cardíaca."

---

### Diapositiva 8: Window 3 - Simulador Clínico (SkillStat Game)
- **Título:** Ventana 3: SkillStat 6-Second Challenge & Evaluación
- **Puntos Clave:**
  - **Emulación de Alta Fidelidad de SkillStat:**
    - Panel interactivo de 5 columnas con los 27 ritmos de Lead II.
    - Botón "Play" que inicia un desafío contrarreloj de 60 segundos.
    - Muestra un trazado desconocido con características reales (frecuencia, variabilidad, ruido bioeléctrico).
  - **Métricas en Pantalla en Tiempo Real:**
    - Contador de intentos (`# Attempts`).
    - Contador de aciertos (`# Correct`).
    - Precisión calculada (`% Accuracy`).
    - Racha actual y mejor racha histórica (`Streak / Best Streak`).
- **Notas del Orador:**
  > "La Ventana 3 traslada el aprendizaje pasivo al entrenamiento activo bajo presión. El cronómetro se detiene de inmediato cuando el usuario acierta, premiando la velocidad y la certeza diagnóstica."

---

### Diapositiva 9: Bucle Pedagógico y Modo "Prep"
- **Título:** Retroalimentación Formativa y Modo Prep
- **Puntos Clave:**
  - **Retroalimentación Inmediata:**
    - Tanto en acierto como en error, el simulador muestra un desglose de los criterios clave (frecuencia, regularidad, onda P y duración QRS).
    - En caso de error, resalta cuál era el diagnóstico correcto y en qué falló la interpretación.
  - **Integración con Modo "Prep":**
    - La interfaz dispone de un botón directo: *"Modo Prep / Estudiar este Ritmo"*.
    - Al presionarlo, el juego conmuta de manera inmediata a la Ventana 1 (LEARNING) con ese ritmo seleccionado y listo para su repaso teórico y medición con calipers.
- **Notas del Orador:**
  > "Esta conexión fluida entre el juego y el atlas de aprendizaje cierra el ciclo formativo: si el estudiante confunde una Fibrilación Auricular con un Flutter Auricular, un solo clic lo lleva al atlas para comparar la onda f caótica con la onda F en diente de sierra."

---

### Diapositiva 10: Demostración en Vivo (Live Demo)
- **Título:** Demostración Funcional de la Plataforma
- **Puntos de Demostración Durante la Exposición:**
  1. *Transición entre ritmos:* Cargar Ritmo Sinusal Normal, cambiar a Bloqueo AV 3° Grado (observar disociación AV y complejos anchos) y Fibrilación Ventricular (trazado caótico).
  2. *Uso del Caliper:* Medir un intervalo R-R en Bradicardia Sinusal y validar la frecuencia cardíaca calculada.
  3. *Predicción en Vivo:* Cargar el "Caso 3: Crítico" en la Ventana 2, observar el pico de riesgo y el gráfico radar alterado.
  4. *Ronda de Juego:* Resolver 2 desafíos en el SkillStat Game y demostrar la activación del Modo Prep.
- **Notas del Orador:**
  > "Procederé a realizar una breve demostración en vivo del software. Noten la fluidez del barrido a 60 FPS, el sonido sincronizado del pico R y la respuesta instantánea del caliper."

---

### Diapositiva 11: Conclusiones y Logros de Ingeniería Biomédica
- **Título:** Conclusiones e Impacto del Proyecto
- **Puntos Clave:**
  - **Cumplimiento Integral de Requerimientos:** Se completaron al 100% las 3 ventanas exigidas en el examen académico con un nivel de acabado B2B empresarial.
  - **Fidelidad Biofísica:** Modelado matemático exacto de 27 ritmos de Lead II con componentes Gaussianas, ruidos musculares y espículas de marcapasos.
  - **Enfoque Clínico Realista:** Inclusión de guías farmacológicas oficiales y dataset clásico de la literatura médica (UCI Cleveland).
  - **Despliegue Flexible:** Compatible con servidores FastAPI locales y ejecución directa autónoma en cualquier equipo para conferencias o clases prácticas.
- **Notas del Orador:**
  > "Este proyecto demuestra cómo la ingeniería de software aplicada a la biomedicina puede generar herramientas de docencia y soporte clínico de altísima calidad, preparadas para su uso en aulas universitarias o centros de simulación médica."

---

### Diapositiva 12: Sesión de Preguntas y Respuestas (Q&A Defense Prep)
- **Título:** Preguntas Anticipadas y Respuestas Técnicas
- **Pregunta 1: ¿Por qué se utilizó la derivación Lead II para el simulador?**
  - *Respuesta:* Lead II es la derivación bipolar estándar de extremidades cuyo eje eléctrico (aproximadamente +60°) es casi paralelo al eje de despolarización auricular y ventricular normal, haciendo que las ondas P, R y T presenten la mayor deflexión positiva y la máxima claridad para el diagnóstico del ritmo.
- **Pregunta 2: ¿Cómo se garantiza la sincronización exacta del audio QRS?**
  - *Respuesta:* Se calculan las coordenadas matemáticas de tiempo del pico R ($t_{peak}$) en el modelo paramétrico. Al renderizarse en el canvas continuo o estático, el procesador detecta el cruce de umbral y ejecuta `playRPeakBeep()` mediante Web Audio API con latencia inferior a 5 ms.
- **Pregunta 3: ¿Qué diferencia existe entre el cálculo clínico de riesgo y el modelo ML?**
  - *Respuesta:* El modelo ML ajusta pesos basados en el dataset Cleveland (regresión logística supervisada), mientras que el componente clínico incorpora la lógica de Framingham y Diamond-Forrester para ponderar variables agudas como la depresión del ST y la pendiente descendente, logrando una estratificación balanceada y libre de sobreajuste.
- **Notas del Orador:**
  > "Muchas gracias por su atención. Quedo a su entera disposición para responder cualquier duda técnica o clínica respecto a la plataforma."
