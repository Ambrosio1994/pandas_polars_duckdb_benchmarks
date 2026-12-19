# Relatório Sumário — Benchmark B (Processamento em Disco)

> **Status:** **Concluído** — **3.061 medições** executadas no Google Colab em **27 cenários (`B1–B11`)**, com **100% de correção (`3.060/3.060` execuções normais válidas)** e **1 ponto de ruptura esperado (`OOM` do Pandas em `5.000.000` linhas sob teto de `3 GB` no teste B11)**.

---

## 1. O que foi feito

O **Benchmark B** ([especificação completa](../Benchmark_B_Processamento_em_Disco.md)) avalia o custo real de ler, consultar, filtrar, agregar, cruzar, ordenar, transformar, atualizar e persistir datasets armazenados em disco (**CSV**, **Parquet** `snappy`/`zstd` e banco **`.duckdb`**) comparando **Pandas**, **Polars** (*eager*, *lazy* e *streaming*) e **DuckDB**.

O experimento separa explicitamente dois modelos arquiteturais:
1. **Arquivo → consulta direta → resultado** (`scan_parquet`/`scan_csv` no Polars Lazy e SQL direto sobre arquivos no DuckDB, explorando *projection pushdown* e *predicate pushdown*);
2. **Arquivo → materialização completa em RAM → operação** (fluxo padrão do Pandas e conversões `to_pandas`).

---

## 2. Como configuramos

### Como interpretar os resultados
- **Fluxo end-to-end vs. kernels isolados:** os testes **B1–B7** medem o tempo **end-to-end do fluxo** sobre arquivos em disco (incluindo leitura, parsing, otimização, execução e materialização/conversão conforme o modo avaliado). Não representam uma comparação isolada de kernels em memória.
- **Separação de materialização:** `DuckDB (direct_arrow)` e `DuckDB (to_pandas)` são reportados separadamente para isolar o custo de conversão para DataFrame Pandas; `Polars Lazy Plan` (somente planejamento) é excluído de rankings de execução.
- **Métricas de CPU e RSS:** monitoradas por amostragem periódica (`~20 ms`). Em operações curtas, representam estimativas observadas no processo e podem não capturar picos transitórios exatos.
- **Validação de equivalência:** agregações (**B4**) normalizam chaves e validam grupos/valores com tolerância float (`rtol=1e-5, atol=1e-4`); ordenações (**B6**) validam sequência por `id` + hash SHA-256; ETL, escrita e mutações (**B7–B9**) reabrem o arquivo/banco e validam contagem, schema, nulos e soma de controle (`valor_total`, `rtol=1e-5`). *(Ressalva: em B5 a validação verificou contagem exata de linhas contra referência Polars; para rigor máximo em futuras rodadas, recomenda-se expandir para validação completa de chaves e conteúdo.)*

### Ambiente registrado (`metadata.json` — `2026-12-19T00:11:44Z`)

| Item | Configuração |
|---|---|
| **SO** | `Linux-6.6.159+-x86_64-with-glibc2.39` (Google Colab) |
| **CPU** | `Intel(R) Xeon(R) CPU @ 2.20GHz` — **1 núcleo físico / 2 threads lógicas** |
| **RAM** | **12,67 GB** total (`9,60 GB` disponíveis no início) |
| **Disco (`/content`)** | **107,72 GB** total (`107,40 GB` livres) · Banda sequencial medida (`64 MB`): **Escrita `98,0 MB/s`** · **Leitura `1.456,1 MB/s`** |
| **Python** | `3.13.18` |
| **Bibliotecas** | `numpy 2.4.6`, `pandas 2.2.3`, `polars 1.35.2`, `duckdb 1.3.2`, `pyarrow 23.0.1`, `psutil 5.9.5`, `plotly 5.24.1` |
| **Threads padrão** | Polars: `2` · DuckDB: `2` · Pandas: majoritariamente single-thread |

### Arquitetura e protocolo
- **Armazenamento híbrido:** todo I/O de leitura/escrita ocorreu sobre o disco local `/content/bench_b/` (sem interferência de rede do FUSE Drive); metadados, CSVs brutos (`results_benchmark_b.csv`), resumo estatístico (`summary_benchmark_b.csv`) e gráficos foram persistidos em `MyDrive/pandas_polars_duckdb_benchmarks/bench_b/`.
- **Notebooks modulares** com checkpoint automático em CSV:
  - [00_setup_e_dados.ipynb](00_setup_e_dados.ipynb) — setup, velocidade de disco e geração de CSV/Parquet equivalentes (`SEED = 42`).
  - [01_bench_b1_b4.ipynb](01_bench_b1_b4.ipynb) — **B1–B4** (leitura completa, seletiva, filtros diretos e `GROUP BY`).
  - [02_bench_b5_b8.ipynb](02_bench_b5_b8.ipynb) — **B5–B8** (JOINs em disco, sort, pipeline ETL E2E e escrita CSV/Snappy/Zstd).
  - [03_bench_b9_b11.ipynb](03_bench_b9_b11.ipynb) — **B9–B11** (`UPDATE` em `.duckdb` vs. regravação Parquet, cache frio vs. quente e escalabilidade/spill até `5.000.000` linhas).
  - [04_analise_graficos.ipynb](04_analise_graficos.ipynb) — consolidação e geração dos 9 gráficos interativos em Plotly.

---

## 3. Testes executados

| Etapa | Escopo | Status |
|---|---|---|
| **00 — Setup e Arquivos** | Medição de disco, CSV + Parquet equivalentes (`500` a `1M`) + auxiliares (`fornecedores_small`, `aux_1to1`, `dirty`) e validação lógica | **Concluído (100%)** |
| **B1 — Leitura completa** | CSV vs. Parquet em subprocessos isolados (7 modos ferramenta/materialização) | **Concluído (100%)** |
| **B2 — Leitura seletiva** | Projeção de 3 de 11 colunas (`id, data, valor_total`) em CSV e Parquet | **Concluído (100%)** |
| **B3 — Filtro no arquivo** | 1%, 50%, 90%, janela de 1 ano e filtro 50% + projeção (direto vs. `to_pandas`) | **Concluído (100%)** |
| **B4 — `GROUP BY` em disco** | 5 agregações em CSV e Parquet sem materializar a base completa | **Concluído (100%)** |
| **B5 — JOIN em disco** | Grande × pequena (INNER/LEFT 1:N) e grande × grande (1:1) em CSV e Parquet | **Concluído (100%)** |
| **B6 — Ordenação em disco** | `ORDER BY valor_total, id` (separando retorno em RAM e escrita Parquet) | **Concluído (100%)** |
| **B7 — Pipeline ETL E2E** | Parquet bruto → parse datas/floats → nulos → filtro válidos → LEFT JOIN → escrita Parquet | **Concluído (100%)** |
| **B8 — Escrita e formatos** | Escrita e tamanho final em CSV, Parquet `snappy` e Parquet `zstd` | **Concluído (100%)** |
| **B9 — `UPDATE` persistente** | SQL transacional em `.duckdb` (c/ `CHECKPOINT`) vs. ler + transformar + regravar Parquet | **Concluído (100%)** |
| **B10 — Cache frio aproximado vs. quente** | `POSIX_FADV_DONTNEED` (aproximação em subprocesso novo) vs. `warm_cache` (médias separadas) | **Concluído (100%)** |
| **B11 — Estratégias de controle de memória** | `100k → 1M → 5M` sob mecanismos distintos: `RLIMIT_AS=3GB` virtual (Pandas), `memory_limit=384MB` + spill (DuckDB) e `Lazy/Streaming` (Polars) | **Concluído (`1 OOM` sob RLIMIT_AS)** |

---

## 4. Resultados e gráficos por teste

### 4.1. Teste B1 — Leitura completa: CSV vs. Parquet (`1.000.000` linhas, subprocessos isolados)

| Ferramenta / Modo | CSV (`83,8 MB`) | RSS CSV | Parquet Snappy (`23,9 MB`) | RSS Parquet | Ganho Parquet |
|---|---:|---:|---:|---:|---:|
| **Pandas (eager)** | `2,71 s` | `404 MB` | `1,62 s` | `361 MB` | `1,7×` |
| **Polars (eager)** | `652,3 ms` | `359 MB` | **`111,4 ms`** | `275 MB` | **`5,9×`** |
| **Polars (lazy collect)** | **`544,7 ms`** | `359 MB` | `181,7 ms` | `277 MB` | `3,0×` |
| **Polars (`lazy_plan`*)** | `0,26 ms` | `134 MB` | `0,52 ms` | `134 MB` | *(não materializa)* |
| **DuckDB (`direct_arrow`)** | `1,15 s` | **`321 MB`** | `293,6 ms` | **`262 MB`** | **`3,9×`** |
| **DuckDB (`in_memory_table`)** | `1,50 s` | `371 MB` | `557,0 ms` | `283 MB` | `2,7×` |
| **DuckDB (`to_pandas`)** | `2,79 s` | `712 MB` | `1,91 s` | `598 MB` | `1,5×` |

- **Destaque:** Polars Eager leu `1M` de linhas em Parquet em **`111,4 ms`** (**`14,5×` mais rápido** que Pandas). No DuckDB, manter o resultado em Arrow (`293,6 ms`, `262 MB` RSS) foi **`6,5×` mais rápido** e consumiu menos da metade da RAM em comparação a exportar para Pandas (`1,91 s`, `598 MB`).

![Teste B1 — Leitura Completa: CSV vs. Parquet](charts/01_leitura_completa_csv_vs_parquet.png)

---

### 4.2. Teste B2 — Leitura seletiva de colunas (`3` de `11` colunas em `1M` linhas)

| Ferramenta | CSV (11 cols → 3 cols) | Ganho CSV | Parquet (11 cols → 3 cols) | Ganho Parquet |
|---|---:|---:|---:|---:|
| **Pandas** | `2,71 s → 1,65 s` | `1,6×` | `1,62 s → 72,1 ms` | **`22,4×`** |
| **Polars (Eager)** | `652 ms → 275,8 ms` | `2,4×` | `111,4 ms → 26,8 ms` | **`4,2×`** |
| **Polars (Lazy)** | `545 ms → 273,1 ms` | `2,0×` | `181,7 ms → 25,8 ms` | **`7,0×`** |
| **DuckDB** | `1,15 s → 1,05 s` | `1,1×` | `293,6 ms → 39,6 ms` | **`7,4×`** |

- **Destaque:** em **Parquet**, o *projection pushdown* lê apenas os *column chunks* solicitados, derrubando o tempo em `4,2×` a `22,4×` (Polars Lazy em **`25,8 ms`**; DuckDB em **`39,6 ms`**). Em **CSV**, o formato linha-a-linha obriga a varrer todos os `83,8 MB`, limitando o ganho.

![Teste B2 — Projection Pushdown: 11 Colunas vs. 3 Colunas](charts/02_leitura_seletiva_csv_vs_parquet.png)

---

### 4.3. Teste B3 — Filtros diretamente no arquivo (`1.000.000` linhas, Parquet)

| Cenário | Pandas (`read+filter`) | Polars Lazy (`scan+filter`) | DuckDB (`direct_arrow`) | DuckDB (`to_pandas`) | Destaque |
|---|---:|---:|---:|---:|---|
| Filtro ~1% (`CANCELADO`) | `437,4 ms` | **`43,4 ms`** | `111,9 ms` | `109,1 ms` | Polars `10,1×` Pandas |
| Filtro ~50% (`ATIVO`) | `682,8 ms` | **`57,5 ms`** | `200,4 ms` | `442,6 ms` | Polars `11,9×` Pandas |
| Filtro ~90% (`≠ PENDENTE`) | `489,5 ms` | **`66,6 ms`** | `491,7 ms` | — | Polars `7,4×` Pandas/DuckDB |
| Janela de 1 ano (`2023`) | `475,7 ms` | **`51,4 ms`** | `126,0 ms` | — | Polars `9,3×` Pandas |
| Filtro 50% + Projeção 3 cols | `236,1 ms` | **`48,2 ms`** | `122,6 ms` | `70,5 ms` | Polars `4,9×` Pandas |

---

### 4.4. Teste B4 — Agregação e `GROUP BY` diretamente sobre arquivos (`1.000.000` linhas)

| Operação | Formato | Pandas (`read+agg`) | Polars Lazy (`scan+agg`) | DuckDB (`direct_arrow`) | Destaque |
|---|---|---:|---:|---:|---|
| Contagem por categoria | **Parquet** | `106,6 ms` | `30,0 ms` | **`7,8 ms`** | **DuckDB `13,7×` Pandas / `3,8×` Polars** |
| Soma e média por região | **Parquet** | `161,4 ms` | `45,9 ms` | **`24,2 ms`** | **DuckDB `6,7×` Pandas** |
| Soma mês × categoria | **Parquet** | `6,39 s` | `284,1 ms` | **`164,8 ms`** | **DuckDB `38,8×` Pandas** |
| Agregação após filtro (`ATIVO`) | **Parquet** | `421,0 ms` | `57,0 ms` | **`45,4 ms`** | **DuckDB `9,3×` Pandas** |
| `GROUP BY` 3 chaves | **Parquet** | `398,3 ms` | `116,0 ms` | **`75,9 ms`** | **DuckDB `5,2×` Pandas** (`to_pandas`: `76,5 ms`) |
| `GROUP BY` 3 chaves | **CSV** | `1,33 s` | **`315,8 ms`** | `581,8 ms` | **Polars vence 5/5 em CSV** |

- **Destaque marcante:** sobre **Parquet**, o **DuckDB venceu 5 de 5 agregações** (chegando a **`7,8 ms`** para agrupar 1M linhas — `100×` mais rápido que o próprio DuckDB em CSV!). Sobre **CSV**, o **Polars Lazy venceu 5 de 5** graças ao parser multi-thread de CSV com *projection pushdown*.

---

### 4.5. Teste B5 — JOIN entre arquivos em disco (`1.000.000` linhas, Parquet)

| Cenário | Pandas (`read+merge`) | Polars Lazy (`scan+join`) | DuckDB (`direct_arrow`) | DuckDB (`to_pandas`) | Destaque |
|---|---:|---:|---:|---:|---|
| `INNER JOIN` grande × pequena (1:N) | `668,8 ms` | **`245,2 ms`** | `420,3 ms` | `1,11 s` | Polars `2,7×` Pandas (`to_pandas` quase triplica) |
| `LEFT JOIN` grande × pequena (1:N) | `508,2 ms` | **`181,4 ms`** | `601,2 ms` | — | Polars `2,8×` Pandas / `3,3×` DuckDB |
| `INNER JOIN` 1:1 grande × grande | `903,9 ms` | `649,9 ms` | **`485,2 ms`** | — | **DuckDB vence no JOIN 1:1 pesado** |

![Consulta Direta sobre Parquet vs. Materialização em Pandas](charts/03_consulta_direta_vs_materializacao.png)

---

### 4.6. Teste B6 — Ordenação (`ORDER BY valor_total, id`) em disco (`1.000.000` linhas)

| Cenário | Formato | Pandas | Polars Lazy | DuckDB | Destaque |
|---|---|---:|---:|---:|---|
| Leitura + Sort → memória | CSV | `2,88 s` | **`859,6 ms`** | `1,67 s` | Polars `3,4×` Pandas |
| Leitura + Sort → memória | Parquet | `1,60 s` | **`403,3 ms`** | `808,7 ms` | Polars `4,0×` Pandas / `2,0×` DuckDB |
| Leitura + Sort + **Escrita Parquet** | Parquet | `2,58 s` | **`674,4 ms`** | `1,08 s` | Polars `3,8×` Pandas / `1,6×` DuckDB |

![Escalabilidade em Disco (Parquet): Tempo Mediano vs. Volume](charts/04_tempo_e_ram_por_volume.png)

---

### 4.7. Teste B7 — Pipeline ETL completo end-to-end (`1.000.000` linhas)

Fluxo: `dirty_1000000.parquet` → parse de datas (~2% inválidas) e preços (~1% inválidos) → `fillna(0.0)` → filtro de registros válidos → cálculo de `valor_total` → `LEFT JOIN fornecedores_small` → escrita em novo Parquet Snappy + reabertura validada.

| Ferramenta / Modo | Tempo mediano | Throughput | Tamanho saída | RSS máx |
|---|---:|---:|---:|---:|
| **Polars Eager (E2E)** | **`607,8 ms`** | **`1,65M linhas/s`** | `23,3 MB` | `1.218 MB` |
| **Polars Lazy / Sink (E2E)** | `628,2 ms` | `1,59M linhas/s` | `23,3 MB` | `1.244 MB` |
| **DuckDB SQL `COPY` (E2E)** | `984,8 ms` | `1,02M linhas/s` | `23,5 MB` | `1.314 MB` |
| **Pandas (E2E)** | `2,86 s` | `0,35M linhas/s` | `19,8 MB` | `1.498 MB` |

![Teste B7 — Pipeline ETL Completo End-to-End](charts/05_pipeline_end_to_end.png)

---

### 4.8. Teste B8 — Escrita e formatos de saída (`1.000.000` linhas)

| Formato / Compressão | Pandas (tempo / tamanho) | Polars (tempo / tamanho) | DuckDB `COPY` (tempo / tamanho) | Razão vs. CSV |
|---|---:|---:|---:|---:|
| **CSV (UTF-8)** | `9,55 s` (`83,8 MB`) | **`918,5 ms`** (`83,8 MB`) | `1,46 s` (`83,8 MB`) | `1,0×` |
| **Parquet (Snappy)** | `1,59 s` (`20,2 MB`) | **`445,6 ms`** (`23,9 MB`) | `863,7 ms` (`24,2 MB`) | `3,5×–4,1×` |
| **Parquet (Zstd)** | `1,85 s` (`17,3 MB`) | **`866,6 ms`** (`18,1 MB`) | `1,10 s` (`18,2 MB`) | **`4,6×–4,8×`** |

- **Destaque:** **`Pandas.to_csv` levou `9,55 s`** (`10,4×` mais lento que Polars `918 ms`). **Parquet Zstd** reduziu o tamanho em **`4,6×` frente ao CSV** (e `24%` menor que Snappy) com escrita ainda em `~0,87–1,10 s`.

![Teste B8 — Custo de Escrita e Compressão por Formato](charts/06_escrita_e_tamanho_formatos.png)

---

### 4.9. Teste B9 — Banco DuckDB persistente (`UPDATE` / `INSERT` / `DELETE`) vs. regravação de Parquet (`1M` linhas)

> **Nota arquitetural:** este teste compara **modelos arquiteturais diferentes** — mutação SQL transacional em tabela `.duckdb` persistente (incluindo `CHECKPOINT` em disco) versus leitura, transformação e reescrita completa de arquivo Parquet. Os resultados orientam escolhas de arquitetura de armazenamento e atualização, não devendo ser interpretados como comparação isolada de kernels equivalentes de `UPDATE`/`INSERT`/`DELETE`.

| Operação | DuckDB SQL (`.duckdb` in-place*) | DuckDB `COPY` (regrava Parquet) | Polars (transforma + regrava Parquet) | Pandas (transforma + regrava Parquet) |
|---|---:|---:|---:|---:|
| **`UPDATE` 1% das linhas** | **`428,9 ms`** | `683,4 ms` | `450,3 ms` | `1,63 s` |
| **`UPDATE` 50% das linhas** | **`328,8 ms`** | `683,2 ms` | `449,6 ms` | `1,46 s` |
| **`INSERT` +1% linhas** | **`259,1 ms`** | — | `386,1 ms` | `1,92 s` |
| **`DELETE` ~1% linhas** | **`123,6 ms`** | — | `385,7 ms` | `1,82 s` |
| **Consulta agregada pós-UPDATE** | **`33,5 ms`** | — | — | — |

*\*Inclui `CHECKPOINT` para garantir persistência em disco.*

![Teste B9 — Banco Persistente (.duckdb) vs. Regravação de Parquet](charts/07_duckdb_update_vs_regravacao.png)

---

### 4.10. Teste B10 — Cache frio aproximado (`POSIX_FADV_DONTNEED`) vs. cache quente (`1M` linhas)

> **Nota sobre o cenário de cache frio:** o cenário frio é **aproximado**. Em container Linux sem privilégio `root`, `POSIX_FADV_DONTNEED` solicita ao sistema operacional o descarte das páginas do arquivo antes de abrir um novo subprocesso, mas **não garante limpeza total do page cache**. Diferenças pequenas (ou execuções quentes ligeiramente mais lentas em cargas *CPU-bound* como CSV/Pandas) refletem variabilidade do sistema e não indicam que cache quente piora o desempenho.

| Formato | Pandas (Frio aprox. → Quente) | Polars (Frio aprox. → Quente) | DuckDB (Frio aprox. → Quente) |
|---|---:|---:|---:|
| **CSV (`83,8 MB`)** | `2,80 s → 2,76 s` | `654,7 ms → 870,6 ms` | `1,24 s → 1,25 s` |
| **Parquet (`23,9 MB`)** | `1,56 s → 1,86 s` | **`117,8 ms → 71,0 ms`** (`1,66×`) | **`368,6 ms → 316,1 ms`** (`1,17×`) |

- **Interpretação:** em Parquet sobre Polars e DuckDB (onde o tempo de leitura é curto), o page cache traz ganho visível (`1,66×` e `1,17×`). Já no CSV e no Pandas, o gargalo é dominado por CPU (parsing de texto / alocação de objetos Python), mascarando o ganho de I/O.

![Teste B10 — Cache Frio Aproximado (fadvise) vs. Cache Quente](charts/08_cache_quente_vs_frio.png)

---

### 4.11. Teste B11 — Escalabilidade sob diferentes estratégias de controle de memória e execução (`100k → 1M → 5M` linhas)

> **Atenção metodológica (mecanismos não equivalentes):** o B11 **não** aplica um teto idêntico de RAM física a todas as ferramentas. Ele observa o comportamento sob três estratégias distintas:
> - **Pandas (`RLIMIT_AS = 3 GB`):** limite do sistema operacional sobre o **espaço de endereçamento virtual** (não equivale diretamente à RAM física/RSS; alocações virtuais do PyArrow podem falhar antes de esgotar a RAM física);
> - **DuckDB (`memory_limit = 384 MB` + `temp_directory`):** limite **interno do gerenciador de memória do engine** com recurso a *spill-to-disk* (o RSS total do processo chegou a `732 MB` incluindo runtime/buffers, enquanto `626,2 MB` foram despejados em disco no sort de `5M`);
> - **Polars (`Lazy / Streaming` / `sink_parquet`):** **estratégia de execução**, sem teto rígido equivalente imposto pelo SO (o RSS observado chegou a `1.776 MB` no sort de `5M`).

| Carga | Volume | Pandas (`RLIMIT_AS 3 GB` virtual) | Polars (`Lazy / Streaming`) | DuckDB (`memory_limit 384 MB` + spill) |
|---|---:|---|---|---|
| **Agregação (filtro + GROUP BY)** | `100k` | `80,5 ms` (`162 MB` RSS) | **`18,0 ms`** (`156 MB` RSS) | `27,0 ms` (`153 MB` RSS) |
| **Agregação (filtro + GROUP BY)** | `1M` | `550,6 ms` (`285 MB` RSS) | **`52,0 ms`** (`179 MB` RSS) | `68,4 ms` (**`157 MB` RSS**) |
| **Agregação (filtro + GROUP BY)** | **`5M`** | `2,77 s` (`737 MB` RSS) | **`218,3 ms`** (`234 MB` RSS) | `248,4 ms` (**`159 MB` RSS**) |
| **Sort completo + escrita Parquet** | `100k` | `277,3 ms` (`195 MB` RSS) | **`128,0 ms`** (`192 MB` RSS) | `147,8 ms` (`198 MB` RSS) |
| **Sort completo + escrita Parquet** | `1M` | `2,73 s` (`469 MB` RSS) | **`762,9 ms`** (`473 MB` RSS) | `1,26 s` (`648 MB` RSS) |
| **Sort completo + escrita Parquet** | **`5M`** | **`OOM` sob `RLIMIT_AS=3GB`** (`ArrowMemoryError`) | **`5,61 s`** (`1.776 MB` RSS) | `84,78 s` (**`732 MB` RSS + `626 MB` spill**) |

![B11 — Escalabilidade sob Diferentes Estratégias de Controle de Memória](charts/09_escalabilidade_spill_ruptura.png)

---

## 5. Registro de Erros de OOM, Falhas e Divergências

Para total transparência na documentação formal da execução:
- **Falha `OOM` registrada (`1` de `3.061` execuções):** em `B11_constrained_sort_spill` (`5.000.000` linhas, ordenação completa + escrita Parquet), o subprocesso do **Pandas** encerrou com `status = oom` e erro `pyarrow.lib.ArrowMemoryError: realloc of size 33554432 failed` sob o limite configurado **`RLIMIT_AS = 3 GB`** (espaço de endereçamento virtual). Esse resultado documenta o ponto de ruptura **sob essa configuração específica**, e não prova que o Pandas sempre falha em `5M` linhas sem esse limite virtual. **Polars** (`Lazy/Streaming`) e **DuckDB** (`memory_limit = 384 MB` com *spill* de `626,24 MB` em disco) concluíram o mesmo volume com sucesso.
- **Demais execuções (`3.060` de `3.061`):** `status = success` e `correctness = True` em **100%** dos cenários de `B1` a `B11`, sem erros de execução nem timeouts.
- **Divergências de consolidação:** verificadas entre os arquivos brutos (`results_b1_b4.csv`, `results_b5_b8.csv`, `results_b9_b11.csv`), `results_benchmark_b.csv` (`3.061` linhas) e `summary_benchmark_b.csv` (`614` grupos agregados apenas sobre `status == 'success'`): **nenhuma divergência numérica encontrada**; a linha de `OOM` é preservada nos dados brutos (`results_benchmark_b.csv`) e explicitada nos gráficos e tabelas do B11.

---

## 6. Limitações metodológicas

- Os resultados representam os workloads, formatos, volumes (`500` a `5.000.000` linhas) e o ambiente documentado (**2 vCPUs**, disco `/content` medido em `98 MB/s` escrita / `1.456 MB/s` leitura). Não devem ser interpretados como um ranking universal das bibliotecas.
- Comparações end-to-end (**B1–B7**) podem incluir custos diferentes de leitura, parsing, conversão e materialização conforme o modo avaliado (`Polars Lazy Plan` mede apenas planejamento e não execução completa).
- **RSS e CPU (`polling ~20 ms`):** RSS é uma métrica do processo (inclui runtime e bibliotecas carregadas) e, em operações curtas, o monitoramento periódico pode não capturar picos transitórios exatos.
- **Cache frio aproximado (`B10`):** `POSIX_FADV_DONTNEED` solicita descarte de páginas, mas não garante limpeza completa do cache do SO.
- **Mecanismos de memória não equivalentes (`B11`):** `RLIMIT_AS` (espaço virtual), `memory_limit` interno do DuckDB e execução `Lazy/Streaming` do Polars são estratégias distintas e não representam um teto idêntico de RAM física.
- **Arquiteturas distintas (`B9`):** mutação SQL em banco `.duckdb` persistente e regravação completa de Parquet comparam modelos arquiteturais diferentes, não operações internas equivalentes.

---

## 7. Conclusão por tipo de workload (Seção 20)

O Benchmark B mostra que o desempenho em disco depende diretamente do formato de armazenamento, da estratégia de execução, do custo de materialização e das restrições de memória:

1. **Formato de arquivo (principal alavanca transversal):** substituir **CSV por Parquet** reduziu espaço em `3,5×–4,6×` (Snappy/Zstd) e acelerou leitura seletiva e agregações em até `22,4×` (Pandas B2) e `100×` (DuckDB B4).
2. **Consultas analíticas agregadas sobre Parquet (`B4`), JOIN 1:1 (`B5`), banco local mutável (`B9`) e controle explícito de memória com spill (`B11`):** **DuckDB** apresentou ótimo desempenho em agregações SQL diretas sobre Parquet (`5/5` no B4, com contagem em `7,8 ms`), no `INNER JOIN 1:1` (`485 ms`), em atualizações transacionais no `.duckdb` (`124–429 ms` com `CHECKPOINT` + consulta pós-UPDATE em `33,5 ms`) e manteve RSS observado estável (`153–159 MB`) agregando até `5M` linhas, além de concluir o sort de `5M` via *spill-to-disk* (`626 MB`) sob `memory_limit = 384 MB`.
3. **Leitura rápida, filtros diretos, consultas em CSV, pipelines ETL (`B1–B3`, `B6–B8`) e sort de `5M`:** **Polars** apresentou resultados fortes em leitura completa/seletiva (`111 ms` / `25,8 ms`), filtros sobre Parquet (`43–67 ms`), todas as 5 agregações em CSV, sort em disco (`403 ms`), pipeline ETL end-to-end (`608 ms` em `1M` linhas), escrita em todos os formatos (`446 ms` Snappy, `867 ms` Zstd, `919 ms` CSV) e sort de `5M` linhas (`5,61 s`, `1.776 MB` RSS).
4. **Custo de fronteira (`to_pandas`):** exportar `1M` de linhas do DuckDB para DataFrame Pandas aumentou expressivamente tempo e RSS (`294 ms → 1,91 s` no B1; `420 ms → 1,11 s` no B5), enquanto em saídas agregadas pequenas (`B4_groupby_3keys`, `75,9 → 76,5 ms`) o impacto foi desprezível.
5. **Pandas:** permaneceu como baseline útil e ganhou `22,4×` com leitura seletiva em Parquet (`B2`), mas teve custos maiores em ETL, escrita CSV (`9,55 s`) e agregações com datas, além de atingir `OOM` no sort de `5M` sob `RLIMIT_AS = 3 GB`.

A conclusão prática é escolher a estratégia conforme o workload, o formato dos dados, o tamanho do resultado materializado e a necessidade de persistência mutável ou controle explícito de memória.
