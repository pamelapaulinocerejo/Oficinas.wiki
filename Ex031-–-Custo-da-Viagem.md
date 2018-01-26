### Desenvolva um programa que pergunte a distância de uma viagem em Km. Calcule o preço da passagem, cobrando R$0,50 por Km para viagens de até  200Km e R$0,45 para viagens mais longas.

``distancia=float(input('Qual é a distância da sua viagem? '))``  
``if (distancia<=200):``  
    ``passagem = distancia *0.5``  
``else:``  
    ``passagem= distancia *0.45``  
``print('Você está prestes a começar uma viagem de {}Km'.format(distancia))``  
``print('O preço da sua passagem será de R${}'.format(passagem))``  