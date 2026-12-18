# MVP — Análise de Dados e Boas Práticas | Eleições SP 2022 × 2026

Projeto acadêmico de Bruno Lopes — Pós-graduação em Ciência de Dados e Analytics, PUC-Rio.

**[Abrir notebook no Google Colab](https://colab.research.google.com/drive/1uemNvfJeEQYpPKQGWmifbYei1SyuOOHa)** · [Consultar notebook versionado](notebooks/MVP_Analise_de_Dados_Eleicoes_SP.ipynb)

## Objetivo

Comparar as candidaturas a deputado estadual em São Paulo nas eleições gerais ordinárias de 2022 e 2026 (primeiro turno), investigando recorrência, reeleição, alterações nos registros de autodeclaração de cor ou raça e diferenças descritivas de desempenho eleitoral.

## Principais resultados

| Hipótese | Resultado observado |
| --- | --- |
| H1 — Recorrência | 287 candidatos recorrentes entre 3.197 pessoas identificadas (8,98%). |
| H2 — Reeleição | 53 reeleitos de 72 candidatos elegíveis à análise (73,61%); 19 não reeleitos e 10 eleitos em 2026 após não eleição em 2022. |
| H3 — Autodeclaração | 39 de 287 recorrentes apresentaram alteração (13,59%); 248 mantiveram (86,41%). |
| H4 — Desempenho eleitoral | Entre os resultados determinados, a taxa de eleição foi de 25,31% para quem manteve a declaração (61/241) e de 5,56% para quem a alterou (2/36); diferença absoluta de 19,76 p.p., calculada antes do arredondamento. |

A população original contém 3.490 candidaturas (2.059 em 2022 e 1.431 em 2026). A análise de sensibilidade, com três critérios de identificação longitudinal, preservou a direção da diferença de H4. O estudo é descritivo e não estabelece causalidade, motivações individuais ou conclusões inferenciais.

## Metodologia

1. Obtenção dos arquivos oficiais do TSE, filtros de recorte e controle de integridade por SHA-256.
2. Diagnóstico de qualidade, estatísticas descritivas e análise exploratória.
3. D1 — tratamento de identificadores e duplicidades; D2 — cruzamento longitudinal; D3 — engenharia de variáveis analíticas.
4. Análise das hipóteses, sensibilidade, controles de qualidade e conclusão.

O notebook é o relatório acadêmico completo: apresenta o dicionário de dados, as decisões metodológicas, 17 figuras, referências, limitações, checklist e declaração de uso de inteligência artificial.

## Reprodução

1. Abra o [notebook no Google Colab](https://colab.research.google.com/drive/1uemNvfJeEQYpPKQGWmifbYei1SyuOOHa).
2. Execute as células em ordem, desde a seção 3. O notebook registra as versões do ambiente, obtém os arquivos do TSE e compara os hashes com os dados de referência.
3. Caso os arquivos na fonte oficial tenham mudado, verifique a versão antes de prosseguir. Não ignore falhas de integridade.
4. Confira os controles e os resultados das seções 3 a 7. Consulte [orientações sobre os dados](data/README.md) e [bibliotecas registradas no ambiente](requirements.txt).

## Estrutura do repositório

- `notebooks/`: notebook principal com código, metodologia e resultados.
- `data/README.md`: fontes e orientações de obtenção.
- `requirements.txt`: versões das bibliotecas registradas no ambiente de desenvolvimento.
- `.gitignore`: regras de exclusão de dados individuais e materiais de trabalho.

## Fonte e privacidade

Fonte primária: [Portal de Dados Abertos do Tribunal Superior Eleitoral](https://dadosabertos.tse.jus.br/). O projeto prioriza resultados agregados e não redistribui os arquivos brutos nem bases individuais tratadas. Os dados originais são obtidos pelos procedimentos documentados no notebook.

As análises se restringem ao recorte definido; os resultados não devem ser generalizados para outros cargos ou eleições.
