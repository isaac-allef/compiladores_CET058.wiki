
# Compiladores

## Descrição

<p>C-Baiano é uma linguagem de programação simples e de fácil entendimento. Ela utiliza letras maiúsculas para palavras reservadas e o restante obrigatoriamente minúsculas, exceto as strings. As palavras reservadas são em português e suas combinações são usadas de modo a parecer uma frase da língua portuguesa, utilizando poucos caracteres especiais.<p>

## Tipos Reconhecidos Pela Linguagem

A tabela a baixo mostra os tipos em C-Baiano e suas equivalências em C.

| C        | C-Baiano           |
| ------------- |:-------------:|
| inteiro      | INTEIRO |
| float      | BARRIL      |
| double | BARRIL DOBRADO      |
| char | MIGUEZIN      | 
| string | MIGUE      | 

## Declaração de Variáveis

```
INTEIRO var_inteiro1 RECEBE 10
BARRIL var_flutuante RECEBE 10.5b
BARRIL DOBRADO var_dobrado RECEBE 1000.7d
MIGUEZIN var_letra RECEBE 'a'
MIGUE var_letras RECEBE "aaa"
```

## Operadores Aritiméticos

A tabela a baixo mostra os operadores aritiméticos em C-Baiano e suas equivalências em C.

|C|C-Baiano|
| ------------- | ------------- |
| + | MAIS |
| - | MENOS |
| * | VEZES |
| / | DIVIDIDO |

## Estrutura Condicional 

```
SE <condição>{
	<faz>
}SE DER MERDA{
	<faz>
}
```

## Estrutura De Repetição

```
ENQUANTO <condição>{
    <faz>
}
```

## Função

```
INTEIRO <nome da função>(<argumento 1>, <argumento 2>, ...){
	<faz>
	TOME DE VOLTA <valor de retorno>
}
```


## Print

```
BOTE NA TELA ( <valor à ser exibido> )
```

## Declaração De Vetor

```
<tipo do vetor> VETOR <nome do vetor> RECEBE [<valor 1>, <valor 2>, ...]
```


## Utilização Do Vetor

```
<nome do vetor>[<índice>]
```

## Operadores Relacionais

A tabela a baixo mostra os operadores relacionais em C-Baiano e suas equivalências em C.

|C|C-Baiano|
| ------------- | ------------- |
| < | MENOR |
| > | MAIOR |
| <= | MENOR IGUAL |
| >= | MAIOR IGUAL |
| == | IGUAL |
| != | DIFERENTE |

## Operadores Lógicos

A tabela a baixo mostra os operadores lógicos em C-Baiano e suas equivalências em C.

|C|C-Baiano|
| ------------- | ------------- |
| && | E |
| \|\| | OU |
| ! | NAO |

## Exemplo

```
INTEIRO contador RECEBE 0
INTEIRO VETOR numeros RECEBE [0,1,2,3,4,5,6,7,8,9]

INTEIRO menor (INTEIRO int1, INTEIRO int2){
	SE int1 MENOR int2{
		BOTE NA TELA ( int1 )
	}SE DER MERDA{
		BOTE NA TELA ( int2 )
	}
	TOME DE VOLTA 0
}
ENQUANTO contador MENOR IGUAL 10{
	SE numeros[contador] IGUAL 5{
		BOTE NA TELA ( numeros[contador] )
	}
	contador RECEBE contador MAIS 1
}
```

# Primeira Parte
<p>Na primeira parte do projeto, foi feito um analisador léxico utilizando o flex, que é uma ferramenta que gera altomaticamente analisadores léxicos, facilitando a geração de tokens. É um programa todo desenvolvido em linguagem C e é uma versão aprimorada do Lex.<p>

Nessa fase do projeto, o analisador léxico identificou os seguintes tokens para a linguagem descrita a cima:
- VETOR
- INT
- FLOAT
- DOUBLE
- CHAR
- STRING
- IF
- ELSE
- WHILE
- ATRIBUICAO
- MENOR
- MAIOR
- MENOR_IGUAL
- MAIOR_IGUAL
- IGUAL
- DIFERENTE
- MAIS
- MENOS
- VEZES
- DIVIDIDO
- RETURN
- PRINT
- VALOR_STRING
- VALOR_CHAR
- identificador
- VALOR_FLOAT
- VALOR_DOUBLE
- VALOR_INT
- ABRE_PARENTESES
- FECHA_PARENTESES
- ABRE_CHAVE
- FECHA_CHAVE
- VIRGULA
- ABRE_COLCHETE
- FECHA_COLCHETE
- E
- OU
- NAO

# Segunda Parte
<p>Na segunda parte do projeto, foi adicionada a ferramenta Bison, que é uma ferramenta capaz de gerar um analisador sintático em linguagens C, C++ e Java. Foram utilizados os tokens gerados pelo Flex como entrada para a análise sintática.<p>

Nessa fase do projeto foi gerada uma arvore analisadora para:
- Expressões matemáticas
- Criação de variáveis
- Atribuição de variáveis
- Condicional SE
- Condicionais SE encadeados

## Exemplos de Entrada e Saida
<p>A saída do Bison deve ser colocada no site <a>http://etetoolkit.org/treeview/<a> para visualisação da árvore.<p>
- Entradas
  1. 2 MAIS 10 DIVIDIDO 2 MENOS 3 VEZES 3
  2. INTEIRO var
  3. SE 10 MAIOR 9 { INTEIRO var RECEBE var2 }
  4. SE 10 MAIOR 9 { SE 1 MENOR 2 { INTEIRO var RECEBE var2 } }
  5. INTEIRO var RECEBE n

- Saidas
  1. ((2,MAIS,(10,DIVIDIDO,2)),MENOS,(3,VEZES,3))
  2. (INTEIRO,var)
  3. ((10,MAIOR,9),SE,((INTEIRO,(var,RECEBE,var2))))
  4. ((10,MAIOR,9),SE,(((1,MENOR,2),SE,((INTEIRO,(var,RECEBE,var2))))))
  5. (INTEIRO,(var,RECEBE,n))