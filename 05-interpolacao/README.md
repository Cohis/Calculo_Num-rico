# 05 · Interpolação polinomial

**Autor:** Murilo Rodrigues Damasceno dos Santos (185308)
**Aulas relacionadas:** Interpolação de Lagrange · Diferenças divididas de Newton · Tarefa de erros de interpolação

## Arquivos

| Arquivo | Tipo | Conteúdo |
|---|---|---|
| [`atividade-guiada_interpolacao-polinomial.ipynb`](atividade-guiada_interpolacao-polinomial.ipynb) · [Colab](https://colab.research.google.com/github/Cohis/Calculo_Num-rico/blob/main/05-interpolacao/atividade-guiada_interpolacao-polinomial.ipynb) | Atividade guiada | Minhas respostas às seções da atividade e três células extras |
| [`tarefa-investigativa_erros-interpolacao-barra-aquecida.ipynb`](tarefa-investigativa_erros-interpolacao-barra-aquecida.ipynb) · [Colab](https://colab.research.google.com/github/Cohis/Calculo_Num-rico/blob/main/05-interpolacao/tarefa-investigativa_erros-interpolacao-barra-aquecida.ipynb) | Tarefa investigativa | Reconstrução do perfil de temperatura de uma barra aquecida a partir de sensores |

### Atividade guiada: interpolação polinomial

- Interpolar × extrapolar e quando uma estimativa é pouco confiável
- Os pontos $(-2, 9), (-1, 4), (0, 1), (1, 0)$ geram $P(x) = x^2 - 2x + 1$: o coeficiente de $x^3$ sai da ordem de $10^{-16}$, resíduo de arredondamento
- Comparação NumPy × **GeoGebra** × **WolframAlpha**: as três concordam em $P(-1{,}5) = 6{,}25$ e $P(0{,}5) = 0{,}25$
- Alterar em $+0{,}5$ a medida em $x = 2$ muda a curva no intervalo **inteiro**: $P(1{,}5)$ vai de 2,3125 para 2,59375, exatamente $\Delta y \cdot L_2(1{,}5) = 0{,}5 \times 0{,}5625$
- **Fenômeno de Runge:** com nós igualmente espaçados o erro máximo cresce com $n$ (≈ 0,44 com 5 nós, 1,05 com 9 e 7,2 com 15). Com 15 nós, Chebyshev cai para ≈ 0,047 e a spline cúbica para ≈ 0,0025

> As células extras usam variáveis definidas no notebook original da atividade, distribuído pela professora.
> Para executá-las, rode-as depois das células desse notebook.

### Tarefa investigativa: barra aquecida ($L = 6$ m)

| Etapa | Pergunta | Métodos comparados |
|---|---|---|
| 1 | Qual método é mais preciso com 7 sensores ideais? | Lagrange (forma baricêntrica), splines linear, quadrática (implementação própria, $C^1$) e cúbica natural |
| 2 | Como o número e a posição dos sensores afetam o erro? | Nós equiespaçados × nós de **Chebyshev–Lobatto**, $N = 5, 9, 13, 17$ |
| 3 | O que acontece com $N$ de 4 a 40? | Erro máximo, RMSE e tempo de construção e de avaliação |
| Extra | Sensores com ruído ($\sigma = 0{,}20$ °C) | Lagrange × spline cúbica × spline de suavização, com 7 e 13 sensores |
| 4 | Qual método recomendar em campo? | Recomendação técnica |

**Conclusão da recomendação:** com poucos sensores exatos, spline cúbica natural como ponto de partida; ao aumentar $N$,
nós de Chebyshev reduzem as oscilações de borda do polinômio global, mas não há um método vencedor para todo $N$.
**Com ruído, interpolar deixa de ser adequado:** spline de suavização ou regressão regularizada, calibradas pela
incerteza dos sensores e validadas com medições independentes. Extrapolar além dos sensores não é sustentado por esses erros.

> A tarefa foi salva sem as saídas. Para ver tabelas e gráficos, execute o notebook (Colab ou Jupyter).

Dependências: `numpy`, `pandas`, `matplotlib`, `scipy`.
