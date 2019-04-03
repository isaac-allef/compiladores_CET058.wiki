
# Compiladores

## Linguagem

<p>Nossa linguagem utiliza letras maiúsculas para palavras reservadas e o restante obrigatoriamente minusculas. Ela é baseada em indentação, os comandos são em português, utilizando o mínimo de caracteres especiais.<p>

```
INTEIRO var_inteiro1 RECEBE 10
INTEIRO var_inteiro2 RECEBE 9
FLUTUANTE var_flutuante RECEBE 10.5
DOBRADO var_dobrado RECEBE 1000.7
LETRA var_letra RECEBE 'a'
LETRAS var_letras RECEBE "aaa"
INTEIRO contador RECEBE 0


FUNCAO VOLTA INTEIRO maior (INTEIRO int1, INTEIRO int2)
SE int1 MAIOR int2
	IMPRIMA ( int1 )
SENAO
	IMPRIMA ( int2 )
VOLTE 0

ENQUANTO contador MENOR IGUAL 10
	IMPRIMA(contador)
	contador RECEBE contador MAIS 1
```