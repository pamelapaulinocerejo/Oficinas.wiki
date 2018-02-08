(44) Elabore um programa que calcule o preço a ser pago por um produto considerando o seu preço normal e condição de pagamento:

* À vista dinheiro/cheque: 10% de desconto
* À vista no cartão: 5% de desconto
* Em até 2x no cartão: preço normal
* 3x ou mais no cartão: 20% de juros

``print('{:=^40}'.format('LOJAS TEMTUDO'))``  
``preco = float(input('Preço das compras: R$ '))``  
``print('''FORMAS DE PAGAMENTO:``  
``[1] À vista Dinheiro/ Cheque``  
``[2] À vista Cartão``  
``[3] 2x no Cartão``  
``[4] 3x ou mais no Cartão''')``  
``opcao = int(input("Qual é a opção? "))``  
``if opcao==1:``  
    ``total= preco - preco*10/100``  
``elif opcao==2:``  
    ``total= preco - preco*5/100``  
``elif opcao==3:``  
    ``total= preco``  
    ``parcelas2= preco/2``  
    ``print('Sua compra será parcelada em 2x de R${} SEM JUROS'.format(parcelas2))``  
``elif opcao==4:``  
    ``total= preco + (preco*20)/100``  
    ``parcelas3=int(input('Em quantas vezes? '))``  
    ``totalp = total/parcelas3 #total parcelado``  
    ``print('Sua compra será parcelada em {}x de R${:.2f} COM JUROS'.format(parcelas3,totalp))``  
``else:``  
    ``total=preco``  
    ``print('Opção inválida. Tente novamente!')``  

``print('Sua compra de R${:.2f} vai custar R${:.2f} no final.'.format(preco, total))``  