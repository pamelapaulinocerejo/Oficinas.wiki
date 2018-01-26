### Faça um programa que leia um ângulo qualquer e mostre na tela o valor do seno, cosseno e tangente desse ângulo.  

``import math``  
``a=float(input('Digite o ângulo que você deseja: '))``
``seno=math.sin(math.radians(a))``  
``print('O ângulo de {} tem o SENO de {:.2}'.format(a,seno))``  
``cos=math.cos(math.radians(a))``  
``print('O ângulo de {} tem o COSSENO de {:.2}'.format(a,cos))``  
``tan=math.tan(math.radians(a))``  
``print('O ângulo de {} tem o TANGENTE de {:.2}'.format(a,tan))``  

``from math import radians, sin, cos, tan``  
``a=float(input('Digite o ângulo que você deseja: '))``  
``seno=sin(radians(a))``  
``print('O ângulo de {} tem o SENO de {:.2}'.format(a,seno))``  
``cos=cos(radians(a))``  
``print('O ângulo de {} tem o COSSENO de {:.2}'.format(a,cos))``  
``tan=tan(radians(a))``  
``print('O ângulo de {} tem o TANGENTE de {:.2}'.format(a,tan))``  