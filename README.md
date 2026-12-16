# MVP — Análise de Dados e Boas Práticas | Eleições SP 2022 × 2026

Projeto acadêmico de Bruno Lopes, Pós-graduação em Ciência de Dados e Analytics (PUC-Rio).

## Objetivo
Realizar análise exploratória e preparação de dados das candidaturas a deputado estadual por São Paulo nas eleições gerais de 2022 e 2026, examinando recorrência de candidaturas, resultados eleitorais e diferenças na autodeclaração de cor ou raça.

## Perguntas
- **H1:** Quantos candidatos participaram de ambos os pleitos?
- **H2:** Quantos foram reeleitos, não reeleitos ou eleitos em 2026 após não eleição em 2022?
- **H3:** Quantos candidatos recorrentes apresentaram diferença em `DS_COR_RACA`?
- **H4:** Como variam as proporções de eleitos em 2026 entre candidatos com e sem alteração declaratória?

## Notebook
[Trabalho no Google Colab](https://colab.research.google.com/drive/1uemNvfJeEQYpPKQGWmifbYei1SyuOOHa)

O notebook constitui o relatório principal e será sincronizado com este repositório após validação da versão atual no Colab.

## Fonte
Portal de Dados Abertos do Tribunal Superior Eleitoral (TSE), arquivos `consulta_cand_2022.zip` e `consulta_cand_2026.zip`. Consulte [instruções de obtenção](data/README.md) e [metodologia preliminar](docs/metodologia.md).

## Princípios
- Análise descritiva, sem treinamento de modelos.
- Preservação de dados originais, rastreabilidade dos tratamentos e validação antes/depois.
- Identificadores pessoais não devem ser publicados no GitHub.
- Interpretações e conclusões serão revisadas antes da entrega.
- A declaração de uso de IA será incluída ao final do notebook, na entrega.

## Progresso — 16/12/2026
Seção 3 concluída: 3.490 registros de candidaturas (2.059 em 2022 e 1.431 em 2026), 51 atributos e 14/14 testes de consolidação aprovados. Próxima etapa: análise exploratória. Consulte [Checkpoint 07](docs/checkpoint_2026-12-16.md) e [decisões metodológicas](docs/decisoes_metodologicas.md).
