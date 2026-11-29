# Métodos Numéricos

A atividade é individual. Utilize a linguagem de programação de sua preferência para implementar os métodos solicitados.

## 1. Raízes de equações - 2 pontos

Implemente um dos métodos de obtenção de raízes estudados em aula. A cada iteração, calcule o erro absoluto e o erro relativo entre aproximações consecutivas. Adote como critério de parada o maior entre os dois erros e encerre o processo quando esse valor for menor ou igual à tolerância definida. Se a aproximação atual for zero, use apenas o erro absoluto nessa iteração.

Estabeleça também um número máximo de iterações. Se esse limite for atingido sem que o critério de parada seja satisfeito, o programa deverá informar que o método não convergiu dentro do limite estabelecido.

## 2. Sistemas lineares - 2 pontos

Implemente a resolução de sistemas lineares ($Ax = b$) por decomposição LU. O programa deve realizar a fatoração da matriz e resolver os sistemas triangulares por substituição direta e retroativa. Apresente o vetor solução.

## 3. Interpolação polinomial - 2 pontos

Implemente um dos seguintes métodos de interpolação: Lagrange ou Newton por diferenças divididas. Apresente a expressão do polinômio interpolador e um gráfico que mostre, nos mesmos eixos, a curva do polinômio e os pontos utilizados na interpolação.

## 4. Ajuste de curvas por mínimos quadrados - 2 pontos

Implemente o ajuste de um polinômio de grau 1 ou 2 pelo método dos mínimos quadrados. Monte o sistema de equações normais e utilize a implementação do item 2 para resolvê-lo.

Apresente a expressão do polinômio ajustado, o valor do coeficiente de determinação ($R^2$) e um gráfico que mostre, nos mesmos eixos, a curva ajustada e os pontos utilizados no ajuste.

## 5. Integração numérica - 2 pontos

Implemente um dos métodos de integração numérica estudados em aula e apresente o valor aproximado da integral definida. Se escolher uma fórmula de Newton-Cotes, implemente sua versão composta. Divida o intervalo de integração em subintervalos e respeite as condições da fórmula escolhida.

## Apresentação

A apresentação será realizada pelo Google Meet, em horário a combinar. Durante a apresentação, execute pelo menos um exemplo de cada item e explique brevemente como o método foi implementado e o que os resultados mostram.