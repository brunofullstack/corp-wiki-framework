# Padrões de Escrita e Organização

Para manter a Wiki profissional e fácil de ler, siga estes padrões:

## 🖋️ Tom de Voz
- **Claro e Conciso**: Vá direto ao ponto. Use frases curtas.
- **Informativo**: O objetivo é ensinar ou informar, não persuadir.
- **Atualizado**: Se uma informação mudou, atualize a Wiki imediatamente.

## 📁 Nomenclatura de Arquivos
- Use `kebab-case` para nomes de arquivos (ex: `visao-tecnica.md` em vez de `VisaoTecnica.md`).
- Evite acentos e espaços em nomes de arquivos e pastas.

## 📑 Formatação Markdown
- Use `# H1` apenas para o título da página.
- Use `## H2` para seções principais e `### H3` para subseções.
- Utilize **negrito** para destacar termos importantes.
- Use blocos de código para comandos, caminhos de arquivo e snippets.

## 🖼️ Mídia e Diagramas
- **Diagramas**: Sempre prefira **Mermaid.js** em vez de imagens estáticas. Isso permite que qualquer pessoa edite o diagrama diretamente no Markdown.
- **Imagens**: Guarde imagens na pasta `docs/assets/` e use caminhos relativos.

## 🔗 Links
- Sempre use links relativos para navegar entre páginas da Wiki (ex: `[Texto](../pasta/arquivo.md)`).
- Links externos devem abrir em uma nova aba (comportamento padrão do MkDocs).
