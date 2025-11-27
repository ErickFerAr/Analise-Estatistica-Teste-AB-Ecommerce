🚀 Projeto de Análise de Teste A/B em E-commerce
Este projeto foca na análise e priorização de hipóteses de negócios, seguida pela avaliação de um Teste A/B em um website de comércio eletrónico. O objetivo é determinar se as alterações implementadas no Grupo B resultaram em melhorias estatisticamente significativas nas principais métricas de negócio (Taxa de Conversão e Tamanho Médio do Pedido).

🎯 Objetivos do Projeto
Priorização de Hipóteses: Utilizar os frameworks ICE e RICE para classificar e selecionar as hipóteses com maior potencial de impacto.

Pré-processamento e Limpeza: Tratar os dados do Teste A/B, identificando e removendo utilizadores que participaram em ambos os grupos, e filtrando pedidos e utilizadores anómalos (outliers).

Análise Acumulada: Visualizar a receita acumulada e a taxa de conversão ao longo do tempo para identificar tendências e anomalias.

Avaliação Estatística: Aplicar o Teste de Mann-Whitney (U de Wilcoxon) para verificar a diferença estatística entre os grupos A e B.

Decisão de Negócio: Recomendar a decisão apropriada (parar, continuar ou declarar inconclusivo) com base na significância estatística.

🛠️ Tecnologias e Ferramentas
O projeto foi desenvolvido usando as seguintes ferramentas e bibliotecas Python:

Python

Pandas: Manipulação e processamento de dados.

NumPy: Suporte a operações numéricas.

Matplotlib / Seaborn: Visualização de dados (gráficos de dispersão, gráficos acumulados).

SciPy (stats): Implementação do Teste de Mann-Whitney para significância estatística.

📂 Estrutura de Dados

A análise utiliza três ficheiros CSV, cada um contendo dados essenciais para as diferentes fases do projeto:

hypotheses_us.csv: Lista de 9 hipóteses com pontuações para Reach, Impact, Confidence e Effort (RICE/ICE).
orders_us.csv: Dados detalhados de pedidos: transactionId, visitorId, date, revenue, e o grupo do teste (group).
visits_us.csv: Dados de visitas por data e grupo: date, group, visits.


⚙️ Metodologia e Passos Chave
1. Priorização de Hipóteses
As hipóteses foram pontuadas e priorizadas usando RICE e ICE. A diferença principal é a inclusão do fator Reach (Alcance) no RICE.

2. Tratamento de Outliers
Para garantir a validade dos testes estatísticos, foram identificados e removidos:

Utilizadores Sujos: Clientes que efetuaram pedidos nos grupos A e B.

Outliers de Pedidos: Pedidos com receita acima do 99º percentil (valor anómalo) e utilizadores que efetuaram 3 ou mais pedidos (99º percentil).

3. Análise Estatística
O Teste de Mann-Whitney foi aplicado aos dados limpos para comparar as métricas entre o Grupo A (Controle) e o Grupo B (Experiência):

📈Recomendação Final

Parar o teste A/B e implementar as alterações do Grupo B para todos os utilizadores. A evidência estatística comprova que as alterações resultaram numa melhoria significativa na Taxa de Conversão, a métrica de maior importância para o negócio. Não houve prejuízo para o Tamanho Médio do Pedido.