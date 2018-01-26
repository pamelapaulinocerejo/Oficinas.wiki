### TIPOS PRIMITIVOS

**int**= inteiro  
**str**= string  
**float**= real  
**bool**= booleano/lógico  


### Exemplo Desafio#03 - Aula 04:

**(A) - Declarando o tipo da Variável:**  
  
``print(type(n1))`` - Comando que imprime e verifica o tipo da variável


* Crie um script Python que leia dois números e tente mostrar a soma entre eles.

``n1= int(input('Digite um número:'))`` #R: Ao declarar o seu tipo, a variável não é mais interpretada como string.  
``n2= int (input('Digite mais um número: '))``  
``s = n1 + n2``  
``print ('A soma vale ', s)``  



**(B) - Conversão de tipo da variável:**
Caso um número seja declarado com um tipo diferente do seu, ele será impresso de acordo com o qual foi identificado.  

Ex:
``n= float(input('Digite um número:'))``  
``print(n)``  
``Digite um número: 7``  
``7.0``  

### Alguns comandos analisam o tipo da variável:

Ex:
``n = input('Digite algo: ')``  
``print('O tipo primitivo desse valor é ', type(a))``  
``print('Só tem espaços? ', a.isspace())``  
``print('É um número? ', a.isnumeric())``  
``print('É alfabético? ', a.isalpha())``  
``print('É alfanumérico? ', a.isalnum())``  
``print('Está em maiúscula? ', a.isupper())``  
``print('Está em minúscula? ', a.islower())``  
``print('"{}" é imprimível?'.format(n), n.isprintable())``  

### DESAFIO

**(4) Faça um programa que leia na tela algo pelo teclado e mostra na tela o seu tipo primitivo e
todas as informações possiveis sobre ele.**