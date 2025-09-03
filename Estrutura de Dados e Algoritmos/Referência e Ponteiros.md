### Referência
Em C++: & (operador de referência atrelados apenas ao C++)

|endereço | conteúdo|
| 0xff         | (valor)     |  --> int valor 

Se temos acesso a referência da variável, eu posso alterá-lo (referênciá-lo).
![[Pasted image 20250826210821.png|500]]
o & faz referencia ao endereço da variável que está na main, e qualquer alteração em sua estrutura, altera na main.
### Ponteiros
Em C/C++: *

- Se V é uma variável e seu conteúdo é 10, temos que * V é um ponteiro para a variável V.
- Sempre tem um tipo atribuído, um nome da variável acompanhado de seu asterisco.
ex: int * p (p é um ponteiro para um inteiro)
ex2: p=&V (p aponta para o mesmo local que V aponta)

diferenças: a referência indica o conteúdo de uma variável. O ponteiro aponta para o endereço. 