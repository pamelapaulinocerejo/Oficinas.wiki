**(60) Faça um programa que leia um número qualquer e mostre seu fatorial.**

``from math import factorial``  
``num=int(input('Digite um número para calcular seu fatorial: '))``  
``f=factorial(num)``  
``print('O fatorial de {} é {}'.format(num, f))``  

ou:

``num=int(input('Digite um número para calcular seu fatorial: '))``  
``c=num``  
``f=1``  
``print('O fatorial de {}! ='.format(num), end=' ')``  
``while c >0:``  
    ``print('{}'.format(c), end=' ')``  
    ``print('x' if c>1 else '=', end=' ')``  
    ``f*=c``  
    ``c-=1``  
``print(f)``  

ou:

``num=int(input('Digite um número para calcular seu fatorial: '))``  
``c=num``  
``f=1``  
``for c in range(num,0,-1):``  
    ``print('{}'.format(c), end=' ')``  
    ``print('x' if c>1 else '=', end=' ')``  
    ``f*=c``  
``print('{}'.format(c))``  