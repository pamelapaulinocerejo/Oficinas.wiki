### CONDICIONAIS SIMPLES E COMPOSTAS  

* Condições são etapas do programa que permitem a escolha de uma entre algumas opções.  

**SIMPLES**  
O comando utilizada para essas situações é o **if** (se).  
Ex:  
     ``if (condição):``  
         ``bloco Verdadeiro``  

**COMPOSTAS**  
Para criar condicionais compostas mais um comando é utilizado, o **else** (senão).  
Ex:   
    ``if (condição):``  
        ``bloco Verdadeiro``  
    ``else(condição):``  
         ``bloco Falso``  

   ``variável=tipo(input('mensagem'))``   
   ``print('mensagem' if (condição Verdadeira) else 'mensagem')``  

**EXEMPLOS**

* Condicional Simples:

``nome= str(input('Qual o seu nome?'))``  
``if nome== 'Fulano':``  
  ``print('Que nome lindo você tem!)``  
``print('Bom dia, {}!'.format(nome))``  

* Condicional Composta:

``nome= str(input('Qual o seu nome?'))``  
``if nome== 'Fulano':``  
  ``print('Que nome lindo você tem!)``   
``else:``  
``print('Que nome mais normal você tem!')``  
``print('Bom dia, {}!'.format(nome))`` 

=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-=-


``n1=float(input('Primeira nota: '))``  
``n2=float(input('Segunda nota: '))``
``m= (n1 +n2)/ 2``  
``A sua média foi {:.1}'.format(m)``
``if (m>=6.0):``  
``print('Sua média foi boa! Parabéns!')``  
``else:``  
``print('Sua média foi ruim! Estude mais!)``


### DESAFIOS:

**(28) Escreva um programa que faça o computador "pensar" em um número inteiro entre 0 e 5 e peça para o usuário descobrir qual foi o número escolhido pelo computador. O programa deverá escrever na tela se o usuário vendeu ou perdeu.**

**(29) Escreva um programa que leia a velocidade de um carro. Se ele ultrapassar 80km/h, mostre uma mensagem dizendo que ele foi multado. A multa vai custar R$7,00 por cada Km acima do limite.** 

**(30) Crie um programa que leia um número inteiro e mostre na tela se ele é PAR ou Ímpar.**

**(31) Desenvolva um programa que pergunte a distância de uma viagem em Km. Calcule o preço da passagem, cobrando R$0,50 para viagens de até 200Km e R$0,45 para viagens mais longas.**

**(32) Faça um programa que leia um ano qualquer e calcule se ele é um ano bissexto.**

**(33) Faça um programa que leia três números e mostre qual é o menor e qual é o maior.**

**(34) Escreva um programa que pergunte o salário de um funcionário e calcule o valor do seu aumento. Para salários superiores a R$1.250,00, calcule um aumento de 10%. Para os inferiores ou iguais o aumento é de 15%.**

**(35) Desenvolva um programa que leia o comprimento de três retas e diga ao usuário se elas podem ou não formar um triângulo.**



