# Árvore de Decisão e Ensemble - Detecção de Fraude em E-commerce

![Python](https://img.shields.io/badge/Python-3.11-blue)
![Pandas](https://img.shields.io/badge/Pandas-black?logo=pandas)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?logo=scikitlearn&logoColor=white)
![XGBoost](https://img.shields.io/badge/XGBoost-0E6A4C)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C)

## 🎯 Sobre o projeto

**O problema:** uma fraude não detectada em um e-commerce gera prejuízo, mas bloquear um cliente legítimo por engano gera fricção e perda de venda. Só 9,36% das transações são fraude, então acurácia não serve como métrica: um modelo que chuta "legítima" sempre já acerta mais de 90%.

**O que o projeto entrega:** uma progressão de quatro notebooks, da exploração dos dados brutos até a escolha de um modelo final. EDA, feature engineering, uma árvore de decisão com poda por validação cruzada como baseline, e dois modelos de ensemble (Random Forest e XGBoost) comparados por PR-AUC. Em cada etapa documento as decisões, inclusive onde um atalho comum (contadores calculados com a base inteira, antes da separação treino/teste) infla o resultado de forma artificial.

**O resultado:** o modelo final é uma Random Forest (`max_depth=8, min_samples_leaf=20, n_estimators=200`), escolhida por validação cruzada contra o XGBoost ajustado. No teste, PR-AUC de 62,01% e ROC-AUC de 76,70%. No corte padrão, recall de 52,33% e precisão de 100,00%.

**Ressalvas:** o modelo captura pouco mais da metade das fraudes no corte padrão. Sem as duas features com vazamento de dados que removi de propósito, quase toda a capacidade preditiva vem de uma única variável, o tempo entre cadastro e compra. É um projeto de aprendizado sobre um dataset público do Kaggle, não um caso aplicado com cliente real.

---

## 📖 Como foi feito

1. **EDA (notebook 01):** dados do Kaggle ([vbinh002/fraud-ecommerce](https://www.kaggle.com/datasets/vbinh002/fraud-ecommerce)) via `kagglehub`, 151.112 transações, 9,36% de fraude. Encontrei dois sinais fortes: tempo entre cadastro e compra (quase sempre fraude em até 1 minuto) e quantos usuários compartilham o mesmo IP ou dispositivo (chega a ~91% de fraude com 5 ou mais contas).
2. **Feature engineering (notebook 02):** cruzei IP com país via `merge_asof`, criei as features de tempo e de contagem de usuários, e codifiquei as categorias. Sinalizei que os dois contadores de usuário usam a base inteira, incluindo o futuro conjunto de teste, um vazamento de dados que decidi manter mas medir à parte.
3. **Árvore de decisão (notebook 03):** treinei uma árvore sem restrição para mostrar o overfitting, depois apliquei poda por custo-complexidade (`ccp_alpha`) escolhida por validação cruzada com PR-AUC, e medi quanto do resultado vinha das duas features com vazamento.
4. **Ensemble (notebook 04):** repeti o processo sem as features com vazamento (a estimativa realista para produção), comparei Random Forest e XGBoost (padrão x ajustado por `GridSearchCV`/`RandomizedSearchCV`), avaliei os três modelos no teste, e testei `scale_pos_weight` para o desbalanceamento (sem efeito prático).

---

## 📊 Resultados

| Modelo | PR-AUC teste | ROC-AUC teste | Recall | Precisão |
|---|---|---|---|---|
| Árvore podada | 58,68% | 77,44% | 52,33% | 100,00% |
| **Random Forest (escolhido)** | **62,01%** | **76,70%** | **52,33%** | **100,00%** |
| XGBoost | 61,80% | 77,23% | 52,44% | 99,26% |

- Os ensembles ganham cerca de 3 pontos percentuais de PR-AUC sobre a árvore única, mas recall e precisão no corte padrão quase não mudam entre os três modelos.
- Sem as duas features com vazamento, `tempo_ate_compra_s` sozinha responde por 92% a 98% da importância em ambos os ensembles.
- Incluindo as features com vazamento, o PR-AUC da Random Forest sobe para 70,10%, mas esse número é um teto otimista e não entra no modelo final.

## ⚠️ Limitações

- O corte padrão (0,5) deixa passar quase metade das fraudes. Ajustar o limiar de decisão via `predict_proba` é o próximo passo natural para trocar parte dessa precisão por mais recall.
- Sem as features com vazamento, o problema tem essencialmente um sinal forte (tempo até a compra), e o resto das variáveis é marginal. Isso explica por que trocar de modelo rendeu pouco.
- `scale_pos_weight` no XGBoost não teve efeito prático aqui, apesar de ser a recomendação padrão para desbalanceamento.
- Dataset público do Kaggle, sem cliente real. O cenário de uso (fila de revisão de uma equipe antifraude) é hipotético.

## 📁 Estrutura do repositório

```
sl-fraude-tree/
├── src/
│   ├── 01_eda_e_preparacao.ipynb
│   ├── 02_preparacao_features.ipynb
│   ├── 03_arvore_decisao.ipynb
│   └── 04_ensemble.ipynb
├── data/
│   ├── Fraud_Data.csv
│   ├── IpAddress_to_Country.csv
│   └── fraude_tratado.csv
├── environment.yml
├── requirements.txt
└── README.md
```

## ⚙️ Como rodar

Requer Python 3.11. Os dados já estão em `data/`, então não é preciso credencial do Kaggle para rodar os notebooks: a célula de download do notebook 01 só é necessária se você apagar os CSVs e quiser baixá-los de novo via `kagglehub` (nesse caso, é preciso uma conta no Kaggle e o token da API, veja a [documentação do kagglehub](https://github.com/Kaggle/kagglehub)).

```
python3 -m venv .venv && source .venv/bin/activate && pip install -r requirements.txt && jupyter notebook src/01_eda_e_preparacao.ipynb
```

No Windows (PowerShell): `python -m venv .venv; .venv\Scripts\Activate.ps1; pip install -r requirements.txt; jupyter notebook src/01_eda_e_preparacao.ipynb`. Se o PowerShell bloquear a ativação, rode antes `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`.

Rode os notebooks em ordem (01 → 02 → 03 → 04), de dentro de `src/`. O notebook 04 é o mais demorado, por causa do `GridSearchCV` da Random Forest e do `RandomizedSearchCV` do XGBoost.
