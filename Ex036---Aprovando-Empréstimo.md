**Escreva um programa para aprovar o empréstimo bancário para a compra de uma casa.
O programa vai perguntar o valor da casa, o salário do comprador e em quantos anos ele vai pagar.
Calcule o valor da prestação mensal sabendo que ela não pode exceder 30% do salário ou então o empréstimo será negado.**

``vcasa= float(input("Valor da casa: R$ "))``  
``salario= float(input("Salário do comprador: R$ "))``  
``financiamento= int(input("Quantos anos de financiamento: "))``  
``parcelas = vcasa/(financiamento*12)``  
``print("Para pagar uma casa de R$ {} em {} anos a prestação será de R$ {:.2f}".format(vcasa, financiamento, parcelas))``  
``psalario= salario*30/100``  
``if (parcelas<=psalario):``  
    ``print("Empréstimo pode ser CONCEDIDO!")``  
``else:``  
    ``print("Empréstimo NÃO pode ser concedido!")``  