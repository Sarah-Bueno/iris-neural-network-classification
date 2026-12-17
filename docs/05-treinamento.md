# 05 — Como uma rede neural aprende

[Voltar ao README](../README.md)

O treinamento consiste em ajustar os pesos e vieses para reduzir uma função de perda. É um processo de otimização numérica.

## Forward propagation

Para uma amostra, as entradas percorrem as camadas da rede. O modelo calcula logits, aplica Softmax e produz probabilidades estimadas para cada espécie.

## Função de perda

Em classificação multiclasse, a entropia cruzada mede a incompatibilidade entre o rótulo correto e a distribuição prevista:

$$L = -\frac{1}{N}\sum_{i=1}^{N}\sum_{k=1}^{K}y_{ik}\log(p_{ik})$$

$y_{ik}$ indica se a classe $k$ é a correta para a amostra $i$, $p_{ik}$ é a probabilidade estimada e $K=3$. Para uma amostra, a perda equivale a $-\log(p_{correta})$.

A perda é diferente da acurácia: duas previsões corretas podem ter probabilidades muito distintas e, portanto, perdas diferentes. Regularização também pode compor a função objetivo.

## Backpropagation (retropropagação)

A retropropagação utiliza a regra da cadeia do cálculo diferencial para determinar como cada parâmetro afeta a perda. Os gradientes são calculados da saída em direção às camadas anteriores.

## Descida do gradiente

Em sua forma básica, os parâmetros são atualizados por:

$$\theta_{t+1}=\theta_t-\eta\nabla_\theta L(\theta_t)$$

$\theta$ representa os parâmetros, $\eta$ a taxa de aprendizado e $\nabla_\theta L$ o gradiente da perda. O sinal negativo indica o sentido de redução local.

- **Batch gradient descent:** usa todas as amostras por atualização.
- **SGD:** usa uma amostra por atualização na definição clássica.
- **Mini-batch:** usa subconjuntos de amostras.
- **Adam:** ajusta o passo usando estimativas de momentos dos gradientes.

O scikit-learn permite diferentes otimizadores para MLP, incluindo Adam, SGD e L-BFGS. A taxa de aprendizado explícita se aplica aos métodos estocásticos, não da mesma forma ao L-BFGS.

## Conceitos de treinamento

- **Época:** passagem pelo conjunto de treinamento nos métodos iterativos por lotes.
- **Taxa de aprendizado:** controla o tamanho das atualizações nos métodos correspondentes.
- **Regularização L2:** penaliza pesos grandes, podendo favorecer a generalização.
- **Convergência:** estabilização da otimização segundo um critério definido.
- **Underfitting:** modelo não representa suficientemente os padrões.
- **Overfitting:** modelo se adapta excessivamente aos exemplos de treino e generaliza mal.

## Experimentos planejados

Comparar uma MLP pequena com uma regressão logística padronizada. Avaliar, com as mesmas dobras, algumas configurações de tamanho de camada oculta e regularização. Registrar função de ativação, otimizador, limite de iterações, semente, eventuais avisos de convergência e desempenho na validação. Não usar o teste para selecionar configurações.

## Conexão com a graduação

- Álgebra Linear: vetores, matrizes e transformações.
- Cálculo: derivadas parciais, gradiente e regra da cadeia.
- Métodos Numéricos: métodos iterativos, critérios de parada e convergência.
- Probabilidade: distribuições estimadas de classes e interpretação das saídas.

## Referência

- [scikit-learn — Neural network models](https://scikit-learn.org/stable/modules/neural_networks_supervised.html)

[Próximo: avaliação](06-avaliacao-do-modelo.md)
