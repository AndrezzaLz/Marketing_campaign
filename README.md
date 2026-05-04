**Customer Personality Analysis - EDA & Clustering**
**Objetivo do Projeto**
Este projeto tem como objetivo realizar a Análise Exploratória de Dados (AED), limpeza estrutural e segmentação de clientes. Através da linguagem Python, a análise busca identificar padrões de comportamento de compra e agrupar consumidores, fornecendo insights sobre a relação entre renda, recência e frequência de aquisições.

**Tecnologias e Bibliotecas**
Linguagem: Python
Manipulação e Análise de Dados: Pandas, NumPy  
Visualização Gráfica: Matplotlib, Seaborn  
Machine Learning e Estatística: Scikit-Learn (KMeans), SciPy (zscore)

**Metodologia Aplicada**
O desenvolvimento do projeto foi dividido em três grandes blocos focados em garantir a integridade dos dados e a precisão dos modelos:

1. Análise Exploratória de Dados (AED)

    Carregamento do dataset utilizando tabulações (\t) como separador. 
    Inspeção da estrutura de dados via métodos como .info() e .describe() para identificar tipos de variáveis, dados faltantes e características estatísticas básicas (média, mediana, quartis).  

2. Limpeza e Pré-processamento

    Seleção de Variáveis: O escopo de análise foi filtrado para colunas focadas na jornada do cliente: Compras com Desconto, Online, Catálogo, Loja Física, Visitas Mensais, Renda (Income) e Recência (Recency).  
    Tratamento de Dados: Remoção de valores nulos e exclusão de mais de 200 registros duplicados.  
    Validação Lógica: Filtragem de linhas para garantir a inexistência de dados quantitativos negativos.  
    Remoção de Outliers: Criação de uma função baseada no Intervalo Interquartil (IQR) aplicando um fator de 1.25 para limpar discrepâncias severas nas distribuições.  

3. Machine Learning: Clusterização

    Normalização: Os dados de frequência de compras foram centralizados e escalonados antes da modelagem.  
    Modelo K-Means: Segmentação da base de clientes em 3 clusters distintos (n_clusters=3).  
    Scoring e Anomalias: Cálculo de Z-Score para avaliar os desvios de cada ponto de dado dentro dos clusters, limpando outliers residuais.  
    Análise de Perfis: Cruzamento dos grupos gerados com a média de Renda e Recência para entender os padrões de atividade de clientes antigos vs. novos, e alto padrão vs. baixo padrão financeiro.
