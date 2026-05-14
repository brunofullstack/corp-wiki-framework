# Post-mortem de Incidente: [Nome do Incidente]

**Data**: AAAA-MM-DD
**Duração**: X minutos/horas
**Severidade**: [S1 - Crítico | S2 - Alto | S3 - Médio]
**Impacto**: [Quantos usuários foram afetados? Quais serviços ficaram fora do ar?]

---

## 📝 Resumo do Evento
[Descreva o que aconteceu de forma sucinta para alguém que não acompanhou o incidente.]

## 🕵️ Detecção
*   **Como foi detectado?** [Monitoramento | Report de usuário | Observação interna]
*   **Quem detectou?** [Nome/Time]
*   **Tempo para detecção (MTTD)**: [X min]

## 🛠️ Resolução
*   **Como foi resolvido?** [Rollback | Hotfix | Mudança de configuração]
*   **Tempo para resolução (MTTR)**: [X min]

## 📉 Cronologia (Linha do Tempo)
*   **HH:MM**: Início do incidente.
*   **HH:MM**: Monitoramento disparou alerta.
*   **HH:MM**: Time de engenharia iniciou investigação.
*   **HH:MM**: Causa raiz identificada.
*   **HH:MM**: Solução aplicada.
*   **HH:MM**: Serviço restabelecido.

## 🔍 Causa Raiz (Root Cause)
[Explique tecnicamente por que o incidente aconteceu. Use a técnica dos "5 Porquês" se possível.]

## ✅ Ações Corretivas (Action Items)
- [ ] [Ação 1] - Responsável: [Nome] - Prazo: [Data]
- [ ] [Ação 2] - Responsável: [Nome] - Prazo: [Data]

---
**Links**: [Log do CloudWatch/Datadog] | [Pull Request de correção]
