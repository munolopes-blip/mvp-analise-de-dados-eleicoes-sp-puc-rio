# Checkpoint 20 — Análise exploratória

Data: 16/12/2026 (sessão de trabalho).

## Estado

Notebook: `notebooks/MVP_Analise_de_Dados_Eleicoes_SP.ipynb`, branch `feature/setup`. Blob verificado: `daca4577abd659096f894db36586865c32def964`. 178 células; síntese 4.3.14 presente e saída de validação da Figura 12 presente. PR #1 deve permanecer em desenvolvimento, sem merge.

## Entregas concluídas

12 visualizações: histograma e boxplot de idade, volume, gênero, cor ou raça, escolaridade, partidos, resultado eleitoral, gênero × resultado, cor ou raça × resultado, idade × resultado e escolaridade × resultado. Controles e interpretações desenvolvidos na sessão.

## Evidências principais

- 3.490 candidaturas: 2.059 em 2022 e 1.431 em 2026 (-30,50%); 94 eleitos em cada ano (4,57% e 6,57%).
- Figura 11: 3.308 registros, 188 eleitos; 180 resultados indefinidos e 2 idades ausentes excluídos apenas da visualização. Índices e quatro campos temporais validados antes da incorporação da idade. Médias dos eleitos 50,90 e 49,83; não eleitos 48,62 e 49,75. IQR dos eleitos 19 e 23,25; não eleitos 15 e 16,25. Sete extremos preservados.
- Figura 12: 3.490 registros, oito categorias, 16 combinações, 188 eleitos. Superior completo: 75/1.207 (6,21%) e 83/917 (9,05%); composição dos eleitos 79,79% e 88,30%. Resultados indefinidos mantidos no denominador. Categorias sem candidaturas têm percentual indefinido.
- Resultados descritivos, sem inferência causal ou conclusão individual de reeleição ou mudança racial.

## Retomada

Iniciar seção 5: revisar template e definir D1–D3; executar e comparar pelo menos duas alternativas para uma decisão; justificar ausência de split em análise descritiva. Construir base longitudinal com CPF estruturalmente válido e tratamento explícito das duplicidades, distinguir recorrência de reeleição, investigar mudanças de autodeclaração e partido, avaliar H1–H4. Controles preliminares de CPF: 2.053 distintos válidos em 2022, 1.431 em 2026, 287 comuns, 1.766 exclusivos de 2022 e 1.144 exclusivos de 2026; revalidar na seção 5.

Pendências finais: dicionário de variáveis derivadas, declaração de IA, backup restrito dos dados brutos e manifesto SHA-256, revisão de privacidade das saídas, checklist e revisão do PR. Não publicar identificadores pessoais nos novos documentos.
