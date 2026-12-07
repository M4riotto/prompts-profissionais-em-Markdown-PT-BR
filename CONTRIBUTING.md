# Contribuindo com o Repositório

Contribuições são muito bem-vindas! Este projeto reúne prompts bem estruturados, testáveis e reutilizáveis em português, organizados por categoria.

## Como contribuir

1. Faça um **fork** deste repositório.
2. Crie uma branch descritiva:
   ```bash
   git checkout -b feat/prompt-nome-do-prompt
   ```
3. Escolha a pasta de categoria adequada (ou proponha uma nova caso faça sentido).
4. Crie **um arquivo `.md` separado por prompt**, usando nomes em `kebab-case` sem acentos (ex.: `roteiro-youtube-alta-retencao.md`).
5. Siga exatamente o padrão definido em [`TEMPLATE-PROMPT.md`](./TEMPLATE-PROMPT.md).
6. Atualize o índice no [`README.md`](./README.md) se estiver adicionando um novo arquivo.
7. Abra um **Pull Request** explicando o objetivo do prompt e em quais modelos/agentes ele foi testado.

## Regras de qualidade e segurança

- **Zero dados sensíveis:** nunca inclua chaves de API, senhas, tokens, e-mails pessoais, nomes de clientes, domínios internos ou caminhos locais privados.
- **Prompts genéricos e reutilizáveis:** use placeholders claros como `[PUBLICO_ALVO]`, `[TEMA]` ou `[STACK]` quando houver partes personalizáveis.
- **Skills sempre por link:** ao recomendar uma Agent Skill, adicione o link oficial do repositório ou diretório (`skills.sh`, GitHub) e o comando opcional de instalação — **não faça upload de arquivos de terceiros**.
- **Estrutura clara:** prefira prompts que definam objetivo, etapas, critérios de verificação, restrições e formato de entrega.
- **Créditos:** se o prompt for inspirado ou adaptado de um guia/repositório público, cite a fonte na seção **Referências & Inspiração**.
