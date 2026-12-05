# 📊 Acidentes de Trabalho no Brasil — Business Intelligence

Projeto de BI desenvolvido na disciplina de **Sistemas de Apoio à Decisão (SAD)** do curso de Sistemas de Informação da UFRPE.

A partir dos dados públicos da **CAT (Comunicação de Acidente de Trabalho) do INSS**, de julho de 2018 a setembro de 2020 (990.870 registros brutos e cerca de 881 mil após a limpeza), construí um pipeline ETL no Pentaho, um data warehouse no PostgreSQL em modelo estrela e um dashboard interativo no Power BI.

### 🔗 [Acessar o dashboard no Power BI](https://app.powerbi.com/view?r=eyJrIjoiYzk1Yjk5ZjctYjhkMC00OGY4LWExZjMtMTBkOGY3YmU1YjE5IiwidCI6ImE2Zjc0ZWZhLTM2NzQtNDQ5YS1hY2FlLWMwYTIzODYzNzUwNCJ9)

## 🛠️ Tecnologias

![Pentaho](https://img.shields.io/badge/Pentaho_PDI-005C8A?style=for-the-badge)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?style=for-the-badge)
![Power BI](https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge)

## 🎯 Objetivo

Transformar os dados brutos da CAT em informação para:

1. Identificar os agentes causadores de acidentes mais frequentes
2. Mapear as partes do corpo mais atingidas
3. Analisar os acidentes por natureza da lesão e tipo de acidente (típico, trajeto e doença)
4. Servir de base para medidas de prevenção e segurança do trabalho

## 🔄 Etapas do projeto

1. **Extração:** arquivos trimestrais da CAT baixados do portal dados.gov.br
2. **Tratamento e limpeza:** correção e padronização dos arquivos CSV (pasta `ETL/csv corrigido`)
3. **ETL no Pentaho PDI:** uma transformação para carregar cada dimensão e outra para a tabela fato (arquivos `.ktr`)
4. **Data warehouse no PostgreSQL:** modelagem dimensional em modelo estrela
5. **Dashboard no Power BI:** consultas OLAP e filtros por região, estado, cidade e período

## ⭐ Modelo estrela

```mermaid
erDiagram
    fato }o--|| dim_tempo : tempo_sk
    fato }o--|| dim_empregado : empregado_sk
    fato }o--|| dim_empresa : empresa_sk
    fato }o--|| dim_acidente : acidente_sk

    fato {
        int tempo_sk FK
        int empregado_sk FK
        int empresa_sk FK
        int acidente_sk FK
        int registro_ocorrencia
    }
    dim_tempo {
        int id_tempo PK
        date data
        int dia
        int mes
        int ano
        int trimestre
        int semestre
    }
    dim_empregado {
        int id_empregado PK
        string sexo
        string cbo_funcao
        string filiacao_de_segurado
        string especie_de_beneficio
    }
    dim_empresa {
        int id_empresa PK
        int cnae_codigo
        string cnae_categoria
        string emitente_cat
        string cidade
        string estado
    }
    dim_acidente {
        int id_acidente PK
        string agente_causador
        string natureza_lesao
        string obito
        string tipo_acidente
        string parte_corpo_atingida
    }
```

## 🔍 Principais achados

**Agentes causadores com mais acidentes**

| Agente causador | % dos acidentes |
|:--|--:|
| Máquinas | 8,5% |
| Motocicleta | 8,1% |
| Metal | 5,4% |
| Veículo | 4,9% |
| Chão – superfície útil | 4,5% |

**Partes do corpo mais atingidas**

| Parte do corpo | % dos acidentes |
|:--|--:|
| Dedo | 24,3% |
| Pé (exceto artelhos) | 8,3% |
| Mão (exceto punho) | 7,2% |
| Perna | 7,0% |
| Joelho | 5,0% |

**Outros pontos**

- A maioria dos acidentes acontece durante o próprio trabalho (77,7% são acidentes típicos)
- Cortes/lacerações (20,8%) e fraturas (17,3%) são as lesões mais comuns
- Técnicos de enfermagem (7,2%) e trabalhadores de linha de produção (5,2%) são as ocupações com mais acidentes
- 69% dos acidentes envolvem homens, e São Paulo concentra 36,6% dos registros
- No período, foram registradas mais de 3 mil mortes

## 📁 Estrutura do repositório

| Arquivo / pasta | Conteúdo |
|:--|:--|
| `ETL/` | Transformações do Pentaho (`dim_acidente`, `dim_empregado`, `dim_empresa`, `dim_tempo` e `fato`) |
| `ETL/csv corrigido/` | Arquivos da CAT já tratados, de jul/2018 a set/2020 |
| `Base de Dados.sql` | Script do data warehouse no PostgreSQL (tabelas e dados) |
| `OLAP.pbix` | Dashboard do Power BI |
| `Projeto_SAD.pdf` e `Projeto_SAD.pptx` | Apresentação do projeto |

## 💾 Fonte de dados

[Comunicação de Acidente de Trabalho – CAT (INSS) – dados.gov.br](https://dados.gov.br/dados/conjuntos-dados/inss-comunicacao-de-acidente-de-trabalho-cat1)
