# PROYECTO 23 — Sistema de check-in en aeropuerto
**Estudiante:** SOSA OCHOA ANAHI
**Materia:** Simulación (MOD600) — UBI La Paz

## Contexto
El Aeropuerto Internacional El Alto tiene 5 mostradores de check-in para vuelos nacionales. En hora pico (5:00-7:00), llegan 120 pasajeros/hora. El check-in manual tarda 4 minutos por pasajero.

## Problema
La cola de pasajeros supera los 40 minutos de espera, generando riesgo de perder vuelos. Se evalúa implementar 4 kioscos de autoservicio que reduzcan el tiempo de check-in a 1.5 minutos, con una inversión de Bs. 350,000.

## Pregunta de decisión
¿Se justifica la inversión en 4 kioscos de autoservicio, o es más eficiente abrir 2 mostradores adicionales con personal?

## Variables clave
| Variable | Distribución sugerida | Parámetro |
|----------|----------------------|-----------|
| Tiempo entre llegadas de pasajeros | Exponencial | λ = 2.0 pasajeros/min |
| Tiempo de check-in manual | Normal | μ = 4min, σ = 1min |
| Tiempo de check-in en kiosco | Normal | μ = 1.5min, σ = 0.4min |
| Número de mostradores | Determinístico | 5 (actual) vs 5+4 kioscos (propuesto) |

## Métrica objetivo
- Tiempo de espera < 10min
- Porcentaje de pasajeros que pierden vuelo < 1%

## Entregable de decisión
Recomendar: (a) Mantener 5 mostradores, (b) Instalar 4 kioscos de autoservicio, o (c) Abrir 2 mostradores adicionales.