CAPÍTULO 2
SISTEMAS DE NUMERAÇÃO 
E CÓDIGOS
• Código BCD; 
• Comparação entre BCD e Binário;
• Circuitos Digitais para BCD; 
• Código Gray; 
• Código ASCII; 
• Detecção de erros pelo método de 
Paridade O que é um Código?
• Quando números, letras ou palavras são representados 
por um grupo especial de símbolos, dizemos que eles 
estão codificados.
• O grupo de símbolos utilizado é denominado código. Ex. 
código morse.
• Um número pode ser representado pelo número binário 
equivalente, resultado da conversão direta. 
• Se o número for representado pelo seu binário 
equivalente, dizemos que é uma codificação em binário 
puro.
• Há codificações que não são em binário puro para 
simplificar as conversões ou outra vantagem. Por 
exemplo: o BCD, o código Gray. Decimal Codificado em Binário
• Se cada dígito de um número decimal for representado 
pelo seu equivalente em binário puro, o resultado será 
um código denominado decimal codificado em binário
(também conhecido por BCD – Binary-Coded-Decimal)
• Como um dígito decimal pode ter no máximo o valor 9, 
são necessários 4 bits para codificar cada dígito decimal
• Portanto as codificações para cada dígito são:
Decimal BCD Decimal BCD
0 0000 5 0101
1 0001 6 0110
2 0010 7 0111
3 0011 8 1000
4 0100 9 1001 Código BCD
• Exemplos
8 7 4
↓ ↓ ↓
1000 0111 0100
9 4 3
↓ ↓ ↓
1001 0100 0011 Código BCD
• Cada conjunto de 4 bits representa um dígito decimal
• Portanto o código BCD não usa as sequências: 1010, 
1011, 1100, 1101, 1110 e 1111.
• São usados apenas 10 dos possíveis 16 grupos de 4 bits.
• Se qualquer um desses números de 4 bits não utilizados 
(ou “proibidos”) aparecer em um circuito que usa o código
BCD, deverá ocorrer uma indicação de erro. Exemplos Binário para BCD
1. Converta 0110100000111001 (BCD) para seu 
equivalente decimal
2. Converta 011111000001 (BCD) para seu equivalente 
decimal
0110 1000 0011 1001
6 8 3 9
0111 1100 0001
7 1
Erro no código BCD: grupo de 4 bits 
proibido Um contador BCD
• Como veremos mais a frente, uma simples porta lógica 
pode transformar um contador comum em contador BCD Comparação entre BCD e binário
• O BCD não é outro sistema de numeração como o 
binário, decimal, octal e hexadecimal. É um sistema 
binário, porém cada dígito é codificado separadamente.
• BCD não é o mesmo que o binário puro.
• Por exemplo, veja a comparação do número 137 em 
binário puro e BCD:
137 = 10001001
 (binário)
137 = 0001		0011		0111 (BCD)
• BCD requer mais bits que o binário puro para representar 
os números decimais maiores que um dígito
• Isto acontece porque o BCD não usa todos os 16 grupos 
possíveis de 4 bits Questões sobre BCD
1. Represente o valor decimal 178 em BCD e binário puro
2. Quantos bits são necessários para representar, em 
BCD, um número decimal de 8 dígitos? E se o mesmo 
número fosse representado em binário puro, quantos 
bits seriam necessários?
3. Qual é a vantagem da codificação BCD de um número 
decimal sobre a codificação em binário puro? E qual é 
a desvantagem? Relações entre as Representações 
Numéricas
Decimal Binário Octal Hexadecimal BCD
0 0000 0 0 0000
1 0001 1 1 0001
2 0010 2 2 0010
3 0011 3 3 0011
4 0100 4 4 0100
5 0101 5 5 0101
6 0110 6 6 0110
7 0111 7 7 0111
8 1000 10 8 1000
9 1001 11 9 1001
10 1010 12 A 0001 0000
11 1011 13 B 0001 0001
12 1100 14 C 0001 0010
13 1101 15 D 0001 0011
14 1110 16 E 0001 0100
15 1111 17 F 0001 0101 Códigos Alfanuméricos
• Um computador precisa ser capaz de manipular 
informações não numérica
• Código ASCII (American Standard Code for Information
Interchange
)
• Possui 7 bits (portanto tem 
2
 = 128 representações codificadas)
• Também representa códigos de controle como o <RETURN> ou 
CR (Carriage Return) (‘\n’ em C) e o <LINEFEED> ou LF (‘\r’
em C)
• Códigos ASCII representam texto puro (o chamado plain text) em 
computadores e equipamentos de comunicação
• Outros exemplos: ISO 8859 e Unicode (UTF-8, UTF-16), 
EBCDIC (Mainframes IBM) Código ASCII Código ASCII Exemplo
• A seguinte sequência de bits é uma mensagem 
codificada em ASCII. Que mensagem é essa?
1001000 1000101 1001100 1010000
• Solução:
Converta cada código de 7 bits em seu equivalente Hexa:
48 45 4C 50
Localize na tabela:
H E L P Exemplo
• Um operador está digitando um programa em Basic em um 
determinado computador. Ele converte cada tecla no código ASCII 
equivalente e armazena o código como um byte na memória. Determine 
a cadeia de caracteres binária que deve ser armazenada na memória 
quando o operador digita a seguinte instrução em Basic: 
GOTO 25
Solução:
G 01000111
O 01001111
T 01010100
O 01001111
(espaço) 00100000
2 00110010
5 00110101 Detecção de Erros pelo Método da 
Paridade
• A movimentação de dados e códigos binários de um local 
para outro é a operação mais frequente em circuitos 
digitais. Exemplos:
• Transmissão de voz digitalizada por um enlace (link) de 
microondas
• Armazenamento e recuperação de dados em disco
• Transmissão de dados por meio de linha telefônica (modem
)
• Há a possibilidade de ocorrência de erros
• Causa principal: ruído elétrico (flutuações aleatórias da
tensão ou corrente que estão presentes em todos os 
sistemas eletrônicos em intensidades diversas) Bit de Paridade
• Ruído em uma transmissão de dados:
• No momento de uma flutuação, o modem receptor pode 
interpretar 0 como 1 e vice-versa.
• Os sistemas devem usar algum método de detecção de 
erro. Uma das técnicas mais simples é o método do 
Bit de Paridade Bit de Paridade
• Consiste em adicionar um bit extra ao conjunto de bits do 
código, podendo ser 0 ou 1. Existem dois métodos:
• Paridade par
• O total de bits 1 do código, incluindo o bit de paridade, deve ser 
par.
• Suponha que o conjunto de bits seja 1000011 (caractere C do 
código ASCII). Neste caso o bit de paridade será 1. A sequência 
transmitida será 
11000011
• Se o número de bits já for par, então adiciona-se o bit 0 de 
paridade. Ex.: Se o código for 1000001 a sequência transmitida 
será 
01000001
• Paridade ímpar
• Idêntico, porém o total de bits 1 do código, incluindo o bit de 
paridade, deve ser ímpar. Exemplo
• Para se transmitir a sequência de caracteres “HELLO” 
usando-se a tabela ASCII e bits de paridade par, qual
será a sequência de bits a ser transmitida?
H- 0 1 0 0 1 0 0 0
E- 1 1 0 0 0 1 0 1
L- 1 1 0 0 1 1 0 0
L- 1 1 0 0 1 1 0 0
O- 1 1 0 0 1 1 1 1
Bits de paridade par anexados Código Gray
• O código Gray é um sistema de código binário inventado 
por Frank Gray.
• De um número para outro apenas um bit varia
Decimal Binário Gray Decimal Binário Gray
0 0000 0000 8 1000 1100
1 0001 0001 9 1001 1101
2 0010 0011 10 1010 1111
3 0011 0010 11 1011 1110
4 0100 0110 12 1100 1010
5 0101 0111 13 1101 1011
6 0110 0101 14 1110 1001
7 0111 0100 15 1111 1000 Aplicação Código Gray: encoder absoluto Encoder absoluto x incremental Encoder absoluto Exercício
• Um contador de 4 bits está ligado a um circuito digital que
converte a entrada binária em código Gray. Desenhe o 
diagrama de tempo: (a) para a saída binária do contador
e (b) para a saída em código gray do conversor.
Contador
de
4 bits
Conversor
para código
Gray
clock
binário
puro
gray Solução:
clock
binário
gray Exercício
• Em um determinado sistema digital os números decimais 
de 000 a 999 são codificados em BCD. Um bit de 
paridade ímpar foi anexado ao final de cada sequência de 
bits. Determine quais das sequências estão com erro.
• A) reais1001010110000trilhoes de dólares em livros 
• B) 0100011101100
• C) 0111110000011
• D) 1000011000101