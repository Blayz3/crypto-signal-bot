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

Generado el 2026-12-08 con los resultados REALES de la SEMANA (2026-12-01 → 2026-12-08, 17 trades, +7.1R).
El bot se entrena solo CADA SEMANA: NO abandona los setups, los PERFECCIONA — prioriza lo que
gana, exige la condición que faltó en lo que pierde, y sube la exigencia si no fue rentable.
**Nivel de exigencia actual: 5/5.**

## ✅ Setups a PRIORIZAR (ganaron con datos reales)
- short momentum continuation: 15 trades, +9.1R, WR 47% → más confianza

## 🔧 Setups a AFINAR (perdieron — NO los abandones: exige la confluencia que faltó)
- (ninguno con muestra suficiente esta semana)

## 📝 Lecciones de las pérdidas de la semana
- Causa:** el stop estaba demasiado ajustado respecto a la volatilidad (≈ 2 × ATR) y la entrada solo contaba con 3 factores de confluencia, por debajo del mínimo exigido de 5.   **Lección:** antes de operar, sitúa el stop al menos 2 × ATR del punto de entrada y exige una confluencia mínima de 5 factores (por ejemplo, ADX ≥ 35, ruptura
- Causa: No se gestionó la posición; al alcanzar +1 R (y casi +2 R) el stop no se movió a break‑even ni se tomó parcial, permitiendo que la reversión borrara la ganancia.   Lección: Siempre asegura al menos 1 R de beneficio (stop a BE o parcial) tan pronto como el precio lo alcance y usa trailing para dejar correr los trades ganadores.
- Causa:** El trade careció de confluencia crítica – faltó la confirmación
- Causa:** Entré sin una confirmación de impulso real; el precio estaba en el POC y, aunque el ADX era alto, no hubo ruptura clara ni señal de fuerza, y el stop estaba demasiado cerca (≈ 1 ATR).   **Lección:** Solo abre cuando veas una ruptura o un pull‑back que confirme el momentum (candle de cierre por encima/por debajo del nivel clave y volumen respaldado) y coloca el stop al menos 2 × ATR para evitar ser sacado por un retroceso inmediato.
- Causa:** el stop quedó dentro de una zona de ruido y no respetó la regla de 2×ATR, de modo que una mínima reversión activó la salida antes de que el impulso bajista se consolidara.   **Lección:** siempre sitúa el stop al menos 2×ATR fuera del nivel estructural y exige una conflu
- Causa:** Entré sin la confluencia mínima requerida (faltó confirmación de ruptura estructural y nivel de liquidez) y coloqué el stop demasiado cerca, dentro de una zona de ruido, lo que permitió que el precio lo alcanzara antes de que el momentum se consolid

**Regla para el bot:** Aplica lo aprendido de MIS resultados: prioriza los setups ganadores con más confianza; los que perdieron NO se abandonan — exígeles confluencia ≥6 y la condición que faltó según las lecciones. Confluencia mínima de 5 factores en CUALQUIER trade (nivel de exigencia 5/5). Objetivo: PERFECCIONAR los setups semana a semana para perder menos de lo evitable; ante la duda, NONE.

Relacionado: [[configuracion-optima]], [[setups-rendimiento]], [[lecciones-aprendidas]], [[confluencia]], [[meta-mensual]]
