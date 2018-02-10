**(50) Desenvolva um programa que leia seis números inteiros e mostre a soma apenas daqueles que forem pares. Se o valor digitado for ímpar, desconsidere-o.**

``soma=0``  
``cont=1``  
``for c in range(0,6):``  
    ``num = int(input('Digite o {}º número: '.format(cont)))``  
    ``cont+=1``  
    ``if num % 2 == 0:``  
        ``soma+= num``  
``print('A soma entre os números pares digitados é {}'.format(soma))``  