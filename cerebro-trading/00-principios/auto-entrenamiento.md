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

Generado el 2026-12-01 con los resultados REALES de la SEMANA (2026-11-24 → 2026-12-01, 10 trades, -4R).
El bot se entrena solo CADA SEMANA: NO abandona los setups, los PERFECCIONA — prioriza lo que
gana, exige la condición que faltó en lo que pierde, y sube la exigencia si no fue rentable.
**Nivel de exigencia actual: 5/5.**

## ✅ Setups a PRIORIZAR (ganaron con datos reales)
- (aún sin setups ganadores con muestra suficiente — sigue recolectando)

## 🔧 Setups a AFINAR (perdieron — NO los abandones: exige la confluencia que faltó)
- short momentum continuation: 8 trades, -2R → tómalo solo con confluencia ≥6 (perfecciona la entrada), si no NONE

## 📝 Lecciones de las pérdidas de la semana
- Causa:** Falta de gestión de salida – no se trasladó el stop a break‑even ni se aseguró una posición parcial cuando el trade ya había generado +1 R, de modo que una reversión borró toda la ganancia.   **Lección:** Cada operación que alcance al menos 1 R debe mover el stop a BE y/o cerrar una parte (ej. 50 % a +1 R), dejando el resto con trailing; así el riesgo se elimina y el trade solo puede convertirse en ganancia.
- Causa:** La entrada careció de confluencia suficiente y de confirmación en un marco temporal superior; solo se cumplieron los 3 factores básicos (EMA, MACD y ADX) y el ADX estaba justo por debajo del umbral óptimo (≥35), lo que permitió un falso impulso y el disparo inmediato del stop.   **Lección:** Antes de operar, exige al menos 5 factores de confluencia, incluyendo una señal de ADX ≥ 35 y alineación de la tendencia en una temporalidad mayor; si cualquiera de esos criterios falta, descarta la operación (NONE).
- Causa:** No gestionaste el trade; mantuviste el stop original en vez de moverlo a break‑even o asegurar una parte cuando el precio alcanzó +1 R.   **Lección:** Cada vez que la posición llegue a +1 R, traslada el stop a BE (y/o cierra una parte) para evitar que una reversión anule la ganancia.
- Causa:** la operación solo tenía alineación de EMAs y MACD positivo; faltó la confluencia mínima (≥5 factores) y el impulso (ADX < 25), de modo que el stop quedó dentro de una zona de ruido y fue alcanzado.   **Lección:** antes de entrar, exige siempre al menos 5 señales de confluencia, incluyendo ADX ≥ 25 y una distancia de stop ≥ 2 × ATR fuera del rango de ruido; si cualquiera falta, descarta la trade.
- Causa:** la señal solo tenía los tres factores básicos (EMA alineadas, MACD negativo y ADX ≈25); faltó una ruptura de estructura o captura de liquidez y el stop quedó dentro del rango de ruido, de modo que el movimiento fue una falsa ruptura
- Causa:** La pérdida se debió a una gestión de riesgo insuficiente; al alcanzar +1 R no se aseguró ninguna parte ni se trasladó el stop a break‑even, dejando la posición vulnerable a la reversión.   **Lección:** En cualquier trade que supere +1 R, cierra al menos un parcial y mueve el stop al precio de entrada (o a +0.5 R) para proteger la ganancia y evitar que una reversión convierta un trade rentable en pérdida.

**Regla para el bot:** Aplica lo aprendido de MIS resultados: prioriza los setups ganadores con más confianza; los que perdieron NO se abandonan — exígeles confluencia ≥6 y la condición que faltó según las lecciones. Confluencia mínima de 5 factores en CUALQUIER trade (nivel de exigencia 5/5). Objetivo: PERFECCIONAR los setups semana a semana para perder menos de lo evitable; ante la duda, NONE.

Relacionado: [[configuracion-optima]], [[setups-rendimiento]], [[lecciones-aprendidas]], [[confluencia]], [[meta-mensual]]
