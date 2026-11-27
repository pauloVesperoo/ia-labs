# Labs de IA

Trabalhos de machine learning e deep learning feitos no curso de Ciência da Computação do Instituto Mauá de Tecnologia, com a análise completa em cada notebook (exploração, preparação, modelagem, avaliação e conclusões).

| Lab | Problema | Técnicas | Resultado principal |
| --- | --- | --- | --- |
| [Previsão de churn](churn-telco/) | Prever se um cliente de telecom vai cancelar o serviço (Telco Customer Churn, IBM) | Árvore de Decisão, Regressão Logística, Naive Bayes, scikit-learn | Regressão Logística com 80,8% de acurácia; árvore escolhida por F1 para não esconder os cancelamentos |
| [Redes neurais com Keras](redes-neurais/) | Classificação (satisfação de passageiros), regressão (custo de plano de saúde) e visão computacional (CIFAR-10) | MLPs e CNN em TensorFlow/Keras, data augmentation, BatchNorm, EarlyStopping | 96,5% de acurácia e AUC 0,995 na classificação; 83,4% de acurácia no CIFAR-10 |

## Como rodar

```bash
python -m venv .venv
source .venv/bin/activate      # no Windows: .venv\Scripts\activate
pip install -r requirements.txt
jupyter lab
```

As bases são baixadas do Kaggle pelo `kagglehub` na primeira execução (ou leia o CSV colocado na mesma pasta do notebook). O lab de redes neurais também roda no Google Colab.
