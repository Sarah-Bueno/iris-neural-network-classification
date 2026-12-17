# 06 — Avaliação e interpretação

[Voltar ao README](../README.md)

Uma avaliação confiável estima o desempenho do modelo sobre observações que não foram utilizadas para ajustá-lo. As métricas a seguir serão calculadas após a implementação.

## Matriz de confusão

A matriz de confusão compara classes reais e previstas. Para o Iris, terá dimensão $3\times3$. Considerando linhas como classes reais e colunas como previsões, a diagonal registra acertos e as demais células registram confusões entre espécies.

Ao avaliar uma espécie contra todas as demais:

- VP: verdadeiro positivo;
- VN: verdadeiro negativo;
- FP: falso positivo;
- FN: falso negativo.

## Métricas planejadas

| Métrica | Fórmula | Interpretação |
| --- | --- | --- |
| Acurácia | $\text{acertos}/N$ | Proporção total de previsões corretas |
| Precisão | $VP/(VP+FP)$ | Entre as previsões da classe, quantas são corretas |
| Recall | $VP/(VP+FN)$ | Entre os exemplos reais da classe, quantos foram identificados |
| F1-score | $2PR/(P+R)$ | Média harmônica entre precisão $P$ e recall $R$ |

As três últimas métricas podem ser calculadas por classe e agregadas. A média macro atribui o mesmo peso a cada espécie, mesmo quando o suporte é diferente. Denominadores nulos exigem uma convenção documentada.

## Validação e generalização

- Usar validação cruzada estratificada apenas no conjunto de desenvolvimento.
- Reportar média e desvio padrão das métricas entre dobras; o desvio indica variabilidade observada, não um intervalo de confiança.
- Selecionar configurações com base em uma métrica definida previamente, como F1 macro.
- Avaliar o modelo escolhido no teste reservado, sem reajustá-lo com base no resultado.
- Interpretar possíveis diferenças entre treino e validação e investigar erros por espécie.

## Modelo de referência

A regressão logística será um baseline para verificar se a complexidade adicional da MLP é justificável. Ambos os modelos devem utilizar as mesmas divisões, transformações adequadas e métricas. Não se presume que a MLP será superior.

## Registro dos experimentos

| Artefato | Planejamento |
| --- | --- |
| Relatório de classificação | Precisão, recall, F1 por classe e suporte |
| Matriz de confusão | Contagens das classes reais versus previstas |
| Comparação de modelos | Métricas de validação e teste |
| Curva de perda | Evolução durante o treino, quando disponibilizada pelo otimizador |
| Discussão | Erros, limitações, generalização e próximos passos |

Com apenas 30 observações previstas no teste, cada erro altera a acurácia em cerca de 3,3 pontos percentuais. Portanto, os resultados devem ser interpretados como evidência de um experimento introdutório, não como prova de desempenho em situações reais.

**Status:** métricas e resultados ainda não calculados.

## Referência

- [scikit-learn — Model evaluation](https://scikit-learn.org/stable/modules/model_evaluation.html)
- [scikit-learn — Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html)

[Voltar ao README](../README.md)
