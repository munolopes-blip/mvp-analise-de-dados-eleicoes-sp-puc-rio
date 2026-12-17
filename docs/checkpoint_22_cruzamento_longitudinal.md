# Checkpoint 22 — Pré-processamento D1 e D2

Data: 17/12/2026. Branch: `feature/setup`. PR #1, sem merge.

## D1 — Identificadores
Base original: 3.490 candidaturas. Dois CPFs estruturalmente inválidos e quatro grupos duplicados válidos (oito registros), todos em 2022. Alternativa A: exclusão conservadora, 3.480 registros; B: resolução contextual com único APTO e atributos de identidade consistentes, 3.484 registros. B reduz exclusões de 10 para 6 (40%), recupera quatro observações e uma pessoa recorrente. Ambas preservam 188 candidaturas eleitas. B adotada. Figura 13 validada.

## D2 — Cruzamento longitudinal
FULL OUTER JOIN por CPF tratado, cardinalidade 1:1. 3.197 pessoas, 117 variáveis; 1.766 somente 2022, 1.144 somente 2026, 287 ambos. Cobertura D1 100%, zero exclusões e duplicidades. Recorrência: 13,98% sobre 2022, 20,06% sobre 2026, 8,98% sobre união. Figura 14 proporcional validada, PNG 300 DPI. Identidade: 276 integralmente consistentes, oito divergências nominais, três de nascimento, nenhuma simultânea. Cenários principal 287, intermediário 284, conservador 276. CPF não equivale a confirmação cadastral independente. 18/18 controles finais aprovados conforme execução reportada no Colab.

| Base | Linhas | Colunas |
|---|---:|---:|
| df_analise | 3490 | 51 |
| df_pessoa_ano | 3484 | 53 |
| df_longitudinal | 3197 | 117 |

## Reprodutibilidade e pendências
Teste em janela anônima encontrou bloqueio de execução múltipla do Colab por compartilhamento com permissão de escrita. Recomenda-se testar cópia privada ou notebook aberto do GitHub, em runtime limpo, após revisão do código. Não é falha Python demonstrada. Teste integral ainda pendente. Verificar acesso independente aos dados TSE e fallback restrito; não publicar identificadores pessoais.

A versão do notebook no GitHub verificada antes deste commit tem 198 células, blob `03f471f06b61adfb78c9049b5725adad3b869057`, ainda sem a consolidação final D2 e Figura 14. É necessário salvar a versão atual do Colab na mesma branch. Este documento registra resultados reportados, não substitui o notebook.

Próximas etapas: D3 engenharia de variáveis, seção 6 hipóteses e sensibilidade, seção 7 boas práticas, revisão de privacidade, manifesto e hashes dos dados, teste integral e revisão do PR.
