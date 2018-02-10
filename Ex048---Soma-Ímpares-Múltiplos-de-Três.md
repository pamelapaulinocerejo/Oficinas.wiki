**(48) Faça um programa que calcule a soma entre todos os números ímpares que são múltiplos de três e que se encontram no intervalo de 1 até 500.**

``impar=0``  
``mult=0``  
``for c in range(1, 501):``  
    ``if c % 2 ==1 and c % 3 == 0:``  
        ``impar+=1``  
        ``mult=mult+c``  
``print('A soma entre todos os {} números ímpares e múltiplos de três é igual a {}'.format(impar, mult))``  

ou:

``impar=0``  
``mult=0``  
``for c in range(1,501,2):``  
    ``if c % 3 == 0:``  
        ``impar += 1``  
        ``mult=mult+c``  
``print('A soma entre todos os {} números ímpares e múltiplos de três é igual a {}'.format(impar, mult))``  