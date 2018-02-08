(43) Desenvolva uma lógica que leia o peso e a altura de uma pessoa, calcule seu IMC e mostre seu status de acordo com a tabela abaixo:

* Abaixo de 18.5: Abaixo do peso
* Entre 18.5 e 25: Peso Ideal
* 25 até 30: Sobrepeso
* 30 até 40: Obesidade
* Acima de 40: Obesidade Mórbida

``peso = float(input('Qual é seu peso? (Kg): '))``  
``altura = float(input('Qual é sua altura (m): '))``  
``imc= peso/(altura*altura)``  
``print('Seu IMC é {:.1f}'.format(imc))``  
``if imc< 18.5:``  
    ``print("Você está ABAIXO DO PESO")``  
``elif imc<=25:``  
    ``print('Parabéns! Você está no seu PESO IDEAL')``  
``elif imc<=30:``  
    ``print('Você está com SOBREPESO')``  
``elif imc <= 40:``  
    ``print ('Você está com OBESIDADE')``  
``else:``  
    ``print('Você está com OBESIDADE MÓRBIDA')``  
