# Metodologia — planejamento

**Recorte:** São Paulo (`SG_UF=SP`), deputado estadual (`CD_CARGO=7`), eleições ordinárias de 2022 e 2026, primeiro turno.

**H1:** candidatos presentes nos dois pleitos.

**H2:** reeleição, não reeleição e eleição em 2026 após não eleição em 2022.

**H3:** divergência em `DS_COR_RACA` entre candidaturas recorrentes.

**H4:** comparação descritiva da eleição em 2026 por manutenção/alteração na autodeclaração.

**Premissas:** `ELEITO POR QP` e `ELEITO POR MÉDIA` são eleitos; suplentes não são eleitos diretamente; `#NULO` indica resultado indeterminado e deve ser tratado à parte. O cruzamento por CPF é hipótese técnica, a validar quanto à disponibilidade, unicidade e privacidade. Não interpretar alterações declaratórias como evidência de motivação.

O notebook é o relatório acadêmico principal. As interpretações e conclusões serão revisadas antes da entrega. A declaração de uso de IA será incluída no final do notebook.

## Preparação concluída
Filtros aplicados sequencialmente, com registro de exclusões. Consolidação vertical com `pd.concat`, sem deduplicação ou imputação. Parâmetros numéricos convertidos com `str()` para compatibilidade com a leitura textual. Consulte [decisões metodológicas](decisoes_metodologicas.md).
