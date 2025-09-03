
### Conceito
Dentro de uma função criada, haverá uma chamada para ela mesma.

A ideia de recursividade vem da natureza do problema. Dado um problema dividido em subproblemas, a forma de resolução para esses subproblemas é o mesmo do problema original !
EX:
``` C++
void rec(int A){
	rec(P-1); // quebrou em problema menor 
}
```

### Onde se encontra, exemplos de problemas.

#### Fatorial:
1! é subproblema de 2!
2! é subproblema de 3!
3! é subproblema de 4! e assim vai...

4!= 4x3x2x1 OU 4x(4-1)!

> Abrir o "Exemplo_Recursivo" no Visual Studio

Pode-se observar uma pilha de recursão na função fatorial, pois ela devolve sempre uma solução acima. Assim retornando o menor problema possível para essa solução.

2x fatorial(1) // joga o valor abaixo
3x fatorial(2) // joga o valor abaixo
4x fatorial(3) // joga o valor abaixo
5x fatorial(4) // joga o valor abaixo

### Somatória recursiva
5= 5+4+3+2+1+0 (cte= 5 e subprob= 5-1)
4= 4+3+2+1+0 (cte=4 e subprob= 4-1)
3= 3+2+1+0 (cte=3 e subprob= 3-1)
2= 2+1+0
1= 1+0
0=0 (elemento neutro da soma)

> Abrir o "Exemplo_somatória_recursiva"

### Importante
Entender como funciona uma função recursiva, o Marcílio provavelmente vai cobrar isso na prova. Entender e escrever uma função recursiva no **papel** é importante.




