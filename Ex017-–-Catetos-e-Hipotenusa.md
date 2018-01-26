### Faça um programa que leia o comprimento do cateto oposto e do cateto adjacente de um triângulo retângulo, calcule e mostre o comprimento da hipotenusa.  

``co= float(input('Comprimento do cateto oposto: '))``  
``ca= float(input('Comprimento do cateto adjacente: '))``  
``h= (ca**2 + co**2)**0.5``                                 # ou (1/2)  
``print('A hipotenusa vai medir {:.2f}'.format(h))``  


``import math``  
``co= float(input('Comprimento do cateto oposto: '))``  
``ca= float(input('Comprimento do cateto adjacente: '))``  
``h= math.hypot(co,ca)``                                  # ou (1/2)  
``print('A hipotenusa vai medir {:.2f}'.format(h))``  

``from math import hypot``  
``co= float(input('Comprimento do cateto oposto: '))``  
``ca= float(input('Comprimento do cateto adjacente: '))``  
``h= hypot(co,ca)``                                # ou (1/2)  
``print('A hipotenusa vai medir {:.2f}'.format(h))``  