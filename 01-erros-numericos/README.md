# 01 · Erros numéricos — Atividade I

**Arquivo:** [`atividade-1_erros-numericos-biofluidodinamica.ipynb`](atividade-1_erros-numericos-biofluidodinamica.ipynb) · [Abrir no Colab](https://colab.research.google.com/github/Cohis/Calculo_Num-rico/blob/main/01-erros-numericos/atividade-1_erros-numericos-biofluidodinamica.ipynb)
**Autores:** Murilo Rodrigues Damasceno dos Santos (185308) e Miguel Rocha Delazzo (185618)
**Aulas relacionadas (repositório da professora):** Aula 2/3 — Erros computacionais · Aula 4 — Bases numéricas

## Do que se trata

Estudo de como **truncamento, arredondamento e precisão de máquina** afetam resultados em problemas
simples de biofluidodinâmica. O notebook está dividido em cinco partes, seguidas de tabelas finais e conclusão:

| Parte | Tema | O que é feito |
|---|---|---|
| A | Truncamento × arredondamento | $x_1 = 3{,}14159265$, $x_2 = 98{,}76543$ e $x_3 = 0{,}00498765$ com 0 a 4 casas; $E_a$, $E_r$ e $E_\%$; gráfico de $E_a$ em escala log |
| B | Pressão arterial | 10 medidas de PA sistólica (119,8 a 122,4 mmHg): média, mínimo, máximo e desvio-padrão com os valores originais, arredondados e truncados |
| C | Hagen–Poiseuille | $Q = \pi r^4 \Delta p / (8 \mu L)$ com $r = 0{,}8$ mm; 9 cenários de erro e sensibilidade de $Q$ ao raio entre 0,70 e 0,90 mm |
| D | Nanocateter | $r = 50$ nm: erro geométrico ($\Delta r$ de 0,1 a 5 nm), `float32` × `float64` e cancelamento ($\delta_1$ direto × $\delta_2 = (1 + \Delta r/r)^4 - 1$) |
| E | Síntese | Quadro-resumo em PNG e GIF com 45 quadros variando o raio do nanocateter de 45 a 55 nm |

## Principais resultados

- Arredondar sempre erra **igual ou menos** que truncar; quando o primeiro algarismo descartado é menor que 5, os dois coincidem.
- Na pressão arterial, a representação inteira preserva bem a média, mas deixa o desvio-padrão e a amplitude mais grosseiros, porque toda a faixa de valores é menor que 3 mmHg.
- Como $Q \propto r^4$, um erro de $X\%$ no raio vira cerca de $4X\%$ na vazão. A aproximação linear $4\,\Delta r/r$ só vale para $\Delta r$ pequeno.
- No nanocateter, `float32` e `float64` diferem em $1{,}49\times10^{-7}$ (relativo), praticamente o *epsilon* do `float32` ($1{,}19\times10^{-7}$).
- Com $\Delta r = 10^{-21}$ m, $\delta_1$ (que subtrai duas vazões quase iguais) já discorda de $\delta_2$ no terceiro algarismo significativo: é o **cancelamento catastrófico**.
- **"Preciso" não é "correto":** na escala nanométrica o modelo contínuo de Hagen–Poiseuille perde validade física, mesmo que a conta continue com muitas casas "certas".

## Como executar

Abra no Google Colab ou no Jupyter e execute as células em ordem.
Dependências: `numpy`, `pandas`, `matplotlib`, `imageio`.
