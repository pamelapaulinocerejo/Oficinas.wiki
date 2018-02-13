**(53) Crie um programa que leia uma frase qualquer e diga se ela é um palíndromo, desconsiderando os espaços.**

``frase=str(input('Digite uma frase: ')).upper()``  
``frase= frase.replace(' ','')``  
``tam= len(frase)``  
``inverso=''``  
``for c in range(tam-1, -1, -1):``  
    ``inverso+= frase[c]``  
``print('O inverso de {} é {}'.format(frase,inverso))``  
``if inverso==frase:``  
    ``print('A frase digitada É um Palíndromo!')``  
``else:``  
    ``print('A frase digitada NÃO é um Palíndromo!')``  

ou:

``frase=str(input('Digite uma frase: ')).strip().upper()``  
``palavras=frase.split()``  
``junto= ''.join(palavras)``  
``inverso=''``  
``for letras in range(len(junto)-1, -1, -1):``  
    ``inverso+=junto[letras]``  
``print('O inverso de {} é {}'.format(junto,inverso))``  
``if inverso==junto:``  
    ``print('A frase digitada é um Palíndromo!')``  
``else:``  
    ``print('A frase digitada NÃO é um Palíndromo!')``  