## Descrição
Crie um pipeline de ETL para processar dados de preços de criptomoedas. O objetivo é extrair dados de uma API pública, transformá-los para análise e carregá-los em um banco de dados para visualização e relatórios.

## Etapas do Projeto

### Extração (Extract)
* Colete dados de preços de criptomoedas de uma API pública, como a API da CoinGecko ou CoinMarketCap.
* Por exemplo, você pode coletar dados de preços, volume de negociação e outras métricas relevantes.

### Transformação (Transform)
* Limpe e prepare os dados: remova valores nulos, corrija tipos de dados e elimine duplicatas.
* Realize transformações, como cálculo de médias móveis, retornos diários, e volatilidade.
* Agregue os dados em diferentes períodos de tempo (ex: diário, semanal, mensal).

### Carregamento (Load)
* Carregue os dados transformados em um banco de dados relacional, como PostgreSQL.
* Configure tabelas adequadas para armazenar os dados transformados.

### Visualização e Análise
* Use uma ferramenta de visualização, como o Tableau ou Power BI, para criar dashboards que exibam métricas e insights chave.
* Alternativamente, você pode usar bibliotecas Python como Matplotlib ou Seaborn para criar gráficos e relatórios.

## Ferramentas e Bibliotecas
* **Pandas**: Para manipulação e transformação de dados.
* **SQLAlchemy**: Para interação com o banco de dados.
* **Requests**: Para chamar APIs REST.
* **Psycopg2** ou **pg8000**: Para conectar e interagir com PostgreSQL.
* **Matplotlib/Seaborn**: Para visualização de dados (opcional).
* **Airflow**: Para orquestração do pipeline de ETL (opcional).