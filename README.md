# Cálculo Numérico — Murilo Rodrigues Damasceno dos Santos

**Cálculo Numérico · UNIFESP — Instituto de Ciência e Tecnologia**
**Profa. Raquel Jahara Lobosco · 2º semestre de 2026**
**Aluno:** Murilo Rodrigues Damasceno dos Santos — RA 185308

Este repositório reúne tudo o que produzi em Cálculo Numérico. Ele abre com a obra que escolhi como
"literatura matemática" e segue com um relato, em primeira pessoa, do que estudei no curso.

---

## Sumário

1. [A literatura selecionada: von Neumann e Goldstine (1947)](#1-a-literatura-selecionada-von-neumann-e-goldstine-1947)
2. [Sobre o que vimos no curso](#2-sobre-o-que-vimos-no-curso)
3. [Mapa do repositório](#3-mapa-do-repositório)
4. [Como executar](#4-como-executar)
5. [Definições e noções obtidas com o curso](#5-definições-e-noções-obtidas-com-o-curso)
6. [Referências](#6-referências)

---

## 1. A literatura selecionada: von Neumann e Goldstine (1947)

> J. von Neumann e H. H. Goldstine. **"Numerical inverting of matrices of high order."**
> *Bulletin of the American Mathematical Society*, 53(11), 1021–1099, 1947.

### 1.1 O que é

O artigo foi escrito enquanto os primeiros computadores eletrônicos ainda estavam sendo construídos. John von
Neumann percebeu que, quando as contas passassem a ser feitas por máquinas, em quantidade enorme e sem ninguém
olhando cada passo, a **precisão dos cálculos** precisaria ser estudada com rigor. Ele e Herman Goldstine escolheram
como exemplo a **eliminação de Gauss** aplicada à inversão de matrizes, justamente porque muita gente achava que ela
não serviria para o cálculo automático: os erros de arredondamento se acumulariam a ponto de estragar a resposta.

O artigo é frequentemente apontado como o **marco inicial da análise numérica moderna**, por ser o primeiro a
estudar de forma sistemática o erro de arredondamento. Grcar (2011) registra uma frase de von Neumann sobre o
trabalho: para fundar uma teoria matemática, é preciso provar o primeiro teorema. Foi o que os dois fizeram para a
precisão da eliminação de Gauss feita por máquina.

### 1.2 O cálculo numérico envolvido

Segundo o resumo de Vuik e de Grcar, o artigo está organizado assim:

- o **capítulo 1** lista as fontes de erro de um cálculo;
- o **capítulo 2** faz um **tratamento axiomático do erro de arredondamento**, isto é, define com precisão o que a
  máquina faz quando arredonda o resultado de cada operação;
- os **capítulos 3 a 5** tratam da álgebra linear necessária, incluindo a **fatoração triangular** da matriz
  (a ideia de $A = LU$, que aparecera antes com Banachiewicz, em 1938, e Dwyer, em 1944);
- o **capítulo 6**, cerca de um quarto do artigo, limita o erro para matrizes **simétricas definidas positivas**,
  mostrando que o erro da fatoração é a soma dos erros cometidos em cada passo da eliminação. Para matrizes
  gerais, os autores aplicam esse resultado a algo parecido com as equações normais;
- o **capítulo 7** dá a interpretação **"regressiva"** (*backward*) do erro: em vez de perguntar quão longe a
  resposta calculada está da exata, pergunta-se de que problema ligeiramente diferente ela é a resposta exata.

O resultado prático foi uma boa notícia: no inverno de 1946–47, em Princeton, von Neumann mostrou que o computador
que estava construindo conseguiria inverter matrizes **maiores do que se julgava possível** na época. A abordagem
do artigo foi adotada por Wallace Givens e James Wilkinson e virou o modelo da análise de erro de arredondamento.
Um ano depois, Alan Turing publicou *Rounding-off errors in matrix processes* (1948), em que cunhou o termo
**número de condição** de uma matriz, a medida de quanto um sistema amplifica perturbações nos dados.

### 1.3 Motivo de escolha

Escolhi essa obra porque ela trata exatamente da pergunta que atravessou todas as minhas atividades: **o que
acontece com a resposta quando quem faz a conta é um computador?** Na Atividade I vi o `float32` errar na sétima
casa; na Atividade II vi um método correto estourar por amplificar o próprio erro; nas listas de sistemas lineares
implementei a eliminação de Gauss sem pivoteamento e calculei o número de condição da matriz do balanço térmico.
Von Neumann e Goldstine foram os primeiros a fazer essas perguntas com rigor, numa época em que nem o computador
existia direito.

### 1.4 O que da disciplina aparece nesta obra

| Tema do curso | Onde aparece em von Neumann–Goldstine | Onde aparece no meu repositório |
|---|---|---|
| Erros, arredondamento, precisão de máquina | Capítulo 2: o arredondamento de cada operação é modelado com precisão, em vez de tratado como "ruído" vago | [`01-erros-numericos`](01-erros-numericos/) |
| Estabilidade | A pergunta central do artigo é se a eliminação **amplifica** os erros de arredondamento ao longo de muitos passos; a análise regressiva separa o erro do método da sensibilidade do problema | [`02-estabilidade-numerica`](02-estabilidade-numerica/) |
| Zeros de funções | Não é tema da obra | [`03-zeros-de-funcoes`](03-zeros-de-funcoes/) |
| Sistemas lineares | É o assunto do artigo: eliminação de Gauss, fatoração triangular ($LU$), matrizes simétricas definidas positivas (a hipótese de Cholesky) e, com Turing, o número de condição | [`04-sistemas-lineares`](04-sistemas-lineares/) |
| Interpolação | Não é tema da obra, mas a mesma ideia de condicionamento explica por que o polinômio de grau alto fica instável: ajustar muitos nós é resolver um sistema cada vez mais mal condicionado | [`05-interpolacao`](05-interpolacao/) |

---

## 2. Sobre o que vimos no curso

### 2.1 Erros e representação numérica

O curso começou pela representação dos números no computador: **bases numéricas** (binário, octal, hexadecimal) e
o padrão de **ponto flutuante**, cuja precisão é limitada pelo *epsilon* de máquina
($\varepsilon \approx 1{,}19\times10^{-7}$ em `float32` e $\approx 2{,}2\times10^{-16}$ em `float64`). A partir daí,
medimos o erro de três formas: **absoluto** $E_a = |x - \tilde x|$, **relativo** $E_r = E_a/|x|$ e **percentual**.

Na **Atividade I**, feita com o Miguel, vi na prática que arredondar nunca erra mais do que truncar e que, na lei
de Hagen–Poiseuille, como $Q \propto r^4$, **um erro no raio aparece multiplicado por quatro na vazão**. No
nanocateter, a diferença entre `float32` e `float64` deu $1{,}49\times10^{-7}$, praticamente o *epsilon* do
`float32`, e a subtração de duas vazões quase iguais mostrou o **cancelamento catastrófico**. A conclusão que mais
ficou foi que "preciso" e "correto" não são a mesma coisa: na escala nanométrica o próprio modelo físico deixa de
valer, por mais casas decimais que a conta tenha.

### 2.2 Estabilidade numérica

Na **Atividade II** simulei o escoamento de Couette com **Euler explícito e diferenças finitas centrais**:

$$u_i^{n+1} = r\,u_{i-1}^n + (1 - 2r)\,u_i^n + r\,u_{i+1}^n, \qquad r = \frac{\nu\,\Delta t}{\Delta y^2}$$

O esquema só é estável para $r \le 1/2$. Com $r = 0{,}8$ o coeficiente $(1 - 2r)$ fica negativo, a atualização
deixa de ser uma média e as oscilações crescem a cada passo. O *overflow* só apareceu no passo 121 (`float32`) ou
917 (`float64`), mas a solução já não tinha sentido físico muito antes. **Instabilidade e overflow são coisas
diferentes**, e trocar para `float64` só adia o sintoma. Também vi que refinar a malha **piora** a restrição, porque
$\Delta t_{max} = \Delta y^2/(2\nu)$ cai com o quadrado de $\Delta y$.

### 2.3 Zeros de funções

Depois estudamos como achar $r$ tal que $f(r) = 0$ quando não existe fórmula fechada:

- **Bisseção**, apoiada no **Teorema do Valor Intermediário (Bolzano)**: se $f(a)f(b) < 0$, existe raiz em
  $[a, b]$. É lenta (convergência linear), mas não falha.
- **Ponto fixo e método babilônico:** reescrever o problema como $x = g(x)$ e iterar; converge se
  $|g'(x^*)| < 1$.
- **Newton:** $x_{k+1} = x_k - f(x_k)/f'(x_k)$, com convergência **quadrática**.
- **Secante:** troca a derivada pela inclinação entre os dois últimos pontos; ordem $\approx 1{,}618$.

Na **Atividade III**, em grupo com o Matheus, o Luiz Ricardo e o Vinicius, implementamos os três métodos para quatro
funções e montamos um dashboard com animações. A bisseção levou sempre 20 iterações, Newton de 2 a 4 e a secante de
4 a 6.

### 2.4 Sistemas lineares

Primeiro os **métodos diretos**: **eliminação de Gauss** (triangularizar $[A \mid b]$ e fazer a substituição
regressiva), **fatoração LU** e **Cholesky** ($A = LL^T$, só para matrizes simétricas definidas positivas). Depois os
**métodos iterativos**, **Jacobi**, **Gauss–Seidel** e **SOR**, com a **dominância diagonal estrita** como condição
suficiente de convergência e o **resíduo** $r = b - A\hat x$ para conferir a solução.

Na lista de eliminação de Gauss resolvi tudo à mão e em Python. Classifiquei sistemas pelo **posto** de $A$ e de
$[A \mid b]$ e implementei `gauss_sem_pivoteamento()`, que concorda com `numpy.linalg.solve` até $10^{-15}$ e falha,
como esperado, quando o pivô é nulo. No **balanço térmico** cheguei a $T_1 = T_2 = T_3 = 5$, com número de condição
$\approx 2{,}39$. Na lista de **Gauss–Seidel**, o método convergiu em 6 iterações para $\approx (1, 2, -1)$ com
critério $\lVert x^{(k)} - x^{(k-1)} \rVert_\infty < 10^{-5}$. Como complemento, fiz um notebook que anima a
eliminação de Gauss e mostra os planos girando sem que o ponto de interseção saia do lugar.

### 2.5 Interpolação polinomial

$n + 1$ pontos distintos determinam um único polinômio de grau no máximo $n$, que pode ser escrito na forma de
**Lagrange** (a **baricêntrica** é a mais estável) ou de **Newton** (diferenças divididas). O erro de interpolação
depende de $f^{(n+1)}$ e de $\prod (x - x_i)$, e daí vem o **fenômeno de Runge**.

Na **atividade guiada**, conferi o polinômio em NumPy, GeoGebra e WolframAlpha e vi que mudar uma única medida altera
a curva no intervalo inteiro, na proporção exata de $L_2(x)$. Com nós igualmente espaçados, o erro máximo **subiu**
de ≈ 0,44 (5 nós) para ≈ 7,2 (15 nós), enquanto os nós de Chebyshev e a spline cúbica resolveram o problema. Na
**tarefa da barra aquecida**, comparei Lagrange, splines linear, quadrática e cúbica e nós de Chebyshev–Lobatto, e
testei sensores com ruído. A conclusão foi que, **com dados ruidosos, o certo é ajustar (spline de suavização,
regressão), não interpolar**.

### 2.6 Integração numérica

Por fim, vimos em aula como aproximar $\int_a^b f(x)\,dx$ com a **regra do ponto médio**, a **regra dos trapézios** e
a **regra de Simpson 1/3**, nas versões simples e compostas, e como o erro cai com o número de subintervalos.

---

## 3. Mapa do repositório

```
├── 01-erros-numericos/         Atividade I: truncamento, arredondamento, Hagen–Poiseuille, nanocateter
├── 02-estabilidade-numerica/   Atividade II: Couette não estacionário, Euler explícito, overflow
├── 03-zeros-de-funcoes/        Atividade III: bisseção, Newton e secante (notebook, dashboard e 12 animações)
├── 04-sistemas-lineares/       Listas: eliminação de Gauss e Gauss–Seidel + eliminação animada
├── 05-interpolacao/            Atividade guiada e tarefa investigativa da barra aquecida
└── requirements.txt
```

| Pasta | Arquivo principal | Tema | Autoria |
|---|---|---|---|
| [`01-erros-numericos`](01-erros-numericos/) | [`atividade-1_erros-numericos-biofluidodinamica.ipynb`](01-erros-numericos/atividade-1_erros-numericos-biofluidodinamica.ipynb) | Erros e precisão | Murilo e Miguel |
| [`02-estabilidade-numerica`](02-estabilidade-numerica/) | [`atividade-2_estabilidade-overflow-couette.ipynb`](02-estabilidade-numerica/atividade-2_estabilidade-overflow-couette.ipynb) | Estabilidade e overflow | Murilo |
| [`03-zeros-de-funcoes`](03-zeros-de-funcoes/) | [`atividade-3_bissecao-newton-secante.ipynb`](03-zeros-de-funcoes/atividade-3_bissecao-newton-secante.ipynb) | Bisseção, Newton e secante | Murilo, Matheus, Luiz Ricardo e Vinicius |
| [`04-sistemas-lineares`](04-sistemas-lineares/) | [`lista_gauss_eliminacao-e-balanco-termico.ipynb`](04-sistemas-lineares/lista_gauss_eliminacao-e-balanco-termico.ipynb), [`lista_gauss-seidel_resolucao.ipynb`](04-sistemas-lineares/lista_gauss-seidel_resolucao.ipynb) e [`complemento_eliminacao-gauss-animada.ipynb`](04-sistemas-lineares/complemento_eliminacao-gauss-animada.ipynb) | Gauss e Gauss–Seidel | Murilo |
| [`05-interpolacao`](05-interpolacao/) | [`atividade-guiada_interpolacao-polinomial.ipynb`](05-interpolacao/atividade-guiada_interpolacao-polinomial.ipynb) e [`tarefa-investigativa_erros-interpolacao-barra-aquecida.ipynb`](05-interpolacao/tarefa-investigativa_erros-interpolacao-barra-aquecida.ipynb) | Lagrange, splines e Chebyshev | Murilo |

Cada pasta tem um `README.md` próprio, com o objetivo, a estrutura, os principais resultados e um link para abrir cada notebook no Colab.

---

## 4. Como executar

Todas as atividades estão em notebooks Jupyter (`.ipynb`), que abrem no **Google Colab** ou no Jupyter. Para rodar localmente:

```bash
git clone https://github.com/Cohis/Calculo_Num-rico.git
cd Calculo_Num-rico
pip install -r requirements.txt
jupyter notebook
```

O dashboard da Atividade III é uma página HTML: basta abrir `03-zeros-de-funcoes/dashboard-html/index.html` no navegador.

---

## 5. Definições e noções obtidas com o curso

Cada parte do curso me deu uma ferramenta para avaliar se um resultado numérico é confiável:

- a análise de **erro**, para saber quantos algarismos são confiáveis;
- a análise de **estabilidade**, para saber se o método está amplificando o erro;
- a **ordem de convergência**, para escolher entre um método seguro e lento e um rápido e exigente;
- o **resíduo**, o **número de condição** e a comparação com uma referência, para validar a resposta;
- a diferença entre **interpolar e ajustar**, para lidar com dados reais, que sempre têm ruído.

O artigo de von Neumann e Goldstine junta quase tudo isso. Antes de existir um computador pronto, eles já
perguntavam quanto erro cada operação introduz, se o método amplifica esse erro e como saber se a resposta final é
confiável. São as mesmas perguntas que eu fiz em cada atividade, e foi isso que me fez enxergar o cálculo numérico
como a base de qualquer resultado que sai de um computador.

---

## 6. Referências

**Declaração de uso de IA**
Para pesquisa sobre a obra, organização do repositório e formatação dos arquivos README, foram feitas consultas e
solicitações à inteligência artificial Claude. As atividades foram realizadas por mim e pelos meus colegas ao longo
da disciplina; a IA também foi usada para reescrever e adequar trechos do texto ao formato de relato sobre o curso.

**Literatura selecionada**

- VON NEUMANN, J.; GOLDSTINE, H. H. Numerical inverting of matrices of high order. *Bulletin of the American
  Mathematical Society*, v. 53, n. 11, p. 1021–1099, 1947.
  [ams.org](https://www.ams.org/bull/1947-53-11/S0002-9904-1947-08909-6/)
- VON NEUMANN, J.; GOLDSTINE, H. H. Numerical inverting of matrices of high order. II. *Proceedings of the American
  Mathematical Society*, v. 2, p. 188–202, 1951.

**Sobre a história e o contexto**

- GRCAR, J. F. John von Neumann's analysis of Gaussian elimination and the origins of modern numerical analysis.
  *SIAM Review*, v. 53, n. 4, p. 607–682, 2011. DOI: [10.1137/080734716](https://doi.org/10.1137/080734716)
- VUIK, C. *50th birthday of modern numerical analysis* (TU Delft).
  [diamhomes.ewi.tudelft.nl](https://diamhomes.ewi.tudelft.nl/~kvuik/wi211/num_anal.html)
- TURING, A. M. Rounding-off errors in matrix processes. *The Quarterly Journal of Mechanics and Applied
  Mathematics*, v. 1, n. 1, p. 287–308, 1948.
- DOPICO, F. M. Alan Turing y los orígenes de la eliminación gaussiana moderna. *Arbor*, v. 189, n. 764, a084, 2013.
  DOI: [10.3989/arbor.2013.764n6007](https://doi.org/10.3989/arbor.2013.764n6007)

**Material do curso**

- LOBOSCO, R. J. Notebooks de aula de Cálculo Numérico (UNIFESP).
  [github.com/rjlobosco/unifesp](https://github.com/rjlobosco/unifesp)
