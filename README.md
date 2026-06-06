# iFood Case - NYC Taxi Data Engineering Pipeline

## Visão Geral

Este projeto implementa um pipeline de engenharia de dados para os dados de corridas de táxis de Nova York. O fluxo cobre:

- ingestão dos arquivos Parquet originais para um volume de raw data (Landing Zone)
- carregamento dos dados brutos na camada Bronze (Delta Lake)
- limpeza e padronização dos dados na camada Silver
- unificação dos dados em uma tabela Gold para análise

O pipeline foi organizado como um notebook em `src/nyc_taxi_data_engineering_pipeline.ipynb`.

## Estrutura do Projeto

- `README.md` - documentação do projeto
- `requirements.txt` - arquivo para dependências (não preenchido neste repositório)
- `src/nyc_taxi_data_engineering_pipeline.ipynb` - notebook com pipeline de dados

## Pré-requisitos

Para executar o pipeline, você precisa de um ambiente Python com suporte a Spark e packages como:

- `pyspark`
- `requests`
- `pandas`

> Observação: o notebook assume que existe um objeto Spark ativo (`spark`). O ambiente ideal é um cluster Databricks ou outro ambiente compatível com Spark e Delta Lake.

## Como Executar

1. importe o notebook `src/nyc_taxi_data_engineering_pipeline.ipynb` no databricks.
2. Garanta que um cluster ou sessão Spark esteja ativo.
3. Execute as células na ordem apresentada:
   1. Configuração do catálogo, schemas e volume
   2. Download dos arquivos raw para a Landing Zone
   3. Ingestão na camada Bronze
   4. Tratamento e armazenagem na camada Silver
   5. Unificação e geração da camada Gold


## O que o código faz em cada etapa

### 1. Configuração do ambiente do Data Lake

- cria um catálogo chamado `nyc_transportation`
- cria schemas Delta para as camadas Bronze, Silver e Gold
- cria um volume de raw data (`nyc_taxi_raw_files`) para armazenar os arquivos de entrada

### 2. Download dos arquivos originais (Landing Zone)

- baixa os arquivos Parquet de `yellow_tripdata` e `green_tripdata` para os meses de janeiro a maio de 2023
- salva os arquivos no volume definido como Landing Zone
- evita downloads repetidos quando os arquivos já existem

### 3. Camada Bronze

- lê todos os arquivos baixados no volume
- aplica transformação básica para extração das colunas `year` e `month`
- salva os dados brutos em tabelas Delta particionadas por ano e mês
- cria duas tabelas Bronze separadas:
  - `nyc_transportation.nyc_taxi_bronze.yellow_taxi_raw`
  - `nyc_transportation.nyc_taxi_bronze.green_taxi_raw`

### 4. Camada Silver

- lê as tabelas Bronze e padroniza o schema de cada tipo de táxi
- converte os dados para tipos apropriados (`string`, `integer`, `decimal`)
- aplica filtros de qualidade:
  - remove linhas com `pickup_datetime`, `dropoff_datetime` ou `total_amount` nulos
  - remove valores monetários menores ou iguais a zero
  - remove registros com `dropoff_datetime` anterior ao `pickup_datetime`
  - remove `passenger_count` inválidos
- salva tabelas limpas e particionadas por ano e mês

### 5. Camada Gold

- lê as tabelas Silver de Yellow e Green Taxi
- adiciona uma coluna `taxi_type` para identificar a origem de cada viagem
- unifica os dados em uma única tabela Gold:
  - `nyc_transportation.nyc_taxi_gold.all_taxi_trips`
- salva a tabela Gold particionada por `year`, `month` e `taxi_type`

## Resultado Esperado

Ao final da execução, o pipeline deve entregar:

- arquivos raw salvos na Landing Zone
- tabelas Bronze com dados brutos carregados
- tabelas Silver com dados limpos e padronizados
- tabela Gold unificada pronta para análises e consumo downstream

## Observações

- Este notebook é um exemplo de pipeline de ETL/ELT com as camadas Bronze, Silver e Gold.
- Caso o volume Unity Catalog não esteja disponível, ajuste o caminho do `volume_path` e a leitura/escrita dos arquivos.
- O notebook pode ser adaptado para outros períodos ou para ingestão incremental.

## Respostas do Desafio

Para obter as respostas das perguntas do desafio, execute o código SQL presente no notebook `analysis/answers.ipynb`. Esse notebook contém as consultas e análises construídas a partir das tabelas geradas pelo pipeline.
