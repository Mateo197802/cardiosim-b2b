# Análisis de señales electrocardiográficas sintéticas para la enseñanza de ritmos cardíacos

**CardioSim B2B** · Fisiología II / Ingeniería Biomédica · Yachay Tech

[Aplicación en GitHub Pages](https://mateo197802.github.io/cardiosim-b2b/) · [Repositorio privado de GitHub](https://github.com/Mateo197802/cardiosim-b2b)

CardioSim B2B es un simulador web para estudiar la morfología y la temporalidad de señales de electrocardiograma (ECG) sintéticas en derivación II. Permite comparar patrones, practicar la medición de intervalos y reconocer ritmos en tiras de seis segundos. Incluye un ejercicio independiente de clasificación con variables cardiovasculares tabulares.

## Módulos

| Módulo | Actividad |
| --- | --- |
| Aprendizaje | Explorar 27 patrones y un escenario adicional de asistolia. Alternar entre el barrido dinámico y la tira de seis segundos, consultar fichas y usar el compás electrónico. |
| Clasificación cardiovascular | Comparar casos ficticios con un formulario de 11 variables y un gráfico radar de seis ejes. El módulo utiliza los valores tabulares del formulario. |
| Práctica de ritmos | Identificar el patrón de una tira sintética en un desafío de 60 segundos, consultar los criterios del ritmo y abrir ese patrón en el atlas mediante el modo Prep. |

## Método de síntesis y medición

Para los patrones con complejos identificables, el generador combina componentes gaussianos que representan las ondas P, Q, R, S y T. Cada componente tiene un centro temporal, un ancho y una amplitud. El ritmo modifica el calendario de activaciones, la morfología o el acoplamiento entre activación auricular y ventricular. La fibrilación ventricular y la asistolia usan expresiones específicas del simulador.

Las tiras se generan a **250 Hz**, con un intervalo de **4 ms** entre muestras. Una tira de seis segundos contiene **1 500 muestras**. El generador devuelve tiempos en segundos, amplitudes en milivoltios e índices de onda R cuando corresponde. Las marcas R provienen de la síntesis y sirven como referencia del ejercicio. El monitor dinámico genera su propio trazado y puede emitir un tono de telemetría sintético asociado al evento de latido.

Si se cuentan $N$ complejos QRS en seis segundos, la estimación es $10N$ latidos por minuto. Para dos ondas R consecutivas separadas por $\Delta t$ milisegundos, la frecuencia correspondiente al intervalo es $60\,000/\Delta t$ latidos por minuto. Por ejemplo, un intervalo R–R de 1 000 ms corresponde a 60 latidos por minuto. Las lecturas del compás son aproximaciones en pantalla. La cuadrícula, el trazado y el compás emplean escalas gráficas propias, por lo que el valor nominal de 25 mm/s y 10 mm/mV sirve como referencia didáctica.

Implementaciones de referencia en el repositorio [Python](backend/app/core/ecg_synthesizer.py), [TypeScript](frontend/src/services/ecgSynthesizerClient.ts) y [monitor dinámico](frontend/src/components/ecg/DynamicECGCanvas.tsx).

## Clasificación cardiovascular y alcance

- **En GitHub Pages**, el navegador suma puntuaciones por variable y aplica una transformación logística. Los umbrales de la interfaz agrupan el resultado para comparar ejemplos.
- **Con FastAPI**, el servidor intenta ajustar una regresión logística sobre el [CSV local](backend/app/data/cleveland_heart.csv). El archivo tiene 88 filas, 11 predictores y una etiqueta binaria `target`. Si falla el ajuste o la inferencia, el servidor recurre al cálculo heurístico.
- **Procedencia y evaluación.** La colección *Heart Disease* de UCI es una referencia para el esquema de variables. El repositorio carece de un registro de procedencia y recodificación por fila que permita atribuir el CSV a la cohorte completa de Cleveland. El código ajusta el modelo con las filas disponibles y carece de una evaluación independiente de discriminación, calibración o generalización. [Referencia de UCI](https://doi.org/10.24432/C52P4X).

El proyecto está destinado a docencia. Utiliza los casos de ejemplo y las señales sintéticas para practicar la interpretación del trazado y comparar salidas del clasificador. Quedan fuera de su alcance el diagnóstico, el pronóstico y las decisiones terapéuticas para pacientes. La regresión logística recibe las 11 variables tabulares del formulario y el simulador de ECG genera las señales por separado.

## Ejecución local

El despliegue de GitHub Pages publica el frontend de React. Para ejecutar también la API, usa dos terminales de PowerShell desde la raíz del repositorio. Usa Node.js 20, la versión configurada en el [flujo de despliegue](.github/workflows/deploy-pages.yml), y Python 3.12 como entorno de referencia.

**Terminal 1 · API**

```powershell
cd backend
python -m venv venv
.\venv\Scripts\python.exe -m pip install -r requirements.txt
.\venv\Scripts\python.exe -m uvicorn app.main:app --host 127.0.0.1 --port 8000
```

**Terminal 2 · Interfaz**

```powershell
cd frontend
npm.cmd ci
npm.cmd run dev
```

Abre [la interfaz local](http://localhost:5173/) o [la documentación OpenAPI](http://127.0.0.1:8000/docs). En Windows también está disponible el lanzador [run.bat](run.bat). Para una demostración sin instalar Node.js ni Python, abre [standalone/index.html](standalone/index.html) desde una copia local. Esa versión carga estilos, fuentes e iconos externos.

## Verificación técnica

Desde la raíz del repositorio, después de instalar las dependencias:

```powershell
npm.cmd --prefix frontend run build
.\backend\venv\Scripts\python.exe -m pytest backend/tests -q
```

La compilación verifica TypeScript y genera `frontend/dist/`. Las pruebas funcionales cubren el catálogo, la generación de trazados, respuestas del clasificador y la verificación del desafío.

Para una comprobación visual, abre el ritmo sinusal normal, observa el barrido durante varios latidos y cambia a la tira de seis segundos. Compara el conteo de complejos con la estimación de frecuencia y usa el compás entre dos marcas R. En el modo de práctica, responde un desafío y comprueba la transición al atlas con el modo Prep.

## Documentación

- [Manual de usuario](docs/Manual_Usuario_ECG_Sim.md)
- [Guion para la defensa oral](docs/Presentacion_Defensa_ECG.md)
- [Documento maestro y catálogo de ritmos](docs/DOCUMENTO_MAESTRO_INSTRUCCIONES_Y_CONTENIDO_COMPLETO.md)
