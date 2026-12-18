# Benchmark B — Pandas vs Polars vs DuckDB: processamento em disco

## 1. Objetivo

Comparar o custo de ler, consultar, transformar, atualizar e persistir datasets armazenados em disco, especialmente em CSV e Parquet. Medir tempo, CPU, memória, throughput, tamanho dos arquivos, leitura seletiva e capacidade de executar consultas sem materializar toda a base em RAM.

Este benchmark é end-to-end quando explicitamente indicado: inclui leitura, operação e escrita. Cada etapa também deve ser medida separadamente para localizar gargalos.

## 2. Ferramentas e cenários

- **Pandas:** leitura e escrita de CSV/Parquet para DataFrame.
- **Polars eager:** leitura materializada e escrita.
- **Polars lazy:** `scan_csv`/`scan_parquet`, plano otimizado e execução/coleta.
- **DuckDB:** SQL diretamente sobre arquivos CSV/Parquet e tabelas persistentes no banco.

Separar dois tipos de comparação:
1. **Arquivo → consulta → resultado:** sem materializar toda a base necessariamente.
2. **Arquivo → DataFrame/tabela em memória → operação:** inclui leitura e materialização.

Não tratar esses cenários como equivalentes sem informar o caminho executado.

## 3. Ambiente e dados

Registrar:
- CPU, RAM, sistema operacional
- Python e versões das ferramentas
- tipo e velocidade do disco
- espaço livre
- configuração de threads
- schema e seed
- compressão e parâmetros dos arquivos

Dataset com colunas:
`id, data, categoria, regiao, fornecedor_id, quantidade, preco_unitario, valor_total, status, observacao, campo_nulo`

Volumes:
- 500 linhas
- 5.000 linhas
- 100.000 linhas
- 1.000.000 linhas
- 5.000.000 ou 10.000.000, se houver capacidade

Gerar arquivos uma vez e reutilizá-los. Manter CSV e Parquet da mesma base lógica.

## 4. Preparação de arquivos

1. Gerar datasets com seed fixa.
2. Escrever CSV com encoding, separador e formato de data documentados.
3. Escrever Parquet com codec de compressão documentado (por exemplo, Snappy ou Zstandard, conforme suportado).
4. Registrar tamanho dos arquivos, schema e quantidade de linhas.
5. Criar tabelas auxiliares para JOIN.
6. Validar que CSV e Parquet representam os mesmos dados.
7. Não contar geração nem criação inicial do arquivo como parte do tempo de leitura.

## 5. Teste B1 — Leitura completa de CSV e Parquet

### Objetivo
Medir tempo e recursos para ler a base completa a partir do disco.

### Procedimento
1. Preparar previamente arquivos CSV e Parquet.
2. Medir Pandas `read_csv` e `read_parquet` em processos independentes.
3. Medir Polars eager `read_csv` e `read_parquet`.
4. Medir Polars lazy `scan_csv`/`scan_parquet` em dois tempos: criação do plano e execução/coleta de todos os dados.
5. Medir DuckDB lendo os arquivos e, separadamente, materializando o resultado quando necessário.
6. Executar aquecimento e pelo menos 5 repetições.
7. Validar linhas, schema e conteúdo.

### Registrar
Tempo, CPU, RSS máximo, tamanho do arquivo e linhas por segundo.

### Atenção
Criar um plano lazy não equivale a ler/materializar a base toda. Mostrar os tempos em separado.

## 6. Teste B2 — Leitura seletiva de colunas

### Objetivo
Comparar o custo de ler somente algumas colunas, em especial em Parquet.

### Procedimento
1. Usar um dataset com várias colunas e tipos variados.
2. Selecionar 2–3 colunas relevantes.
3. Implementar leitura seletiva no Pandas, Polars e DuckDB, conforme suportado.
4. Comparar CSV e Parquet separadamente.
5. Medir tanto a leitura materializada quanto consulta direta a arquivo.
6. Validar as colunas e valores retornados.

### Registrar
Tempo, CPU, RSS, bytes/arquivo lidos se houver medição confiável, tamanho da saída e correção.

## 7. Teste B3 — Filtro diretamente no arquivo

### Objetivo
Avaliar se a ferramenta consegue filtrar dados sem carregar tudo para uma estrutura completa em memória.

### Cenários
- filtro que retorna 1%
- filtro que retorna 50%
- filtro que retorna 90%
- filtro por data
- filtro por status ou valor
- filtro combinado com projeção

### Procedimento
1. Definir predicados e contagens esperadas.
2. Implementar leitura + filtro no Pandas como cenário end-to-end.
3. Implementar Polars lazy com scan, filtro e coleta do resultado.
4. Implementar DuckDB SQL diretamente sobre CSV/Parquet.
5. Medir consulta sem conversão do resultado para outra biblioteca.
6. Medir conversão/materialização em um cenário separado.
7. Executar 5 repetições.
8. Validar resultado.

### Registrar
Tempo, CPU, RSS, linhas retornadas, throughput e correção.

## 8. Teste B4 — Agregação e GROUP BY sobre arquivos

### Objetivo
Comparar agregações executadas a partir de arquivos sem necessariamente carregar toda a base.

### Operações
- contagem por categoria
- soma e média por região
- agrupamento por mês e categoria
- agregação com filtro prévio
- agrupamento por múltiplas chaves

### Procedimento
1. Preparar CSV e Parquet equivalentes.
2. Implementar fluxo de leitura completa + agregação em Pandas.
3. Implementar scan + agregação lazy em Polars.
4. Implementar SQL no DuckDB diretamente sobre os arquivos.
5. Separar leitura, execução e conversão do resultado.
6. Aquecer e executar 5 repetições.
7. Validar grupos e valores, normalizando ordem e definindo tolerância numérica.

### Registrar
Tempo, CPU, RSS, quantidade de grupos, tamanho do resultado e correção.

## 9. Teste B5 — JOIN entre arquivos/tabelas

### Objetivo
Medir cruzamentos de dados quando uma ou ambas as tabelas estão armazenadas em disco.

### Cenários
- tabela grande + tabela pequena
- duas tabelas grandes
- chave única
- chave repetida 1:N
- correspondência parcial

### Procedimento
1. Gerar e salvar tabela principal e tabela de referência em CSV e Parquet.
2. Controlar cardinalidade e match rate.
3. Medir leitura + JOIN em Pandas.
4. Medir Polars lazy scan + join + coleta.
5. Medir DuckDB SQL JOIN diretamente sobre os arquivos.
6. Medir separadamente eventual materialização do resultado.
7. Validar cardinalidade, conteúdo e linhas esperadas.

### Registrar
Tempo, CPU, RSS, linhas de entrada/saída, tamanho do resultado e correção.

## 10. Teste B6 — Ordenação e ORDER BY em disco

### Objetivo
Comparar leitura e ordenação de datasets armazenados.

### Procedimento
1. Preparar arquivos com ordem inicial aleatória.
2. Definir coluna de ordenação e desempate determinístico.
3. Medir leitura + ordenação + materialização em Pandas.
4. Medir Polars lazy scan + sort + coleta.
5. Medir DuckDB SQL `ORDER BY` sobre arquivos.
6. Se houver uso de temporários/spill, registrar diretório, tamanho e configuração.
7. Validar ordem final.
8. Separar o tempo de escrita do resultado.

### Registrar
Tempo, CPU, RSS, uso de temporários e linhas ordenadas por segundo.

## 11. Teste B7 — Pipeline completo: leitura, transformação e escrita

### Objetivo
Medir um fluxo real de preparação de dados.

### Pipeline de exemplo
1. Ler arquivo de origem.
2. Converter tipos e datas.
3. Tratar nulos.
4. Filtrar registros inválidos.
5. Criar `valor_total`.
6. Agrupar ou enriquecer com tabela de referência.
7. Gravar resultado em Parquet.

### Procedimento
1. Definir regras, schema final e resultado esperado.
2. Implementar pipeline equivalente em Pandas, Polars eager, Polars lazy e DuckDB.
3. Medir o pipeline completo.
4. Medir etapas individuais em outra rodada para identificar gargalos.
5. Executar 5 repetições com arquivos de saída exclusivos.
6. Reabrir cada saída e validar conteúdo e schema.

### Registrar
Tempo total e por etapa, CPU, RSS, bytes lidos/escritos, tamanho final e correção.

## 12. Teste B8 — Escrita e formatos de saída

### Objetivo
Comparar custo e tamanho ao persistir resultados em CSV e Parquet.

### Procedimento
1. Usar um DataFrame/tabela de origem equivalente.
2. Escrever CSV e Parquet em cada ferramenta.
3. Definir encoding, compressão, schema e opções.
4. Medir escrita sem incluir geração dos dados.
5. Registrar tamanho do arquivo.
6. Reabrir arquivo e medir leitura posterior em um teste separado.
7. Validar valores, tipos lógicos e nulos.

### Registrar
Tempo de escrita, CPU, RSS, tamanho final, razão de compressão e correção.

### Atenção
CSV não preserva tipos da mesma maneira que Parquet. Definir schema de leitura e comparar dados lógicos, não apenas tipos físicos inferidos.

## 13. Teste B9 — UPDATE e alteração em banco persistente

### Objetivo
Medir alteração de dados em tabela persistente no DuckDB e comparar com o custo de transformar e regravar arquivos usando Pandas/Polars.

### Cenários
- atualizar 1% das linhas
- atualizar 50% das linhas
- inserir novas linhas
- apagar linhas por condição
- consultar tabela após alteração
- transformação completa + regravação em arquivo como comparação end-to-end

### Procedimento
1. Criar banco DuckDB e tabela inicial a partir do dataset.
2. Criar cópia/restauração da base para cada repetição.
3. Executar `UPDATE`, `INSERT` ou `DELETE` com predicado controlado.
4. Medir a operação isolada e consulta posterior.
5. Para Pandas/Polars, carregar arquivo, transformar e gravar nova versão; identificar que é outro modelo de alteração.
6. Medir também fluxo completo desde arquivo.
7. Validar quantidade de linhas e valores modificados.

### Registrar
Tempo da alteração, tempo de leitura/escrita, CPU, RSS, bytes escritos, linhas alteradas e correção.

### Atenção
Não comparar UPDATE SQL isolado com transformação de DataFrame sem contabilizar leitura e persistência. Apresentar ambos como cenários distintos.

## 14. Teste B10 — Cache frio e quente

### Objetivo
Identificar o efeito do cache do sistema operacional e da ferramenta sobre leituras repetidas.

### Procedimento
1. Definir se o cenário será cache quente ou frio.
2. Para cache quente, executar uma leitura inicial e repetir imediatamente, registrando as rodadas.
3. Para cache frio, usar método confiável e seguro de limpar/evitar cache apenas se o ambiente permitir; não presumir cache frio após reiniciar o processo.
4. Registrar a política e limitações.
5. Comparar CSV e Parquet, volume e ferramenta.
6. Não misturar resultados de cache frio e quente na mesma média.

### Registrar
Tempo, CPU, RSS, tipo de cache assumido e notas sobre a confiabilidade do procedimento.

## 15. Teste B11 — Escalabilidade, RAM limitada e spill

### Objetivo
Avaliar como ferramentas se comportam com bases grandes e memória limitada.

### Procedimento
1. Medir RAM disponível e espaço livre.
2. Escolher uma operação que possa ser executada diretamente sobre arquivo: filtro + agregação, JOIN ou sort.
3. Aumentar dataset gradualmente.
4. Executar cada combinação em subprocesso independente.
5. Definir timeout e limite de memória conservadores.
6. Registrar sucesso, timeout, erro de memória e spill para disco.
7. Monitorar RSS e diretórios temporários.
8. Validar resultado em volume menor ou por processamento em chunks.
9. Não deixar o benchmark comprometer o sistema operacional.

### Registrar
Tempo, RSS máximo, CPU, status, tamanho do dataset, uso de temporários e throughput.

## 16. Monitoramento e métricas

- Tempo com `time.perf_counter()`
- CPU média e pico por monitor contínuo
- RSS máximo do processo
- throughput de linhas por segundo
- bytes lidos e escritos, quando mensuráveis
- tamanho do arquivo de entrada e saída
- correção dos resultados
- status: sucesso, erro, timeout ou OOM

CPU acima de 100% pode representar uso de múltiplos núcleos. Documentar a convenção.

## 17. Repetições e condições

1. Executar uma rodada de aquecimento.
2. Fazer pelo menos 5 repetições medidas.
3. Usar subprocessos independentes para medir pico de memória e evitar contaminação entre testes.
4. Registrar todas as repetições.
5. Apresentar mediana, média, desvio padrão, mínimo e máximo.
6. Documentar cache, threads, compressão, versões e hardware.
7. Não descartar outliers sem justificativa explícita.

## 18. Arquivo de resultados

Salvar resultados em CSV:
`test_name, tool, mode, rows, input_format, compression, repetition, elapsed_s, cpu_avg_pct, cpu_peak_pct, rss_peak_mb, bytes_read, bytes_written, output_rows, output_bytes, correctness, status, notes`

Salvar metadados do ambiente em JSON.

## 19. Gráficos recomendados

- leitura completa CSV vs Parquet
- leitura seletiva CSV vs Parquet
- tempo de consulta direta vs materialização
- tempo e RAM por volume
- pipeline end-to-end
- escrita e tamanho dos formatos
- DuckDB UPDATE vs transformação + regravação
- cache quente vs frio
- sucesso/falha e ponto de ruptura

## 20. Conclusão

Concluir por tipo de workload: leitura completa, leitura seletiva, consulta, agregação, JOIN, sort, pipeline e persistência. Informar que resultados dependem de hardware, schema, tamanho, compressão, cache e configuração. Evitar declarar um vencedor absoluto.
