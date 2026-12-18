# Benchmark A — Pandas vs Polars vs DuckDB: processamento em memória

## 1. Objetivo

Comparar Pandas, Polars e DuckDB em operações analíticas realizadas sobre dados previamente carregados ou materializados em memória. O foco é medir tempo, CPU, memória, throughput, escalabilidade e correção.

Este benchmark não deve misturar o tempo de leitura do arquivo com o tempo de processamento. O carregamento inicial é medido em uma etapa própria e, depois, os testes de operação usam dados já disponíveis na memória.

## 2. Ferramentas e modos

- **Pandas:** DataFrame em memória.
- **Polars eager:** DataFrame materializado.
- **Polars lazy:** plano de consulta; medir separadamente criação do plano e execução/coleta.
- **DuckDB:** tabela ou relação de dados previamente carregada em memória. Medir separadamente qualquer conversão do resultado para Pandas ou Polars.

DuckDB é um mecanismo SQL analítico, enquanto Pandas e Polars são bibliotecas de DataFrame. Comparar operações equivalentes, sem esconder diferenças de modelo.

## 3. Ambiente e registro

Registrar antes dos testes:
- CPU, núcleos físicos e lógicos
- RAM total e disponível
- sistema operacional
- Python e versões de Pandas, Polars, DuckDB e NumPy
- disco usado para preparar os dados
- configuração de threads de cada ferramenta
- seed, schema e tamanho dos datasets

Fixar dependências em `requirements.txt`, `uv.lock` ou equivalente. Executar na mesma máquina, sem tarefas pesadas concorrentes.

## 4. Dataset e volumes

Gerar dados sintéticos uma única vez por volume, com seed fixa. Sugestão de colunas:

| Coluna | Tipo lógico | Conteúdo |
|---|---|---|
| `id` | inteiro | identificador único |
| `data` | data | datas distribuídas em vários anos |
| `categoria` | string/categórica | categoria com baixa cardinalidade |
| `regiao` | string/categórica | região |
| `fornecedor_id` | inteiro | chave repetida |
| `quantidade` | inteiro | quantidades variadas |
| `preco_unitario` | decimal/float | preços |
| `valor_total` | decimal/float | quantidade × preço |
| `status` | string/categórica | status do registro |
| `observacao` | string | texto de comprimento variável |
| `campo_nulo` | nullable | valores ausentes em proporção conhecida |

Volumes:
- 500 linhas
- 5.000 linhas
- 100.000 linhas
- 1.000.000 linhas
- 5.000.000 linhas, se a máquina suportar
- 10.000.000 linhas, como teste opcional de estresse

Gerar também tabelas auxiliares para JOIN, com chaves únicas e repetidas controladas.

## 5. Preparação geral de cada rodada

1. Criar ou carregar o dataset fora do trecho cronometrado.
2. Confirmar schema, quantidade de linhas e seed.
3. Criar uma cópia inicial independente para cada ferramenta.
4. Iniciar monitor de CPU e memória.
5. Executar uma rodada de aquecimento, não contabilizada.
6. Executar pelo menos 5 repetições medidas; usar 10 para operações muito rápidas.
7. Registrar cada repetição individualmente.
8. Validar resultado fora da região cronometrada, quando possível.
9. Salvar os resultados brutos e metadados.
10. Repetir para cada volume e ferramenta.

Não imprimir DataFrames grandes, gerar dados aleatórios ou fazer conversões de ferramenta dentro do trecho medido, a menos que essa conversão seja o próprio objeto do teste.

## 6. Teste A1 — Carregamento e materialização em memória

### Objetivo
Medir quanto custa disponibilizar os dados em estruturas que possam ser operadas.

### Procedimento
1. Gerar dataset e salvá-lo previamente em CSV e Parquet.
2. Medir separadamente o tempo de `read_csv` e `read_parquet` no Pandas.
3. Medir `read_csv` e `read_parquet` no Polars eager.
4. Medir criação de plano com `scan_csv`/`scan_parquet` no Polars lazy e, separadamente, execução/coleta.
5. No DuckDB, medir conexão e leitura/registro separadamente; medir materialização do resultado se o cenário exigir.
6. Repetir nos volumes definidos.
7. Validar contagem de linhas, schema e conteúdo.

### Registrar
Tempo de leitura/materialização, CPU média e pico, RSS máximo, linhas por segundo e tamanho do arquivo de origem.

## 7. Teste A2 — Filtros e seleção de colunas

### Objetivo
Comparar filtros com diferentes níveis de seletividade e projeção de colunas.

### Cenários
- filtro que mantém aproximadamente 1% das linhas
- filtro que mantém aproximadamente 50%
- filtro que mantém aproximadamente 90%
- seleção de 2–3 colunas em uma tabela larga
- filtro combinado com projeção

Exemplos de predicados: valor acima de um limite, status igual a um valor, intervalo de datas ou categoria em uma lista.

### Procedimento
1. Definir as condições e calcular previamente o número esperado de linhas.
2. Implementar a mesma condição no Pandas, Polars eager/lazy e DuckDB SQL.
3. Medir filtro isolado e filtro + projeção como casos distintos.
4. Não incluir leitura do arquivo.
5. Aquecer e executar 5 repetições.
6. Validar contagem, conteúdo e colunas retornadas.

### Registrar
Tempo, CPU, RSS máximo, linhas retornadas, throughput e correção.

## 8. Teste A3 — Agregações e GROUP BY

### Objetivo
Comparar contagens, somas, médias e agrupamentos.

### Operações
- contagem total e por categoria
- soma e média de `valor_total` por categoria
- soma por mês e região
- agrupamento por duas ou três chaves
- agregação após filtro

### Procedimento
1. Controlar cardinalidade das chaves e documentá-la.
2. Implementar `groupby` no Pandas, `group_by` no Polars e `GROUP BY` no DuckDB.
3. Usar regras equivalentes de nulos, datas e arredondamento.
4. Medir cada operação separadamente.
5. Comparar Polars eager e lazy.
6. Executar aquecimento e 5–10 repetições.
7. Normalizar ordem do resultado e validar valores com tolerância definida para floats.

### Registrar
Tempo, CPU, RSS, número de grupos, linhas processadas por segundo e correção.

## 9. Teste A4 — JOIN entre tabelas

### Objetivo
Comparar cruzamentos de tabelas em diferentes tamanhos e cardinalidades.

### Cenários
- tabela grande com tabela pequena
- tabela grande com tabela grande
- JOIN 1:1 por chave única
- JOIN 1:N com chaves repetidas
- chaves sem correspondência
- JOIN por múltiplas colunas, se equivalente

### Procedimento
1. Gerar tabela principal e tabela de referência.
2. Controlar repetição de chaves e percentual de correspondência.
3. Implementar `merge` no Pandas, `join` no Polars e SQL JOIN no DuckDB.
4. Usar o mesmo tipo de JOIN.
5. Medir com as tabelas já carregadas.
6. Fazer aquecimento e 5 repetições.
7. Validar linhas, chaves e duplicações esperadas.

### Registrar
Tempo, CPU, RSS, linhas de saída, cardinalidade e correção.

## 10. Teste A5 — Ordenação

### Objetivo
Medir ordenação de dados em memória.

### Cenários
- ordenar por número
- ordenar por data
- ordenar por duas colunas
- dataset aleatório
- dataset parcialmente ordenado, como cenário adicional

### Procedimento
1. Definir ordem inicial.
2. Implementar `sort_values`, `sort`/`sort_by` e `ORDER BY`.
3. Usar uma chave de desempate (`id`) para resultados determinísticos.
4. Medir ordenação sem leitura de arquivo.
5. Aquecer e executar 5 repetições.
6. Validar a sequência ordenada.

### Registrar
Tempo, CPU, RSS e linhas ordenadas por segundo.

## 11. Teste A6 — Transformações, tipos e valores nulos

### Objetivo
Comparar operações comuns de limpeza e preparação de dados.

### Operações
- criar coluna derivada
- converter strings em datas
- converter tipos numéricos
- preencher ou remover nulos
- normalizar texto
- criar categoria por regra condicional
- executar pipeline com 4–6 operações encadeadas

### Procedimento
1. Gerar dados com proporção conhecida de nulos e strings inválidas.
2. Definir regras e resultado esperado.
3. Implementar operações nativas nas três ferramentas.
4. Não usar UDF Python em apenas uma ferramenta; UDF deve ser um teste separado.
5. Medir operações isoladas e pipeline completo.
6. Comparar Polars eager e lazy.
7. Validar tipos, nulos, linhas e valores.

### Registrar
Tempo, CPU, RSS, linhas mantidas, nulos antes/depois e throughput.

## 12. Teste A7 — Alterações e mutações lógicas

### Objetivo
Comparar o custo de transformar ou modificar dados em memória.

### Cenários
- criar coluna derivada para todas as linhas
- modificar logicamente 1% e 50% das linhas
- acrescentar 1% de linhas
- remover linhas por condição

### Procedimento
1. Restaurar a base original antes de cada repetição.
2. Definir se a operação cria nova estrutura ou altera a existente.
3. Implementar transformação equivalente em Pandas e Polars.
4. No DuckDB, usar consulta/relacional em memória e identificar a semântica; UPDATE em tabela persistente pertence ao Benchmark B.
5. Medir operação isolada.
6. Validar quantidade e conteúdo das linhas modificadas.

### Registrar
Tempo, CPU, RSS, linhas modificadas/adicionadas/removidas e correção.

## 13. Teste A8 — CPU, memória e threads

### Objetivo
Entender uso de recursos e efeito do paralelismo.

### Procedimento
1. Escolher operações representativas: filtro, agregação, JOIN e sort.
2. Executar com configuração padrão.
3. Executar com uma thread, quando configurável.
4. Executar com 2 ou 4 threads, se suportado.
5. Monitorar CPU e RSS durante a execução.
6. Fazer aquecimento e 5 repetições.
7. Calcular speedup comparando tempo com 1 thread e N threads.
8. Registrar diferenças de configuração entre engines.

### Registrar
Tempo, CPU média/pico, RSS máximo, threads, throughput e speedup.

## 14. Monitoramento e métricas

- **Tempo:** `time.perf_counter()`
- **CPU:** `psutil` ou monitor externo contínuo
- **Memória:** RSS máximo do processo; subprocessos separados ajudam a capturar picos e isolar rodadas
- **Throughput:** linhas processadas ÷ segundos
- **Correção:** row count, schema, valores, nulos e hash normalizado

CPU acima de 100% pode indicar uso de múltiplos núcleos, dependendo da ferramenta de monitoramento. Explicar a convenção no relatório.

## 15. Resultado e gráficos

Salvar cada execução em CSV com campos:
`test_name, tool, mode, rows, repetition, elapsed_s, cpu_avg_pct, cpu_peak_pct, rss_peak_mb, output_rows, correctness, notes`

Gráficos:
- tempo vs linhas
- RSS vs linhas
- CPU vs linhas
- speedup por operação
- eager vs lazy
- threads padrão vs single-thread

## 16. Conclusão

Concluir por operação e volume. Não declarar uma ferramenta vencedora universal. Informar hardware, versões, schema, threads, limitações e variabilidade dos resultados.
