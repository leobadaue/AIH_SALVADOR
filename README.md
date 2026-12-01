# Produção Hospitalar e Valores Aprovados pelo SUS em Salvador (1º Semestre de 2024)

**Disciplina:** Análises de Negócios com Uso de Big Data (AV3)

**Integrantes:**
- CAMILA LACERDA BARBOSA
- DEIVSON LAUREANO VIEIRA PIRES
- LEONARDO DA SILVA BADAUÊ
- LUCAS KELVIM SILVA CASTRO
- WENDEL SANTOS MUNIZ
- YAN MOTA ESQUIVEL DAS NEVES

---

## 1. Pergunta Central e Objetivo Geral

**Pergunta central:** Como se distribuíram as AIHs processadas e os valores aprovados pelo SUS entre os grupos de estabelecimentos de Salvador de janeiro a junho de 2024, e qual foi o impacto da alta complexidade e dos atendimentos a moradores de outros municípios sobre os volumes e recursos financeiros da rede?

**Objetivo geral:** Analisar a distribuição do volume de internações (AIHs) e dos recursos financeiros aprovados pelo SUS em Salvador no 1º semestre de 2024, comparando grupos de natureza jurídica e avaliando o impacto estatístico e financeiro da alta complexidade e do atendimento a pacientes residentes em outros municípios.

---

## 2. Fonte dos Dados e Recorte

- **Origem:** Sistema de Informações Hospitalares do SUS (SIH/SUS) — Dados Abertos do Ministério da Saúde
- **Portal do dataset:** https://dadosabertos.saude.gov.br/dataset/sih_producao_hospitalar
- **Link direto do arquivo compactado (266 MB):** https://s3.sa-east-1.amazonaws.com/ckan.saude.gov.br/saes/drac/SIH_Pprocedimento_Hosp/csv/sih_procedimentos_hospitalares_sus_2024_csv.zip
- **Dicionário de dados:** https://s3.sa-east-1.amazonaws.com/ckan.saude.gov.br/saes/drac/pdf/SIH_prod_procedimentos_hospitalares_SUS.pdf
- **Data de acesso:** 30/11/2026

### Arquivos CSV utilizados

Dentro do arquivo `sih_procedimentos_hospitalares_sus_2024_csv.zip`, são lidos os seis arquivos referentes ao 1º semestre de 2024 (separador `;`, separador decimal `,`, `CNES` e `CNPJ` como texto):

1. `sih_procedimentos_hospitalares_sus_jan_2024.csv`
2. `sih_procedimentos_hospitalares_sus_fev_2024.csv`
3. `sih_procedimentos_hospitalares_sus_mar_2024.csv`
4. `sih_procedimentos_hospitalares_sus_abr_2024.csv`
5. `sih_procedimentos_hospitalares_sus_mai_2024.csv`
6. `sih_procedimentos_hospitalares_sus_jun_2024.csv`

### Volumetria do recorte

| Métrica | Valor |
| :--- | ---: |
| Tamanho do arquivo ZIP oficial | 266,1 MB (266.101.998 bytes / 253,77 MiB) |
| Bytes descompactados (6 CSVs) | 859.694.413 bytes |
| Linhas lidas no Brasil (6 CSVs) | 2.727.557 |
| Linhas filtradas para Salvador (`IBGE == 292740`) | 51.775 |
| Colunas de origem | 16 |
| Base tratada em Parquet (`salvador_2024s1.parquet`) | 978.502 bytes (19 colunas) |

### Justificativa do recorte e limitações

O recorte de seis meses (janeiro a junho de 2024) fornece volume suficiente para comparar os grupos de natureza jurídica, a participação da alta complexidade e o fluxo de pacientes residentes fora de Salvador, mantendo o processamento viável em memória em ambiente local e no Google Colab.

Principais limitações metodológicas do conjunto de dados:
- `ANO_MES` representa a competência de processamento/faturamento da AIH, e não necessariamente a data exata de internação ou alta.
- Os registros representam AIHs aprovadas (ou procedimentos consolidados por AIH), não correspondendo diretamente a pacientes únicos (um mesmo paciente pode ter múltiplas AIHs no período).
- `VALOR` refere-se ao valor aprovado segundo a tabela de procedimentos do SUS, não refletindo o custo hospitalar real nem eventuais glosas ou complementações locais.
- O conjunto não contém variáveis de capacidade instalada, número de leitos, taxa de ocupação ou tempo de permanência.
- O recorte semestral impede a avaliação de sazonalidade anual completa (2º semestre não incluído).

---

## 3. Estrutura do Repositório e Artefatos Gerados

```text
.
├── README.md
├── requirements.txt
├── .gitignore
├── data/
│   └── .gitkeep
├── notebooks/
│   ├── 01_ingestao_e_tratamento.ipynb
│   └── 02_analise_estatistica.ipynb
└── outputs/
    ├── tabelas/
    │   ├── 00_diagnostico_qualidade.csv
    │   ├── 01_resumo_natureza_juridica.csv
    │   ├── 02_resumo_complexidade.csv
    │   ├── 03_resumo_residencia.csv
    │   ├── 04_top_estabelecimentos_pareto.csv
    │   └── 05_testes_estatisticos.csv
    └── graficos/
        ├── 01_aihs_e_valor_mensal.png
        ├── 02_distribuicao_normalizacao.png
        ├── 03_comparativo_volume_valor.png
        ├── 04_pareto_estabelecimentos.png
        └── 05_boxplots_valor_medio.png
```

### Mapeamento de arquivos gerados por notebook

**`notebooks/01_ingestao_e_tratamento.ipynb`**
- `data/sih_2024.zip` — download oficial do SIH/SUS 2024 (ignorado pelo Git).
- `data/salvador_2024s1.parquet` — base filtrada para Salvador e tratada para consumo do notebook 02 (ignorado pelo Git).
- `outputs/tabelas/00_diagnostico_qualidade.csv` — resumo da auditoria de qualidade antes do tratamento.

**`notebooks/02_analise_estatistica.ipynb`**
- Tabelas em `outputs/tabelas/`:
  - `01_resumo_natureza_juridica.csv`
  - `02_resumo_complexidade.csv`
  - `03_resumo_residencia.csv`
  - `04_top_estabelecimentos_pareto.csv`
  - `05_testes_estatisticos.csv`
- Gráficos em `outputs/graficos/` (150 dpi):
  - `01_aihs_e_valor_mensal.png`
  - `02_distribuicao_normalizacao.png`
  - `03_comparativo_volume_valor.png`
  - `04_pareto_estabelecimentos.png`
  - `05_boxplots_valor_medio.png`

---

## 4. Ambiente de Execução e Passo a Passo

- **Python:** 3.12 ou superior (validado em Python 3.14.10)
- **Bibliotecas:** versões exatas fixadas em `requirements.txt` (`pandas==3.1.2`, `numpy==2.5.5`, `scipy==1.18.1`, `matplotlib==3.11.2`, `pyarrow==26.0.1`, `jupyter==1.1.1`).

Os notebooks devem ser executados rigorosamente na ordem **`01_ingestao_e_tratamento.ipynb` → `02_analise_estatistica.ipynb`**.

### Execução local

1. Crie e ative o ambiente virtual na raiz do repositório:
   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```
   *(No Windows PowerShell: `.venv\Scripts\Activate.ps1`)*

2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```

3. Inicie o Jupyter e execute os notebooks em sequência (`01` e depois `02`):
   ```bash
   jupyter notebook
   ```

### Execução no Google Colab

1. Clone o repositório na sessão do Colab (ou faça upload da pasta do projeto no Google Drive e monte o Drive com `drive.mount`):
   ```bash
   !git clone https://github.com/leobadaue/AIH_SALVADOR.git
   %cd AIH_SALVADOR
   ```
2. Instale apenas as dependências faltantes caso necessário (Colab já inclui a maioria das bibliotecas listadas em `requirements.txt`):
   ```bash
   !pip install -q pyarrow scipy pandas numpy matplotlib
   ```
3. Abra `notebooks/01_ingestao_e_tratamento.ipynb` e execute todas as células para baixar `data/sih_2024.zip` e gerar `data/salvador_2024s1.parquet`.
4. Na mesma sessão (ou preservando a pasta `data/` no Drive), abra `notebooks/02_analise_estatistica.ipynb` e execute todas as células para gerar as tabelas em `outputs/tabelas/` e os gráficos em `outputs/graficos/`.
