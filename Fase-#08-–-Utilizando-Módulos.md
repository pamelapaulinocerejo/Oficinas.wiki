### TRABALHANDO COM MÓDULOS
Módulos são funcionalidades adicionais armazenadas em bibliotecas que podem ser importadas.

**Import**  
Comando import é usado para importar bibliotecas.

Ex: **import math** - Importa todos os arqs da biblioteca math

**From Import**  
Comando utilizado para importar arquivo especifico de determinada biblioteca.

Ex: from math import ceil, floor - Importa as funções ceil e floor da biblioteca math


**(A)**

``import math``  
``num=int(input('Digite um número: '))``  
``raiz = math.sqrt(num)``  
``print('A raiz de {} é igual a {}'.format(num,math.ceil(raiz)))`` # A função math.ceil arredondou para cima o valor de raiz  
``print('A raiz de {} é igual a {}'.format(num,math.floor(raiz)))`` # A função math.ceil arredondou para baixo o valor de raiz  


``from math import sqrt,floor``  
``num=int(input('Digite um número: '))``  
``raiz = sqrt(num)``  
``print('A raiz de {} é igual a {}'.format(num,ceil(raiz)))`` # A função math.ceil arredondou para cima o valor de raiz  
``print('A raiz de {} é igual a {}'.format(num,floor(raiz)))`` # A função math.ceil arredondou para baixo o valor de raiz  

Ex:  
**import emoji**  
``print(emoji.emojize("Olá Mundo :earth_americas:", use_aliases=True))`` #Utilizando a função do módulo  

### PESQUISA POR BIBLIOTECAS
* Internet:  
[Site Python](https://www.python.org/) > Docs > Library References


### COMANDO DE PESQUISA POR FUNÇÕES DE UMA BIBLIOTECA:
* Comando:  
Ctrl + espaço

### DESAFIOS

**(16) Crie um programa que leia um número real qualquer pelo teclado e mostre na tela a sua porção inteira.**  
Ex: Digite um número: X.XXX
O número X.XXX tem a parte inteira X

**(17) Faça um programa que leia o comprimento do cateto oposto e do cateto adjacente de um triângulo retângulo, calcule e mostre o comprimento da hipotenusa.**

**(18) Faça um programa que leia um ângulo qualquer e mostre na tela o valor do seno, cosseno e tangente desse ângulo.**  

**(19) Um professor quer sortear um dos seus quatro alunos para apagar o quadro. Faça um programa que ajude ele, lendo o nome deles e escrevendo o nome do escolhido.**  

**(20) O mesmo professor do desafio anterior quer sortear a ordem de apresentação de trabalhos dos alunos. Faça um programa que leia o nome dos quatro alunos e mostre a ordem sorteada.**  

**(21) Faça um programa em Python que abra e reproduza o àudio de um arquivo MP3.**  