**(57) Faça um programa que leia o sexo de uma pessoa mas só aceite M ou F. Caso esteja errado peça digitação novamente até ter um valor correto.**

``sexo = str(input('Digite seu sexo [F/M]: ')).strip().upper()``  
``while sexo not in 'MF':``  
    ``sexo = str(input('Dados inválidos. Por favor, informe seu sexo: ')).strip().upper()``  
``print('Sexo {} registrado com sucesso!'.format(sexo))``  