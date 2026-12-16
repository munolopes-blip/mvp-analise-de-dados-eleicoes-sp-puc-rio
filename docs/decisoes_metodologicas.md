# Registro de decisões metodológicas

| ID | Decisão | Justificativa | Seção |
|---|---|---|---|
| DM-01 | Leitura textual e conversão dos parâmetros numéricos com str() | Preservar zeros à esquerda e garantir compatibilidade dos filtros | 3.5 / 3.8 |
| DM-02 | Preservar originais e trabalhar com cópias | Comparar antes e depois dos tratamentos | 3.6 |
| DM-03 | SHA-256 do ZIP e CSV e manifesto JSON | Identificar versões e alterações; hash não recupera versões antigas | 3.4 |
| DM-04 | Utilizar todos os registros do recorte, sem amostragem | Cobrir a população disponível | 3.8 |
| DM-05 | Preservar marcadores de ausência inicialmente | Distinguir significados antes de tratar | 3.5 |
| DM-06 | Filtrar ano, UF, tipo, turno e cargo sequencialmente | Delimitar escopo e registrar exclusões | 3.8 |
| DM-07 | Não publicar identificadores pessoais | Minimizar exposição de dados | Transversal |
| DM-08 | Consolidar verticalmente sem deduplicar ou imputar | Preservar registros para diagnóstico posterior | 3.9 |
| DM-09 | Executar testes de consistência e preservar referência analítica | Verificar integridade da consolidação; 14/14 aprovados | 3.10 |

Registro evolutivo. Decisões de tratamento posteriores serão documentadas com justificativa e impacto observado.
