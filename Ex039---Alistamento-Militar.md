(39) Faça um programa que leia o ano de nascimento de um jovem e informe de acordo com sua idade. Seu programa tambem deverá mostrar o tempo que faltou ou que passou do prazo.
* Se ele ainda vai se alistar ao serviço militar
* Se é a hora de se alistar
* Se já passou do tempo do alistamento

``from datetime import date``  
``atual = date.today().year``  
``nasc = int(input("Ano de nascimento: "))``  
``idade= atual - nasc``  
``print("Quem nasceu em {} tem {} anos em {}.".format(nasc,idade, atual))``  
``if idade==18:``  
    ``print('Você tem que se alistar IMEDIATAMENTE'.format(nasc, idade, atual))``  

``elif idade < 18:``  
    ``idadealistamento = 18 - idade``  
    ``anoalistamento = atual + idadealistamento``  
    ``print('''Ainda faltam {} anos para o alistamento.``  
    ``Seu alistamento será em {}'''.format(idadealistamento, anoalistamento))``  

``else:``  
    ``idadealistamento = idade - 18``  
    ``anoalistamento = atual - idadealistamento``  
    ``print('''Você já deveria ter se alistado há {} anos.``  
    ``Seu alistamento foi em {}'''.format(idadealistamento, anoalistamento))``  
