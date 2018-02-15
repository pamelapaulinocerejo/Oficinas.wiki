**(58) Melhore o jogo do DESAFIO 028 onde o computador deve "pensar" em um número entre 0 e 10 até o usuário adivinhar corretamente o resultado, mostrando no final quantos palpites foram necessários para vencer.**

``from random import randint``  
``from time import sleep``  
``maquina= randint(0, 10)``  
``import time``  

``print('Vou pensar em um número entre 0 e 10. Tente adivinhar...')``  
``jogador= int(input('Em que número eu pensei? '))``  
``print('PROCESSANDO...')``  
``sleep(2)``  
``erros=1``  
``while jogador != maquina:``  
    ``erros+=1``  
    ``print('Você perdeu! Tente adivinhar novamente...')``  
    ``jogador = int(input('Em que número eu pensei? '))``  
    ``print('PROCESSANDO...')``  
    ``sleep(2)``  
``if erros>1:``  
    ``print('Parabéns! Após {} jogadas você me venceu.'.format(erros))``  
``else:``  
    ``print('Parabéns! Você me venceu de primeira!')``  

ou: 

``from random import randint``  
``maquina= randint(0, 10)``  

``print('''Sou seu computador...``  
``Acabei de pensar em um número entre 0 e 10.``  
``Será que você consegue adivinhar qual foi? ''')``  
``jogador= int(input('Qual é seu palpite? '))``  
``erros=1``  
``while jogador != maquina:``  
    ``erros+=1``  
    ``if maquina>jogador:``  
        ``print('Mais... Tente adivinhar novamente...')``  
        ``jogador = int(input('Em que número eu pensei? '))``  
    ``else:``  
        ``print('Menos... Tente adivinhar novamente...')``  
        ``jogador = int(input('Em que número eu pensei? '))``  
``if erros>1:``  
    ``print('Parabéns! Após {} jogadas você me venceu.'.format(erros))``  
``else:``  
    ``print('Parabéns! Você me venceu de primeira!')``  

ou:


``from random import randint``  
``maquina=randint(0, 10)``  
``print('''Sou seu computador...``  
``Acabei de pensar em um número entre 0 e 10.``  
``Será que você consegue adivinhar qual foi? ''')``  
``acertou= False``  
``erros=0``  
``while not acertou:``  
    ``jogador = int(input('Qual é seu palpite? '))``  
    ``erros+=1``  
    ``if jogador== maquina:``  
        ``acertou=True``  
    ``else:``  
        ``if jogador< maquina:``  
            ``print('Mais... Tente mais uma vez.')``  
        ``elif jogador >maquina:``  
            ``print('Menos...Tente mais uma vez.')``  
``print('Acertou após {} tentativas. Parabéns!'.format(erros))``  