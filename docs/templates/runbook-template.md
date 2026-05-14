# Runbook: [Nome do Sistema/Processo]

*   **Dono do Serviço**: [Nome do Squad/Time]
*   **Criticidade**: [Alta | Média | Baixa]
*   **Canal de Suporte**: [#slack-channel]

## 📌 Visão Geral
[Descrição rápida do que este sistema faz e por que ele é importante.]

## 🚦 Verificação de Saúde (Health Check)
[Como saber se o sistema está funcionando corretamente?]
- URL: `https://api.empresa.com/health`
- Métrica chave: [Taxa de erro < 1%]

## 🆘 Problemas Comuns e Soluções
### 1. [Erro X]
- **Sintoma**: [O que o usuário vê]
- **Causa**: [Por que acontece]
- **Solução**: [Passo a passo para resolver]

### 2. [Lentidão no Banco]
- **Sintoma**: [Timeout nas requisições]
- **Solução**: [Executar script de limpeza / Escalar instância]

## 🛠️ Comandos de Operação
```bash
# Reiniciar o serviço
npm run restart

# Visualizar logs em tempo real
tail -f /var/log/app.log
```

## 🔄 Deploy e Rollback
[Como subir uma nova versão e como voltar em caso de erro.]
