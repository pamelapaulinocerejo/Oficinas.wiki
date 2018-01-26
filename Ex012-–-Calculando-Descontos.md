### Faça um algoritmo que leia o preço de um produto e mostre seu novo preço, com 5% de desconto.  

``p=float(input('Qual é o preço do produto? R$'))``  
``np= p - (p*5/100)``  
``print('O produto que custava R${}, na promoção de 5% vai custar R${}'.format(p,np))``  