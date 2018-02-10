**(45) Crie um programa que faça o computador jogar jokenpô com você.**

``from random import randint``  
``from time import sleep``  
``itens = ('Pedra', 'Papel', 'Tesoura')``  
``pc = randint(0, 2)``  
``print('''Suas opções:``  
``[0] Pedra``  
``[1] Papel``  
``[2] Tesoura''')``  
``jogador= int(input('Qual é a sua jogada? '))``  

``if jogador==0:``  
    ``if pc==0:``  
        ``resultado='EMPATE'``  
    ``elif pc==1:``  
        ``resultado='VOCÊ PERDEU'``  
    ``elif pc==2:``  
        ``resultado='VOCÊ GANHOU'``  
    ``else:``  
        ``print('JOGADA INVÁLIDA')``  

``elif jogador==1:``  
    ``if pc==0:``  
        ``resultado='VOCÊ GANHOU'``  
    ``elif pc==1:``  
        ``resultado= 'EMPATE'``  
    ``elif pc==2:``  
        ``resultado= 'VOCÊ PERDEU'``  
    ``else:``  
        ``print('JOGADA INVÁLIDA')``  

``elif jogador==2:``  
    ``if pc==0:``  
        ``resultado='VOCÊ PERDEU'``  
    ``elif pc==1:``  
        ``resultado='VOCÊ GANHOU'``  
    ``elif pc==2:``  
        ``resultado='EMPATE'``  
    ``else:``  
        ``print('JOGADA INVÁLIDA')``  
``print('JO')``  
``sleep(1)``  
``print('KEN')``  
``sleep(1)``  
``print('PO!!!')``  
``sleep(1)``  
``print('-='*20)``  