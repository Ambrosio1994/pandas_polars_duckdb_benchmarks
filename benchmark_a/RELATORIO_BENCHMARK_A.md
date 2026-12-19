# Relatório Sumário — Benchmark A (Processamento em Memória)

> **Status:** **Concluído** — **4.060 medições** executadas no Google Colab em **36 cenários** (`A1–A8`), com **100% de correção (`0` falhas)** nos volumes de `500`, `5.000`, `100.000` e `1.000.000` linhas.

---

## 1. O que está sendo feito

O **Benchmark A** ([especificação completa](../Benchmark_A_Processamento_em_Memoria.md)) compara **Pandas**, **Polars** (*eager* e *lazy*) e **DuckDB** (em memória) em operações analíticas sobre dados já materializados em RAM.

O experimento mede, de forma reproduzível e separando carregamento (**A1**) das operações em memória (**A2–A8**):
- **Tempo mediano** (`time.perf_counter()`), com 1 rodada de aquecimento + 10 repetições (≤ 5k linhas) ou 5 repetições (≥ 100k linhas);
- **CPU média/pico** (`psutil`, escala `0%–200%` para 2 vCPUs) e **memória RSS máxima (MB)**;
- **Throughput** (linhas/s), efeito de **paralelismo (1 vs. 2 threads)** e **correção determinística** (contagem, schema, nulos, tolerância float e hash SHA-256 de `id`).

---

## 2. Como configuramos

### Como interpretar os resultados
- **Escopo por workload:** os tempos e recursos medidos refletem exatamente o fluxo, volume e formato testados neste ambiente — não devem ser lidos como um ranking universal das bibliotecas.
- **Planejamento vs. execução:** `Polars Lazy Plan` mede apenas a construção do plano lógico (sem leitura ou materialização) e é mantido fora de rankings e gráficos de speedup; para execução real usamos `Polars (Lazy Collect)`.
- **Métricas de CPU e RSS:** coletadas por amostragem periódica (`~20 ms` via `psutil`). Representam **estimativas observadas no processo** (e em operações muito curtas, abaixo de `20 ms`, podem não capturar picos transitórios exatos). Em **A2–A7** (sessão compartilhada), o RSS inclui bibliotecas e estruturas carregadas previamente; para pegada isolada de processo, consulte **A1** e **A8** (subprocessos independentes).
- **Validação de equivalência:** agregações (**A3**) comparam grupos e valores normalizados por chaves com tolerância numérica (`rtol=1e-5, atol=1e-4`); ordenações (**A5**) validam sequência completa via desempate `id` + hash SHA-256; transformações (**A6**) verificam linhas, colunas e contagens de nulos. *(Ressalva: nos validadores atuais de JOIN em A4 e mutações em A7 a checagem principal foi de contagem de linhas contra referência Polars; para rigor máximo em futuras rodadas, recomenda-se expandir para validação completa de chaves e valores.)*

### Ambiente registrado (`metadata.json` — `2026-12-18T22:51:30Z`)

| Item | Configuração |
|---|---|
| **SO** | `Linux-6.6.159+-x86_64-with-glibc2.39` (Google Colab) |
| **CPU** | `Intel(R) Xeon(R) CPU @ 2.20GHz` — **1 núcleo físico / 2 threads lógicas** |
| **RAM** | **12,67 GB** total (`11,48 GB` disponíveis no início) |
| **Disco (`/content`)** | **107,72 GB** total (`107,61 GB` livres) |
| **Python** | `3.13.18` |
| **Bibliotecas** | `numpy 2.4.6`, `pandas 2.2.3`, `polars 1.35.2`, `duckdb 1.3.2`, `pyarrow 23.0.1`, `psutil 5.9.5`, `matplotlib 3.10.0` |
| **Threads padrão** | Polars: `2` · DuckDB: `2` · Pandas: majoritariamente single-thread |

### Arquitetura, dados e reprodutibilidade
- **Notebooks modulares** com checkpoint automático em CSV (retomada segura sem refazer testes concluídos):
  - [00_setup_e_dados.ipynb](00_setup_e_dados.ipynb) — monta o Drive, gera `bench_utils.py`, grava `metadata.json` e gera os datasets.
  - [01_bench_a1_a4.ipynb](01_bench_a1_a4.ipynb) — executa **A1–A4** (`2.190` medições).
  - [02_bench_a5_a8.ipynb](02_bench_a5_a8.ipynb) — executa **A5–A8** (`1.870` medições).
  - [03_analise_graficos.ipynb](03_analise_graficos.ipynb) — consolida `results_benchmark_a.csv` (`4.060` linhas), `summary_benchmark_a.csv` e gera os **7 gráficos interativos em Plotly**.
- **Armazenamento híbrido:** arquivos de dados em `/content/bench_a/data/` (I/O rápido local) e resultados/metadados/gráficos persistidos em `MyDrive/pandas_polars_duckdb_benchmarks/bench_a/`.
- **Geração sintética (`SEED = 42`):** tabela principal com 11 colunas (`id`, `data`, `categoria`, `regiao`, `fornecedor_id`, `quantidade`, `preco_unitario`, `valor_total`, `status`, `observacao`, `campo_nulo`) em CSV (UTF-8, `,`, ISO-8601) e Parquet (`snappy`), mais tabelas auxiliares para **A4** (`fornecedores_small`, `aux_1to1`, `aux_multikey`), **A5** (`partial_sorted`) e **A6** (`dirty` com ~2% datas inválidas e ~1% preços `"N/A"`).
- **Isolamento de processos:** **A1** e **A8** rodaram em **subprocessos Python isolados** (com `PRAGMA disable_progress_bar;` no DuckDB) para capturar o RSS máximo real de cada ferramenta sem interferência entre sessões.

---

## 3. Testes executados

| Etapa | Escopo | Medições | Correção | Status |
|---|---|---:|---:|---|
| **00 — Setup e Dados** | Metadados, geração CSV/Parquet + auxiliares e validação CSV ≡ Parquet | 4 volumes | 100% | **Concluído** |
| **A1 — Carregamento** | CSV e Parquet em subprocessos isolados (6 combinações ferramenta/modo) | 360 | 100% | **Concluído** |
| **A2 — Filtros e Projeção** | Filtros ~1%, ~50%, ~90%, projeção 3 colunas e filtro 50% + projeção | 750 | 100% | **Concluído** |
| **A3 — Agregações / GROUP BY** | Contagem, soma/média, mês×região, 3 chaves e agregação pós-filtro | 600 | 100% | **Concluído** |
| **A4 — JOINs** | Grande×pequena (INNER/LEFT 1:N), grande×grande (1:1) e multi-chave | 480 | 100% | **Concluído** |
| **A5 — Ordenação** | Numérica, data, 2 colunas e parcialmente ordenado (desempate por `id`) | 480 | 100% | **Concluído** |
| **A6 — Transformações e Nulos** | 6 operações nativas isoladas + pipeline encadeado de 6 etapas | 840 | 100% | **Concluído** |
| **A7 — Mutações Lógicas** | Coluna derivada, update 1%, update 50%, append 1% e delete | 450 | 100% | **Concluído** |
| **A8 — CPU, Memória e Threads** | Filtro, GROUP BY, JOIN e Sort em `1 thread` vs. `2 threads` (`1M` linhas) | 100 | 100% | **Concluído** |
| **Total** | **36 cenários distintos** | **4.060** | **100%** | **Concluído** |

---

## 4. Resultados por teste

### Visão geral visual (`1.000.000` linhas — 32 operações A1–A7)

![Visão Executiva — Tempo Mediano por Operação](charts/07_heatmap_visao_geral.png)

![Speedup vs. Pandas por Operação](charts/04_speedup_por_operacao.png)

---

### 4.1. Etapa 00 — Datasets gerados e validados

| Volume (linhas) | CSV (MB) | Parquet Snappy (MB) | Compressão | Nulos (`campo_nulo`) | Tempo de geração |
|---:|---:|---:|---:|---:|---:|
| `500` | `0,04` | `0,02` | `2,05×` | `14,20%` | `0,28 s` |
| `5.000` | `0,41` | `0,13` | `3,13×` | `14,32%` | `0,03 s` |
| `100.000` | `8,29` | `2,36` | `3,51×` | `14,98%` | `0,46 s` |
| `1.000.000` | `83,80` | `23,91` | `3,50×` | `14,98%` | `6,43 s` |

---

### 4.2. Teste A1 — Carregamento e materialização (`1.000.000` linhas, subprocessos isolados)

| Formato | Pandas (eager) | Polars (eager) | Polars (lazy collect) | Polars (lazy plan*) | DuckDB (tabela RAM) | DuckDB (`to_pandas`) |
|---|---:|---:|---:|---:|---:|---:|
| **CSV (83,8 MB)** | `1,62 s` (404 MB) | **`644,6 ms`** (360 MB) | `758,1 ms` (359 MB) | `0,22 ms` (134 MB) | `1,44 s` (371 MB) | `3,40 s` (741 MB) |
| **Parquet (23,9 MB)** | `447,2 ms` (362 MB) | `105,5 ms` (278 MB) | **`104,2 ms`** (258 MB) | `0,43 ms` (133 MB) | `632,7 ms` (282 MB) | `853,8 ms` (600 MB) |

> **Nota sobre Polars Lazy Plan:** este modo mede apenas o custo de construção do plano de consulta (`0,22–0,43 ms`). Ele não inclui a execução completa nem a materialização do resultado e, portanto, **não entra** nos rankings nem nos cálculos de speedup. Para comparar execução real, usamos `Polars (lazy collect)` junto a Pandas, Polars Eager e DuckDB.

- **Destaque:** ler **Parquet** foi **6,1× mais rápido** que CSV no Polars e **3,6×** no Pandas. No DuckDB, converter o resultado para DataFrame Pandas (`to_pandas`) aumentou significativamente o tempo e o RSS observado no processo (`371 → 741 MB` em CSV).

![Escalabilidade: Tempo Mediano por Volume de Linhas](charts/01_tempo_vs_linhas.png)

---

### 4.3. Teste A2 — Filtros e seleção de colunas (`1.000.000` linhas)

| Cenário | Pandas | Polars (eager) | Polars (lazy) | DuckDB (Arrow) | Destaque |
|---|---:|---:|---:|---:|---|
| Filtro ~1% (`CANCELADO`) | `85,7 ms` | `5,9 ms` | **`5,8 ms`** | `134,7 ms` | Polars `14,8×` Pandas |
| Filtro ~50% (`ATIVO`) | `215,5 ms` | `17,4 ms` | **`17,1 ms`** | `178,4 ms` | Polars `12,6×` Pandas |
| Filtro ~90% (`≠ PENDENTE`) | `158,4 ms` | `21,5 ms` | **`21,3 ms`** | `387,2 ms` | Polars `7,4×` Pandas |
| Projeção (3 colunas) | `15,8 ms` | `0,49 ms` | **`0,26 ms`** | `12,0 ms` | Polars zero-copy (`60×`) |
| Filtro 50% + Projeção 3 cols | `110,9 ms` | `17,8 ms` | **`7,5 ms`** | `45,9 ms` | Pushdown Lazy (`2,4×` Eager) |

- **Nota:** no DuckDB, retornar 90% da tabela com todas as 11 colunas via `.fetch_arrow_table()` paga custo alto de materialização (`387 ms`); quando projeta apenas 3 colunas (`A2_filter50_project`), cai quase 4× (`45,9 ms`).

---

### 4.4. Teste A3 — Agregações e `GROUP BY` (`1.000.000` linhas)

| Operação | Pandas | Polars (eager) | Polars (lazy) | DuckDB | Destaque |
|---|---:|---:|---:|---:|---|
| Contagem por categoria (10 grupos) | `77,9 ms` | `25,6 ms` | `26,4 ms` | **`23,9 ms`** | DuckDB vence (`3,3×` Pandas) |
| Soma e média por categoria | `90,1 ms` | `27,1 ms` | **`26,8 ms`** | `43,1 ms` | Polars `3,4×` Pandas |
| Soma por mês × região (~360 grupos) | `5,40 s` | `275,1 ms` | `462,3 ms` | **`273,0 ms`** | DuckDB/Polars **~20×** Pandas |
| `GROUP BY` 3 chaves (~200 grupos) | `262,6 ms` | `104,6 ms` | `99,5 ms` | **`77,4 ms`** | DuckDB vence (`3,4×` Pandas) |
| Agregação após filtro (`ATIVO`) | `188,0 ms` | `55,5 ms` | **`39,0 ms`** | `55,0 ms` | Polars Lazy `4,8×` Pandas |

- **Destaque:** o **DuckDB brilha em agregações SQL** (saída compacta, sem custo pesado de materialização), vencendo em 3 dos 5 cenários e empatando tecnicamente com Polars Eager em mês × região (~`273 ms` contra `5,40 s` do Pandas).

---

### 4.5. Teste A4 — JOINs entre tabelas (`1.000.000` linhas)

| Cenário | Pandas | Polars (eager) | Polars (lazy) | DuckDB | Destaque |
|---|---:|---:|---:|---:|---|
| `INNER JOIN` grande × pequena (1:N) | `298,4 ms` | `318,9 ms` | **`289,8 ms`** | `397,4 ms` | Disputa acirrada Polars/Pandas |
| `LEFT JOIN` grande × pequena (1:N) | `151,5 ms` | **`36,2 ms`** | `37,0 ms` | `655,7 ms` | Polars `4,2×` Pandas / `18×` DuckDB |
| `INNER JOIN` 1:1 grande × grande | `429,8 ms` | `587,0 ms` | `726,6 ms` | **`397,4 ms`** | DuckDB vence no JOIN pesado 1:1 |
| `INNER JOIN` multi-chave (`cat, região`) | `222,2 ms` | **`191,1 ms`** | `193,7 ms` | `520,9 ms` | Polars vence por margem moderada |

---

### 4.6. Teste A5 — Ordenação em memória (`1.000.000` linhas, com desempate por `id`)

| Cenário | Pandas | Polars (eager) | Polars (lazy) | DuckDB | Destaque |
|---|---:|---:|---:|---:|---|
| Numérica (`valor_total, id`) | `1,16 s` | **`307,0 ms`** | `506,8 ms` | `744,4 ms` | Polars `3,8×` Pandas |
| Por data (`data, id`) | `756,8 ms` | `376,5 ms` | **`369,7 ms`** | `726,2 ms` | Polars `2,0×` Pandas/DuckDB |
| 2 colunas (`categoria, valor_total, id`) | `1,53 s` | `1,18 s` | **`901,0 ms`** | `1,12 s` | Polars Lazy `1,7×` Pandas |
| Parcialmente ordenado (`valor_total, id`) | `997,2 ms` | `326,3 ms` | **`227,5 ms`** | `641,0 ms` | Polars Lazy `4,4×` Pandas |

---

### 4.7. Teste A6 — Transformações, tipos e nulos (`1.000.000` linhas, operações nativas)

| Operação | Pandas | Polars (eager) | Polars (lazy) | DuckDB | Destaque |
|---|---:|---:|---:|---:|---|
| Coluna derivada (`valor_total * 1.15`) | `55,4 ms` | `2,1 ms` | **`2,0 ms`** | `363,6 ms` | Polars `27×` Pandas |
| Parse de datas (c/ ~2% inválidas) | `261,4 ms` | `168,6 ms` | **`143,0 ms`** | `530,3 ms` | Polars Lazy `1,8×` Pandas |
| Cast string → float (c/ ~1% `"N/A"`) | `499,7 ms` | **`25,1 ms`** | `46,9 ms` | `505,9 ms` | Polars Eager `20×` Pandas |
| Preenchimento de nulos (`fillna`) | `60,7 ms` | **`2,2 ms`** | `2,4 ms` | `313,9 ms` | Polars `27×` Pandas |
| Normalização de texto (`strip + lower`) | `501,5 ms` | `209,4 ms` | **`107,4 ms`** | `665,3 ms` | Polars Lazy `4,7×` Pandas |
| Categoria condicional (`CASE` 3 faixas) | `155,7 ms` | **`16,4 ms`** | `18,7 ms` | `423,8 ms` | Polars `9,5×` Pandas |
| **Pipeline completo (6 etapas encadeadas)** | `1,28 s` | `444,1 ms` | **`233,6 ms`** | `980,5 ms` | **Lazy `1,9×` Eager / `5,5×` Pandas** |

![Polars: Ganho do Modo Lazy vs. Eager](charts/05_eager_vs_lazy.png)

---

### 4.8. Teste A7 — Alterações e mutações lógicas (`1.000.000` linhas)

> **Nota semântica (estratégias internas distintas):** este teste compara **transformações logicamente equivalentes**, não o mesmo modelo físico de mutação. Pandas modifica cópias *in-place* em alguns cenários; Polars produz novos DataFrames imutáveis (compartilhando buffers colunares inalterados); DuckDB executa consultas relacionais em memória retornando uma tabela Arrow. Os tempos refletem o custo de cada estratégia, incluindo alocação e construção do resultado quando aplicável.

| Cenário | Pandas | Polars (`immutable_new`) | DuckDB (`in_memory_rel`) | Destaque |
|---|---:|---:|---:|---|
| Nova coluna derivada | `5,9 ms` *(in-place)* | **`2,0 ms`** | `234,8 ms` | Polars `3,0×` mesmo sem mutação in-place |
| Alterar ~1% das linhas | `84,5 ms` *(in-place)* | **`4,1 ms`** | `232,3 ms` | Polars `20,6×` Pandas |
| Alterar ~50% das linhas | `203,4 ms` *(in-place)* | **`7,8 ms`** | `238,3 ms` | Polars `26,1×` Pandas |
| Append +1% linhas | `25,7 ms` | **`0,38 ms`** (`rechunk=False`) | `223,2 ms` | Polars `67×` Pandas |
| Remoção por condição | `162,2 ms` | **`35,6 ms`** | `344,7 ms` | Polars `4,6×` Pandas |

---

### 4.9. Teste A8 — CPU, memória isolada e threads (`1.000.000` linhas, subprocessos isolados)

| Operação | Pandas (1T) | Polars (1T → 2T) | Speedup Polars | DuckDB (1T → 2T) | Speedup DuckDB | RSS 2T (Pd / Pl / Ddb) |
|---|---:|---:|---:|---:|---:|---|
| **Filtro 50%** | `114,3 ms` | `20,5 → 17,8 ms` | **`1,15×`** | `177,8 → 164,3 ms` | `1,08×` | `410 / 320 / 348 MB` |
| **GROUP BY 3 chaves** | `382,9 ms` | `117,2 → 122,2 ms` | `0,96×` | **`98,2 → 73,9 ms`** | **`1,33×`** | `442 / 502 / 285 MB` |
| **JOIN 1:N** | `336,8 ms` | **`263,3 → 176,8 ms`** | **`1,49×`** | `283,7 → 310,3 ms` | `0,91×` | `558 / 471 / 396 MB` |
| **Sort numérico** | `1,34 s` | **`415,7 → 316,0 ms`** | **`1,32×`** | `850,5 → 724,4 ms` | `1,17×` | `468 / 484 / 891 MB` |

![Teste A8 — Impacto de Threads](charts/06_threads_single_vs_default.png)

![Consumo de Memória (RSS Máximo em Subprocessos Isolados)](charts/02_rss_vs_linhas.png)

![Uso Médio de CPU por Volume de Linhas](charts/03_cpu_vs_linhas.png)

---

## 5. Limitações metodológicas

- Os resultados representam os workloads, formatos, volumes (`500` a `1.000.000` linhas) e o ambiente documentado (**2 vCPUs**, `Intel Xeon @ 2.20GHz`, `12,67 GB` RAM). Não devem ser interpretados como um ranking universal das bibliotecas.
- O modo `Polars Lazy Plan` mede planejamento e não execução completa; por isso foi separado das comparações de execução e excluído dos cálculos de speedup.
- **Limitação da métrica de memória em A2–A7:** o RSS é medido no nível do processo e pode incluir memória das bibliotecas e estruturas de dados previamente carregadas. Portanto, representa o pico observado do processo, não uma atribuição isolada e exata da memória incremental de cada operação. Mesmo nos subprocessos isolados (**A1** e **A8**), o RSS inclui o runtime Python e as bibliotecas carregadas.
- **Amostragem periódica de CPU e RSS (`~20 ms`):** em operações muito curtas (ex.: projeção de colunas ou colunas derivadas em `< 10 ms`), o monitor pode não capturar todas as variações nem o pico transitório exato. Os valores devem ser lidos como estimativas observadas durante a execução.
- Os testes de alteração (**A7**) comparam workloads lógicos equivalentes implementados sob modelos distintos (*in-place* vs. imutável vs. consulta relacional em memória), e as consultas no DuckDB incluem o custo de materialização via `.fetch_arrow_table()`.

---

## 6. Conclusão por operação e volume

O benchmark mostra que o desempenho em memória depende diretamente da operação, do volume, da estratégia de execução e do custo de materialização do resultado:

1. **Volumes pequenos (`500` linhas):** todas as ferramentas executam na faixa de sub-milissegundos a poucos milissegundos (`0,5–8 ms`). Polars teve o menor overhead de despacho (`0,48–0,79 ms`), Pandas manteve-se competitivo em operações simples e DuckDB apresentou overhead fixo de ~`1,8–3,3 ms` por consulta SQL.
2. **Fluxos orientados a DataFrame (`A1`, `A2`, `A5`, `A6`, `A7` em `1M` linhas):** **Polars** apresentou resultados fortes em grande parte desses workloads, beneficiado por armazenamento colunar Arrow e otimização de planos no modo **Lazy Collect** (`+90%` no pipeline de 6 etapas e `+137%` em filtro + projeção frente ao Eager).
3. **Agregações SQL (`A3`) e JOIN 1:1 pesado (`A4`):** **DuckDB** destacou-se em `GROUP BY` de 3 chaves (`77,4 ms`), contagem por categoria (`23,9 ms`), soma mês × região (`273 ms`) e `INNER JOIN` 1:1 grande × grande (`397 ms`), além de registrar o menor pico de RSS observado no processo em `GROUP BY` (`285 MB`) e `JOIN` (`396 MB`) no subprocesso isolado **A8**. Em operações que retornam todas as 11 colunas de `1M` linhas via `.fetch_arrow_table()`, o custo de materialização penaliza o tempo total.
4. **Pandas:** funcionou como baseline útil e competitivo em `INNER JOIN` `1:N` (`298 ms`) e `1:1` (`430 ms`), mas apresentou custos maiores em operações intensivas de string/data (`5,40 s` em mês × região) e ordenação (`1,16–1,53 s`) por operar majoritariamente em single-thread.

A conclusão prática não é declarar uma biblioteca vencedora universal, mas escolher a abordagem mais adequada ao perfil da operação, ao tamanho da saída materializada e às restrições de memória e paralelismo do ambiente.
