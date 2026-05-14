# Corporate Wiki Framework

Este é um framework reutilizável para documentação corporativa, projetado para ser o ponto de partida de qualquer organização (startups, ERPs, operações internas, etc.).

## Estrutura

O framework está organizado em camadas lógicas:

- **Estratégico**: Visão de negócio, roadmaps e KPIs.
- **Técnico**: Engenharia, arquitetura, DevOps, infraestrutura, segurança e dados.
- **Operacional**: Processos, incidentes, runbooks e suporte.
- **Governança & Produto**: Compliance, gestão de pessoas e visão de produto.
- **Cultura & Onboarding**: Princípios da empresa e guias de entrada.

## Como utilizar

1. Clone este repositório.
2. Instale as dependências: `pip install -r requirements.txt`.
3. Customize o `mkdocs.yml` com o nome e cores da sua empresa.
4. Substitua os conteúdos fictícios pelos reais da sua organização utilizando os [Templates](docs/templates/).
5. Execute localmente: `mkdocs serve`.
6. Faça o deploy: `mkdocs build`.

## Requisitos

- Python 3.x
- MkDocs Material
- Plugins listados no `mkdocs.yml`
