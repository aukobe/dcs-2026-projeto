# Entrega final – rodada final com o data lake da turma [RF-05, RF-10, RF-27, RF-28]

- **Executor:** autor
- **Data e hora:** 2026-12-02, das 21h32 às 22h23 UTC (horários dos logs: make sync às 21:32:10Z, make cobertura às 21:34:40Z; o último make test terminou antes de 22h23, quando a saída foi gravada)
- **Ambiente:** Codespace do repositório, `.env` apontando para o data lake da turma (`lake-aulas-mackenzie.afonsolelis.tech`, bucket `tcg`)
- **Saída completa:** `/tmp/final.txt` (fora do repositório, 1171 linhas); abaixo, só as linhas relevantes, copiadas sem alteração. Arquivo conferido antes da cópia: nenhum usuário, senha ou chave na saída; só aparecem o endpoint público e nomes de testes com `MINIO_ACCESS_KEY`, `MINIO_SECRET_KEY` e `secrets`.
- **Pendências:** fecha a P-02 e a P-04 de `docs/pendencias_aula08.md`.

## Roteiro seguido

1. make sync
2. make silver
3. make gold
4. make cobertura
5. make test (antes das correções T-59 e T-60)
6. make test (acrescentado depois dos commits das correções T-59 e T-60)

## make sync

Os 116 arquivos de `origin/dados-raw:raw/` já estavam no data lake: todos recusados por já existirem, nenhum regravado (RF-05).

```text
2026-12-02T21:32:10Z INFO tcg.sync.leitor_branch: arquivos em origin/dados-raw:raw/: 116
2026-12-02T21:32:35Z INFO __main__: sincronização encerrada: enviados=0 recusados=116 fora_do_escopo=0 falhas=0
```

## make silver

```text
2026-12-02T21:33:08Z INFO __main__: quarentena por tabela: preco_diario: 0, cambio_diario: 0, demais: 0
2026-12-02T21:33:32Z INFO __main__: linhas gravadas por tabela: colecao: 1, produto: 281, cambio_diario: 25, cdi_diario: 24, preco_diario: 12934, quarentena: 0
```

A `preco_diario` foi gravada em 29 partições, de `data=2026-11-03` a `data=2026-12-01`.

## make gold

```text
2026-12-02T21:34:17Z INFO __main__: coleções na gold: 23237, 23821, 24073, 24269, 24325, 24380, 24541, 24688
2026-12-02T21:34:35Z INFO __main__: linhas gravadas por tabela: dim_colecao: 8, dim_produto: 2491, fato_preco_diario: 49235, dim_data: 30, dim_acabamento: 3, fato_cambio_diario: 30
2026-12-02T21:34:40Z INFO __main__: carteiras gravadas (taxa_venda=0.15, propria=calculada): composicao_carteira: 22, liquidacao_carteira: 290, liquidacao_item: 986, metricas_carteira: 10, gold_turma_carteira: 145
```

## make cobertura

```text
2026-12-02T21:34:40Z INFO __main__: cobertura: 29 datas, 0 faltantes
periodo: 2026-11-03 a 2026-12-01 (29 datas)
resumo: 29 datas, 29 com bruto, 0 registradas, 0 faltantes
```

Nenhuma data faltante: nada a acrescentar na tabela "Dias sem coleta" do README.

## make test

Antes das correções T-59 e T-60:

```text
======================== 463 passed in 76.00s (0:01:16) ========================
```

Depois das correções T-59 e T-60:

```text
======================== 476 passed in 69.99s (0:01:09) ========================
```

## Painel com os dados reais e correções T-59 e T-60

Ao abrir o painel (`make painel`) com os dados reais desta rodada, dois problemas apareceram com as coleções novas da turma:

- **Placar da turma (RF-28):** quebrou com coleções cuja gold_turma está fora do contrato do RF-26.
- **P3 (RF-17):** a DRI sumiu do gráfico, porque a base 100 passou a ser o primeiro dia comum a todas as coleções, depois do último dia da DRI.

As duas foram corrigidas nas tarefas T-59 (commits 2d4fd59, b5753e5 e 1265d0b; `docs/evidencias/T-59_placar_contrato.txt`) e T-60 (commits 2cde899 e afe3118; `docs/evidencias/T-60_p3_dri.txt`). Depois dos commits, o autor conferiu no painel:

- **Placar:** 4 coleções válidas no placar e 3 avisadas por gold_turma fora do contrato: MEW (23237), BLK (24325) e PBL (24688).
- **P3:** a DRI e seis coleções, com base desde 27/11; a JTG fica fora, com aviso.
- **P5:** 7 coleções.

## Backup do bruto (P-02)

- **Comando:** `git archive` de `origin/dados-raw`, caminho `raw/`.
- **Arquivo:** `backup_raw_dri_2026-12-02.tar.gz`
- **sha256:** `49dde8ce87ad281c3ec85cfb5ee7f071b4bef79375d6fe045120ec8615e8b5ad`
- **Guarda:** pelo autor, fora do repositório e do data lake da turma.

## Limite desta evidência

A coleta diária no GitHub Actions continua ativa depois de 2026-12-02. As datas posteriores a 2026-12-01 não estão nesta evidência: nem na cobertura, nem na silver e na gold, nem no backup.
