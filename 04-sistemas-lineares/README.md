# 04 · Sistemas lineares — Listas de exercícios

**Autor:** Murilo Rodrigues Damasceno dos Santos (185308)
**Aulas relacionadas:** Sistemas lineares — Gauss e LU · Cholesky e Jacobi · Método SOR

## Arquivos

| Arquivo | Método | Conteúdo |
|---|---|---|
| [`lista_gauss_eliminacao-e-balanco-termico.ipynb`](lista_gauss_eliminacao-e-balanco-termico.ipynb) · [Colab](https://colab.research.google.com/github/Cohis/Calculo_Num-rico/blob/main/04-sistemas-lineares/lista_gauss_eliminacao-e-balanco-termico.ipynb) | **Eliminação de Gauss** (direto) | Os 5 exercícios: resoluções manuais passo a passo, código comentado, resultados e interpretações |
| [`lista_gauss-seidel_resolucao.ipynb`](lista_gauss-seidel_resolucao.ipynb) · [Colab](https://colab.research.google.com/github/Cohis/Calculo_Num-rico/blob/main/04-sistemas-lineares/lista_gauss-seidel_resolucao.ipynb) | **Gauss–Seidel** (iterativo) | Q5–Q7 em Python (tabela das iterações e gráficos); Q1–Q4 no PDF manuscrito, com link no próprio notebook |
| [`complemento_eliminacao-gauss-animada.ipynb`](complemento_eliminacao-gauss-animada.ipynb) · [Colab](https://colab.research.google.com/github/Cohis/Calculo_Num-rico/blob/main/04-sistemas-lineares/complemento_eliminacao-gauss-animada.ipynb) | Eliminação de Gauss (visual) | Gera um GIF da eliminação sobre $[A \mid b]$ com a geometria ao lado: cada equação é um plano (3×3) ou uma reta (2×2) |

### Eliminação de Gauss

1. **Ex. 1:** forma matricial $A\mathbf{x} = \mathbf{b}$ (com conferência: 1a) $x = 16/7,\ y = 17/7$; 1b) $(2, 1, 2)$)
2. **Ex. 2:** eliminação de Gauss passo a passo, com os multiplicadores $m_{ik}$ e a substituição regressiva. Solução $(2, 3, -1)$
3. **Ex. 3:** classificação pelo **posto** de $A$ e de $[A \mid b]$: infinitas soluções, nenhuma solução e solução única, com conferência por `numpy.linalg.matrix_rank`
4. **Ex. 4:** função `gauss_sem_pivoteamento()` comparada com `numpy.linalg.solve` (diferença ≈ $10^{-15}$, resíduo nulo), mais um exemplo extra com pivô nulo, em que o método falha e o NumPy (com pivoteamento parcial) resolve
5. **Ex. 5:** **balanço térmico** com matriz tridiagonal, diagonalmente dominante e simétrica positiva definida. Solução $T_1 = T_2 = T_3 = 5$ e número de condição $\kappa(A) \approx 2{,}39$ (sistema bem condicionado)

### Gauss–Seidel

- Sistema $10x - y + 2z = 6$, $-x + 11y - z = 22$, $2x - y + 10z = -10$, a partir de $\mathbf{x}^{(0)} = (0, 0, 0)$
- Critério de parada $\lVert \mathbf{x}^{(k)} - \mathbf{x}^{(k-1)} \rVert_\infty < 10^{-5}$
- Convergência em **6 iterações** para $(1{,}00000003;\ 1{,}99999998;\ -1{,}00000001)$, perto da solução exata $(1, 2, -1)$
- Gráficos de $x^{(k)}, y^{(k)}, z^{(k)}$ e do erro entre iterações em escala log

### Complemento: eliminação animada

Usa só `numpy` e `Pillow`. Mostra que, em cada operação de linha $R_i \leftarrow R_i - m_{ik}R_k$, o plano gira em
torno da reta onde corta o plano do pivô e o ponto de interseção **não sai do lugar**: a eliminação produz um
sistema equivalente. Também traz o pivoteamento parcial e o exemplo do balanço térmico.

Dependências: `numpy`, `matplotlib`, `Pillow`.
