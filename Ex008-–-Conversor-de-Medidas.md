### Escreva um programa que leia um valor em metros e o exiba convertido em centímetros e milímetros.  

``m=float(input('Metros(m): '))``  
``print ('{}m convertidos em centímetros equivalem a {} e {} em milímetros'.format(m,(m*100),(m*1000)))``  


**Correção Guanabara:**

``medida = float(input('Uma distância em metros: '))``  
``cm = medida * 100``  
``mm = medida * 1000``  
``print('A medida de {}m corresponde a {}cm e {}mm'.format(medida,cm,mm))``  