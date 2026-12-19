# Pandas vs Polars vs DuckDB — Benchmarks

Repositório de benchmarks comparando **Pandas**, **Polars** (*eager* e *lazy*) e **DuckDB** em operações analíticas, medindo tempo de execução, CPU, memória (RSS), throughput, escalabilidade e correção.

O projeto é dividido em duas frentes principais:
- **Benchmark A — Processamento em memória:** operações analíticas sobre dados já carregados/materializados em RAM ([especificação](Benchmark_A_Processamento_em_Memoria.md)).
- **Benchmark B — Processamento em disco:** leitura completa/seletiva, consultas diretas sobre CSV/Parquet, persistência e atualização em disco ([especificação](Benchmark_B_Processamento_em_Disco.md)).

---

## Estrutura do projeto

```text
pandas_polars_duckdb_benchmarks/
├── Benchmark_A_Processamento_em_Memoria.md   # Especificação completa do Benchmark A
├── Benchmark_B_Processamento_em_Disco.md     # Especificação completa do Benchmark B
├── README.md                                 # Visão geral e instruções de execução
├── .gitignore
├── teste_colab.ipynb                         # Verificação rápida de conexão/ambiente no Colab
├── benchmark_a/                              # Benchmark A — Processamento em Memória (concluído)
│   ├── 00_setup_e_dados.ipynb                # Setup, metadados, bench_utils.py e geração sintética
│   ├── 01_bench_a1_a4.ipynb                  # A1 (Load), A2 (Filtros), A3 (GROUP BY), A4 (JOINs)
│   ├── 02_bench_a5_a8.ipynb                  # A5 (Sort), A6 (Limpeza/Pipeline), A7 (Mutações), A8 (Threads)
│   ├── 03_analise_graficos.ipynb             # Consolidação CSV, resumo estatístico e 7 gráficos Plotly
│   ├── charts/                               # 7 gráficos PNG em alta resolução (2x Retina)
│   └── RELATORIO_BENCHMARK_A.md              # Relatório sumário (com gráficos embutidos) e conclusões
└── benchmark_b/                              # Benchmark B — Processamento em Disco (concluído)
    ├── 00_setup_e_dados.ipynb                # Setup, velocidade de disco, bench_b_utils.py e arquivos CSV/Parquet
    ├── 01_bench_b1_b4.ipynb                  # B1 (Leitura), B2 (Seletiva), B3 (Filtros), B4 (GROUP BY em disco)
    ├── 02_bench_b5_b8.ipynb                  # B5 (JOINs), B6 (Sort), B7 (Pipeline ETL), B8 (Escrita CSV/Snappy/Zstd)
    ├── 03_bench_b9_b11.ipynb                 # B9 (UPDATE .duckdb vs regravação), B10 (Cache), B11 (Spill até 5M)
    ├── 04_analise_graficos.ipynb             # Consolidação CSV e 9 gráficos interativos em Plotly
    ├── charts/                               # 9 gráficos PNG em alta resolução (2x Retina)
    └── RELATORIO_BENCHMARK_B.md              # Relatório sumário (com gráficos embutidos) e conclusões
```

---

## Como executar o Benchmark A no Google Colab

Os notebooks foram estruturados em modo modular com armazenamento híbrido:
- **Datasets sintéticos (`SEED = 42`)** ficam em `/content/bench_a/data/` (disco local rápido do Colab);
- **Módulo utilitário, metadados, CSVs de resultado e gráficos** são persistidos no Google Drive em `MyDrive/pandas_polars_duckdb_benchmarks/bench_a/`.

### Ordem de execução
1. Abra `benchmark_a/00_setup_e_dados.ipynb`, conecte ao kernel do Colab (**Select Kernel > Colab > Auto Connect**) e execute **Run All**.
2. Execute `benchmark_a/01_bench_a1_a4.ipynb` (gera `results_a1_a4.csv`).
3. Execute `benchmark_a/02_bench_a5_a8.ipynb` (gera `results_a5_a8.csv`).
4. Execute `benchmark_a/03_analise_graficos.ipynb` para consolidar `results_benchmark_a.csv`, `summary_benchmark_a.csv` e gerar os 7 gráficos interativos em Plotly (`charts/`).

> Caso o runtime do Colab reinicie entre um notebook e outro, os notebooks `01` e `02` recuperam `bench_utils.py` do Drive e regeneram automaticamente os dados em `/content` com a mesma seed.

---

## Padrão de registro dos resultados

Cada repetição medida é gravada em CSV com o schema:

```text
test_name, tool, mode, rows, repetition, elapsed_s, cpu_avg_pct, cpu_peak_pct, rss_peak_mb, output_rows, correctness, notes
```

---

## Conclusões do Benchmark A (Processamento em Memória)

Executado no Google Colab (`Intel Xeon @ 2.20GHz`, **2 vCPUs**, **12,67 GB RAM**, Python `3.13.18`, `Pandas 2.2.3`, `Polars 1.35.2`, `DuckDB 1.3.2`) com **4.060 medições** em **36 cenários (`A1–A8`)** e **100% de correção** nos volumes de `500` até `1.000.000` linhas.

### Principais resultados em `1.000.000` linhas (mediana)

| Operação | Pandas | Polars (melhor) | DuckDB | Destaque |
|---|---:|---:|---:|---|
| **A1 · Leitura Parquet** | `447,2 ms` | **`104,2 ms`** *(lazy)* | `632,7 ms` | Polars `4,3×` Pandas (`6,1×` mais rápido que CSV) |
| **A2 · Filtro 50% + Projeção** | `110,9 ms` | **`7,5 ms`** *(lazy)* | `45,9 ms` | Pushdown do Polars Lazy (`14,8×` Pandas) |
| **A3 · `GROUP BY` (3 chaves)** | `262,6 ms` | `99,5 ms` *(lazy)* | **`77,4 ms`** | DuckDB vence (`3,4×` Pandas) com menor RSS (`285 MB` no A8) |
| **A3 · Soma mês × região** | `5,40 s` | `275,1 ms` *(eager)* | **`273,0 ms`** | DuckDB e Polars **~20×** mais rápidos que Pandas |
| **A4 · `INNER JOIN` 1:1 (grande × grande)** | `429,8 ms` | `587,0 ms` *(eager)* | **`397,4 ms`** | DuckDB vence no JOIN pesado 1:1 |
| **A4 · `LEFT JOIN` 1:N (grande × pequena)** | `151,5 ms` | **`36,2 ms`** *(eager)* | `655,7 ms` | Polars `4,2×` Pandas / `18×` DuckDB |
| **A5 · Ordenação numérica** | `1,16 s` | **`307,0 ms`** *(eager)* | `744,4 ms` | Polars `3,8×` Pandas |
| **A6 · Pipeline completo (6 etapas)** | `1,28 s` | **`233,6 ms`** *(lazy)* | `980,5 ms` | Polars Lazy `1,9×` Eager / `5,5×` Pandas |
| **A8 · Paralelismo (`1T → 2T`)** | `1T` fixo | até **`1,49×`** *(JOIN)* | até **`1,33×`** *(GROUP BY)* | Ganho claro mesmo com apenas 2 vCPUs |

![Visão Executiva — Tempo Mediano por Operação (Benchmark A)](benchmark_a/charts/07_heatmap_visao_geral.png)

![Speedup vs. Pandas por Operação (Benchmark A)](benchmark_a/charts/04_speedup_por_operacao.png)

### Síntese (sem vencedor universal)
- **Polars** teve o melhor desempenho geral em fluxos de DataFrame (1º lugar em **28 das 32** operações de A1–A7: `16` em Lazy, `12` em Eager), beneficiado por memória colunar *zero-copy* e otimização de planos no modo **Lazy** (`+90%` no pipeline de 6 etapas e `+137%` em filtro + projeção frente ao Eager).
- **DuckDB** se destacou em **agregações SQL (`GROUP BY`)** e no **`INNER JOIN` 1:1 grande × grande**, além de registrar o **menor pico de RSS isolado** em `GROUP BY` (`285 MB`) e `JOIN` (`396 MB`) no A8. Em operações que devolvem todas as 11 colunas de `1M` de linhas via `.fetch_arrow_table()` (ex.: filtro 90% e A7), o custo de materialização penaliza o tempo total.
- **Pandas** permaneceu competitivo em `500` linhas e em `INNER JOIN` `1:N` (`298 ms`), mas ficou atrás em operações intensivas de texto/data (`5,40 s` em mês × região) e ordenação por ser majoritariamente single-thread.
- **Limitações:** resultados obtidos em runtime de **2 vCPUs** até **`1M` linhas**; em máquinas com mais núcleos e volumes de `5M–10M`, a vantagem multi-thread de Polars e DuckDB tende a crescer.

Para todas as tabelas detalhadas de A1–A8 e metadados do ambiente, consulte [benchmark_a/RELATORIO_BENCHMARK_A.md](benchmark_a/RELATORIO_BENCHMARK_A.md).

---

## Conclusões do Benchmark B (Processamento em Disco)

Executado no Google Colab (`Intel Xeon @ 2.20GHz`, **2 vCPUs**, **12,67 GB RAM**, disco `/content` medido em **98 MB/s escrita / 1.456 MB/s leitura**) com **3.061 medições** em **27 cenários (`B1–B11`)**, **100% de correção** nas 3.060 execuções normais e **1 OOM controlado** do Pandas em `5M` linhas sob limite de `3 GB`.

### Principais resultados em `1.000.000` linhas (Parquet) e estresse `5M`

| Workload | Pandas | Polars (melhor) | DuckDB | Destaque |
|---|---:|---:|---:|---|
| **B1 · Leitura completa Parquet** | `1,62 s` | **`111,4 ms`** *(eager)* | `293,6 ms` *(Arrow)* | Polars `14,5×` Pandas · DuckDB menor RSS (`262 MB`) |
| **B2 · Leitura seletiva (3/11 cols)** | `72,1 ms` | **`25,8 ms`** *(lazy)* | `39,6 ms` | *Projection pushdown*: ganho de `4,2×` a `22,4×` sobre B1 |
| **B3 · Filtro 50% + Projeção 3 cols** | `236,1 ms` | **`48,2 ms`** *(lazy)* | `122,6 ms` *(Arrow)* | Polars `4,9×` Pandas |
| **B4 · `GROUP BY` 3 chaves (Parquet)** | `398,3 ms` | `116,0 ms` *(lazy)* | **`75,9 ms`** | **DuckDB vence 5/5 em Parquet** (contagem em `7,8 ms`!) |
| **B5 · `INNER JOIN` 1:1 (Parquet)** | `903,9 ms` | `649,9 ms` *(lazy)* | **`485,2 ms`** | DuckDB vence 1:1 pesado · Polars vence 1:N (`181–245 ms`) |
| **B7 · Pipeline ETL completo (E2E)** | `2,86 s` | **`607,8 ms`** *(eager)* | `984,8 ms` *(`COPY`)* | Polars `4,7×` Pandas (`1,65M linhas/s`) |
| **B8 · Escrita CSV / Snappy / Zstd** | `9,55 s / 1,59 s / 1,85 s` | **`919 / 446 / 867 ms`** | `1,46 s / 864 ms / 1,10 s` | Zstd reduz `4,6×` vs. CSV (`18,1 MB` vs. `83,8 MB`) |
| **B9 · `DELETE` / `UPDATE 50%` persistente** | `1,82 s / 1,46 s` *(rewr.)* | `386 / 450 ms` *(rewr.)* | **`124 / 329 ms`** *(`.duckdb`)* | DuckDB persistente + consulta pós-UPDATE em `33,5 ms` |
| **B11 · Agregação em `5M` linhas** | `2,77 s` (`737 MB`) | **`218,3 ms`** (`234 MB`) | `248,4 ms` (**`159 MB`**) | DuckDB mantém RSS constante (`153→157→159 MB`) |
| **B11 · Sort + Escrita em `5M` linhas** | **`OOM`** *(`RLIMIT_AS=3GB` virtual)* | **`5,61 s`** (`1.776 MB` RSS) | `84,78 s` (**`732 MB` RSS + `626 MB` spill**) | Estratégias de memória distintas (não é teto equivalente de RAM) |

![Teste B2 — Projection Pushdown: 11 Colunas vs. 3 Colunas](benchmark_b/charts/02_leitura_seletiva_csv_vs_parquet.png)

![B11 — Escalabilidade sob Diferentes Estratégias de Controle de Memória](benchmark_b/charts/09_escalabilidade_spill_ruptura.png)

### Síntese (sem vencedor absoluto)
- **Parquet é decisivo:** reduz espaço em `3,5×–4,6×` e acelera consultas seletivas e agregações em até `22,4×–100×` frente ao CSV.
- **DuckDB** destacou-se em agregações SQL diretas sobre Parquet (`5/5` no B4), `INNER JOIN 1:1` (`B5`), mutações transacionais em banco `.duckdb` persistente (`B9`, arquitetura distinta de regravação de arquivo) e controle explícito de memória com *spill-to-disk* (`626 MB` no sort de `5M` sob `memory_limit = 384 MB`).
- **Polars** apresentou resultados fortes em leitura completa/seletiva (`B1–B2`), filtros diretos (`B3`), consultas sobre CSV (`5/5` no B4 CSV), sort em disco (`B6`), pipeline ETL end-to-end (`B7`) e escrita em todos os formatos (`B8`).
- **Evite `to_pandas` em resultados grandes:** converter `1M` de linhas do DuckDB para Pandas aumentou o tempo em até `6,5×` (B1) e `2,6×` (B5).
- **Notas metodológicas e OOM:** os mecanismos de memória no B11 não são equivalentes (`RLIMIT_AS` virtual no Pandas vs. `memory_limit` interno no DuckDB vs. `Lazy/Streaming` no Polars), o cenário de cache frio no B10 é aproximado (`POSIX_FADV_DONTNEED`), RSS/CPU são estimativas amostradas a cada `~20 ms`, e a falha `OOM` do Pandas em `5M` linhas está documentada em detalhes no relatório formal.

Para todas as tabelas detalhadas de B1–B11, limitações metodológicas, registro de OOM/falhas e os 9 gráficos em alta resolução, consulte [benchmark_b/RELATORIO_BENCHMARK_B.md](benchmark_b/RELATORIO_BENCHMARK_B.md).
