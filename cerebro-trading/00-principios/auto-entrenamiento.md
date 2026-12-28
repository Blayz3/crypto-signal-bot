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

Generado el 2026-12-28 con los resultados REALES de la SEMANA (2026-12-21 → 2026-12-28, 19 trades, -1.4R).
El bot se entrena solo CADA SEMANA: NO abandona los setups, los PERFECCIONA — prioriza lo que
gana, exige la condición que faltó en lo que pierde, y sube la exigencia si no fue rentable.
**Nivel de exigencia actual: 5/5.**

## ✅ Setups a PRIORIZAR (ganaron con datos reales)
- short momentum continuation: 4 trades, +5.2R, WR 75% → más confianza

## 🔧 Setups a AFINAR (perdieron — NO los abandones: exige la confluencia que faltó)
- EMA alignment bullish continuation: 9 trades, -0.5R → tómalo solo con confluencia ≥6 (perfecciona la entrada), si no NONE

## 📝 Lecciones de las pérdidas de la semana
- Causa: Entraste en el pull‑back sin una confirmación de impulso real; aunque las EMAs estaban alineadas, faltó al menos un factor clave (candle de reversión/volumen) y la confluencia quedó por debajo del umbral de 5, lo que provocó un timing prematuro contra la tendencia inmediata.   Lección: Antes de abrir, exige confirmación de momentum (candle bullish, aumento de volumen) y al menos 5 factores de confluencia, o mantén la posición en espera hasta que el precio rompa la EMA20 y el ADX siga fuerte.
- Causa:** Entré solo con el rebote en el VAL y alineación de EMAs, sin confirmar un impulso real (ADX por debajo del umbral crítico y sin ruptura de EMA200), por lo que la señal carecía de confluencia suficiente y el precio revirtió rápidamente, activando el stop.   **Lección:** Exige siempre al menos 5
- Causa:** Entré sin la confluencia mínima de fuerza de momentum (ADX < 25) y sin una señal de captura de liquidez; la alineación de EMAs y el MACD negativo fueron insuficientes para confirmar una continuación real, por lo que el precio revirtió casi de inmediato.   **Lección:** Antes de abrir un short, exige siempre al menos tres factores críticos – ADX ≥ 25, señal de liquidity grab o ruptura estructural, y R : R ≥ 2 – y verifica que el precio esté en un impulso claro; si falta cualquiera, descarta la operación (none).
- Causa:** Entrada prematura con confluencia insuficiente (solo EMA alineadas + ADX + VAH ≈ 3 factores) y sin confirmación de ruptura de estructura, lo que dejó el stop demasiado cercano al rango y permitió que el precio retroceda rápidamente.   **Lección:** Exige siempre ≥5 factores de confluencia y una confirmación clara (cierre por encima de la EMA200 y ruptura de swing) antes de entrar; si falta cualquiera de esos criterios, descarta la operación o ajusta el stop a al menos 2 × ATR.
- Causa:** La gestión del trade falló; al alcanzar +1 R no se trasladó el stop a break‑even ni se aseguró una posición parcial, permitiendo que la reversión borrara la ganancia.   **Lección:** Implementa la regla de gestión sin excepción: al tocar +1 R mueve el stop a BE y cierra al menos un 30‑40 % de la posición; solo deja correr el resto con trailing. Esto protege la ganancia y reduce la probabilidad de que un retroceso elimine el trade.
- Causa:** Entró con solo 3 factores de confluencia y sin confirmación de momentum (ADX < 25), por lo que el pull‑back se dio contra la tendencia y el stop se activó inmediatamente.   **Lección:** Antes de operar, exige al menos 5 factores de confluencia y un ADX ≥ 25 (o señal clara de fuerza); si falta cualquiera, descarta la entrada (NONE).

**Regla para el bot:** Aplica lo aprendido de MIS resultados: prioriza los setups ganadores con más confianza; los que perdieron NO se abandonan — exígeles confluencia ≥6 y la condición que faltó según las lecciones. Confluencia mínima de 5 factores en CUALQUIER trade (nivel de exigencia 5/5). Objetivo: PERFECCIONAR los setups semana a semana para perder menos de lo evitable; ante la duda, NONE.

Relacionado: [[configuracion-optima]], [[setups-rendimiento]], [[lecciones-aprendidas]], [[confluencia]], [[meta-mensual]]
