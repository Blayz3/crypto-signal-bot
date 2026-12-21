---
title: Autoentrenamiento (aprendido de mis resultados)
type: principio
tags: [autoentrenamiento, aprendizaje, seleccion, cuarentena, mejora]
bias: [long, short]
regime: [any]
timeframe: [any]
weight: high
---

# Autoentrenamiento (aprendido de mis resultados)

Generado el 2026-12-21 con los resultados REALES de la SEMANA (2026-12-14 → 2026-12-21, 29 trades, -6.8R).
El bot se entrena solo CADA SEMANA: NO abandona los setups, los PERFECCIONA — prioriza lo que
gana, exige la condición que faltó en lo que pierde, y sube la exigencia si no fue rentable.
**Nivel de exigencia actual: 5/5.**

## ✅ Setups a PRIORIZAR (ganaron con datos reales)
- EMA bullish continuation: 3 trades, +6.2R, WR 67% → más confianza

## 🔧 Setups a AFINAR (perdieron — NO los abandones: exige la confluencia que faltó)
- EMA alignment bullish continuation: 7 trades, -7R → tómalo solo con confluencia ≥6 (perfecciona la entrada), si no NONE
- short momentum continuation: 11 trades, -7R → tómalo solo con confluencia ≥6 (perfecciona la entrada), si no NONE
- EMAs alineadas + MACD positivo + ADX fuerte: 4 trades, -4R → tómalo solo con confluencia ≥6 (perfecciona la entrada), si no NONE

## 📝 Lecciones de las pérdidas de la semana
- Causa:** Entré sin la confirmación de ruptura y con confluencia insuficiente; el precio estaba aún en la zona de impulso y el stop quedó dentro del rango de volatilidad, por lo que la posición fue invalidada casi inmediatamente.   **Lección:** Antes de cualquier short, exige al menos 5 factores de confluencia (ruptura clara bajo soporte, ADX ≥ 35, señal de EMA200, volumen y patrón de velas) y coloca el stop fuera del rango de ruido, esperando una confirmación de retroceso antes de entrar.
- Causa:** El trade careció de confirmación de tendencia mayor y el stop quedó dentro de una zona de ruido; el ADX estaba por debajo del umbral óptimo (≈35) y el nivel de stop (≈2×ATR) no protegía contra la volatilidad intradía, de modo que el precio retrocedió rápidamente y activó el stop.   **Lección:** Antes de entrar, exige confluencia de tendencia mayor (ADX ≥ 35, precio claramente por encima/por debajo de la EMA 200 y sin estar en rango) y coloca el stop fuera
- Causa:** Entrada prematura; el precio ya había agotado el impulso bajista y faltó una confirmación de continuación (ruptura de swing low, aumento de volumen o retest
- Causa:** Entré sin confirmar que el impulso bajista persistía en un timeframe superior; el ADX apenas alcanzaba 25 y
- Causa:** No se gestionó la posición; el stop quedó estático y se dejó que el precio rebotara, perdiendo la ganancia ya obtenida.   **Lección:** Cuando el trade alcance +1 R, mueve
- Causa:** El setup careció de una confluencia crítica – el ADX estaba por debajo del umbral fuerte (≈35) y no hubo confirmación de captura de liquidez, por lo que el stop quedó dentro de una zona de ruido y el precio volvió rápidamente contra la posición.   **Lección:** Solo abre shorts cuando el ADX sea ≥35 y exista una señal clara de liquidity grab (p.ej., ruptura de un nivel de soporte con volumen), y coloca el stop al menos 2 × ATR fuera de la zona de ruido; si falta cualquiera de esos criterios, descarta la operación.

**Regla para el bot:** Aplica lo aprendido de MIS resultados: prioriza los setups ganadores con más confianza; los que perdieron NO se abandonan — exígeles confluencia ≥6 y la condición que faltó según las lecciones. Confluencia mínima de 5 factores en CUALQUIER trade (nivel de exigencia 5/5). Objetivo: PERFECCIONAR los setups semana a semana para perder menos de lo evitable; ante la duda, NONE.

Relacionado: [[configuracion-optima]], [[setups-rendimiento]], [[lecciones-aprendidas]], [[confluencia]], [[meta-mensual]]
