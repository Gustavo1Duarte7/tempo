Data Cleaning & EDA: Dataset "Tempo"
Este repositório contém um Jupyter Notebook focado na limpeza e tratamento de dados de um dataset meteorológico (tempo.csv). O objetivo principal foi transformar dados brutos e inconsistentes num conjunto de dados estruturado e pronto para análise ou machine learning.

📌 Problemas Identificados
Ao carregar o dataset, foram identificados os seguintes problemas que precisavam de correção:

Aparencia: Existência de uma categoria inválida ("menos").

Temperatura: Presença de um outlier extremo (1220), fora do intervalo lógico de -130 a 130.

Umidade: Presença de valor fora do intervalo (0-100) e valores nulos (NaN).

Vento: Valores nulos e dados inconsistentes.

🛠️ Tecnologias Utilizadas
Python 3

Pandas: Para manipulação e tratamento das tabelas.

Seaborn: Para visualização e análise estatística inicial.

Statistics: Para cálculos de tendência central (mediana e moda).

🚀 Etapas de Limpeza Realizadas
1. Tratamento de Dados Categóricos
Aparência: A categoria inconsistente "menos" foi substituída pela moda do conjunto ("chuva"), garantindo a padronização conforme o domínio do problema (sol, nublado, chuva).

Vento: Valores nulos e inconsistentes foram preenchidos com a moda ("FALSO").

2. Tratamento de Dados Numéricos
Temperatura: Identificámos um valor de 1220. Aplicámos o tratamento de substituição pela mediana (73.5), que é menos sensível a valores extremos.

Umidade: Valores acima de 100 e valores nulos foram corrigidos utilizando a mediana (85.5) para manter a distribuição estatística.

3. Verificação Final
Execução de isnull().sum() para garantir que nenhum valor nulo permaneceu no dataframe.

Verificação dos intervalos de valores para assegurar que todos os dados estão dentro dos limites lógicos definidos.

📊 Resultado Final
O dataframe final apresenta 14 registos limpos, com tipos de dados corretos e sem valores ausentes, permitindo uma análise fiável sobre as condições que levam à decisão de "Jogar" (sim/nao).
