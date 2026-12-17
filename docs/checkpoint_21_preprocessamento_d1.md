# Checkpoint 21 — Pré-processamento D1

Data: 17/12/2026

Notebook verificado na branch feature/setup: `notebooks/MVP_Analise_de_Dados_Eleicoes_SP.ipynb` (blob `03f471f06b61adfb78c9049b5725adad3b869057`, 198 células). Seção 5.2.8 presente e saída de validação da base definitiva confirmada.

## Decisão D1 concluída

Base original: 3.490 candidaturas, 51 variáveis. Dois registros com CPF estruturalmente inválido; quatro grupos duplicados válidos em 2022, todos elegíveis para resolução contextual.

| Indicador | A | B |
|---|---:|---:|
| Registros mantidos | 3480 | 3484 |
| Exclusões | 10 | 6 |
| Recorrentes | 286 | 287 |
| Pessoas distintas | 3194 | 3197 |
| Eleitos preservados | 188 | 188 |

Selecionada B: redução de 40% das exclusões, ganho de cobertura de 0,1146 p.p. e recuperação de uma pessoa recorrente. Figura 13 validada pelo usuário, exportada no Colab a 300 DPI.

`df_pessoa_ano`: 3484 linhas, 53 variáveis; 2053 em 2022 e 1431 em 2026. Chave ANO_ELEICAO + CPF_TRATADO única; nenhum CPF estruturalmente inválido remanescente. Base original preservada. Validação estrutural não equivale a confirmação cadastral.

## Continuidade

D2: cruzamento longitudinal por CPF e validação complementar de identidade entre pleitos; D3: variáveis derivadas. Contagens preliminares: 1766 somente 2022, 1144 somente 2026, 287 em ambos. Não interpretar ausência como ausência de candidatura em outros cargos/UFs.

Pendências: execução integral independente no Colab, revisão de privacidade, contingência da fonte TSE e manifesto de integridade, avaliação das hipóteses e checklist final. Manter branch feature/setup e PR aberto, sem merge.
