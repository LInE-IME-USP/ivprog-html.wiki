Em qualquer ambiente para codificação de algoritmos, as variáveis são utilizadas para armazenar valores a serem utilizados no código. Um exemplo simples de sua utilidade é a obtenção do quadrado de um número a ser digitado pelo usuário. Neste exemplo, ao escrever o código o programador não sabe qual valor será digitado, assim precisa preparar em seu algoritmo um "local" especial para armazenar o valor a ser informado, que é representado por uma variável. 

## Criação de variáveis
No iVProgH, para criar uma nova variável deve-se utilizar o botão ![](http://www.matematica.br/ivprogh5/manual/imagens/botao_variaveis.png).

Inicialmente não existem variáveis disponíveis. Ao pressionar pela primeira vez o botão de criação (acima), uma nova variável será inserida (com nome inicial newVar0). Para alterar seu nome, basta clicar sobre o nome da variável e informar o novo rótulo.

Na imagem abaixo é possível ver a manipulação de variáveis dentro do iVProgH: criação,  edição do nome, alteração do valor inicial e mudança de tipo.

<p align="center">
<img src="https://im.ezgif.com/tmp/ezgif-1-11056f4adf.gif" />
</p>

## Tipos de variáveis

Outra característica importante de variáveis é o espaço que cada uma ocupa e o formato de sua representação. Isso quer dizer que cada tipo de variável utiliza uma quantidade padrão de memória (isso costuma ser expresso em bytes - agrupamento de 8 bits). Esta questão não será aprofundada aqui, pois o foco desta página é apresentar os rudimentos da programação e o funcionamento básico do iVProgH.

Mas existe uma questão muito importante que precisa ser enfatizada: qualquer computador digital dispõe de uma quantidade finita de memória e por isso não consegue representar qualquer número. Se quiser entender a razão dessa impossibilidade, tente entender a frase seguinte, senão pule-a. 

> Os números inteiros são infinitos, não existindo nem um maior inteiro e nem um menor inteiro, ou dito de outra forma, dado qualquer número inteiro sempre existe um outro maior que ele e também um outro menor que ele!<br>
 Assim, suponha que cada dígito (que são: 0, 1 até 9) precise de 4 bits para ser representado e que o computador considerado tenha disponível um total de N bits. Então este computador poderia representar um número com até N/4 dígitos.<br>
Por exemplo, um computador básico atual vem com no mínimo 2 giga-bytes de espaço em memória (RAM - Random Access Memory), o que equivale a aproximadamente 2 bilhões de bytes, resultando em 2 x 8 bilhões de bits. Assim, o maior número inteiro positivo que caberia neste computador seria um número com 2 x 8 / 4 = 16 bilhões de dígitos.<br>
Note que um inteiro com 16 bilhões de dígitos é tremendamente maior que o inteiro 16 bilhões, pois esse último tem apenas 11 dígitos.<br>
Então, se representarmos esse número com 16 bilhões de dígitos por X, basta multiplicá-lo por 10 que resultaria em um número com 16 bilhões e 1 dígitos, o que não caberia na memória do computador considerado, o que resultaria em erro (que usualmente é denominado por overflow). 

Se estiver interessado em saber mais sobre esta questão de espaço-representação, siga este [apontador](https://www.ime.usp.br/~leo/mac2166/2017-1/introducao_var.html) e este [apontador](https://www.ime.usp.br/~leo/mac2166/2017-1/introducao_char_float.html). 

Do ponto de vista prático, no iVProgH estão disponíveis as variáveis inteiras, reais, textos e lógicas. Ao criar uma variável, como indicado acima, esta é criada com o tipo inteira. Para alterar seu tipo, pode-se clicar no ícone da chave inglesa, ao lado do nome da variável (e.g. newVar0) e escolher seu tipo. 