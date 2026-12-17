# Checkpoint 18 — Estatísticas descritivas

## Escopo e evidência
Concluí as análises computacionais da seção 4.2 e a síntese 4.2.8 no [notebook](../notebooks/MVP_Analise_de_Dados_Eleicoes_SP.ipynb), branch feature/setup. Versão revisada: blob 1459dbe0b1b266367d641ddb0feeef4c781a9917, 134 células. As dez células analíticas da seção possuem saídas salvas; não há saídas do tipo error. A revisão foi estática, sem reexecução integral.

## Resultados
| Indicador | 2022 | 2026 |
|---|---:|---:|
| Candidaturas | 2059 | 1431 |
| Idade média | 48,86 | 49,87 |
| Idade mediana | 49 | 50 |
| Participação feminina (%) | 32,83 | 32,84 |
| Branca (%) | 64,30 | 66,95 |
| Parda (%) | 21,03 | 19,85 |
| Preta (%) | 13,31 | 11,88 |
| Indígena (%) | 0,29 | 0,56 |
| Superior completo (%) | 58,62 | 64,08 |
| Siglas originais | 32 | 28 |
| Eleitos | 94 | 94 |
| Proporção de eleitos (%) | 4,57 | 6,57 |
| Candidaturas por eleito | 21,90 | 15,22 |
| Suplentes | 1140 | 955 |
| Não eleitos | 726 | 301 |
| #NULO | 99 | 81 |

A base contém 3490 candidaturas; a redução foi de 628 (-30,50%). Utilizei frequências absolutas e relativas e desvio-padrão populacional (ddof=0). Mantive as categorias originais e os marcadores especiais. A proporção de eleitos usa todos os registros, não apenas aptos. Resultados agregados não demonstram reeleição ou mudança racial individual.

## Diagnóstico partidário
Identifiquei 37 siglas originais, 23 comuns, nove exclusivas de 2022 e cinco de 2026. A normalização diagnóstica de PC do B / PCDOB reduziu a cardinalidade consolidada para 36, sem modificar a base original. A equivalência institucional requer validação documental. Recomendo complementar a interpretação do notebook com o resultado explícito 37 → 36.

## Pendências e continuidade
- Seção 4.3: visualizações univariadas e bivariadas, com achados, evidências e relação com hipóteses.
- Seção 5: consolidação individual por CPF válido; comparação efetiva de alternativas de classificação racial; critérios de eleição e reeleição; padronização partidária complementar. Não equiparar #NULO automaticamente a não eleito.
- Revisão de privacidade: busca textual de padrões de CPF nas saídas não encontrou ocorrências; não constitui auditoria completa. Rever exposição da matrícula acadêmica antes da entrega pública.
- Revisar hierarquia de títulos (4.2.1 ainda sem cabeçalho Markdown próprio), dicionário de variáveis derivadas, declaração de uso de IA, manifesto/checksums e fallback restrito dos dados brutos.
- Manter PR #1 aberto, sem merge. Próxima etapa: seção 4.3.
