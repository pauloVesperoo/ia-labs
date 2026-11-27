# Previsão de churn de clientes

Trabalho da disciplina de Inteligência Artificial e Aplicações (CIC407): classificação binária para prever se um cliente de uma operadora de telecom vai cancelar o serviço, usando a base [Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) (7.043 clientes, 26,5% de cancelamentos).

## O que tem no notebook

1. **Preparação dos dados:** identificador irrelevante removido, 11 valores em branco disfarçados de texto, 22 linhas duplicadas, um atributo redundante (`TotalCharges` ≈ `tenure` × `MonthlyCharges`, correlação 0,9996) e 18 grupos inconsistentes (mesmo perfil, decisões diferentes).
2. **Três modelos comparados** contra um baseline que responde sempre "ficou" (73,6% de acurácia e zero cancelamentos encontrados):

| Modelo | Acurácia | Precisão | Revocação | F1 |
| --- | --- | --- | --- | --- |
| Árvore de Decisão (entropy, profundidade 6) | 0,801 | 0,632 | 0,592 | 0,612 |
| Regressão Logística | 0,808 | 0,673 | 0,535 | 0,596 |
| Naive Bayes (Bernoulli) | 0,706 | 0,467 | 0,801 | 0,590 |

3. **Escolha de hiperparâmetros por F1, não por acurácia:** otimizar por acurácia levava a uma árvore próxima do baseline, que quase não identifica cancelamentos.
4. **Interpretação:** importância dos atributos na árvore e coeficientes da regressão. Contrato mês a mês, pouco tempo de casa, internet por fibra óptica e pagamento por cheque eletrônico são os maiores sinais de risco; mais da metade dos cancelamentos acontece nos primeiros 6 meses.
5. **Limiar de decisão como parâmetro de negócio:** baixar o limiar da regressão logística de 0,5 para 0,3 sobe a revocação de 54% para 76%, ao custo de mais falsos positivos.
6. **Estabilidade:** 200 divisões aleatórias de treino e teste, com desvio padrão abaixo de 1% nos três modelos.

## Como rodar

Coloque o CSV na pasta ou deixe o notebook baixar com o `kagglehub`, e execute as células em ordem. Dependências no [requirements.txt](../requirements.txt).
