# Samuel Figueiredo

**Engenheiro de dados em formação | Python, PySpark, SQL e AWS**

Construo pipelines que levam dados de APIs e sistemas até tabelas prontas para análise. Sou cofundador da [SyrData](https://syrdata.com.br), onde respondo por toda a engenharia de dados, e trabalho com dados e analytics na IN10 Tecnologia. Curso Engenharia de Software no Unileste.

Tenho interesse em engenharia de dados no setor financeiro.

### Projeto principal: SyrData

A [SyrData](https://syrdata.com.br) conecta empresas a especialistas de dados. O especialista escreve só a transformação e o dashboard; a plataforma valida, processa, guarda e publica os dados no Power BI, com os clientes isolados entre si.

Projetei e construí a infraestrutura de dados na AWS:

- **Processamento:** Python e Polars no ECS Fargate, com carga incremental em tabelas Apache Iceberg
- **Orquestração:** Step Functions, EventBridge e Lambda
- **Infraestrutura como código:** 44 módulos Terraform e publicação pelo GitHub Actions
- **Qualidade:** mais de 4.000 testes automatizados
- **Segurança:** permissões, banco de dados e repositório separados por projeto

O frontend e o backend são do meu sócio, [Yan Vieira](https://github.com/yanrogerfv).

**[Leia o estudo de caso, com a arquitetura e as decisões técnicas](https://github.com/SamuelF15/syrdata-estudo-de-caso)**

### Na IN10

- **Ingestão e orquestração:** coleta com Airbyte e agendamento com Apache Airflow
- **Processamento:** PySpark no EMR Serverless
- **Data lake na AWS:** camadas raw, curated e gold no S3, com Glue Catalog e consultas no Athena
- **Entrega:** modelagem em SQL e painéis no Power BI

### Outros projetos

| Projeto | O que mostra | Tecnologias |
|---|---|---|
| [1 bilhão de linhas](https://github.com/SamuelF15/1_bilhao_de_linhas) | A mesma agregação de 107 s para 0,84 s em 100 milhões de linhas | Python, DuckDB, Parquet |
| [API de produtos](https://github.com/SamuelF15/Crud_Mercado_Livre) | API REST com validação, testes e interface web | FastAPI, PostgreSQL, Docker |
| [Análise com Spark](https://github.com/SamuelF15/Desafios_Spark) | Perguntas de negócio respondidas com DataFrames e Spark SQL | PySpark, Spark SQL |

O código da IN10 e da SyrData fica em repositórios privados.

### Contato

[LinkedIn](https://www.linkedin.com/in/samuel-figueiredo-008b28275) | Coronel Fabriciano, MG
