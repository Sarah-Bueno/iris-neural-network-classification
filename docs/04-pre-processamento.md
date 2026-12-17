# 04 — Pré-processamento e qualidade dos dados

[Voltar ao README](../README.md)

O pré-processamento organiza as entradas para que o modelo receba informações consistentes e para que a avaliação reproduza o cenário de dados inéditos.

## Separação dos dados

Estratégia inicial proposta: separar 80% das observações para desenvolvimento e 20% para teste, com estratificação por espécie. Em uma base de 150 amostras equilibradas, isso corresponde a 120 exemplos de desenvolvimento e 30 exemplos de teste (10 por classe), se a divisão ocorrer exatamente como planejada.

Dentro do conjunto de desenvolvimento, usar validação cruzada estratificada, inicialmente com cinco partes, para comparar configurações. Após a escolha, reajustar o modelo no conjunto de desenvolvimento completo e avaliar no teste reservado.

## Padronização

A padronização coloca cada atributo em uma escala comparável:

$$x' = \frac{x-\mu_{treino}}{\sigma_{treino}}$$

A média e o desvio padrão são calculados sobre o treino (ou a parte de treino de cada dobra). Os mesmos valores são utilizados na transformação da validação e do teste. Para atributos constantes, o escalonador deve tratar a divisão por zero de forma segura.

O estimador sugerido é o StandardScaler. A padronização pode favorecer a otimização da MLP quando diferentes atributos possuem escalas distintas.

## Preparação do alvo

Os nomes das espécies podem ser convertidos em rótulos inteiros, com o mapeamento registrado. Essa codificação identifica as classes, sem pressupor uma ordenação entre elas. O MLPClassifier aceita rótulos de classe; não é necessário fazer one-hot encoding manual do alvo nesse caso.

## Prevenção do vazamento de dados

Data leakage ocorre quando informações indisponíveis no momento da previsão influenciam o aprendizado ou a seleção do modelo, produzindo uma avaliação otimista.

Práticas propostas:

- Separar o teste antes de transformações ajustadas aos dados.
- Ajustar o escalonador somente no treino de cada dobra de validação.
- Encapsular escalonamento e modelo em um Pipeline do scikit-learn.
- Não selecionar hiperparâmetros com base no teste final.
- Registrar a semente aleatória, versões das bibliotecas e método de divisão.

## Fluxo

```mermaid
flowchart TD
    A[Dados brutos] --> B[Divisão estratificada]
    B --> C[Desenvolvimento]
    B --> D[Teste reservado]
    C --> E[Validação cruzada com Pipeline]
    E --> F[Escolha de configuração]
    F --> G[Reajuste no desenvolvimento completo]
    D --> H[Avaliação final]
    G --> H
```

## Referências

- [scikit-learn — Common pitfalls and recommended practices](https://scikit-learn.org/stable/common_pitfalls.html)
- [scikit-learn — Cross-validation](https://scikit-learn.org/stable/modules/cross_validation.html)

[Próximo: treinamento](05-treinamento.md)
