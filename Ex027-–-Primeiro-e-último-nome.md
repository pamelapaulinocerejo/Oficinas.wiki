### Faça um programa que leia o nome completo de uma pessoa, mostrando em seguida o primeiro e o último nome separadamente.
     Ex: Nome: Fulana Souza
        Primeiro:Fulana
        Último: Souza

``nome=str(input('Digite seu nome completo: ')).strip()``  
``e1 = nome.find(' ')``  
``e2 = nome.rfind(' ')``  
``print('Primeiro: {}'.format(nome[:e1]))``  
``print('Último: {}'.format(nome[e2:]))``  

``nome = str(input('Digite seu nome completo: ')).strip()``  
``n = nome.split()``  
``print('Primeiro: {}'.format(n[0]))``  
``print('Último: {}'.format(n[len(n)-1]))``  