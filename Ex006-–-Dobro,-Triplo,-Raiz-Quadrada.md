### Crie um algoritmo que leia um número e mostre o seu dobro, triplo e raiz quadrada.

**Modo com três variáveis:**  

``n= float(input('Digite um número: '))``  
``d=(n*2)``  
``t=(n *3)``  
``rq=(pow(n,n))``  
``print('O dobro deste número é {}, seu triplo é {} e sua raiz quadrada é {}'.format(d,t,rq))``  

**Modo com uma variável:**

``n= float(input('Digite um número: '))``  
``print('O dobro deste número é {}, seu triplo é {} e sua raiz quadrada é {}'.format((n*2),(n *3),(pow(n,n))))``  

**Correções Guanabara dos dois modos de aplicação:**

``n= int(input('Digite um número: '))``  
``d=n*2``  
``t=n *3``  
``r=n **(1/2)``  
``print('O dobro de {} vale {}'.format(n,d))``  
``print('O triplo de {} vale {}. \nA raiz quadrada de {} é igual a {:.2f}.'.format(n,t,n,r))``  

``n= int(input('Digite um número: '))``  
``print('O dobro de {} vale {}'.format(n,(n*2)))``  
``print('O triplo de {} vale {}. \nA raiz quadrada de {} é igual a {:.2f}.'.format(n,(n *3),n,(n **(1/2))))``  
