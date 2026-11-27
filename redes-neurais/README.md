# Redes neurais com TensorFlow/Keras

Projeto em grupo da disciplina de Inteligência Artificial e Aplicações (CIC407), com Felipe Magalhães Mostaço, Murilo Teles e Luca Pinheiro Gomes. Três redes montadas camada por camada, cada uma com a justificativa da arquitetura, da loss, do otimizador e das métricas.

| Rede | Base | Arquitetura | Resultado no teste |
| --- | --- | --- | --- |
| Classificação | [Airline Passenger Satisfaction](https://www.kaggle.com/datasets/teejmahal20/airline-passenger-satisfaction) (~130 mil passageiros) | MLP 128-64-32 com Dropout, saída sigmoid | Acurácia 96,48%, AUC 0,995 |
| Regressão | [Medical Cost Personal Dataset](https://www.kaggle.com/datasets/mirichoi0218/insurance) (1.338 beneficiários) | MLP 64-32, saída linear, alvo padronizado | MAE US$ 2.870 (21% da média), RMSE US$ 4.558 |
| Visão computacional | CIFAR-10 (60 mil imagens 32x32, 10 classes) | CNN com 3 blocos Conv2D + BatchNorm + MaxPooling, data augmentation | Acurácia 83,42% |

## Destaques

- Divisão treino, validação e teste com padronização ajustada só no treino.
- EarlyStopping e ReduceLROnPlateau, com as curvas de treino e validação plotadas.
- Previsão de novas instâncias em cada rede (passageiros, beneficiários e imagens fictícias).
- Análise dos erros: no CIFAR-10, as confusões se concentram entre classes parecidas (gato x cachorro, automóvel x caminhão); na regressão, os maiores erros ficam na faixa de custo intermediária, que as variáveis disponíveis não explicam.

## Como rodar

Funciona no Google Colab ou localmente. As bases do Kaggle são baixadas pelo `kagglehub` e o CIFAR-10 vem do próprio Keras.
