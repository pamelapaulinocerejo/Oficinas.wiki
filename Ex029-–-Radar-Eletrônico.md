### Escreva um programa que leia a velocidade de um carro. Se ele ultrapassar 80km/h, mostre uma mensagem dizendo que ele foi multado. A multa vai custar R$7,00 por cada Km acima do limite.

``vel=int(input('Qual é a velocidade atual do carro?'))``  
``limite = 80``  
``multa= (vel-limite) * 7.00``  
``if (vel<=limite):``  
     ``print('Tenha um bom dia! Dirija com segurança!')``   
``else:``  
    ``print('MULTADO! Você excedeu o limite permitido que é de 80Km/h')``  
    ``print('Você deve pagar uma multa de R${}!\n Tenha um bom dia! Dirija com segurança!'.format(mul))``   