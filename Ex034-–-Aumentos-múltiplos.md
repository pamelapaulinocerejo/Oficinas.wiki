### Escreva um programa que pergunte o salário de um funcionário e calcule o valor do seu aumento. Para salários superiores a R$1.250,00, calcule um aumento de 10%. Para os inferiores ou iguais, o aumento é de 15%.

``nome=str(input('Digite nome do funcionário: '))``  
``salario=float(input('Digite seu salário: '))``  
``if salario> 1250:``  
    ``salario= salario+ (salario*10/100)``  
``if salario<= 1250:``  
    ``salario=salario+ (salario*15/100)``  
``print('O novo salário de {} é R${}'.format(nome, salario))``  