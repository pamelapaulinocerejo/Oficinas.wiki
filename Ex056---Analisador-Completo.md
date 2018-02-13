### (56) Desenvolva um programa que leia o nome, idade e sexo de quatro pessoas. No final do programa, mostre:

  - Média de idade do grupo
  - Nome do homem mais velho
  - Quantas mulheres tem menos de 20

``m20=0``  
``velho=0``  
``totalid=0``  
``nomevelho=''``  
``for c in range(1,5):``  
    ``print('---- {}ª PESSOA ----'.format(c))``  
    ``nome = str(input('Nome: ')).strip()``  
    ``idade = int(input('Idade: '))``  
    ``sexo = str(input('Sexo [F/M]: ')).strip()``  

    ``totalid+= idade``  
    ``media= totalid/4``  

    ``if c == 1 and sexo in 'Mm':``  
        ``velho = idade``  
        ``nomevelho = nome``  
    ``if sexo in "Mm" and idade > velho:``  
        ``velho = idade``  
        ``nomevelho = nome``  

    ``if sexo in "Ff" and idade<20:``  
        ``m20=m20 +1``  

``print('A média de idade do grupo é de {} anos'.format(media))``  
``print('O homem mais velho tem {} anos e se chama {}'.format(velho, nomevelho))``  
``print('Ao todo são {} mulheres com menos de 20 anos'.format(m20))``  