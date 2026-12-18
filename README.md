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
└── benchmark_a/
    ├── 00_setup_e_dados.ipynb                # Setup, metadados, bench_utils.py e geração sintética
    ├── 01_bench_a1_a4.ipynb                  # A1 (Load), A2 (Filtros), A3 (GROUP BY), A4 (JOINs)
    ├── 02_bench_a5_a8.ipynb                  # A5 (Sort), A6 (Limpeza/Pipeline), A7 (Mutações), A8 (Threads)
    ├── 03_analise_graficos.ipynb             # Consolidação CSV, resumo estatístico e 6 gráficos
    └── RELATORIO_BENCHMARK_A.md              # Relatório sumário de configuração, testes e resultados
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
4. Execute `benchmark_a/03_analise_graficos.ipynb` para consolidar `results_benchmark_a.csv`, `summary_benchmark_a.csv` e gerar os 6 gráficos em `charts/`.

> Caso o runtime do Colab reinicie entre um notebook e outro, os notebooks `01` e `02` recuperam `bench_utils.py` do Drive e regeneram automaticamente os dados em `/content` com a mesma seed.

---

## Padrão de registro dos resultados

Cada repetição medida é gravada em CSV com o schema:

```text
test_name, tool, mode, rows, repetition, elapsed_s, cpu_avg_pct, cpu_peak_pct, rss_peak_mb, output_rows, correctness, notes
```

Para detalhes do ambiente registrado e resultados consolidados do Benchmark A, consulte [benchmark_a/RELATORIO_BENCHMARK_A.md](benchmark_a/RELATORIO_BENCHMARK_A.md).
