# 02 — Redes neurais artificiais

[Voltar ao README](../README.md)

Uma rede neural artificial é um modelo formado por transformações parametrizadas organizadas em camadas. A MLP (Multilayer Perceptron) combina transformações afins e funções não lineares para aprender relações entre entradas e saídas.

## Neurônio artificial

Um neurônio calcula uma soma ponderada das entradas e adiciona um viés:

$$z = \sum_{i=1}^{n} w_i x_i + b = w^T x + b$$

$$a = f(z)$$

- $x_i$: entrada;
- $w_i$: peso que participa da determinação da resposta;
- $b$: viés (termo independente, diferente do viés estatístico);
- $z$: valor antes da ativação;
- $a$: saída após aplicar a função de ativação $f$.

Por exemplo, com $x=(2,3)$, $w=(0.5,-1)$ e $b=0.2$, temos $z=-1.8$. Com ReLU, a saída é zero. Este é um exemplo matemático ilustrativo, não um resultado do projeto.

## Organização em camadas

| Camada | Função no projeto |
| --- | --- |
| Entrada | Receber as quatro medidas padronizadas |
| Oculta | Aprender combinações não lineares dos atributos |
| Saída | Produzir escores para as três espécies |

Em uma camada densa, cada neurônio recebe as saídas da camada anterior. Em notação matricial, $z^{(l)} = W^{(l)}a^{(l-1)} + b^{(l)}$.

## Funções de ativação

As ativações não lineares permitem representar relações impossíveis de obter apenas empilhando transformações afins.

| Função | Definição | Observação |
| --- | --- | --- |
| ReLU | $\max(0,z)$ | Ponto de partida para camada oculta |
| Sigmoid | $1/(1+e^{-z})$ | Saída entre 0 e 1; pode saturar |
| Tanh | $\tanh(z)$ | Saída entre -1 e 1; pode saturar |

Para classificação multiclasse, a Softmax transforma os escores de saída (logits) em uma distribuição de probabilidades estimadas:

$$p_j = \frac{e^{z_j}}{\sum_{k=1}^{K}e^{z_k}}, \quad K=3$$

As probabilidades somam 1 e a classe prevista corresponde ao maior valor. Isso não significa que as probabilidades estejam necessariamente bem calibradas.

## Arquitetura inicial proposta

Uma camada oculta pequena com ReLU e uma saída Softmax com três classes. O tamanho da camada oculta será escolhido com validação, não a partir do desempenho no teste final. A MLP do scikit-learn fornece Softmax para classificação multiclasse e permite obter probabilidades estimadas.

## Questões de estudo

1. Por que precisamos de funções de ativação não lineares?
2. Como a multiplicação matricial relaciona as camadas?
3. Qual é a diferença entre logits e probabilidades?

## Referência

- [scikit-learn — Neural network models](https://scikit-learn.org/stable/modules/neural_networks_supervised.html)

[Próximo: dataset Iris](03-dataset-iris.md)
