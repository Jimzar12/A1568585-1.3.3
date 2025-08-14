# Actividad asistida con ChatGPT (LITE)
**“Beyond-Obvious Dashboards” — App inmobiliaria con análisis de emociones**  
**Duración:** 1 h 30 min · **Formato:** equipos de 2–3 · **Sin código**

---

## Objetivo
Diseñar y argumentar **un dashboard no obvio** que relacione:
- comportamiento en la app,
- señales **emocionales** (valencia/arousal),
- y resultados de negocio (visita, oferta, cierre),
usando **prompts en ChatGPT** (no programación).

---

## Reglas de trabajo
- **Sin código.** Solo análisis, discusión y prompts.
- Equipos de **2–3** con roles:  
  **Facilitación** (tiempos), **Análisis** (prompts, síntesis), **Relatoría** (documento final).
- Entrega: **1 página** + **bocetos** (a mano o herramienta).

---

## Agenda (90 min)
- **00:00–00:10** Ideación (1 hipótesis no obvia)  
- **00:10–00:25** Selección y formalización  
- **00:25–00:45** Guion de dashboard (3 vistas con decisiones)  
- **00:45–01:00** Contrafactual + sesgos/ética  
- **01:00–01:20** Narrativa (resumen 150–200 palabras)  
- **01:20–01:30** Presentaciones (3 min/equipo)

---

## Contexto conceptual del “dataset”
Sin datos reales: asumimos que la app registra por usuario/sesión/listado:

**Comportamiento**: ver listados, **guardar**, **contactar**, **agendar visita**, **visita** (virtual/presencial), **oferta**, **cierre**; tiempos entre eventos; **uso de filtros**; **simulador hipotecario**; **dwell** por foto (fachada, cocina, baño, **plano**); recorridos **3D/video**; **revisitas**.  
**Emoción (IA)**: **valencia** (−1..+1), **arousal** (0..1), **emoción dominante** (alegría, sorpresa, confianza, disgusto, miedo, tristeza).  
**Inmueble**: precio, tipo (casa/depto), recámaras, baños, m², antigüedad, amenities, barrio.  
**Usuario**: presupuesto, **urgencia** (mudanza ≤90 días), **preaprobación** hipotecaria, perfil (primerizo/inversionista).  
**Sesión**: plataforma (iOS/Android/Web), canal (orgánico/ads/referral), fecha/hora, nº de sesión.  
**Resultados**: **C2V** (visita), **V2O** (oferta), **O2C** (cierre), **TTO** (días a primera oferta).

---

## Glosario de **métricas** (con descripciones breves)
- **C2V (%)**: % que agenda/realiza **visita** tras ver listados. *Primera señal de intención fuerte.*  
- **V2O (%)**: % de **visitas** que terminan en **oferta**. *Impacto de la experiencia en visita.*  
- **O2C (%)**: % de **ofertas** que se **cierran**. *Calidad del pipeline/negociación.*  
- **TTO (días)**: días desde la 1ª sesión hasta la **1ª oferta**. *Convicción + fricción.*  
- **TTFMI (s)**: tiempo hasta **primera acción valiosa** (guardar/contactar). *Muy bajo: impulso; muy alto: fricción.*  
- **Dwell en plano (s)**: segundos viendo el **plano**. *Ayuda a validar el **fit**.*  
- **Revisitas (#)**: veces que un usuario vuelve al mismo inmueble. *Interés o indecisión.*  
- **Uso de filtros avanzados (%/binario)**: interacciones con filtros; *intención cualificada*.  
- **Valencia (−1..+1)**: tono emocional medio (negativo→positivo).  
- **Arousal (0..1)**: activación emocional (bajo→alto).  
- **Confianza del modelo (0..1)**: seguridad de la recomendación (si existe recomendador).  
- **Aceptación (% = 1−override)**: cuánto sigue el usuario la sugerencia del modelo.

> **Métricas derivadas (opcionales)**  
> **Momentum Index**: intervalos de retorno ↓ + acciones valiosas ↑ entre sesiones.  
> **QIS (0–100)**: score de intención (fit + dwell plano + revisitas + filtros + emoción positiva).  
> **Emotion–Utility Delta**: emoción − ajuste objetivo (precio/m²/zona).

---

## Glosario de **dimensiones** (segmentaciones)
- **Perfil de usuario**: primerizo / inversionista.  
- **Urgencia**: mudanza ≤90 días / >90 días.  
- **Preaprobación**: sí / no.  
- **Precio (bines)**: rangos por mercado.  
- **Tipo**: casa / departamento.  
- **Orden de consumo**: **plano-primero** vs no.  
- **Valencia (bines)**: baja / media / alta.  
- **Arousal (bines)**: bajo / medio / alto.  
- **Plataforma**: iOS / Android / Web.

---

## Sugerencias de **temas** (elige 1)
**A) Funnel + Emoción (recomendado)**  
- **Métricas**: C2V, TTFMI, Valencia.  
- **Dimensiones**: Perfil, Precio.  
- **Hipótesis ejemplo**: “**TTFMI muy bajo** reduce **C2V** en **primerizos**, salvo con **valencia** alta.”

**B) Contenido persuasivo**  
- **Métricas**: Dwell en plano, C2V, TTO.  
- **Dimensiones**: Orden de consumo, Urgencia.  
- **Hipótesis**: “Ver **plano primero** acorta **TTO** en usuarios con **urgencia**.”

**C) IA en el loop (simplificado)**  
- **Métricas**: Confianza, Aceptación, V2O.  
- **Dimensiones**: Tipo de inmueble, Precio.  
- **Hipótesis**: “**Confianza alta** sin **aceptación** alta **no** mejora **V2O**.”

---

## Prompts (copiar/pegar)

### Fase 1 — Ideación (10 min)
> Con estas **métricas** [C2V, TTFMI, Valencia] y **dimensiones** [Perfil, Precio], dame **3 hipótesis no obvias y falsables**. Para cada una, sugiere 3 **vistas** (tipo de gráfico) y un **decision trigger** (“si X entonces Y”).

### Fase 2 — Selección (15 min)
> Evalúa las 3 hipótesis por **impacto**, **accionabilidad**, **medibilidad** y **riesgo de sesgo**. Elige **1** y justifícala en 3 líneas. Propón una segunda como plan B.

### Fase 3 — Guion de dashboard (20 min)
> Para la hipótesis “[X]”, diseña **3 vistas**. Para cada vista:  
> • **Título insight-first**, • **Pregunta**, • **Métrica × Dimensión**,  
> • **Patrón esperado** si es cierta y si es falsa, • **Decision trigger**.

### Fase 4 — Contrafactual + ética (15 min)
> Si la hipótesis fuera **falsa**, dame 2 explicaciones alternativas (operación/mercado/muestreo) y cómo las descartarías. Enumera **2 riesgos éticos** del uso de emociones y **2 guardrails** concretos.

### Fase 5 — Narrativa (20 min)
> Escribe un **resumen (150–200 palabras)** con: hallazgo principal, límites (no causalidad), **decisión** y **siguiente experimento** (p. ej., cambiar orden de activos o umbral de acción).

---

## Plantilla de **entrega** (1 página + bocetos)
**Equipo:** [nombres] · **Hipótesis (falsable):** [texto]  
**Métricas clave (2–3):** [..] · **Dimensiones (1–2):** [..]

**Guion de dashboard (3 vistas)**  
1) **Título:** […] · **Pregunta:** […] · **Métrica×Dimensión:** […] · **Decision trigger:** […]  
2) **Título:** […] · …  
3) **Título:** […] · …

**Contrafactual:** [qué veríamos si no es cierto]  
**Riesgos/Guardrails (2 + 2):** [..]  
**Decisión propuesta:** [acción] · **Próximo experimento:** [..]

**Bocetos**: adjuntar foto/diagramas simples.

---

## Buenas prácticas
- No confundir **correlación** con **causalidad**.  
- Menos es más: **2–3 métricas bien defendidas** > 10 suposiciones.  
- Cada vista debe tener un **decision trigger** claro.  
- Preguntar siempre: **“¿y si el patrón fuera el contrario?”** y **“¿qué sesgos podrían explicarlo?”**

---

## Criterios de evaluación (100 pts)
- **Hipótesis no obvia y clara (20)**  
- **Selección de métricas/dimensiones (20)**  
- **Guion de dashboard con triggers (25)**  
- **Pensamiento crítico (contrafactual + ética) (20)**  
- **Claridad del 1-pager y bocetos (15)**
