# Documentação de API: [Nome do Serviço]

*   **Endpoint Base**: `https://api.empresa.com/v1`
*   **Autenticação**: Bearer Token (JWT)

## 📡 Endpoints

### 1. Listar Recursos
`GET /recursos`

**Parâmetros de Query**:
- `limit`: Quantidade de itens (default: 10)
- `offset`: Ponto de partida

**Resposta (200 OK)**:
```json
{
  "data": [],
  "total": 0
}
```

### 2. Criar Recurso
`POST /recursos`

**Body**:
```json
{
  "nome": "string",
  "valor": "number"
}
```

## ⚠️ Erros Comuns
- `401 Unauthorized`: Token inválido ou expirado.
- `403 Forbidden`: Usuário não tem permissão para este recurso.
- `422 Unprocessable Entity`: Erro de validação nos campos enviados.

## 🚀 Exemplo de Integração (cURL)
```bash
curl -X GET "https://api.empresa.com/v1/recursos" \
     -H "Authorization: Bearer YOUR_TOKEN"
```
