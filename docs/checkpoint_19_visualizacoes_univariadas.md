# Checkpoint 19 — Visualizações univariadas

Concluí as oito visualizações univariadas: histograma e boxplot de idade, volume anual, gênero, cor ou raça, escolaridade, distribuição partidária e resultados eleitorais.

## Controles e achados
- 3.490 candidaturas: 2.059 em 2022 e 1.431 em 2026 (-30,50%).
- Idade: 2.057 e 1.431 registros válidos; médias 48,86 e 49,87 anos.
- Gênero: participação feminina 32,83% e 32,84%.
- Cor ou raça: participação branca 64,30% e 66,95%; categorias originais preservadas.
- Superior completo: 58,62% e 64,08%.
- Partidos: 36 siglas normalizadas; dez destacados por volume consolidado, demais agrupados apenas para visualização. Participação dos dez: 42,20% e 56,39%.
- Eleitos: 94 em cada pleito; proporções sobre todas as candidaturas de 4,57% e 6,57%. Mantive #NULO separado.

Os controles apresentados no Colab confirmaram os totais e frequências relativas. Verifiquei a versão do notebook na branch feature/setup (156 células, sem saídas de erro registradas; blob f5f69939176223c7c1e0f0cf2f7ac2a9e964456e). Não reexecutei o notebook nesta verificação.

## Continuidade
- Figura 9: gênero × resultado eleitoral; depois cor ou raça, idade e escolaridade × resultado.
- Comparar denominadores incluindo e excluindo #NULO na seção 5; comparação ainda não executada formalmente.
- Definir regras longitudinais de recorrência e reeleição, tratar duplicidades de CPF e documentar limitações.
- Manter pendentes a revisão final de privacidade, documentação de fallback e reprodutibilidade.

Sem merge com main neste checkpoint.
