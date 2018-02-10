**(51) Desenvolva um programa que leia o primeiro termo e a razão de uma PA. No final, mostre os dez primeiros termos dessa progressão.**

``print('='*40)``  
``print('10 TERMOS DE UMA P.A')``  
``print('='*40)``  

``t1=int(input('Primeiro Termo: '))``  
``razao=int(input('Razão: '))``  
``fim=10``  
``for c in range(t1,fim*razao,razao):``  
    ``print(c,'→', end=' ')``  
``print('Acabou!')``  

ou:

``print('='*40)``  
``print('10 TERMOS DE UMA P.A')``  
``print('='*40)`` 

``t1=int(input('Primeiro Termo: '))``  
``razao=int(input('Razão: '))``  
``fim=t1 + (10-1)* razao``  
``for c in range(t1,fim,razao):``  
    ``print('{}'.format(c), end='→')``  
``print('Acabou!')``  