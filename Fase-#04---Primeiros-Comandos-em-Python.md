### PRIMEIROS COMANDOS EM PYTHON
 
### EXPRESSÕES

* Mensagens (strings) possuem delimitadores especiais, as aspas simples (') ou duplas (").
* As aspas acompanham as mensagens e os parênteses acompanham as aspas.
* Todos os comandos são funções e todas as funções devem ser utilizadas com parênteses.
* Números são utilizados para efetuarem cálculos. Para representá-los como mensagens adicionam-se aspas.

Ex:   
``print('Olá, Mundo!')``   
``print(7 +4) = 11``    
``print('7' + '4') = '74'``    
``'7' +'4' = '74'``    
``print ('Olá' + 5) -- erro - Não é possível exibir string e número (int, float) utilizando o mais(+) concatenação.``  
``print ('Olá', 5) = Olá 5``  


### VARIÁVEIS 

* São objetos que ocupam posições localizadas na memória.
* No Python as variáveis(objetos) são criadas com letras minúsculas.
* O símbolo de igual (=) permite à variável receber um dado.

Ex: 
``nome= 'Fulano'``  
``idade= 24``  
``peso= 53.0``  
``print(nome, idade, peso)``  

### INTERAÇÃO  
O comando de entrada input(leia) possibilita a interação com o usuário.  

Ex: 
``nome=input('Qual é o seu nome?')``  
``idade=input('Qual a sua idade?')``  
``peso=input('Quanto você pesa?')``  
 
### DESAFIOS  

**(1)** Crie um script Python que leia o nome de uma pessoa e mostre uma mensagem de boas-vindas de acordo com o valor digitado.  
Ex: Qual é o seu nome?  
Olá, Fulano ! Prazer em te conhecer !
 
**(2)** Crie um script Python que leia o dia, o mês e o ano de uma pessoa e mostre uma mensagem com a data formatada.  
Ex: Dia =  
    Mes=  
    Ano=  
Você nasceu no dia xx de xxx de xxxx. Correto?  

**(3)** Crie um script Python que leia dois números e tente mostrar a soma entre eles.  
Ex: Primeiro número  
    Segundo número  
    A soma é X  

