# Post-mortem: Lentidão no PDV em horários de pico

**Data**: 2026-05-14
**Duração**: 45 minutos
**Severidade**: S1 - Crítico
**Impacto**: 25% das lojas reportaram lentidão ao finalizar vendas.

---

## 📝 Resumo do Evento
Durante o horário de almoço, o serviço de checkout apresentou latência de até 15 segundos por transação, causando filas nas lojas físicas.

## 🕵️ Detecção
*   **Como foi detectado?** Alerta do Datadog para P99 latência > 2s.
*   **Tempo para detecção (MTTD)**: 2 min.

## 🛠️ Resolução
O time de infraestrutura escalou horizontalmente o serviço de checkout de 3 para 8 instâncias.

## 🔍 Causa Raiz
Falta de índices na tabela de transações temporárias, causando Full Table Scan durante a validação de estoque.

## ✅ Ações Corretivas
- [x] Escalar instâncias (Imediato)
- [ ] Criar índices sugeridos pelo DBA (Prazo: 24h)
- [ ] Implementar cache para consulta de estoque (Prazo: 7 dias)
