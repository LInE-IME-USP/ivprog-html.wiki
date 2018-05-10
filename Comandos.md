Os comandos são as difentes instruções disponíveis na linguagem. Na atual versão do iVProgH existem seis (6) diferentes comandos, explicados abaixo.

Em cada um dos 6 comandos, apresentaremos uma versão sintética do comando, em uma linguagem que será apelidada de Portugol. Também será apresentado um exemplo em linguagem C. 

## Atribuição

Para atribuir valor a alguma variável. Obtém-se a imagem abaixo.<br>

_Representação em "Portugol":_ x = x * x + x + 1;. Variável x receberá o valor resultante da expressão à direita (x * x + x + 1;). <br>
_Representação em C:_ x = x * x + x + 1;. 

<p align="center">
<img src="https://im.ezgif.com/tmp/ezgif-1-619ebd4539.gif" />
</p>

## Se verdadeiro então

Para executar comando de acordo com uma condição (expressão lógica). 

_Representação em "Portugol":_ se (a < b) faça CMD1; senão CMD2. Se a for estritamente menor que b, execute comando CMD1, senão execute comando CMD2. <br>
_Representação em C:_ if (a < b) CMD1; else CMD2;. Sendo CMD1 e CMD2 qualquer comando válido de C. 

<p align="center">
<img src="https://im.ezgif.com/tmp/ezgif-1-c73a2e8f28.gif" />
</p>

**Atenção:** a decisão (execução do comando) ocorre durante sua execução, com os valores desse contexto. Durante a execução, a condição é avaliada, se resultar em verdadeiro, o comando subordinado ao "se" será executado, senão será executado o comando sob o "senão". Pode-se deixar qualquer um deles vazio. 

## Repita N vezes

Repetir todos os comandos subordinados (sob esse) N vezes. 

_Representação em "Portugol":_ repetir N vezes { CMD1; ...; CMK; }.<br>
_Representação em C:_ for (i=0; i < N; i++) { CMD1; ...; CMK; }. 

<p align="center">
<img src="https://im.ezgif.com/tmp/ezgif-1-258eeb92c5.gif" />
</p>

Observe na imagem acima, que é possível repetir os comandos uma quantidade fixa de vezes ou o valor de uma variável. É possível ainda que o usuário selecione uma variável para ser incrementada a cada iteração da repetição.

## Enquanto verdadeiro

Outro comando de repetição, repetindo enquanto a condição for verdadeira.


_Representação em "Portugol":_ enquanto (CONDICAO) { CMD1; ...; CMK; }. <br>
_Representação em C:_ while (CONDICAO) { CMD1; ...; CMK; }. 

<p align="center">
<img src="https://im.ezgif.com/tmp/ezgif-1-1c7c7f36ae.gif" />
</p>

Nesse comando, o bloco subordinando será repetido até que a condição de entrada deixe de ser verdadeira. 

## Leitura de dados

Comando para permitir que o usuário entre um número/texto/Verdadeiro/Falso para o programa.


_Representação em "Portugol":_ leia(x);. Ler um valor e armazenar em x.<br>
_Representação em C:_ scanf("%d", &x);. 

<p align="center">
<img src="https://im.ezgif.com/tmp/ezgif-1-bb8e68bd57.gif" />
</p>

## Escrita de dados

Comando para permitir que o usuário receba uma saída do programa.


_Representação em "Portugol":_ escreva(x);. Escreva no dispositivo de saída padrão o valor armazenado em x.<br>
_Representação em C:_ printf("%d\n", x);. 

<p align="center">
<img src="https://im.ezgif.com/tmp/ezgif-1-8bda33d626.gif" />
</p>