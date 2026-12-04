# Guía de estudio para la sustentación

En la sustentación cada integrante debe poder explicar y modificar el método y el código asociado. Estudie en este orden.

## 1. AHP (`motor.py`)
- **Matriz recíproca** (`matriz_desde_juicios`): a_ji = 1/a_ij, diagonal 1. ¿Por qué solo se piden n(n−1)/2 juicios?
- **Prioridades** (`prioridades_vector_propio`): vector propio asociado al mayor valor propio, normalizado a suma 1.
  `prioridades_media_geometrica`: media geométrica de cada fila, normalizada. Con matriz consistente coinciden.
- **Consistencia** (`consistencia`): IC = (λmáx − n)/(n − 1); RC = IC/RI; se acepta si RC ≤ 0,10. RI viene de `IA_SAATY`.
  Pregunta típica: ¿por qué RC = 0 si todos los juicios son 1? (λmáx = n).
- **Peso global** = producto de los pesos locales desde la meta (`pesos_jerarquia`).
- **Normalización del curso** (`normalizar_ahp`): 1) min-max (0 peor, 1 mejor; los criterios a minimizar se invierten);
  2) dividir por la suma de la columna para que cada criterio reparta 1 unidad. Puntaje = Σ peso × valor (`evaluar_ahp`).
- **AHP grupal** (`agregar_juicios`): media geométrica elemento a elemento; conserva la reciprocidad.

## 2. Dominancia (`analisis_dominancia`)
A domina a B si es ≥ en todos los criterios (según su sentido) y > en al menos uno.

## 3. Programación de compromiso
- Ideal = mejor valor de cada criterio; anti-ideal = peor (`ideal_antiideal`).
- Distancia normalizada lineal d = (ideal − x)/(ideal − anti-ideal) ∈ [0,1] (`distancias_normalizadas`).
- Métricas (`distancias_compromiso`): L1 = Σ w·d; L2 = √Σ(w·d)²; L∞ = max w·d; Lp = (Σ(w·d)^p)^(1/p).
  Pregunta típica: ¿por qué L1 y L∞ pueden elegir distinto? (L1 compensa; L∞ penaliza la peor brecha).
- **Conjunto compromiso**: según el documento del curso (*Métodos MO discretos: factores ponderantes y compromiso*, Prof. P. Jaramillo) es el conjunto de soluciones de compromiso para 1 < m < ∞ (min L_m, con
  Lm = Σ wᵢᵐ·dᵢᵐ); en la práctica se calculan solo m = 1, 2 e ∞. Aquí: alternativas mejores en L1, L2 o L∞ (`conjunto_compromiso`).

## 4. Sensibilidad
- **Deslizador** (`reajustar_pesos`): al fijar el peso t de un criterio, los demás se multiplican por (1−t)/(1−w_k).
- **Cruces exactos** (`puntos_de_cambio`): el puntaje de cada alternativa es una recta en t, así que dos alternativas se
  cruzan en t* = −Δr/(Δc−Δr). No se busca por tanteo.
- **Montecarlo** (`montecarlo_pesos`): sortear pesos que suman 1 (Dirichlet o U(0,1) normalizado), recalcular puntajes y
  contar cuántas veces cada alternativa es primera. La semilla fija la secuencia.

## Ejercicio recomendado
Cambie un juicio a propósito en el carro eléctrico y explique qué le pasa a λmáx, RC y al ranking; luego cambie la
normalización de compromiso a «vectorial» y explique por qué las distancias ya no están en [0,1].
