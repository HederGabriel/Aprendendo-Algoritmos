# K-vizinhos mais proximos

Um algoritmo muito utilizado para Classificação e Recomendação de algo

---

## Classificação

Para classificar um elemento `x` o algoritmo compara certas caracteristicas como se fosse um Gráfico.

![Ilustração em três etapas do algoritmo dos K-vizinhos mais próximos. Na primeira, uma nova fruta marcada com ponto de interrogação aparece à esquerda de laranjas L e toranjas T. Na segunda, setas apontam os três pontos mais próximos da fruta. Na terceira, a fruta é identificada como provável laranja porque dois dos três vizinhos são L e um é T. Textos visíveis: 1. VOCÊ TEM UMA NOVA FRUTA PARA CLASSIFICAR; 2. VOCÊ OLHA PARA OS TRÊS VIZINHOS MAIS PRÓXIMOS DELA; 3. MAIS VIZINHOS SÃO LARANJAS, LOGO ESTA FRUTA PROVAVELMENTE É UMA LARANJA.](img/passo-a-passo.png)

![Gráfico de dispersão que relaciona cor e tamanho de frutas. L representa laranja e T representa toranja. Setas mostram o ponto central próximo de dois L e um T. Textos visíveis: COR, VERMELHO, LARANJA, TAMANHO, PEQUENO e GRANDE.](img/grafico.png)
> L -> Laranja
> T -> Toranja

Como nesse exemplo da Classificação do **Ponto** em **Laranja ou Toranja**: <br>
Pegamos k elementos mais proximos do **Ponto** e vemos a quais dele ele tem maior similaridade.

Nesse caso, o Ponto está próximo de 2L e 1T, logo ele **provavelmente** é uma laranja 

> Nesse caso escolhemos k = 3

---

## Sistema de Recomendação

Podemos usar `K` elementos já classificados como base para definir uma recomendação `x`, da seguinte maneira:

![Ilustração desenhada à mão de um gráfico de dispersão com vários animais. Setas pretas ligam alguns animais ao coelho central e a outros vizinhos próximos. Ao fundo, os eixos simples do gráfico se cruzam no canto inferior esquerdo e os animais ocupam o espaço interno. Os desenhos têm estilo informal e expressão leve e divertida.](img/recomendar.png)

> Exemplo Netflix

Pegamos o nosso usuário (Coelho) e vemos as suas caracteristicas já definidas até o momento, pegamos os `k` elementos mais próximos e vemos quais filmes eles gostaram, e com base nisso os recomendamos para o Coelho
> k = 5

---

## Extração de Características
Para que o algoritmo funcione é necessário a extração previa de características dos `k` elementos.

Apos realizar a Extração das Características:

![Ilustração feita à mão de três frutas alinhadas sobre uma superfície horizontal e identificadas pelas letras A, B e C. A fruta C é a maior, enquanto A e B são menores e de tamanho semelhante. O texto abaixo mostra TAMANHO: 2 para A, 2 para B e 4 para C; e VERMELHIDÃO: 2 para A, 1 para B e 5 para C. Os traços têm estilo informal.](img/extrair-l-t.png)
> Exemplo das Laranjas e Toranjas

temos que calcular a similaridade/distância entre os elementos, para fazer isso basta utilizar a formula de calcular a distância mais simples:
> Ou então utilizar a **Similaridade de Cosseno**

$$
\sqrt{(x_1-x_2)^2+(y_1-y_2)^2}
$$

> Com mais características basta aumentar o número de coordenadas inseridos na formula
$$
\sqrt{(a_1-a_2)^2+(b_1-b_2)^2+(c_1-c_2)^2+(d_1-d_2)^2+(e_1-e_2)^2}
$$

---

## Regressão

Imagine que você queira fazer mais que recomendar `x`, você deseja adivinhar como `Pessoa` avaliará determinado `x`, o nome disso é **Regressão**.

Basta pegar as avaliações das `pessoas` mais próximas e fazer uma média, isso é ***regressão***.

---

> Para que tudo funcione como deve, é muito importante escolher boas características.