# 03 — Dataset Iris

[Voltar ao README](../README.md)

## Origem e estrutura

O Iris é um conjunto tabular clássico associado ao trabalho de Ronald Fisher (1936) e disponibilizado pelo UCI Machine Learning Repository. É adequado para experimentos introdutórios, pois contém quatro atributos numéricos e três espécies.

| Propriedade | Valor informado pela fonte |
| --- | --- |
| Observações | 150 |
| Atributos de entrada | 4 |
| Classes | 3 |
| Observações por classe | 50 |
| Dados ausentes | Não informados como presentes na base UCI |

## Dicionário de dados

Os nomes abaixo são descritivos; os nomes exatos das colunas serão registrados conforme a versão carregada.

| Variável | Tipo | Unidade | Papel |
| --- | --- | --- | --- |
| Comprimento da sépala | Numérico contínuo | cm | Entrada |
| Largura da sépala | Numérico contínuo | cm | Entrada |
| Comprimento da pétala | Numérico contínuo | cm | Entrada |
| Largura da pétala | Numérico contínuo | cm | Entrada |
| Espécie | Categórico | — | Alvo |

Classes: *Iris setosa*, *Iris versicolor* e *Iris virginica*.

A matriz de atributos completa terá dimensão $150 \times 4$ e o vetor de rótulos terá 150 elementos.

## Hipóteses a investigar

- As medidas da pétala podem ajudar a separar as espécies.
- Pode existir sobreposição entre algumas espécies.
- A correlação entre atributos pode afetar a facilidade de classificação.

Essas hipóteses não representam resultados próprios do projeto.

## Análise exploratória planejada

- [ ] Conferir origem, versão, dimensões, unidades e tipos.
- [ ] Verificar dados ausentes, duplicatas e valores fora do esperado.
- [ ] Conferir a distribuição das classes para orientar a separação.
- [ ] Calcular média, mediana, desvio padrão e quartis no conjunto de treinamento.
- [ ] Examinar gráficos de distribuição, dispersão e correlação no treinamento.
- [ ] Registrar observações que orientem a escolha do modelo.

Duplicatas não devem ser removidas automaticamente: medidas iguais podem corresponder a plantas distintas. É necessário investigar sua origem e o possível risco de vazamento entre conjuntos.

## Limitações

O conjunto é pequeno, equilibrado e restrito a três espécies. Um resultado favorável nesse contexto não demonstra, por si só, que o modelo funcione sobre imagens, outras espécies ou condições reais de coleta.

## Referências

- [UCI — Iris](https://archive.ics.uci.edu/dataset/53/iris)
- [scikit-learn — load_iris](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html)

[Próximo: pré-processamento](04-pre-processamento.md)
