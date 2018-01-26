### OPERADORES ARITMÉTICOS

* Operadores aritméticos são binários, ou seja, necessitam de dois operandos(númerico,string ou variável) para calcularem.  
* Em operações aritméticas são usadas o duplo símbolo de igualdade (==).  

**5 + 2 == 7   - Adição**  
**5 - 2 == 3   - Subtração**  
**5 * 2 == 10  - Multiplicação**  
**5 / 2 == 2.5 - Divisão**  
**5 ** 2 == 25 - Exponenciação**  
**5 // 2 == 2  - Divisão Inteira**  
**5 % 2 == 1   - Módulo**  

### ORDEM DE PRECEDÊNCIA

**1º - ()**  
**2º - ( ** )**  
**3º - (*), /, //, %**  
**4º - +, -**  

### FORMATAÇÃO EM MÁSCARAS

``n=input('Qual o seu nome? ')``    
``print('Prazer em te conhecer, {:20}!'.format(n))``  - Conteúdo da variável (n) ocupará 20 espaços  
``print('Prazer em te conhecer, {:>20}!'.format(n))`` - Conteúdo da variável alinhado à direita  
``print('Prazer em te conhecer, {:<20}!'.format(n))`` - Conteúdo da variável alinhado à esquerda  
``print('Prazer em te conhecer, {:^20}!'.format(n))`` - Conteúdo da variável centralizado  
``print('Prazer em te conhecer, {:=^20}!'.format(n))``- Conteúdo da variável centralizado e simbolo preencherá espaços vazios  


*  Máscara formatada para receber 3 caracteres do tipo real após a vírgula.
*  Para não quebrar linhas utilizar o comando end=''. É possível preencher o espaço vazio entre as aspas do comando.
*  Para quebrar linhas utilizar o comando \n

``n1=int(input('Outro valor: '))``  
``s= n1 + n2``  
``m= n1 * n2``  
``d= n1 / n2``  
``di= n1 // n2``  
``e = n1 ** n2``  
``print('A soma é {}, o produto é {} e a divisão é {:.3f}'.format(s,m,d), end='')``  
``print('Divisão inteira {} e potência {}'.format(di, e))``  



### DESAFIOS

**(5) Faça um programa que leia um número inteiro e mostre na tela o seu sucessor e seu antecessor.**  

**(6) Crie um algoritmo que leia um número e mostre o seu dobro, triplo e raiz quadrada.**  

**(7) Desenvolva um programa que leia as duas notas se um aluno, calcule e mostre sua média.**  

**(8) Escreva um programa que leia um valor em metros e o exiba convertido em centímetros e milímetros.**  

**(9) Faça um programa que leia um número inteiro qualquer e mostre na tela a sua tabuada.**  

**(10) Crie um programa que leia quanto uma pessoa tem na carteira e mostre quantos dólares ela pode comprar.**  

**(11) Faça um programa que leia a largura e a altura de uma parede em metros, calcule a sua àrea e a quantidade de tinta necessária para pintá-la, sabendo que cada litro de tinta pinta uma área de 2m².**  

**(12) Faça um algoritmo que leia o preço de um produto e mostre seu novo preço com 5% de desconto.**  

**(13) Faça um algoritmo que leia o salário de um funcionário e mostre seu novo salário com 15% de aumento.**  