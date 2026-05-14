# ADR 001: Escolha do PostgreSQL como Banco de Dados Principal

*   **Status**: Aceito
*   **Data**: 2026-05-14
*   **Decisores**: @arquitetura-team
*   **Contexto Técnico**: Precisamos de um banco de dados relacional robusto para suportar as operações do ERP.

## Contexto e Problema
O sistema atual utiliza uma mistura de arquivos JSON e SQLite, o que não escala para operações multi-empresa e alta concorrência. Precisamos de uma solução que suporte transações ACID e tenha forte suporte da comunidade.

## Opções Consideradas
1.  **PostgreSQL**: Relacional, maduro, suporte a JSONB.
2.  **MySQL**: Relacional, rápido para leitura, mas com menos recursos avançados de tipos.
3.  **MongoDB**: NoSQL, flexível, mas dificulta a consistência de dados financeiros complexos.

## Decisão Escolhida
Escolhemos o **PostgreSQL** devido à sua robustez, suporte nativo a tipos complexos e excelente performance com grandes volumes de dados relacionais.

### Consequências
*   **Positivas**: Maior confiabilidade dos dados, facilidade de auditoria.
*   **Negativas**: Necessidade de maior conhecimento em tuning de banco.
*   **Neutras**: Migração de dados será necessária.

## Links e Referências
*   [PostgreSQL Documentation](https://www.postgresql.org/docs/)
