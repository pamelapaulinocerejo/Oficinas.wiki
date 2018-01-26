# Oficinas

[Atividades Desplugadas](https://github.com/pamelapaulinocerejo/Oficinas/wiki/Atividade-Desplugada)

[Python](https://github.com/pamelapaulinocerejo/Oficinas/wiki/Python)

    n1=int(input('Digite o primeiro número:'))
    n2=int(input('Digite o segundo número:'))
    n3=int(input('Digite o terceiro número:'))
    
    maior=0
    menor=0
    if n1>n2 and n3:
        maior=n1
    if n2>n1 and n3:
        maior=n2
    if n3>n1 and n2:
        maior=n3
    
    print('O maior número digitado foi {}'.format(maior))
    