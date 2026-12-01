# Risk AI - Arquitectura del sistema

## Arquitectura general

Risk AI utiliza una arquitectura modular basada en agentes inteligentes, recuperación de información, herramientas de cálculo, memoria y observabilidad.

## Componentes

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Agente inteligente | LangGraph | Coordinar herramientas y respuestas |
| Modelo de lenguaje | Gemini | Interpretar consultas |
| Planificador | LangGraph | Planificar y replanificar tareas |
| RAG | Chroma y embeddings locales | Recuperar información contextual |
| Estadísticas exactas | Pandas | Calcular cantidades desde el CSV |
| Seguridad | Python | Validar entradas y proteger credenciales |
| Memoria | MemorySaver y Chroma | Mantener contexto y preferencias |
| Observabilidad | Python y psutil | Registrar métricas y eventos |
| Dashboard | Streamlit y Plotly | Visualizar resultados |
| Datos | CSV | Almacenar registros simulados |

## Diagrama de arquitectura

```mermaid

flowchart TD

    U[Usuario] --> S[Validacion de seguridad]

    S --> A[Agente LangGraph]

    S --> P[Planificador]

    P --> A

    A <--> L[Gemini]

    A <--> M[Memoria]

    A --> R[RAG]

    A --> E[Estadisticas exactas]

    A --> C[Calculo de riesgo]

    A --> G[Generacion de reportes]

    R --> V[(Chroma)]

    E --> D[(CSV de siniestros)]

    C --> D

    A --> O[Observabilidad]

    O --> T[Logs y metricas]

    T --> B[Dashboard Streamlit]

```

## Flujo de procesamiento

1. El usuario realiza una consulta.

2. El sistema valida la entrada.

3. El agente interpreta la solicitud.

4. Se seleccionan las herramientas necesarias.

5. Se consultan los datos correspondientes.

6. Se genera una respuesta.

7. Se redactan las credenciales detectadas en las salidas.

8. Durante las pruebas instrumentadas se registran métricas y trazas.

9. El dashboard permite analizar los resultados almacenados.

## Decisiones de arquitectura

- Separar la búsqueda semántica de los cálculos estadísticos exactos.

- Mantener una estructura modular.

- Validar entradas antes de utilizar el modelo de lenguaje.

- Conservar los resultados originales para comparar las mejoras.

- Separar la visualización de resultados de la ejecución del agente.

## Limitaciones

- Dependencia de un proveedor externo de inteligencia artificial.

- Datos simulados con fines académicos.

- Memoria persistente sin aislamiento completo entre usuarios.

- Protección contra inyecciones basada parcialmente en reglas heurísticas.

- Observabilidad experimental mediante baterías de pruebas.

- Integración de fuentes externas en el RAG pendiente de verificar.

- Requiere validación adicional antes de su uso en producción.




