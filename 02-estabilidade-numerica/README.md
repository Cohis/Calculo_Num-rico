# 02 · Estabilidade numérica e overflow — Atividade II

**Arquivo:** [`atividade-2_estabilidade-overflow-couette.ipynb`](atividade-2_estabilidade-overflow-couette.ipynb) · [Abrir no Colab](https://colab.research.google.com/github/Cohis/Calculo_Num-rico/blob/main/02-estabilidade-numerica/atividade-2_estabilidade-overflow-couette.ipynb)
**Autor:** Murilo Rodrigues Damasceno dos Santos (185308)

## Do que se trata

Simulação do **escoamento de Couette não estacionário** pela equação da difusão de quantidade de movimento

$$\frac{\partial u}{\partial t} = \nu \frac{\partial^2 u}{\partial y^2}$$

discretizada por **Euler explícito no tempo e diferenças finitas centrais no espaço**:

$$u_i^{n+1} = r\,u_{i-1}^{n} + (1 - 2r)\,u_i^{n} + r\,u_{i+1}^{n}, \qquad r = \frac{\nu\,\Delta t}{\Delta y^2}$$

com $H = 0{,}01$ m, $\nu = 10^{-4}$ m²/s e $U = 1$ m/s. O objetivo é relacionar o passo de tempo com a
estabilidade do método e com o *overflow* em `float32` e `float64`.

## Estrutura do notebook

0. Importações e função de simulação (interrompe ao detectar *overflow* ou NaN)
1. Verificação da estabilidade: Caso A ($\Delta t = 0{,}001$ s, $r = 0{,}40$) e Caso B ($\Delta t = 0{,}002$ s, $r = 0{,}80$)
2. Detecção de *overflow*: os 4 testes (2 tipos × 2 passos), tabela e gráfico em escala log
3. Interpretação física
4. Capacidade de representação: `float32` × `float64`
5. Refinamento da malha (21 → 41 pontos)
6. Perfil de velocidade estacionário $u(y) = U(1 - y/H)$
7. Conclusão

## Principais resultados

- $\Delta t_{max} = \Delta y^2/(2\nu) = 0{,}00125$ s na malha de 21 pontos, então o Caso B é instável antes mesmo de rodar.
- Com $r = 0{,}80$ o coeficiente $(1 - 2r)$ fica negativo e a atualização deixa de ser uma média ponderada: qualquer oscilação entre vizinhos é amplificada a cada passo.
- O *overflow* aparece por volta do passo **121** em `float32` e do passo **917** em `float64`, mas a solução já não tinha sentido físico muito antes. **Trocar o tipo só adia o sintoma.**
- Dobrar a malha reduz $\Delta t_{max}$ a 1/4 (0,0003125 s): $\Delta t = 0{,}001$ s passa a dar $r = 1{,}60$. Com $\Delta t = 0{,}00025$ s, $r$ volta a 0,40 e a simulação é estável.
- Simulando até $t = 6$ s (seis vezes $H^2/\nu$), o erro contra o perfil estacionário fica em $E_\infty \sim 10^{-15}$ m/s, no nível do arredondamento.

## Como executar

Dependências: `numpy`, `pandas`, `matplotlib`.
