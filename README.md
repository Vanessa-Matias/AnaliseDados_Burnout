# 📂 Projeto Acadêmico: Análise de Regressão e Bem-Estar Ocupacional

---

## 💡 Sobre o Projeto

Este projeto, desenvolvido para a disciplina de **Ciência de Dados** (Turma TADS044), tem como objetivo principal aplicar técnicas de **Regressão** para modelar e prever o **Score de Equilíbrio entre Vida Pessoal e Profissional** de trabalhadores.

Utilizando um *dataset* sobre o impacto do trabalho remoto pós-pandemia, a análise visa determinar o poder preditivo de variáveis estruturais (idade, cargo, horas de trabalho e modalidade de trabalho) sobre uma medida de bem-estar subjetivo.

### 🎯 Conclusão Chave

Os resultados de Machine Learning obtidos (R² negativo em todos os modelos) indicam que o bem-estar e o equilíbrio profissional são fenômenos complexos, **pouco previsíveis** por fatores estruturais e demográficos. A análise aponta para a necessidade de incluir variáveis contextuais e qualitativas (como cultura da empresa e suporte gerencial) para uma modelagem mais eficaz.
* **Fonte de Dados (Dataset):** O conjunto de dados (`post_pandemic_remote_work_health_impact_2025.csv`) foi obtido no **Kaggle** e consiste em uma pesquisa simulada de 3157 participantes.
* **Link da Fonte:** [Post Pandemic Remote Work Health Impact (Kaggle)](https://www.kaggle.com/code/devraai/postpandemic-remote-work-burnout-analysis?select=post_pandemic_remote_work_health_impact_2025.csv)
---

## 🛠️ Como Rodar na Sua Máquina (Ambiente Colab/Jupyter)

Este projeto foi desenvolvido e é melhor visualizado como um **Jupyter Notebook** (formato `.ipynb`).

### Pré-requisitos

Certifique-se de ter as seguintes bibliotecas instaladas no seu ambiente Python:

```bash
pip install pandas numpy scikit-learn xgboost matplotlib
````

## Passo a Passo
* Baixar o Projeto: Clone este repositório para sua máquina local.

* Obter os Dados: O arquivo de dados (post_pandemic_remote_work_health_impact_2025.csv) está incluso no repositório.

## Ambiente Colab:

* Abra o Google Colab e use a opção Upload Notebook (Carregar Notebook) para abrir o arquivo Burnout.ipynb.

* Na Célula 1A do Notebook, certifique-se de que o Google Drive está montado corretamente (necessário para carregar o arquivo CSV).
 ```bash
from google.colab import drive
drive.mount('/content/drive')
````
* Execute todas as células em sequência para replicar o pipeline completo: carregamento, pré-processamento (engenharia de features, One-Hot Encoding), treinamento dos modelos de Regressão e visualização dos resultados.
