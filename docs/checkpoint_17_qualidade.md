# Checkpoint 17 — Diagnóstico de qualidade

Data: 16/12/2026

## Evidências revisadas

Consolidei 3.490 candidaturas (2.059 em 2022 e 1.431 em 2026), com 51 variáveis originais. Os 14 testes de consolidação e os 20 controles de correspondência código–descrição foram aprovados. Não identifiquei divergências de descrição entre códigos comuns aos pleitos.

| Resultado eleitoral | 2022 | 2026 |
|---|---:|---:|
| Eleito por QP | 85 | 86 |
| Eleito por média | 9 | 8 |
| Não eleito | 726 | 301 |
| Suplente | 1140 | 955 |
| #NULO | 99 | 81 |
| Total | 2059 | 1431 |

Identifiquei 94 registros classificados como eleitos em cada ano. Optei por manter suplentes e resultados #NULO separados; a classificação binária e seu denominador serão explicitados no pré-processamento. A situação da candidatura apresenta 1.868 registros aptos e 191 inaptos em 2022, mas 1.431 registros #NE em 2026. Por isso, não aplicarei filtros assimétricos por aptidão.

## Decisões de qualidade

Preservei as candidaturas originais, sem eliminar registros por repetição de CPF. Identifiquei quatro repetições excedentes de CPF estruturalmente válido em 2022 e dois registros com CPF inválido, também sem data de nascimento. A análise longitudinal preliminar contém 2.053 CPFs válidos distintos em 2022, 1.431 em 2026, 287 comuns, 1.766 exclusivos de 2022 e 1.144 exclusivos de 2026. A validade estrutural não comprova titularidade. A recorrência não equivale a reeleição.

Calculei 3.488 idades e identifiquei 11 valores extremos superiores pelo IQR, que não serão removidos apenas por esse critério. Preservei as categorias oficiais de cor ou raça, distinguindo ausência e não divulgação.

## Continuidade

- Finalizar a síntese 4.1.7 no notebook e avançar para 4.2.
- Revisar os textos em primeira pessoa ou linguagem técnica direta, evitando referências a 'o aluno'.
- Versionar o notebook Colab na branch feature/setup após verificar código e saídas quanto a identificadores pessoais e segredos.
- Implementar fallback de dados em armazenamento restrito, com manifesto e SHA-256; não publicar CSVs brutos no repositório público.
- Validar as regras definitivas de desempenho, reeleição e consolidação por pessoa/ano na seção 5.

Este checkpoint registra os resultados informados da execução no Colab; não substitui a revisão integral do arquivo ipynb.
