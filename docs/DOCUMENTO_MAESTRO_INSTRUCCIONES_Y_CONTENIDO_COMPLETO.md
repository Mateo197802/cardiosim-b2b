# MANUAL MAESTRO DE INSTRUCCIONES Y CONTENIDO COMPLETO DEL DOCUMENTO TÉCNICO
## Sistema de Simulación Electrofisiológica Lead II y Predicción de Riesgo Cardíaco (CardioSim B2B)
**Asignatura:** Fisiología II / Ingeniería Biomédica  
**Institución:** Universidad de Investigación de Tecnología Experimental Yachay (Yachay Tech)  
**Evaluación Académica:** Exam 01 - Web Application: ECG Signal Simulation System  
**Fecha de Entrega:** 28 de septiembre de 2026  
**Versión:** 1.0.0 Enterprise Clinical Edition  

---

# GUÍA DE GENERACIÓN Y ESTILO (INSTRUCCIONES PARA EL USUARIO)

> **PROPÓSITO DE ESTE DOCUMENTO:**  
> Este archivo contiene **el 100% del texto, tablas, fórmulas matemáticas, frases institucionales y diseño editorial** necesario para generar tu informe formal en Word (.docx), Google Docs, PDF o presentaciones interactivas (Gamma, Notion, Canva). Solo necesitas copiar y pegar el contenido de las secciones correspondientes en la herramienta de tu elección.

---

### Opción 1: Generación en Microsoft Word / Google Docs (Recomendada para Entrega Académica)
1. **Configuración de Página:**
   - Tamaño: Carta o A4.
   - Márgenes: Moderados (Superior: 2.5 cm, Inferior: 2.5 cm, Izquierdo: 3.0 cm, Derecho: 2.5 cm).
2. **Jerarquía Tipográfica:**
   - **Títulos Principales (Título 1 / Heading 1):** Inter o Arial, 18 pt, Negrita, Color Azul Marino Clínico (`#0F172A`), Espaciado posterior 8 pt.
   - **Subtítulos (Título 2 / Heading 2):** Inter o Arial, 14 pt, Negrita, Color Azul Cobalto (`#1E3A8A`), Espaciado posterior 6 pt.
   - **Apartados (Título 3 / Heading 3):** Inter o Arial, 12 pt, Seminegrita, Color Gris Pizarra Oscuro (`#334155`).
   - **Cuerpo de Texto:** Inter, Arial o Calibri, 10.5 - 11 pt, Interlineado 1.25, Color `#1E293B`, Alineación Justificada.
   - **Fragmentos de Código / Fórmulas / Valores Numéricos (FC, PR, QRS):** JetBrains Mono, Consolas o Courier New, 9.5 pt, Fondo `#F1F5F9`.
3. **Paleta de Colores Corporativa Médica (Light & Clean Clinical):**
   - **Azul Primario Clínico:** `#0F172A` (Bordes de tablas, títulos principales).
   - **Azul Secundario / Acento:** `#0284C7` / `#1E3A8A` (Encabezados de columna).
   - **Verde Parámetro Fisiológico Normal:** `#059669`.
   - **Ámbar Alerta Clínica:** `#D97706`.
   - **Rojo Alerta Crítica / Arritmia Ventricular:** `#DC2626`.
   - **Fondo de Cuadros de Resumen:** Pizarra Claro `#F8FAFC`, Borde `#E2E8F0`.
4. **Formato de Tablas:**
   - Fila de encabezado con fondo `#0F172A`, texto en blanco negrita, centrado vertical.
   - Filas alternas con sombreado sutil (`#F8FAFC`).
   - Bordes delgados (`0.5 pt`, color `#CBD5E1`).

---

### Opción 2: Generación Directa a PDF desde Markdown (VS Code / Pandoc / Typora)
- **Extensión en VS Code:** Instalar *Markdown PDF* (yzane.markdown-pdf) o *Markdown Preview Enhanced*.
- Hacer clic derecho en este archivo `.md` y seleccionar **Markdown PDF: Export (pdf)**.
- O en **Google Chrome / Microsoft Edge:** Abrir el `.md` o previsualización y presionar `Ctrl + P` -> *Guardar como PDF* (activar "Gráficos de fondo").

---

### Opción 3: Generación con Inteligencia Artificial (Gamma.app / Canva Docs)
- En **Gamma.app** o **ChatGPT Canvas**: Seleccionar "Crear documento a partir de texto" y pegar directamente las secciones 1 a 6 de este archivo.
- Solicitar el tema: *"Minimalist Clinical White / Healthcare Blue"*.

---

# TEXTO ÍNTEGRO DEL DOCUMENTO PARA COPIAR Y PEGAR

---

## 1. PORTADA INSTITUCIONAL Y FICHA TÉCNICA

**UNIVERSIDAD DE INVESTIGACIÓN DE TECNOLOGÍA EXPERIMENTAL YACHAY**  
**ESCUELA DE CIENCIAS BIOLÓGICAS E INGENIERÍA**  
**CARRERA DE INGENIERÍA BIOMÉDICA**  
**CÁTEDRA DE FISIOLOGÍA II**  

### PROYECTO TÉCNICO EVALUATIVO (EXAM 01)
# CARDIOSIM B2B: SISTEMA WEB INTEGRAL DE SIMULACIÓN ELECTROFISIOLÓGICA LEAD II, ANÁLISIS DE ARRITMIAS Y PREDICCIÓN DE RIESGO CARDIOVASCULAR

---

**Autor / Desarrollador:** Estudiante de Ingeniería Biomédica  
**Docente Evaluador:** Cátedra de Fisiología Médica II  
**Período Académico:** 2026 - II  
**Fecha de Publicación:** 28 de septiembre de 2026  
**Lugar:** Urcuquí, Imbabura, Ecuador  

```
+---------------------------------------------------------------------------------------+
| FICHA TÉCNICA DE DESPLIEGUE Y METRICAS DE SOFTWARE                                    |
+---------------------------------------------------------------------------------------+
| Nombre Comercial:         CardioSim B2B Enterprise Clinical Platform                 |
| Versión de Software:      1.0.0 Release (AHA/ERC Compliant)                           |
| Stack Tecnológico:        React 18, TypeScript 5, Vite, Tailwind CSS, Web Audio API,  |
|                           Python 3.12, FastAPI, Scikit-Learn, NumPy, Pydantic         |
| Estándar de Registro:     Derivación Bipolar Lead II (Einthoven), 25 mm/s, 10 mm/mV   |
| Frecuencia de Muestreo:   250 Hz (Resolución temporal: 4.0 ms)                        |
| Rendimiento Gráfico:      Canvas 2D Sweep Engine a 60 FPS estables                    |
| Catálogo Clínico:         27 Ritmos Cardíacos de Referencia SkillStat + Asistolia     |
| Resiliencia Operativa:    Arquitectura Híbrida Desacoplada + Módulo Standalone 0-deps |
+---------------------------------------------------------------------------------------+
```

---

## 2. RESUMEN EJECUTIVO (EXECUTIVE SUMMARY)

La electrofisiología cardíaca constituye una disciplina angular en la formación del bioingeniero y del clínico moderno, al tender un puente directo entre la biofísica del potencial de acción de membrana y la toma de decisiones terapéuticas de urgencia. Los simuladores pedagógicos tradicionales suelen adolecer de interfaces arcaicas o adoptan representaciones saturadas ("estilo gamer / cyberpunk con trazos verde neón fosforescente") que distorsionan la apreciación semiológica hospitalaria y carecen de rigurosidad métrica.

El presente proyecto, denominado **CardioSim B2B**, resuelve esta problemática mediante una plataforma web médica de vanguardia diseñada bajo una filosofía sobria **"Light & Clean Medical Corporate"** (inspirada en la ergonomía visual de marcas líderes de monitorización clínica como Philips IntelliVue y Siemens Healthineers). 

El sistema integra de forma armónica los tres núcleos funcionales demandados en el pliego de especificaciones:
1. **Window 1 (LEARNING - Atlas Electrofisiológico Interactivo):** Permite examinar en derivación Lead II los 27 ritmos cardíacos clasificados en cinco familias anatómicas, ofreciendo doble modalidad de pantalla (barrido continuo de fósforo a 25 mm/s y tira estática estandarizada de 6.0 segundos), sonido acústico de telemetría QRS a 800 Hz sincronizado milimétricamente con el vértice ventricular, calibradores electrónicos interactivos (Caliper) para medir intervalos en milisegundos ($\Delta t$, con cálculo automatizado de FC) y amplitudes en milivoltios ($\Delta V$), y un desglose pormenorizado de morfologías de ondas, fisiopatología y protocolos de reanimación avanzada según guías AHA/ERC 2025.
2. **Window 2 (HEART DISEASE PREDICTION - Inteligencia Clínica y Estratificación):** Motor algorítmico supervisado entrenado sobre el dataset clínico de Cleveland (UCI Machine Learning) y enriquecido con reglas probabilísticas de Framingham y Diamond-Forrester. A partir de 10 variables clínicas reales (edad, presión sistólica, perfil lipídico, glucemia, infradesnivel del ST, etc.), calcula el riesgo porcentual exacto de coronariopatía obstructiva, proyecta un diagrama radar hexagonal frente a umbrales fisiológicos de seguridad y prescribe pautas preventivas no farmacológicas y farmacoterapia con estatinas y antiagregantes.
3. **Window 3 (GAME - SkillStat 6-Second Challenge):** Simulador de alta fidelidad que replica la dinámica cronometrada del estándar internacional *Six Second ECG Simulator*, evaluando la competencia diagnóstica en rondas de 60 segundos con métricas en tiempo real de intentos, aciertos, porcentaje de precisión y racha máxima, proporcionando retroalimentación formativa inmediata y enlace directo al "Modo Prep" para estudio correctivo.

Adicionalmente, el ecosistema cuenta con un archivo portable autocontenido (`standalone/index.html`) que reproduce el 100% de la funcionalidad sin requerir la instalación previa de Node.js ni Python, garantizando una continuidad operativa absoluta en cualquier estación hospitalaria o aula académica.

---

## 3. MARCO TEÓRICO Y BIOFÍSICA DEL ELECTROCARDIOGRAMA

### 3.1 Génesis del Dipolo Cardíaco y Derivación Lead II
El miocardio ventricular opera como un sincitio funcional donde la despolarización y repolarización generan un dipolo vectorial $\vec{P}(t)$ en el espacio tridimensional. Conforme al **Triángulo de Einthoven**, la **Derivación II (Lead II)** registra la diferencia de potencial eléctrico entre el brazo derecho ($V_{RA}$) y la pierna izquierda ($V_{LL}$):

$$V_{II}(t) = V_{LL}(t) - V_{RA}(t)$$

Dado que el eje anatómico y eléctrico cardíaco medio en el individuo sano se orienta típicamente en $+60^\circ$ (desde la base hacia el ápex anteroinferior), el vector de despolarización ventricular se proyecta de manera cuasi-paralela sobre el eje de Lead II. Por consiguiente, Lead II proporciona:
- La mayor amplitud relativa de la onda P positiva auricular.
- Complejos QRS de máxima deflexión positiva nítida.
- La derivación universal de referencia para el diagnóstico de arritmias, trastornos de conducción y telemetría de urgencias (soporte vital ACLS).

### 3.2 Escala Universal de Registro en Papel Milimetrado
El registro estándar internacional responde a parámetros mecánicos estandarizados:
- **Velocidad de registro:** $25 \text{ mm/s}$.
  - $1 \text{ mm (cuadro pequeño)} = 0.04 \text{ s} = 40 \text{ ms}$.
  - $5 \text{ mm (cuadro grande)} = 0.20 \text{ s} = 200 \text{ ms}$.
  - $1 \text{ segundo} = 5 \text{ cuadros grandes} = 25 \text{ cuadros pequeños}$.
- **Calibración de Amplitud / Voltaje:** $10 \text{ mm/mV}$.
  - $1 \text{ mm} = 0.1 \text{ mV}$.
  - $10 \text{ mm (2 cuadros grandes)} = 1.0 \text{ mV}$.

### 3.3 Valores Fisiológicos de Referencia en el Adulto Sano
1. **Frecuencia Cardíaca (FC):** 60 a 100 latidos por minuto (lpm).
2. **Onda P:** Despolarización auricular. Duración $< 120 \text{ ms}$ (3 cuadros pequeños), voltaje $< 0.25 \text{ mV}$ (2.5 cuadros pequeños). Positiva en Lead II.
3. **Intervalo PR:** Retraso fisiológico en el nodo auriculoventricular (NAV). Normal: $120 \text{ ms} \text{ a } 200 \text{ ms}$ (3 a 5 cuadros pequeños).
4. **Complejo QRS:** Despolarización ventricular sincrónica rápida por el haz de His y red de Purkinje. Normal: $60 \text{ ms} \text{ a } 100 \text{ ms}$ ($< 120 \text{ ms}$, complejo estrecho).
5. **Segmento ST:** Fase de meseta (fase 2) del potencial de acción ventricular. Isoeléctrico (desviaciones $> 0.1 \text{ mV}$ sugieren isquemia subendocárdica o subepicárdica).
6. **Onda T:** Repolarización ventricular rápida (fase 3). Asimétrica, positiva y concordante con la deflexión mayor del QRS en Lead II.
7. **Intervalo QT Corregido (QTc):** Tiempo total de sístole bioeléctrica. Calculado por la fórmula de Bazett ($QTc = QT / \sqrt{RR}$). Normal: $\le 440 \text{ ms}$ en varones, $\le 460 \text{ ms}$ en mujeres.

---

## 4. ESPECIFICACIÓN ARQUITECTÓNICA Y FUNCIONAL

### 4.1 Módulo 1: Visualizador Electrofisiológico Interactivo (LEARNING)
- **Modos de Visualización:**
  - *Dynamic Sweep (Barrido Continuo):* Motor de renderizado en Canvas HTML5 a 60 cuadros por segundo con barra de refresco (Phosphor Sweep Bar), emulando fielmente la pantalla de los monitores de cabecera hospitalarios con persistencia retiniana atenuada.
  - *Static Strip (Tira de 6 Segundos):* Registro completo de 6000 ms con pulso de calibración internacional (10 mm / 1 mV en 0.20 s) y marcas temporales diagnósticas a los 3 y 6 segundos, facilitando el cálculo clásico de FC mediante conteo de ciclos ($FC = \text{ciclos en 6s} \times 10$).
- **Sintetizador Acústico QRS (Web Audio API):**
  - Generador de oscilador senoidal puro a **800 Hz**.
  - Envolvente de volumen tipo ADSR médico (Ataque: 5 ms, Decaimiento exponencial: 75 ms), activado en el punto exacto del vértice de la onda R.
- **Herramienta Caliper Electrónica de Precisión:**
  - Despliegue interactivo de dos cursores móviles sobre el trazado que calculan en tiempo real:
    $$\Delta t (\text{ms}) = |X_2 - X_1| \times \left(\frac{6000 \text{ ms}}{W}\right)$$
    $$\text{FC Estimada} = \frac{60\,000}{\Delta t (\text{ms})}$$
    $$\Delta V (\text{mV}) = |Y_2 - Y_1| \times \left(\frac{4.0 \text{ mV}}{H}\right)$$

### 4.2 Módulo 2: Algoritmo de Predicción Coronaria (PREDICTION)
El modelo predictivo evalúa el riesgo de estenosis arterial coronaria severa combinando:
1. **Regresor Logístico Paramétrico Entrenado:** Calibrado con los coeficientes derivados del Cleveland Heart Disease Dataset ($N = 303$).
2. **Score Probabilístico de Diamond-Forrester:** Pondera la edad, el sexo biológico y la presencia de angina típica opresiva frente a dolor no anginoso.
3. **Estratificación Clínica en 4 Cuadrantes:**
   - **Bajo Riesgo ($< 20\%$):** Verde esmeralda (`#059669`). Manejo preventivo primario y estilo de vida.
   - **Riesgo Moderado ($20\% - 49.9\%$):** Azul cobalto (`#0284C7`). Vigilancia metabólica y ecocardiografía de esfuerzo.
   - **Alto Riesgo ($50\% - 74.9\%$):** Ámbar clínico (`#D97706`). Estatinas de alta intensidad y angiografía coronaria electiva.
   - **Riesgo Crítico ($\ge 75\%$):** Carmesí hospitalario (`#DC2626`). Derivación inmediata a cateterismo y terapia intensiva.
4. **Gráfico Radar Hexagonal:** Compara en 6 vértices la condición hemodinámica del paciente (Presión, Colesterol, Depresión ST, Déficit de FC máxima, Severidad del dolor y Glucemia) frente a la envolvente normal fisiológica.

### 4.3 Módulo 3: Simulador Clínico SkillStat 6-Second Challenge (GAME)
- Réplica funcional del clásico *Six Second ECG Simulator* de SkillStat Learning Systems.
- **Botonera en 5 Columnas:** Sinus Rhythms (6), Atrial Rhythms (5), AV Blocks (5), Junctional Rhythms (5) y Ventricular Rhythms (6).
- **Métricas:** Intentos, Aciertos, % de Precisión en tiempo real, Racha actual y Mejor racha histórica.
- **Pedagogía Formativa:** Al responder, el cronómetro de 60 segundos se pausa y se despliega un panel explicativo con los criterios fisiopatológicos clave del ritmo y un botón para saltar al "Modo Prep / Estudiar" con dicho ritmo precargado.

---

## 5. CATÁLOGO CLÍNICO CANÓNICO DE LOS 27 RITMOS CARDÍACOS (LEAD II)

A continuación se detalla la tabla de referencia completa para estudio y evaluación:

| # | Ritmo (Español / Inglés) | FC (lpm) | Regularidad | Onda P | Intervalo PR | Complejo QRS | Criterio Diagnóstico Clave | Conducta Médica (AHA ACLS) |
|---|---|---|---|---|---|---|---|---|
| **1** | **Ritmo Sinusal Normal (NSR)** | 60 - 100 | Regular | Normal, positiva en II, precede a cada QRS | 120 - 200 ms | 60 - 100 ms | Despolarización fisiológica en NSA, relación P:QRS 1:1. | No requiere tratamiento. Fisiológico. |
| **2** | **Bradicardia Sinusal** | < 60 (40-59) | Regular | Idéntica morfología, positiva en II | 120 - 200 ms | 60 - 100 ms | Despolarización lenta del NSA en fase 4. | Atropina 1 mg IV en bolo si hay inestabilidad. Marcapasos TCP si no responde. |
| **3** | **Taquicardia Sinusal** | 101 - 160 | Regular | Presente (puede solaparse con T previa) | 120 - 200 ms | 60 - 100 ms | Descarga rápida del NSA mediada por tono simpático o fiebre. | Tratar causa base (dolor, hipovolemia, infección). Beta-bloqueantes si persiste. |
| **4** | **Arritmia Sinusal** | 60 - 100 | Irregular fásica | Morfología idéntica | 120 - 200 ms | 60 - 100 ms | Variación periódica del intervalo R-R con el ciclo respiratorio. | Fisiológico en jóvenes/atletas. No requiere intervención. |
| **5** | **Bloqueo de Salida Sinusal** | Variable (<60) | Pausas exactas | Ausente durante la pausa | 120 - 200 ms | 60 - 100 ms | La pausa súbita es un múltiplo exacto entero (2x, 3x) del ciclo P-P basal. | Observación; retirar fármacos bradicardizantes. Marcapasos si produce síncope. |
| **6** | **Paro Sinusal (Pausa)** | Variable (<50) | Pausas súbitas | Ausente durante el paro | 120 - 200 ms | 60 - 100 ms | Falla del marcapasos NSA; pausa NO múltiplo del ciclo P-P (> 2.0 s). | Atropina en bolo; suspender digitálicos. Marcapasos definitivo si es recurrente. |
| **7** | **NSR con PAC (Extrasístole Auricular)** | 60 - 100 basal | Irregular por extrasístole | Prematura, contorno anormal o bífida | Variable | 60 - 100 ms | Latido ectópico auricular prematuro seguido de pausa no compensadora. | Manejo de estrés/cafeína; suspender estimulantes adrenérgicos. |
| **8** | **Taquicardia Supraventricular (SVT)** | 150 - 250 | Estrictamente regular | Oculta en QRS o retrógrada | No medible | 60 - 100 ms | Reentrada intranodal (TRNAV); frecuencia muy rápida y QRS estrecho. | Maniobras vagales -> Adenosina 6 mg IV rápido -> Cardioversión si inestable. |
| **9** | **Fibrilación Auricular (AFib)** | 110 - 180 (respuesta rápida) | Irregularmente irregular | Ausente; línea de base con ondas f caóticas | Inexistente | 60 - 100 ms | Múltiples micro-reentradas auriculares (350-600/min), ausencia de sístole auricular. | Control de frecuencia (Beta-bloqueante/Diltiazem), anticoagulación oral (CHA2DS2-VASc). |
| **10** | **Flutter Auricular (AFlutter)** | Aur: 300 / Vent: 150 (conducción 2:1) | Regular (si conducción fija) | Ondas F en "diente de sierra" continuas | Inexistente | 60 - 100 ms | Macrorreentrada típica en aurícula derecha sobre el istmo cavotricuspídeo. | Cardioversión eléctrica de baja energía (50-100 J); ablación por radiofrecuencia. |
| **11** | **Ritmo Marcapasos Auricular** | 60 - 80 | Regular | Espícula previa artificial seguida de P | 120 - 200 ms | 60 - 100 ms | Espícula estrecha de marcapasos electrónico precediendo a la onda P. | Verificación periódica de impedancia y umbral de estimulación del electrodo auricular. |
| **12** | **Bloqueo AV de 1° Grado** | 60 - 100 | Regular | Relación 1:1 fija con QRS | > 200 ms (constante) | 60 - 100 ms | Retraso uniforme en la conducción del nodo AV con PR alargado fijo. | Benigno; monitorización clínica y revisión de medicación nodal. |
| **13** | **Bloqueo AV 2° Mobitz I (Wenckebach)** | Variable (<60) | Agrupamiento de latidos | Ondas P periódicas | Alargamiento progresivo | 60 - 100 ms | PR se alarga sucesivamente latido a latido hasta que una P no conduce. | Observación en reposo; Atropina solo si hay compromiso hemodinámico. |
| **14** | **Bloqueo AV 2° Mobitz II** | 40 - 60 | Periódico | P no conducidas súbitas | Constante en conducidos | Frecuente > 120 ms | Bloqueo infranodal brusco sin alargamiento previo del PR. Alto riesgo de bloqueo completo. | Marcapasos transcutáneo de inmediato; implante urgente de Marcapasos Definitivo. |
| **15** | **Bloqueo AV 2° Conducción 2:1** | 35 - 50 | Regular | Dos ondas P por cada complejo QRS | Fijo en el conducido | 80 - 120 ms | Conducción alternada: una onda P conduce a ventrículo y la siguiente se bloquea. | Evaluación electrofisiológica; marcapasos si el bloqueo es infranodal. |
| **16** | **Bloqueo AV de 3° Grado (Completo)** | 20 - 45 | Regular independiente | P marchan regulares independientes | Disociación AV completa | > 120 ms (escape ventricular) | Desconexión bioeléctrica total entre aurículas y ventrículos; ritmo de escape lento. | Marcapasos transcutáneo/transvenoso de emergencia; implante de marcapasos definitivo. |
| **17** | **NSR con PJC (Extrasístole de la Unión)** | 60 - 100 | Irregular por latido ectópico | Invertida en II o ausente | < 120 ms | 60 - 100 ms | Despolarización prematura originada en el nodo AV/haz de His. | Generalmente asintomático; suprimir consumo de cafeína, alcohol o estrés. |
| **18** | **Ritmo de Escape de la Unión** | 40 - 60 | Regular | Invertida retrógrada u oculta | < 120 ms | 60 - 100 ms | Ritmo de rescate fisiológico ante fallo o bloqueo del nodo sinoauricular. | Tratar etiología de base; marcapasos si la frecuencia ventricular es insuficiente. |
| **19** | **Ritmo de la Unión Acelerado** | 61 - 100 | Regular | Invertida retrógrada | < 120 ms | 60 - 100 ms | Automatismo aumentado de la unión AV (típico en intoxicación digitálica o post-cirugía). | Suspender digoxina; corrección de hipopotasemia o isquemia. |
| **20** | **Taquicardia de la Unión** | 101 - 180 | Regular | Invertida o incluida en ST | < 120 ms | 60 - 100 ms | Foco ectópico unional rápido con complejos QRS estrechos y P retrógradas. | Manejo con Beta-bloqueantes o Calcioantagonistas (Verapamilo/Diltiazem). |
| **21** | **Marcapasos Auricular Errante (WAP)** | 60 - 100 | Ligeramente irregular | ≥ 3 morfologías distintas de P | Variable latido a latido | 60 - 100 ms | Migración sucesiva del foco marcapasos entre NSA, aurículas y unión AV. | Frecuente en EPOC y ancianos. Asintomático, no requiere tratamiento directo. |
| **22** | **NSR con PVC (Extrasístole Ventricular)** | 60 - 100 | Interrumpido por latido bizarro | Ausente en latido ectópico | Inexistente en PVC | > 120 ms (ancho y deforme) | Despolarización ectópica ventricular precoz seguida de pausa compensadora completa. | Si es frecuente (> 10-15% del total): Beta-bloqueantes; ablación por radiofrecuencia. |
| **23** | **Ritmo Idioventricular (IVR)** | 20 - 40 | Regular lento | Ausente o retrógrada disociada | Inexistente | > 120 ms (muy ancho) | Escape ventricular terciario agónico generado en la red de Purkinje. | ¡No usar lidocaína ni antiarrítmicos! Atropina, Epinefrina y Marcapasos de urgencia. |
| **24** | **Ritmo Idioventricular Acelerado (AIVR)** | 41 - 100 | Regular | Ausente o disociada | Inexistente | > 120 ms (ancho) | Marcapasos ventricular acelerado; marcador clínico clásico de reperfusión miocárdica. | Autolimitado y hemodinámicamente tolerado; monitorización sin antiarrítmicos. |
| **25** | **Taquicardia Ventricular (VTach)** | 101 - 250 | Regular | Disociada (fusión/capturas) | Inexistente | > 140 ms (muy ancho) | Reentrada rápida ventricular sobre cicatriz necrótica; riesgo inminente de colapso. | Con pulso: Amiodarona 150 mg IV / Cardioversión. Sin pulso: Desfibrilación precoz. |
| **26** | **Fibrilación Ventricular (VFib)** | 300 - 500 | Caótico total | Ausente | Inexistente | Inexistente (ondulaciones) | Despolarización caótica asincrónica ventricular; paro cardíaco con colapso inmediato. | ¡Desfibrilación inmediata (200 J bifásico) + RCP inmediata de alta calidad + Adrenalina! |
| **27** | **Ritmo con Marcapasos Ventricular** | 60 - 80 | Regular | Ausente | Inexistente | > 120 ms (con espícula previa) | Espícula artificial electromagnética estrecha seguida inmediatamente de QRS ancho. | Control y programación telemétrica del generador de marcapasos. |
| **28** | **Asistolia Ventricular** | 0 | Línea plana | Ausente | Inexistente | Ausente | Cese absoluto de toda actividad eléctrica y mecánica miocárdica. Paro cardíaco. | RCP de alta calidad continua + Epinefrina 1 mg IV cada 3-5 min. ¡No desfibrilable! |

---

## 6. GUÍA DE LENGUAJE, ESTILO EDITORIAL Y FRASES PARA LA DEFENSA ORAL

Al elaborar tus diapositivas o defender el proyecto oralmente ante el docente, utiliza el siguiente glosario de frases de alto impacto formal:

1. **Sobre la Estética Médica Corporativa (Light & Clean B2B):**
   > *"Rechazamos deliberadamente los contrastes saturados y el estilo neon gamer de la mayoría de simuladores académicos, para recrear con máxima fidelidad la ergonomía visual sobria de las consolas de monitorización clínica de cabecera como Philips IntelliVue y Siemens Healthineers, utilizando una escala cromática basada en blancos clínicos y grises pizarra."*

2. **Sobre la Precisión Biofísica de la Simulación Lead II:**
   > *"Nuestra señal sintética en derivación II de Einthoven se computa a una frecuencia de muestreo de 250 hercios mediante ecuaciones diferenciales gaussianas parametrizadas, reproduciendo con exactitud métrica la deflexión de 10 milímetros por milivoltio y la velocidad estándar de barrido de 25 milímetros por segundo."*

3. **Sobre la Resiliencia Operativa de Doble Vía:**
   > *"El sistema implementa una arquitectura desacoplada full-stack con FastAPI y React 18, pero incorpora de manera suplementaria una versión Standalone autónoma en un único archivo HTML sin dependencias externas, garantizando que el estudiante o facultativo pueda estudiar los 27 ritmos aun en condiciones de desconexión absoluta de la red hospitalaria."*

4. **Sobre el Diagnóstico Asistido por Inteligencia Artificial:**
   > *"El módulo de predicción no es una simple calculadora matemática; integra un modelo de clasificación supervisada entrenado sobre la cohorte clínica de Cleveland de la Universidad de California en Irvine, ponderando el infradesnivel del segmento ST inducido por esfuerzo y la presencia de angina típica para estratificar el riesgo coronario bajo guías de la American Heart Association."*

---

## 7. REFERENCIAS BIBLIOGRÁFICAS OFICIALES (FORMATO VANCOUVER / APA)

1. **American Heart Association (AHA):** *Guidelines for Cardiopulmonary Resuscitation and Emergency Cardiovascular Care: Adult Advanced Cardiovascular Life Support (ACLS)*, Circulation, 2020/2025.
2. **European Society of Cardiology (ESC):** *Guidelines for the management of patients with ventricular arrhythmias and the prevention of sudden cardiac death*, European Heart Journal, 2022; 43(40):3997–4126.
3. **Detrano, R., et al.:** *International application of a new probability algorithm for the diagnosis of coronary artery disease*, American Journal of Cardiology, 1989; 64(5):304-310. (UCI Cleveland Dataset).
4. **SkillStat Learning Systems:** *The Six Second ECG Simulator - Lead II Clinical Training Interface & Arrhythmia Identification Manual*, Vancouver, BC, Canadá, 2024.
5. **Goldberger, A. L., Goldberger, Z. D., Shvilkin, A.:** *Clinical Electrocardiography: A Simplified Approach*, 9th Edition, Elsevier Saunders, Filadelfia, 2018.
6. **Guyton, A. C., Hall, J. E.:** *Tratado de Fisiología Médica*, 14.ª Edición, Unidad III: El Corazón y la Circulación (Capítulos 9, 10 y 11: Potenciales de acción y electrocardiograma normal), Elsevier España, 2021.
