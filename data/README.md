# Dados e reprodução

Fonte primária: [Portal de Dados Abertos do TSE](https://dadosabertos.tse.jus.br/).

| Pleito | Arquivo oficial | CSV utilizado dentro do ZIP |
| --- | --- | --- |
| 2022 | [consulta_cand_2022.zip](https://cdn.tse.jus.br/estatistica/sead/odsele/consulta_cand/consulta_cand_2022.zip) | `consulta_cand_2022_SP.csv` |
| 2026 | [consulta_cand_2026.zip](https://cdn.tse.jus.br/estatistica/sead/odsele/consulta_cand/consulta_cand_2026.zip) | `consulta_cand_2026_SP.csv` |

O [notebook](../notebooks/MVP_Analise_de_Dados_Eleicoes_SP.ipynb) realiza o download, registra metadados e valida a integridade dos arquivos. A leitura utiliza codificação `latin-1` e separador `;`. O recorte compreende São Paulo (`SG_UF=SP`), deputado estadual (`CD_CARGO=7`), eleição ordinária (`CD_TIPO_ELEICAO=2`) e primeiro turno (`NR_TURNO=1`).

## Versão de referência

Os hashes SHA-256 abaixo correspondem aos arquivos que fundamentam os resultados registrados no notebook.

| Arquivo | SHA-256 |
| --- | --- |
| ZIP 2022 | `505fd09bdb5aa59fde505225d5d5af9c9eef02e745bdbb087d20b01fc5ff617e` |
| CSV SP 2022 | `90c8179d45516ca4c937e6074213ca9c6db00ea2de6729cf41c481bacaa84672` |
| ZIP 2026 | `84c62a148de36f2ceafa5fc8a73d64f900087bae4c608ac78b8dc174d5fecbba` |
| CSV SP 2026 | `1512ce1bf2f214050d21d81df9b7a27ac4375701187b6217488f923a8080f87c` |

Os endereços do TSE podem disponibilizar versões atualizadas; o hash identifica os bytes de referência, mas não garante a disponibilidade futura dessa versão. Uma divergência exige avaliação da fonte e dos resultados antes de prosseguir.

As pastas `data/raw/` e `data/processed/` são criadas durante a execução e não devem ser versionadas. O manifesto de metadados é gerado pelo notebook em `data/metadata/manifesto_dados_tse.json`, sem necessidade de redistribuir os dados individuais. A documentação de campos e marcadores está na seção 2 do notebook e no LEIAME oficial do TSE.
