# Risk AI - Traspaso tecnico EFT

Responsable: Lucia Salazar
Asignatura: Ingenieria de Soluciones con Inteligencia Artificial
Proyecto: Agente inteligente de riesgo vial

## 1. Materiales disponibles

- docs/eft/01_caso_organizacional.md
- docs/eft/02_arquitectura.md
- docs/arquitectura.png
- docs/memoria.png
- docs/planificador.png
- dashboard.py
- notebooks/Risk_AI_Observabilidad_Seguridad.ipynb
- evidencias/eft/observabilidad/
- evidencias/eft/seguridad/
- evidencias/eft/mejoras/
- resultados/base/
- resultados/mejorado/

## 2. Resultados experimentales

| Indicador | Base | Mejorado |
| --- | --- | --- |
| Ejecuciones | 39 | 39 |
| Precision | 94.9% | 97.4% |
| Consistencia | 97.4% | 94.9% |
| Errores tecnicos | 0% | 0% |
| Latencia media | 2567.5 ms | 2496.7 ms |
| Latencia P95 | 6876.2 ms | 5777.2 ms |
| RAM media | 706.2 MB | 318.4 MB |

Validacion independiente: 56 de 56 comprobaciones coincidentes.

## 3. Ejecucion

Actualizar repositorio:
    git pull origin main

Instalar dependencias:
    python -m pip install -r requirements.txt

Ejecutar dashboard:
    python -m streamlit run dashboard.py

Validar resultados:
    python -m observabilidad.validar_informe

Abrir Notebook:
    python -m jupyterlab

El Notebook de observabilidad utiliza resultados existentes
y no requiere nuevas llamadas a Gemini.

## 4. Pendientes de Alexis

- Documentar prompts y configuracion del LLM.
- Verificar e integrar fuentes internas y externas del RAG.
- Documentar herramientas del agente.
- Documentar memoria de corto y largo plazo.
- Documentar planificacion y replanificacion.
- Preparar Notebook de implementacion del agente.
- Incorporar evidencias de funcionamiento.
- Integrar ambas partes en la entrega final.

## 5. Pendientes conjuntos

- Integrar informe academico en PDF.
- Revisar diagramas y referencias.
- Completar justificaciones tecnicas y reflexiones propias.
- Verificar la ejecucion de los notebooks.
- Preparar defensa individual.
- Revisar requisitos de entrega en AVA y correo docente.

## 6. Limitaciones

- El conjunto de siniestros utilizado es simulado.
- La consistencia disminuyo 2.5 puntos porcentuales.
- El LLM concentra el 92.7% del tiempo de etapas medidas.
- Las protecciones contra inyecciones son heuristicas.
- La memoria persistente no tiene aislamiento completo por usuario.
- No se ha realizado una prueba de carga en produccion.
- El Notebook fue ejecutado localmente; falta verificar Colab.
- No se deben incluir credenciales en los entregables.

## 7. Repositorio

https://github.com/kodevlyu/agente-riesgo-vial

Rama: main
