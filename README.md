# CNNs e RNNs

Atividade 3 da disciplina de **Redes Neurais** – Universidade Estadual do Ceará (UECE).

**Autor:** Francisco Cláudio da Silva Sena Filho

Dois experimentos independentes com **PyTorch**: uma **Rede Neural Convolucional** para classificação de imagens e uma **Rede Neural Recorrente** para análise de sentimento, comparando RNN simples, LSTM e GRU.

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/f-claudiosena/CNNs-e-RNNs/blob/main/Atividade3_CNN_RNN_PyTorch.ipynb)

## Conteúdo

O notebook [`Atividade3_CNN_RNN_PyTorch.ipynb`](Atividade3_CNN_RNN_PyTorch.ipynb) já está salvo com todas as saídas e gráficos.

| Experimento | Dataset | O que é apresentado |
|---|---|---|
| **CNN** | Fashion-MNIST (10 classes, 28×28) | duas configurações de hiperparâmetros justificadas (filtros, kernel, stride, padding, pooling, ativação, perda, otimizador, taxa, batch, épocas), resumo camada a camada com parâmetros, curvas de loss e acurácia, matriz de confusão, métricas por classe, exemplos de erros, filtros e mapas de ativação |
| **RNN** | IMDB (críticas positivas/negativas) | tokenização e vocabulário, sequências de tamanho variável (*padding* + *packing*), RNN simples × LSTM × GRU com os mesmos hiperparâmetros, parâmetros por camada, curvas, matriz de confusão, acurácia por tamanho da crítica, previsões em frases novas |

Nos dois experimentos os dados são divididos em **treino, validação e teste**. A melhor época e a melhor configuração são escolhidas **só pela validação**, e o teste é usado uma única vez, no final.

## Resultados principais

| Experimento | Configuração | Parâmetros | Acurácia de validação | Acurácia de teste |
|---|---|---|---|---|
| CNN | A (32/64 filtros 3×3, ReLU, max pooling, Dropout, Adam) | 421.642 | 92,78% | **92,14%** |
| CNN | B (16/32 filtros 5×5, Tanh, pooling de média, SGD) | 46.730 | 90,18% | 89,54% |
| RNN | RNN simples | 1.288.385 | 76,76% | 76,62% |
| RNN | LSTM | 1.313.345 | 86,16% | 85,86% |
| RNN | GRU | 1.305.025 | 87,46% | **86,55%** |

## Como executar

**Google Colab:** clique em "Abrir no Colab" e use *Ambiente de execução → Executar tudo*. Com GPU (*Alterar o tipo de ambiente de execução → GPU*) leva poucos minutos; em CPU, entre 20 e 40 minutos. Os datasets são baixados automaticamente.

**Localmente:**

```bash
pip install -r requirements.txt
jupyter notebook Atividade3_CNN_RNN_PyTorch.ipynb
```

As sementes aleatórias são fixas, então os resultados são reproduzíveis no mesmo ambiente.
