# Como conectar o Graviola ao OpenAI Codex CLI

Este guia mostra como conectar o servidor MCP remoto do Graviola ao Codex CLI. No mesmo computador, o Codex compartilha essa configuração MCP com a extensão da IDE e com o aplicativo desktop do ChatGPT.

## Pré-requisitos

- Codex CLI instalado e disponível como `codex` no terminal.
- Uma conta Graviola e um workspace que você tem autorização para usar.
- Acesso de rede a `https://mcp.graviola.dev/api/mcp`.

O Graviola usa Streamable HTTP. Operações protegidas do workspace exigem autenticação OAuth ou uma chave de API autorizada pelo workspace. Este passo a passo usa OAuth para evitar colocar segredos no histórico do terminal ou em arquivos do projeto.

## Adicione o servidor MCP remoto

No terminal, execute:

```sh
codex mcp add graviola --url https://mcp.graviola.dev/api/mcp
```

Inicie a autenticação OAuth:

```sh
codex mcp login graviola
```

Conclua a autorização do Graviola no navegador e volte ao terminal. Se o terminal não conseguir abrir um navegador, use:

```sh
codex mcp login graviola --no-browser
```

Abra o endereço de autorização exibido, entre na conta e cole o endereço completo de redirecionamento no terminal quando solicitado.

Confira se o servidor está configurado:

```sh
codex mcp list
```

Na interface de terminal do Codex, execute `/mcp` para ver o servidor ativo e suas ferramentas. O aplicativo desktop do ChatGPT e a extensão Codex da IDE compartilham a configuração local; reinicie o cliente se o Graviola não aparecer de imediato.

## Verifique o acesso com segurança

Comece com uma solicitação somente de leitura:

> Mostre meu workspace Graviola, os créditos disponíveis e os projetos. Não faça buscas de pessoas, não revele dados de contato e não envie emails.

Confirme se o workspace conectado é o esperado. Campos disponíveis, permissões e créditos dependem do workspace autenticado e do plano atual. Revise qualquer ação solicitada antes de aprová-la.

## Solução de problemas

| Sintoma | O que verificar |
| :--- | :--- |
| `graviola` não aparece em `codex mcp list` | Execute novamente `codex mcp add` e confira a saída do terminal. |
| O servidor aparece, mas pede autenticação | Execute `codex mcp login graviola` e conclua o OAuth. |
| O navegador não consegue voltar ao terminal | Use `--no-browser` e cole o endereço completo de redirecionamento quando solicitado. |
| O login funciona, mas o workspace nega acesso | Confira sua participação no workspace e o nível de acesso concedido ao Graviola. |
| Busca ou campos de contato indisponíveis | Verifique as permissões do workspace, o plano, os campos disponíveis e os créditos restantes. |

Para relatar um erro de conexão, envie à [equipe Graviola](mailto:toni@graviola.dev) a versão do Codex, o status HTTP e uma mensagem de erro sem dados sensíveis. Não compartilhe chaves de API, códigos OAuth, cookies, dados de candidatos ou conteúdo de caixas de email.

## Referências

- [Configuração MCP do OpenAI Codex](https://developers.openai.com/codex/mcp/)
- [Guia de conexão do Graviola](../connect.md)
- [Diagnóstico de autenticação MCP do Graviola](../mcp-authentication-diagnostics.md)
- [Guia do produto Graviola](https://graviola.dev/product)
