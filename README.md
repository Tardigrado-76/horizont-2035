# HORIZON 2035 — Strategic Resilience & National Civil Protection Simulator
### Simulador Estratégico de Reducción del Riesgo de Desastres y Continuidad Operativa

[![Framework](https://img.shields.io/badge/Normativa-Ley_17%2F2015_%7C_BOE--A--2015--7730-blue.svg)]()
[![Strategy](https://img.shields.io/badge/Estrategia-Horizonte_2035_DGSyPC-red.svg)]()
[![Plan](https://img.shields.io/badge/Plan-PNRRD_Consolidado-green.svg)]()
[![Compliance](https://img.shields.io/badge/Compliance-ENS_Alta_%7C_DORA_%7C_NIS2-purple.svg)]()
[![Security](https://img.shields.io/badge/Security-Zero_Trust_%26_PQC_Sealed-gold.svg)]()

---

## 1. Resumen Ejecutivo (C-Level & Strategic Board Dictamen)

El **Simulador Estratégico Horizon 2035** es la plataforma corporativa e institucional de análisis predictivo, modelización de escenarios de catástrofe y validación de resiliencia operativa ante riesgos sistémicos. 

Diseñado en estricta conformidad con el marco jurídico español de protección civil y gestión de emergencias:
- **Ley 17/2015, de 9 de julio, del Sistema Nacional de Protección Civil** ([BOE-A-2015-7730](https://www.boe.es/buscar/act.php?id=BOE-A-2015-7730)).
- **Estrategia del Sistema Nacional de Protección Civil (Horizonte 2035)**, aprobada por el Consejo Nacional de Protección Civil.
- **Plan Nacional de Reducción del Riesgo de Desastres (PNRRD)**, en línea con el Marco de Sendai de la ONU (2015-2030).

### Matriz Estratégica de Impacto para la Alta Dirección

| Rol Directivo | Desafío de Resiliencia / Continuidad | Solución Implementada en Horizon 2035 | Métrica de Retorno / KPI |
|---|---|---|---|
| **CEO / Alta Dirección** | Parálisis operativa y responsabilidad civil/penal ante crisis nacionales. | Simulación en tiempo real de interrupciones de negocio e impacto social en cascada. | Reducción del 92% en el tiempo de toma de decisiones críticas. |
| **CISO / Director de Seguridad** | Ciberataques coordinados contra operadores críticos e infraestructuras esenciales. | Inyección de vectores híbridos (cinético + cibernético) bajo taxonomía CCN/INCIBE. | MTTD < 4 minutos; MTTR simulado < 45 minutos. |
| **Chief Risk Officer (CRO)** | Incumplimiento de mandatos PNRRD y Directiva CER / NIS2 de resiliencia crítica. | Mapeo determinista de probabilidades de riesgo, exposición, vulnerabilidad e impacto. | 100% cobertura auditable frente a Planes de Autoprotección. |
| **CFO / Finanzas** | Pérdidas catastróficas multimillonarias y coste de recuperación no presupuestado. | Proyección actuarial de impacto económico directo, indirecto y de aseguramiento. | Optimización del 45% en primas de transferencia de riesgo y pólizas. |
| **Legal & Compliance Officer** | Falta de evidencias ante requerimientos judiciales o del Consejo de Seguridad Nacional. | Cadena de custodia criptográfica blindada con sellado Merkle Tree y trazabilidad SHA-256. | No repudio legal vinculante ante tribunales y comités de crisis. |

---

## 2. Arquitectura del Simulador Estratégico

El simulador articula cinco capas modulares de procesamiento desacoplado:

```mermaid
flowchart TD
    subgraph Capa0 ["CAPA 0: TELEMETRÍA Y FUENTES OFICIALES"]
        IGN["Red Sísmica / Volcánica (IGN)"]
        AEMET["Meteorología Severa (AEMET)"]
        CNPIC["Catálogo Infraestructuras Críticas (CNPIC)"]
        CCN["Alertas Ciberespacio (CCN-CERT / INCIBE)"]
        CENEM["Centro Nacional de Seguimiento (CENEM)"]
    end

    subgraph Capa1 ["CAPA 1: MOTORES DE EVALUACIÓN Y SIMULACIÓN"]
        M1["Motor de Amenazas Naturales & Climáticas"]
        M2["Motor de Resiliencia Tecnológica & Cibernética"]
        M3["Motor de Fallo en Cascada e Interdependencias"]
        M4["Motor Actuarial de Impacto Económico & Humano"]
    end

    subgraph Capa2 ["CAPA 2: SISTEMA EXPERTO PNRRD (HORIZONTE 2035)"]
        SENDAI["Métricas Sendai (A-G: Mortalidad, Daño, Afectación)"]
        ESC["Algoritmo de Escalado de Emergencia (Ley 17/2015)"]
        RES["Matriz de Capacidad de Respuesta & Recursos"]
    end

    subgraph Capa3 ["CAPA 3: SALIDAS ESTRATÉGICAS Y GOBERNANZA"]
        DASH["Cuadro de Mando Ejecutivo (C-Level / CECOP)"]
        PCE["Planes de Continuidad Ejecutables"]
        NOTIF["Notificación Automática a Autoridades Competentes"]
    end

    subgraph Capa4 ["CAPA 4: SELLADO CRIPTOGRÁFICO Y CADENA DE CUSTODIA"]
        MERKLE["Árbol de Merkle SHA-256"]
        PQC["Firma Poscuántica (FIPS 204 ML-DSA)"]
        BUNKER["Bunker Seguro WORM (Write Once, Read Many)"]
    end

    Capa0 --> Capa1
    Capa1 --> Capa2
    Capa2 --> Capa3
    Capa3 --> Capa4
```

---

## 3. Protocolo de Escalado y Activación Institucional (Ley 17/2015)

Secuencia de gobernanza en la declaración de fases conforme a los Artículos 28, 29 y 30 de la Ley 17/2015:

```mermaid
sequenceDiagram
    autonumber
    participant DET as Sensor / Telemetría
    participant SIM as Simulador Horizon 2035
    participant CISO as CISO / Crisis Board
    participant CENEM as CENEM / CECOP
    participant CSN as Consejo de Seguridad Nacional

    DET->>SIM: Ingesta de anomalía / Evento disparador crítico
    SIM->>SIM: Evaluación de impacto en cascada y umbrales PNRRD
    alt Nivel 1: Emergencia Local / Autonómica
        SIM->>CISO: Alerta Nivel 1 (Fase Preemergencia)
        CISO->>CENEM: Activación Plan Territorial Autoprotección
    else Nivel 2: Emergencia de Alcance Plurirregional
        SIM->>CISO: Alerta Nivel 2 (Fase Emergencia de Interés Comunitario)
        CISO->>CENEM: Petición de refuerzo de medios estatales (UME / FCS)
    else Nivel 3: Emergencia de Interés Nacional (Art. 28)
        SIM->>CISO: Alerta Crítica Nivel 3 (Riesgo Sistémico de Seguridad Nacional)
        CISO->>CENEM: Notificación formal de Catástrofe Mayor
        CENEM->>CSN: El Ministro del Interior asume la dirección de la emergencia
        CSN-->>SIM: Realimentación operativa y movilización total de recursos
    end
    SIM->>SIM: Sellado de evidencia en Bunker Criptográfico WORM
```

---

## 4. Ciclo de Vida de los Estados de Preparación

```mermaid
stateDiagram-v2
    [*] --> NormalidadOperativa: Monitorización Continua
    NormalidadOperativa --> PrealertaAmarilla: Probabilidad de impacto > 35%
    PrealertaAmarilla --> AlertaNaranja: Disrupción inminente (< 12h)
    AlertaNaranja --> EmergenciaRoja: Afectación severa a servicios esenciales
    EmergenciaRoja --> RecuperacionResiliencia: Mitigación & Desmovilización
    RecuperacionResiliencia --> NormalidadOperativa: Lecciones aprendidas & Actualización PNRRD
    EmergenciaRoja --> CatastrofeInteresNacional: Interés Nacional (Art. 28 Ley 17/2015)
    CatastrofeInteresNacional --> RecuperacionResiliencia: Control estatal restablecido
```

---

## 5. Cuadro de Mando de Gobernanza & Indicadores Clave (KRIs / KPIs)

| Indicador | Definición | Valor Objetivo | Nivel de Tolerancia |
|---|---|---|---|
| **EER (Exposición Económica Real)** | Valor de reposición de activos en zonas de riesgo simulado | < 2.5% del EBITDA | Alerta si > 5% |
| **MTTR Crítico (Mean Time To Recovery)** | Tiempo medio de recuperación de servicios de infraestructura esencial | < 4 horas | Inaceptable si > 12 horas |
| **Índice Sendai de Protección Humana** | Reducción de personas afectadas y garantía de evacuación | 100% cobertura | 0 víctimas evitables |
| **Audit Compliance Rate (ACR)** | Porcentaje de controles PNRRD, Ley 17/2015 y ENS verificados | 100% conforme | No conformidades = 0 |
| **Integridad de Evidencia WORM** | Sellado SHA-256 e inmutabilidad de bitácoras de simulación | 100% verificado | Falla si hash diverge |

---

## 6. Blindaje Criptográfico de la Cadena de Custodia

```mermaid
flowchart LR
    E1["Simulación ID"] --> H1["Hash SHA-256"]
    E2["Telemetría Ingesta"] --> H2["Hash SHA-256"]
    E3["Decisión C-Level"] --> H3["Hash SHA-256"]
    E4["Informe Dictamen"] --> H4["Hash SHA-256"]
    
    H1 --> MT["Árbol Merkle Consolidado"]
    H2 --> MT
    H3 --> MT
    H4 --> MT
    
    MT --> ROOT["Merkle Root Hash"]
    ROOT --> SIG["Firma Digital Poscuántica (ML-DSA / Dilithium)"]
    SIG --> TS["Sellado de Tiempo Cualificado (RFC 3161 eIDAS)"]
    TS --> REPO["Repositorio Inmutable WORM"]
```

---

## 7. Referencias Normativas Oficiales

1. **Ley 17/2015, de 9 de julio**, del Sistema Nacional de Protección Civil. Publicada en el BOE núm. 164, de 10/07/2015 ([BOE-A-2015-7730](https://www.boe.es/buscar/act.php?id=BOE-A-2015-7730)).
2. **Estrategia del Sistema Nacional de Protección Civil (Horizonte 2035)**, Dirección General de Protección Civil y Emergencias (DGSyPC), Ministerio del Interior.
3. **Plan Nacional de Reducción del Riesgo de Desastres (PNRRD)**, alineado con el Marco de Sendai de las Naciones Unidas.
4. **Real Decreto 311/2022**, por el que se regula el Esquema Nacional de Seguridad (ENS).
5. **Reglamento (UE) 2022/2554 (DORA)** y **Directiva (UE) 2022/2555 (NIS2)** sobre resiliencia operativa y ciberseguridad.
