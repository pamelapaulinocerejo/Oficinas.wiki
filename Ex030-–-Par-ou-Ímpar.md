### Crie um programa que leia um número inteiro e mostre na tela se ele é PAR ou IMPAR.

``num= int(input('Digite um número: '))``  
``tipo = num % 2``  
``if (tipo == 0):``  
    ``tipo='PAR'``  
``else:``  
    ``tipo='IMPAR'``  
``print('O número {} é {}'.format(num, tipo))``  