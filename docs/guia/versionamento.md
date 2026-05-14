# Versionamento da Wiki

Para manter o histórico e a integridade da documentação, seguimos estas práticas de versionamento:

## 🏷️ Tags e Releases
- Sempre que houver uma mudança estrutural significativa (ex: novos módulos, mudança de tema), criamos uma nova tag (v1.x.x).
- Mudanças de conteúdo não precisam de tags, mas devem ser documentadas via commits claros.

## 🌿 Branches
- **main**: Documentação oficial e publicada.
- **drafts/**: Para novas seções ou revisões profundas antes de irem para a main.

## 📝 Histórico de Mudanças
O MkDocs utiliza o plugin `git-revision-date-localized` para exibir a data da última atualização no rodapé de cada página.
