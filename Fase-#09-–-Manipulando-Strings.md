### MANIPULANDO CADEIAS DE TEXTO - STRINGS  

* O Python diferencia maiúsculas de minúsculas.  



**FATIAMENTO**  

É o fracionamento de uma string através do referenciamento numérico dos espaços ocupados na memória.

**Fatiamento de um único caractere:**  

``variável= 'String'``      #A variável é declarada como uma string.  
                            #A string do exemplo ocupa 5 espaços na memória (0-5)   

A string está posicionada dessa forma:  

**S t r  i  n  g**  
**0 1 2 3 4 5**  

``print(variável[lista])`` #Lista refere o número da memória correspondente a letra da string
``#l``                      #Ex: lista=0  

Ex:
``frase='Curso Python'``        # 11 espaços na memória  
``print(frase[7])``             #Espaços vazios entre as strings também são numerados
``#y``  

* **Fatiamento de um intervalo da cadeia:**  

``frase='Curso Python'``  
``print(frase[9:11])``  
``#ho``  

* **Fatiamento de um intervalo com salto:**  

``frase='Curso Python'``  
``print(frase[0:9:2])``         #Número dos espaços de 0 a 9 com intervalo de 2.  
``#CroPt``  

``frase='Curso Python'``  
``print(frase[:5])``            #Quando não especificado o início do intervalo, será exibido desde o início da string (0)  
``#Curso``  

``frase='Curso Python'``  
``print(frase[3:])``            #Quando não especificado o final do intervalo,  
``#so Python``                  #será exibido apartir do número de início até o final da string  

``frase='Curso Python'``  
``print(frase[3::2])``          #Exibirá a partir do número do início do intervalo até o final com salto de 2.  
``#s yhn``  




### ANÁLISE DA STRING

* **Verificando Comprimento da String:**  

``frase='Curso Python'``  
``print(len(frase))``  
``#12``  

* **Contagem de um Caractere em uma String:**  

``frase='Curso Python'``  
``print(frase.count('o'))``  
``#2``  

* **Contagem com Fatiamento:**

``frase='Curso Python'``  
``print(frase.count('u',0,11))``  
``#1``  

* **Encontrar Início da Posição de um Intervalo:**  

``frase='Curso Python'``  
``print(frase.find('Py'))``  
``#6``  

``frase='Curso Python'``  
``print(frase.find('de'))``       #Caso a string declarada não exista o resultado será -1  
``#-1``  

* **Identificar Determinada String na Variável:**

``frase='Curso Python'``  
``print('Python' in frase)``  
``#True``  




### TRANSFORMAÇÃO

* **Substituição de Strings:**

``frase='Curso Python'``  
``print(frase.replace('Python','em Video'))``  
``#Curso em Video``  

* **Transformando em Maiúsculas:**

``frase='Curso Python'``  
``print(frase.upper())``  
``#CURSO PYTHON``  

``**Transformando em Minúscula:**  

``frase='Curso Python'``  
``print(frase.lower())``  
``#curso python``  

* **Capitalizando:**  

``frase='Curso Python'``  
``print(frase.capitalize())``  
``#Curso python``  

* **Transforma em maiúscula o carácter após o espaço vazio:**

``frase='Curso Python'``  
``print(frase.title())``  
``#Curso Python``  

* **Retira espaços vazios da String:**

``frase='   Curso Python    '``  
``print(len(frase))``  
``frase= frase.strip()``  
``print(len(frase))``  
``#19``  
``#12``  


* **Retira os espaços vazios à direita:**

``frase='   Curso Python    '``  
``print(len(frase))``  
``frase= frase.rstrip()``  
``print(len(frase))``  
``#19``  
``#15``  


* **Retira os espaços vazios à esquerda:**

``frase='   Curso Python   '``  
``print(len(frase))``  
``frase= frase.lstrip()``  
``print(len(frase))``  



### DIVISÃO

* **Divide as palavras da string:**

``frase='Curso Python'``  
``print(frase.split())``  
``#['Curso', 'Python']``  

**A string é dividida dessa forma:**  
  0            1  
Curso    Python  
01234    012345  

Ex:  
``frase='Curso Python'``     
``frase= frase.split()``    
``print(frase[0])``    
``#Curso``    

* **Encontrar letra de um bloco específico:**  

``frase='Curso Python'``  
``frase= frase.split()``  
``print(frase[0][2])``  
``#r``  

* **Une as palavras divididas com um traço:**

``frase='Curso Python'``  
``print('-'.join(frase))``  
``#C-u-r-s-o- -P-y-t-h-o-n``      #ERRO: Era para ser exibido Curso-Python (segundo ex do Guan
``abara)  

* **Comando Print Para Textos Longos:**

Utilizar 3x aspas duplas("):

``print ("""Getting Python ! Next, install the Python interpreter on your computer. This is the program that reads Python programs and carries out their instructions; you need it before you can do any Python programming. Mac OSX distributions from 10.3 (Panther) and up include a version of Python, which may be suitable for beginning despite being as much as two years out of date. Linux distributions also frequently include Python, which is readily upgraded.""")``  




**DESAFIOS**

**(22) Crie um programa que leia o nome completo de uma pessoa e mostre:  
    - O nome com todas as letras maiúsculas  
    - O nome com todas minúsculas  
    - Quantas letras ao todo(sem considerar espaços)  
    - Quantas letras tem o primeiro nome**  

**(23) Faça um programa que leia um número de 0 a 9999 e mostre na tela cada um dos digitos separados.  
     Ex: Digite um número: 1834  
      Unidade: 4  
      Dezena:3  
      Centena:8  
      Milhar:1**  

**(24) Crie um programa que leia o nome de uma cidade e diga se ela começa ou não com o nome "SANTO".**  

**(25) Crie um programa que leia o nome de uma pessoa e diga se ela tem "SILVA" no nome. (True or False)**  

**(26) Faça um programa que leia uma frase pelo teclado e mostre:  
     - Quantas vezes aparece a letra "A"  
     - Em que posição ela aparece a primeira vez  
     - Em que posição ela aparece a última vez**  

**(27) Faça um programa que leia o nome completo de uma pessoa, mostrando em seguida o primeiro e o último nome separadamente.  
     Ex: Nome: Fulana Souza  
         Primeiro:Fulana  
         Último: Souza**  
