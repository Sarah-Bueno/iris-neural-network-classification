# 01 — Fundamentos de Machine Learning

[Voltar ao README](../README.md)

## O que é aprendizado de máquina?

Machine Learning (ML) estuda métodos que aprendem padrões a partir de dados para realizar tarefas, em vez de depender exclusivamente de regras definidas manualmente. Um modelo é uma função parametrizada que transforma entradas em previsões. Durante o treinamento, seus parâmetros são ajustados para reduzir uma medida de erro.

## Paradigmas

| Paradigma | Característica | Exemplo |
| --- | --- | --- |
| Supervisionado | Aprende com entradas e respostas conhecidas | Classificar uma flor por espécie |
| Não supervisionado | Identifica estruturas sem rótulos previamente fornecidos | Agrupar flores por semelhança |
| Por reforço | Aprende decisões a partir de recompensas em um ambiente | Agente que aprende uma estratégia |

No aprendizado supervisionado, o conjunto de exemplos pode ser representado por pares $(x_i,y_i)$, em que $x_i$ contém as características da observação e $y_i$ sua resposta esperada.

- **Regressão:** prevê uma variável numérica contínua.
- **Classificação binária:** escolhe entre duas classes.
- **Classificação multiclasse:** escolhe uma dentre três ou mais classes mutuamente exclusivas.
- **Classificação multirrótulo:** permite associar múltiplas classes à mesma observação.

## Aplicação ao Iris

A entrada é um vetor de quatro medidas da flor; a saída é uma entre três espécies. O modelo deve aprender uma função que generalize para flores que não participaram do treinamento.

O objetivo não é memorizar os dados, mas identificar padrões úteis para novas observações. Uma rede neural é uma alternativa de classificação, mas não necessariamente superior a um modelo linear ou a outros métodos em um conjunto pequeno.

## Parâmetros e hiperparâmetros

- **Parâmetros:** pesos e vieses aprendidos durante o treinamento.
- **Hiperparâmetros:** configurações escolhidas antes do ajuste, como arquitetura, regularização e taxa de aprendizado (quando aplicável).

## Questões de estudo

1. Por que o Iris é um problema supervisionado e multiclasse?
2. Qual é a diferença entre aprender e memorizar?
3. Por que comparar uma rede neural com regressão logística?

## Referência

- [scikit-learn — Supervised learning](https://scikit-learn.org/stable/supervised_learning.html)

[Próximo: redes neurais](02-redes-neurais.md)
