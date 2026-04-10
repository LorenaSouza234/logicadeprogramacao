# Desafios de Lógica de Programação - Nível Iniciante (Pseudocódigo)

Aqui estão desafios simples para praticar lógica de programação básica. Cada desafio tem um **pseudocódigo com lacunas** (____) para você preencher. Complete com as palavras ou expressões corretas.

## Desafio 1: Verificar se é maior de idade
**Enunciado:** Crie um programa que leia a idade de uma pessoa e diga se ela é maior de idade (18 anos ou mais).

```
ALGoritmo MaiorIdade
  DECLARE idade NUMERICO
  LEIA idade
  
  SE ____ >= 18 ENTÃO
    ESCREVA "Maior de idade"
  SENÃO
    ESCREVA "Menor de idade"
  FIM_SE
FIM_ALGORITMO
```

**Lacunas:** 1. ____

## Desafio 2: Soma de dois números
**Enunciado:** Leia dois números e mostre a soma deles.

```
ALGoritmo Soma
  DECLARE num1, num2, resultado NUMERICO
  LEIA num1
  LEIA num2
  
  resultado ← ____ + ____
  ESCREVA "A soma é: ", resultado
FIM_ALGORITMO
```

**Lacunas:** 2. ____  3. ____

## Desafio 3: Par ou Ímpar
**Enunciado:** Leia um número e diga se é par ou ímpar.

```
ALGoritmo ParImpar
  DECLARE numero NUMERICO
  LEIA numero
  
  SE (numero MOD ____) = 0 ENTÃO
    ESCREVA "Par"
  SENÃO
    ESCREVA "Ímpar"
  FIM_SE
FIM_ALGORITMO
```

**Lacunas:** 4. ____

## Desafio 4: Contar de 1 a 10
**Enunciado:** Mostre os números de 1 até 10.

```
ALGoritmo Contar110
  PARA i ← ____ ATÉ 10 COM PASSO 1 FAÇA
    ESCREVA i
  FIM_PARA
FIM_ALGORITMO
```

**Lacunas:** 5. ____

## Desafio 5: Média de 3 notas
**Enunciado:** Leia 3 notas e calcule a média. Se média >= 7, aprovado; senão, reprovado.

```
ALGoritmo Media
  DECLARE n1, n2, n3, media NUMERICO
  LEIA n1, n2, n3
  
  media ← (n1 + n2 + ____) / ____
  
  SE media >= 7 ENTÃO
    ESCREVA "Aprovado! Média: ", media
  SENÃO
    ESCREVA "Reprovado! Média: ", media
  FIM_SE
FIM_ALGORITMO
```

**Lacunas:** 6. ____  7. ____

## Desafio 6: Tabuada de 5
**Enunciado:** Mostre a tabuada do 5 (5x1 até 5x10).

```
ALGoritmo Tabuada5
  PARA i ← 1 ATÉ ____ FAÇA
    resultado ← 5 * i
    ESCREVA "5 x ", i, " = ", resultado
  FIM_PARA
FIM_ALGORITMO
```

**Lacunas:** 8. ____

## Desafio 7: Maior de três números
**Enunciado:** Leia 3 números e mostre o maior.

```
ALGoritmo Maior3
  DECLARE a, b, c, maior NUMERICO
  LEIA a, b, c
  
  maior ← a
  
  SE b > maior ENTÃO
    maior ← ____
  FIM_SE
  
  SE c > maior ENTÃO
    maior ← ____
  FIM_SE
  
  ESCREVA "Maior número: ", maior
FIM_ALGORITMO
```

**Lacunas:** 9. ____  10. ____

## Gabarito (Respostas)
1. `idade`  
2. `num1`  3. `num2`  
4. `2`  
5. `1`  
6. `n3`  7. `3`  
8. `10`  
9. `b`  10. `c`

**Instruções:** Copie os desafios, preencha as lacunas e teste mentalmente ou em um simulador de pseudocódigo. Boa prática!
