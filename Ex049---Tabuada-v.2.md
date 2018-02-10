**(49) Refaça o DESAFIO 09, mostrando a tabuada de um número que o usuário escolher utilizando o laço **For**.**

``num=int(input('Digite um valor para ver sua tabuada: '))``  
``for c in range(1,11):``  
    ``tab= num* c``  
    ``print('{} x {} = {}'.format(num, c, tab))``  

ou: 

``num=int(input('Digite um valor para ver sua tabuada: '))``  
``for c in range(1, 11):``  
   ``print('{} x {} = {}'.format(num, c, num*c))``  