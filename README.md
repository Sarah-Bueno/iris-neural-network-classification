# Classificação de flores Iris com Redes Neurais

Projeto de estudo em Machine Learning voltado à classificação multiclasse de flores do gênero *Iris* por meio de uma rede neural artificial do tipo Multilayer Perceptron (MLP).

A proposta surgiu como aprofundamento do minicurso **“Dos fundamentos à implementação: como uma rede neural aprende”**, ministrado por Júlia G. S. A. Nozaki durante a 2ª Semana Acadêmica de Ciência de Dados e Inteligência Artificial da Universidade Federal de Santa Maria (UFSM) — Campus Cachoeira do Sul.

> **Status:** fundamentação teórica e planejamento. A implementação, os experimentos e os resultados ainda serão desenvolvidos.

## Objetivos

- Compreender o funcionamento matemático de neurônios artificiais, funções de ativação e retropropagação.
- Explorar e preparar dados tabulares para classificação supervisionada.
- Construir e treinar uma MLP para distinguir três espécies de Iris.
- Comparar a rede neural com um modelo de referência mais simples.
- Avaliar a generalização do modelo com métricas de classificação e documentar suas limitações.

## Dataset

O [Iris Dataset (UCI)](https://archive.ics.uci.edu/dataset/53/iris) possui 150 observações, distribuídas igualmente entre três espécies: *Iris setosa*, *Iris versicolor* e *Iris virginica*. Cada observação contém quatro medidas em centímetros: comprimento e largura da sépala, comprimento e largura da pétala.

O problema consiste em prever a espécie com base nessas quatro variáveis. Trata-se de classificação de dados tabulares, não de imagens.

## Arquitetura proposta

Uma MLP simples é o ponto de partida para o estudo. A quantidade de neurônios na camada oculta será avaliada durante os experimentos.

```mermaid
flowchart LR
    A[Medidas da flor: 4 atributos] --> B[Padronização]
    B --> C[Camada de entrada: 4 valores]
    C --> D[Camada oculta: ReLU]
    D --> E[Saída: 3 classes / Softmax]
    E --> F[Espécie prevista]
```

## Metodologia planejada

1. Carregamento e análise exploratória dos dados.
2. Separação estratificada em treinamento e teste.
3. Padronização ajustada apenas sobre os dados de treinamento.
4. Treinamento de uma MLP e de um modelo de referência (regressão logística).
5. Validação cruzada estratificada no conjunto de treinamento.
6. Avaliação final no conjunto de teste reservado.
7. Análise de erros, documentação dos resultados e limitações.

## Tecnologias previstas

| Tecnologia | Aplicação planejada |
| --- | --- |
| Python | Implementação e experimentação |
| NumPy | Operações numéricas e vetoriais |
| Pandas | Exploração e manipulação de dados |
| Matplotlib / Seaborn | Visualização e análise de métricas |
| scikit-learn | Pré-processamento, MLP, baseline e avaliação |
| Jupyter Notebook | Registro dos experimentos |

## Documentação teórica

| Arquivo | Conteúdo |
| --- | --- |
| [01 — Machine Learning](docs/01-machine-learning.md) | Aprendizado supervisionado e classificação |
| [02 — Redes neurais](docs/02-redes-neurais.md) | Neurônio artificial, MLP e ativações |
| [03 — Dataset Iris](docs/03-dataset-iris.md) | Características e exploração dos dados |
| [04 — Pré-processamento](docs/04-pre-processamento.md) | Separação, padronização e vazamento de dados |
| [05 — Treinamento](docs/05-treinamento.md) | Função de perda, gradiente e retropropagação |
| [06 — Avaliação do modelo](docs/06-avaliacao-do-modelo.md) | Métricas, generalização e comparação |

## Progresso

- [x] Definição do problema e organização inicial do repositório
- [x] Registro da fundamentação teórica
- [ ] Análise exploratória de dados
- [ ] Pré-processamento e criação dos pipelines
- [ ] Treinamento dos modelos e validação cruzada
- [ ] Avaliação final e análise de erros
- [ ] Documentação dos experimentos e conclusões

## Referências

- [UCI Machine Learning Repository — Iris](https://archive.ics.uci.edu/dataset/53/iris)
- [scikit-learn — Neural network models (supervised)](https://scikit-learn.org/stable/modules/neural_networks_supervised.html)
- [scikit-learn — Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html)

**Autora:** Sarah Bueno | Graduanda em Ciência de Dados e Inteligência Artificial — UFSM
