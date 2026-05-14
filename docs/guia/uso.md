# Como utilizar este Framework

Este framework foi projetado para ser flexível e crescer com a sua organização. Aqui estão as diretrizes para aproveitá-lo ao máximo.

## 🏗️ Filosofia de Organização

A Wiki segue uma estrutura de **Camadas de Contexto**:

1.  **Estratégico**: O "Porquê". Visão de longo prazo e decisões que afetam toda a empresa.
2.  **Técnico**: O "Como". Implementação, ferramentas e padrões de engenharia.
3.  **Operacional**: O "O Quê". Processos do dia a dia e manutenção do sistema.
4.  **Cultura**: O "Quem". Pessoas, valores e onboarding.

## 🛠️ Primeiros Passos

### 1. Customização de Identidade
No arquivo `mkdocs.yml`, altere:
- `site_name`: Nome da sua empresa ou projeto.
- `theme.palette`: Escolha as cores que combinam com sua marca.
- `copyright`: Atualize o rodapé.

### 2. Substituição de Conteúdo
Navegue pelas pastas em `docs/` e substitua os arquivos `.md` pelo conteúdo real. 
- Use os arquivos na pasta `docs/templates/` para manter a consistência.
- Copie o template desejado para a pasta de destino e renomeie-o.

### 3. Navegação
A navegação é controlada pela seção `nav` no `mkdocs.yml`. Sempre que criar uma nova seção ou página importante, lembre-se de registrá-la lá.

## 🚀 Publicação
Recomendamos o uso de CI/CD para publicar sua Wiki automaticamente (ex: GitHub Pages, GitLab Pages ou Vercel).

```yaml
# Exemplo simples de comando para build
pip install -r requirements.txt
mkdocs build
```
