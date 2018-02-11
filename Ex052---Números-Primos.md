**(52) Faça um programa que leia um número inteiro e diga se ele é ou não um número primo.**

``contd=0``  # Contador Divisíveis  
``num=int(input('Digite um número: '))``  
``for c in range(1,num+1):``  
    ``if num % c == 0:``  
        ``print('\033[33m', end=' ')``  
        ``contd = contd + 1``  
    ``else:``  
        ``print('\033[31m', end=' ')``  
    ``print('{}'.format(c), end=' ')``  

``print('\n\033[mO número {} foi divisível {} vezes'.format(num, contd))``  
``if contd>2:``  
    ``print('E por isso ele NÃO é primo!')``  
``else:``  
    ``print('E por isso ele é PRIMO!')``  