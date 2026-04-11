# PRD

## 1. Problema
O pipeline resolve um problema de classificação supervisionada, onde o modelo deve aprender a prever classes a partir de dados numéricos gerados sinteticamente.

## 2. Base do repositório
Pipeline: run_experiment.py  
Config: configs/exp01_baseline.yaml

## 3. Entrada e saída
- Entrada: dados sintéticos com múltiplas features numéricas
- Saída: modelo treinado e métricas de desempenho (val_loss e val_acc)

## 4. Abordagem técnica
O pipeline utiliza um modelo de rede neural do tipo MLP (TinyMLP), treinado com dados divididos em treino e validação. O treinamento é realizado com PyTorch e os resultados são registrados utilizando MLflow, permitindo rastreamento e comparação entre execuções.

## 5. Modificação proposta
Foi realizada a alteração do parâmetro hidden_dim do modelo, passando de 64 para 128, aumentando a quantidade de neurônios na camada oculta.

## 6. Hipótese
O aumento da dimensão oculta pode melhorar a capacidade do modelo de aprender padrões mais complexos, resultando em melhor desempenho nas métricas de validação.

## 7. Evidência esperada
Espera-se observar diferença nas métricas de desempenho, especialmente aumento da acurácia (val_acc) e redução da perda (val_loss), além do registro dessas informações no MLflow.

## 8. Uso do Antigravity
A IA generativa foi utilizada para auxiliar na compreensão do pipeline, correção de erros durante a execução (ambiente e MLflow) e validação do funcionamento do sistema após as alterações.