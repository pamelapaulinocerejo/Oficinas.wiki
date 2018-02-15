** (59) Crie um programa que leia dois valores e mostre um menu na tela:**
 - [1] somar
 - [2] multiplicar
 - [3] maior
 - [4] novos números
 - [5] sair do programa

**O programa deve realizar a operação solicitada em cada caso.**

``from time import sleep``  
``acerto= False``  
``n1=int(input('Primeiro valor: '))``  
``n2=int(input('Segundo valor: '))``  
``while not acerto:``  
    ``print('''{}``  
    ``[1] Somar``  
    ``[2] Multiplicar``  
    ``[3] Maior``  
    ``[4] Novos números``  
    ``[5] Sair do programa'''.format('=-'*20))``  
    ``opcao = int(input('{} Qual é sua opção? '.format('>'*5)))``  
    ``if opcao==1:``  
        ``s= n1 + n2``  
        ``print('A soma entre {} + {} é {}'.format(n1, n2, s))``  
    ``elif opcao==2:``  
        ``m= n1*n2``  
        ``print('O produto entre {} x {} é {}'.format(n1, n2, m))``  
    ``elif opcao==3:``  
        ``if n1> n2:``  
            ``print('O número {} é maior que {}'.format(n1, n2))``  
        ``elif n2> n1:``  
            ``print('O número {} é maior que {}'.format(n2, n1))``  
        ``else:``  
            ``print('Os números são iguais')``  
    ``elif opcao==4:``  
        ``n1=int(input('Primeiro valor: '))``  
        ``n2=int(input('Segundo valor: '))``  
    ``elif opcao==5:``  
        ``print('Saindo do programa...')``  
        ``print('=-' * 20)``  
        ``sleep(2)``  
        ``print('Fim do programa. Volte sempre!')``  
        ``acerto= True``  
    ``else:``  
        ``print('Opção inválida. Tente novamente !')``  

ou: 



