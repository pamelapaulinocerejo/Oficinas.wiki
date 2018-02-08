(42) Refaça o desafio 35 dos triângulos, acrescentando o recurso de mostrar que tipo de triângulo será formado:
* Equilátero - Todos os lados iguais
* Isósceles - Dois lados iguais
* Escaleno - Todos os lados diferentes

``s1 = float(input("Primeiro Segmento: "))``  
``s2 = float(input("Segundo Segmento: "))``  
``s3 = float(input("Terceiro Segmento: "))``  

``if s1<s2 +s3 and s2<s1+s3 and s3<s1+s2:``  
    ``if s1 != s2 and s2 != s3 and s3 != s1:``  
        ``tipo = 'ESCALENO'``  
    ``elif s1 == s2 and s1 != s3 or s2 == s3 and s2 != s1 or s3 == s1 and s3 != s2:``  
        ``tipo = 'ISÓSCELES'``  
    ``elif s1 == s2 == s3:``  
        ``tipo = "EQUILÁTERO"``  
    ``print('Os segmentos acima PODEM FORMAR um triângulo {}'.format(tipo))``  
``else:``  
    ``print('Os segmentos acima NÃO podem formar um triângulo !')``  

