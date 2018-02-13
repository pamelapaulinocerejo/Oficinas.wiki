**(54) Crie um programa que leia o ano de nascimento de sete pessoas. No final, mostre quantas pessoas ainda não atingiram a maioridade e quantas já são maiores.**

``from datetime import date``  
``maior=0``  
``menor=0``  
``atual= date.today().year``  
``for c in range(1,8):``  
    ``nasc = int(input('Ano de nascimento da {}ª pessoa: '.format(c))``  
    ``idade = atual-nasc``  
    ``if idade>=21:``  
        ``maior= maior + 1``  
    ``else:``  
        ``menor= menor + 1``  
``print('Nessa lista há {} maiores e {} menores de idade'.format(maior, menor))``  