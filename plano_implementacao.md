# Plano de Implementação — Atividade Prática de Métodos Numéricos

Este documento define o plano técnico e estrutural para o desenvolvimento do notebook Jupyter **`atividade_metodos_numericos.ipynb`**, atendendo integralmente aos requisitos especificados em [atividade_pr_tica_m_todos_num_ricos.md](file:///c:/Users/lucas/OneDrive/Documentos/GitHub/metodos_numericos_atvd/atividade_pr_tica_m_todos_num_ricos.md).

---

## 1. Visão Geral e Arquitetura do Notebook

- **Arquivo de entrega:** `atividade_metodos_numericos.ipynb`
- **Linguagem:** Python 3
- **Bibliotecas permitidas (apenas suporte básico e visualização):**
  - `numpy` — exclusivamente para criação/manipulação básica de arrays e matrizes (vetores, indexação, malha de plotagem).
  - `matplotlib.pyplot` — geração de gráficos comparativos.
- **Restrição de implementação:** Todos os algoritmos numéricos serão implementados **do zero**, sem utilização de rotinas prontas de alto nível (como `scipy`, `np.linalg.solve`, `np.polyfit`, `np.trapz`/`np.trapezoid`, etc.).

### Estrutura Padronizada por Item (para apresentação no Google Meet)
Cada um dos 5 tópicos seguirá a mesma organização didática no notebook:
1. **Fundamentação teórica concisa** (célula Markdown com definição matemática e fórmulas principais em LaTeX).
2. **Implementação modular e comentada** (funções Python bem documentadas, com validação de entradas e docstrings objetivas).
3. **Execução de exemplo(s) prático(s)** (exibição de tabelas, expressões algébricas, resultados numéricos e gráficos).
4. **Análise e interpretação dos resultados** (explicação breve do comportamento numérico, precisão e conclusão para apoiar a exposição oral).

---

## 2. Detalhamento Técnico por Item

### Item 1 — Raízes de Equações: Método da Bissecção (2 pontos)

- **Objetivo:** Encontrar uma raiz aproximada de $f(x) = 0$ no intervalo inicial $[a, b]$.
- **Pré-condições e validações:**
  - Verificar se $a < b$.
  - Verificar se algum extremo já é raiz ($f(a) = 0$ ou $f(b) = 0$).
  - Garantir a condição de mudança de sinal (Teorema de Bolzano): $f(a) \cdot f(b) < 0$. Caso contrário, interromper com mensagem clara informando que o intervalo não garante mudança de sinal.
- **Lógica iterativa:**
  - A cada iteração $k \ge 1$, calcular o ponto médio:
    $$x_k = \frac{a_k + b_k}{2}$$
  - Atualizar o subintervalo mantendo a mudança de sinal:
    - Se $f(x_k) = 0$, a raiz exata foi encontrada e o algoritmo encerra.
    - Se $f(a_k) \cdot f(x_k) < 0$, definir $b_{k+1} = x_k$ e manter $a_{k+1} = a_k$.
    - Caso contrário, definir $a_{k+1} = x_k$ e manter $b_{k+1} = b_k$.
- **Cálculo de erros e critério de parada (a partir de $k \ge 2$):**
  - Erro absoluto entre aproximações consecutivas:
    $$E_{\text{abs}} = |x_k - x_{k-1}|$$
  - Erro relativo:
    - Quando $x_k \neq 0$:
      $$E_{\text{rel}} = \frac{|x_k - x_{k-1}|}{|x_k|}, \qquad E_{\text{crit}} = \max(E_{\text{abs}}, E_{\text{rel}})$$
    - **Caso especial ($x_k = 0$):** usar **apenas** o erro absoluto nessa iteração ($E_{\text{crit}} = E_{\text{abs}}$), evitando divisão por zero.
  - Encerrar o método com sucesso quando $E_{\text{crit}} \le \text{tol}$.
- **Controle de limite de iterações (`max_iter`):**
  - Se `max_iter` for atingido sem que $E_{\text{crit}} \le \text{tol}$ (e sem $f(x_k) = 0$), retornar/exibir aviso explícito informando que **o método não convergiu dentro do limite estabelecido**.
- **Demonstrações previstas no notebook:**
  1. **Exemplo convergente:** exibição de tabela completa iteração a iteração (`k`, `a`, `b`, `x_k`, `f(x_k)`, `E_abs`, `E_rel`, `E_crit`) e gráfico de $f(x)$ destacando a raiz obtida.
  2. **Exemplo de não convergência:** execução com `max_iter` intencionalmente reduzido para demonstrar o disparo da mensagem de limite atingido.

---

### Item 2 — Sistemas Lineares: Decomposição LU (2 pontos)

- **Objetivo:** Resolver sistemas lineares do tipo $Ax = b$ por fatoração LU e substituições triangulares, servindo também como módulo reutilizável para o Item 4.
- **Funções modulares planejadas:**
  1. `fatoracao_lu(A)`:
     - Implementa a fatoração de Doolittle ($L$ triangular inferior com diagonal unitária e $U$ triangular superior) com **pivoteamento parcial** ($PA = LU$) para aumentar a estabilidade numérica e evitar divisão por pivô nulo (quando não há troca de linhas, $P = I$ e tem-se diretamente $A = LU$).
     - Verifica se a matriz é quadrada e não singular (pivô nulo indica matriz singular/sistema sem solução única).
  2. `substituicao_direta(L, b_perm)`:
     - Resolve o sistema triangular inferior $Ly = Pb$ de cima para baixo:
       $$y_i = \frac{1}{L_{ii}}\left((Pb)_i - \sum_{j=0}^{i-1} L_{ij} y_j\right)$$
  3. `substituicao_retroativa(U, y)`:
     - Resolve o sistema triangular superior $Ux = y$ de baixo para cima:
       $$x_i = \frac{1}{U_{ii}}\left(y_i - \sum_{j=i+1}^{n-1} U_{ij} x_j\right)$$
  4. `resolver_sistema_lu(A, b)`:
     - Orquestra `fatoracao_lu`, `substituicao_direta` e `substituicao_retroativa`, retornando o vetor solução $x$ (e opcionalmente $L$, $U$, $P$, $y$ para inspeção didática).
- **Saídas no exemplo prático:**
  - Exibição das matrizes $L$, $U$ (e $P$, se houver permutação), do vetor intermediário $y$, do **vetor solução $x$** e da verificação do resíduo $\|Ax - b\|_\infty$.

---

### Item 3 — Interpolação Polinomial: Método de Lagrange (2 pontos)

- **Objetivo:** Construir o polinômio interpolador $P_n(x)$ que passa exatamente por um conjunto de $n+1$ pontos $(x_0, y_0), \dots, (x_n, y_n)$ usando polinômios de Lagrange.
- **Validações:**
  - Conferir que os vetores `x` e `y` têm o mesmo comprimento (pelo menos 2 pontos) e que todos os nós $x_i$ são distintos entre si.
- **Formulação implementada:**
  - Polinômios base de Lagrange:
    $$L_i(x) = \prod_{\substack{j=0 \\ j \neq i}}^{n} \frac{x - x_j}{x_i - x_j}$$
  - Polinômio interpolador:
    $$P_n(x) = \sum_{i=0}^{n} y_i L_i(x)$$
- **Expressão algébrica e avaliação:**
  - Implementar rotina auxiliar para **multiplicação e soma de polinômios representados por vetores de coeficientes** (do zero, sem `np.polyfit`), expandindo manualmente os produtos dos binômios $(x - x_j)$ de cada $L_i(x)$ para obter os coeficientes na forma padrão:
    $$P_n(x) = c_n x^n + c_{n-1} x^{n-1} + \dots + c_1 x + c_0$$
  - Exibir os pesos de Lagrange $\left(w_i = \dfrac{y_i}{\prod_{j \neq i}(x_i - x_j)}\right)$ e a **expressão explícita de $P_n(x)$** formatada em texto legível.
- **Visualização gráfica (`matplotlib`):**
  - Plotar nos mesmos eixos a curva contínua de $P_n(x)$ sobre uma malha fina no intervalo $[x_{\min}, x_{\max}]$ e os pontos originais $(x_i, y_i)$ como marcadores destacados, com título, rótulos dos eixos, grade e legenda.

---

### Item 4 — Ajuste de Curvas por Mínimos Quadrados (2 pontos)

- **Objetivo:** Ajustar um polinômio de **grau 1 ou 2** a um conjunto de pontos experimentais $(x_k, y_k)$ pelo método dos mínimos quadrados, utilizando obrigatoriamente a resolução LU do Item 2.
- **Parametrização e equações normais:**
  - Função parametrizada para aceitar `grau` $\in \{1, 2\}$.
  - Para grau $m$ ($m = 1$ ou $m = 2$), montar explicitamente o sistema de equações normais $M \cdot c = d$ de dimensão $(m+1) \times (m+1)$:
    $$M_{ij} = \sum_{k=1}^{N} x_k^{i+j}, \qquad d_i = \sum_{k=1}^{N} y_k x_k^i, \qquad i, j \in \{0, \dots, m\}$$
  - **Integração com o Item 2:** Resolver $M \cdot c = d$ chamando diretamente `resolver_sistema_lu(M, d)`.
- **Métrica de qualidade do ajuste ($R^2$):**
  - Calcular os valores ajustados $\hat{y}_k = P(x_k)$, a média $\bar{y}$ e o coeficiente de determinação:
    $$R^2 = 1 - \frac{\sum_{k=1}^{N} (y_k - \hat{y}_k)^2}{\sum_{k=1}^{N} (y_k - \bar{y})^2}$$
- **Saídas e visualização no notebook:**
  - Exemplo principal com ajuste de **grau 2** (e comparação opcional com **grau 1** sobre o mesmo conjunto de dados, destacando o ganho em $R^2$).
  - Exibição da matriz normal $M$, do vetor $d$, da **expressão algébrica do polinômio ajustado** e do valor de $R^2$.
  - Gráfico com `matplotlib` exibindo, nos mesmos eixos, a curva ajustada e os pontos experimentais utilizados no ajuste.

---

### Item 5 — Integração Numérica: Regra dos Trapézios Composta (2 pontos)

- **Objetivo:** Aproximar a integral definida $\int_a^b f(x)\,dx$ aplicando a fórmula de Newton-Cotes de grau 1 (Trapézios) em sua **versão composta**.
- **Validação das condições da fórmula:**
  - Exigir $a < b$ (ou tratar inversão de limites se aplicável, deixando claro no contrato da função que $a < b$).
  - Exigir que o número de subintervalos $n$ seja um **inteiro positivo** ($n \ge 1$).
  - Calcular o passo uniforme $h = \frac{b - a}{n}$ e gerar os $n + 1$ nós igualmente espaçados $x_i = a + i \cdot h$ para $i = 0, 1, \dots, n$.
- **Formulação composta:**
  $$I \approx \frac{h}{2}\left[f(x_0) + 2\sum_{i=1}^{n-1} f(x_i) + f(x_n)\right]$$
- **Saídas e demonstração no notebook:**
  - Apresentar o **valor aproximado da integral definida** para uma função com integral analítica conhecida, exibindo também o erro absoluto em relação ao valor exato e um comparativo rápido variando o número de subintervalos $n$.
  - Gerar **gráfico ilustrativo** mostrando a curva contínua $f(x)$ e os trapézios preenchidos sobre cada subintervalo $[x_i, x_{i+1}]$, facilitando a explicação visual na apresentação.

---

## 3. Checklist de Verificação e Entrega

Quando a fase de codificação for iniciada, o notebook será validado seguindo os critérios abaixo:
- [x] **Execução limpa de ponta a ponta:** todas as células de código foram executadas em sequência no Python 3.10 com `numpy 2.2.6` (utilizando mock de `matplotlib` na validação local por ausência do pacote instalado neste ambiente).
- [x] **Independência de solvers prontos:** confirmado que nenhuma função pronta externa substitui os métodos implementados (Bissecção, LU, Lagrange, Mínimos Quadrados e Trapézios).
- [x] **Aderência a todos os requisitos do enunciado:**
  - Critério de parada $\max(E_{\text{abs}}, E_{\text{rel}})$ com tratamento de $x_k = 0$ e aviso de não convergência em `max_iter` (Item 1);
  - Fatoração LU + substituições direta e retroativa + vetor solução (Item 2);
  - Expressão do polinômio de Lagrange + curva e pontos nos mesmos eixos (Item 3);
  - Equações normais resolvidas via função do Item 2 + expressão + $R^2$ + curva e pontos nos mesmos eixos (Item 4);
  - Trapézios composta com subintervalos, validação de $n \ge 1$ e valor aproximado da integral (Item 5).
- [x] **Prontidão para apresentação no Google Meet:** textos curtos e objetivos, saídas numéricas salvas no `.ipynb` e código de plotagem pronto para renderização dos gráficos ao executar no Google Colab ou Jupyter com `matplotlib`.
