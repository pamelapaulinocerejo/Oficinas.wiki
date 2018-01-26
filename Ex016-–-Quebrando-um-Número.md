### Crie um programa que leia um número real qualquer pelo teclado e mostre na tela a sua porção inteira.

* Comando (''') torna tudo comentário

``'''from math import trunc``  
``n=float(input('Digite um valor: '))``  
``print('O valor digitado foi {} e sua porção inteira é {}'.format(n, trunc(n)))'''``  

``n= float(input('Digite um valor: '))``  
``print('O valor digitado foi {} e sua porção inteira é {}'. format(n, int(n)))``  