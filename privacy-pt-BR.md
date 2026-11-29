---
title: Política de Privacidade do WindowSafe
lang: pt-BR
---

# Política de Privacidade do WindowSafe

**Texto traduzido automaticamente. Em caso de dúvida, vale a versão em inglês: https://felixvonvollmer-png.github.io/windowsafe-privacy/privacy-en.html**

Versão 0.1.1 · Última atualização: 29 de novembro de 2026

O WindowSafe é um complemento do Firefox que mantém uma cópia de segurança local das suas janelas e abas normais, para que você possa reabrir uma janela que foi perdida. Esta página explica em palavras simples o que ele armazena e o que não armazena.

**Em resumo:** o WindowSafe funciona somente no seu computador. Ele não tem servidores, contas, rastreamento nem análises, e o próprio complemento não envia nada para lugar nenhum.

## O que o WindowSafe armazena

Para as suas janelas normais do Firefox, ele armazena:

- os endereços (URLs) e os títulos das suas abas abertas, e a ordem delas
- os grupos de abas, e se uma aba está fixada ou silenciada
- o contêiner de uma aba (se você usa os contêineres do Firefox)
- o tamanho e a posição da janela
- o nome da janela e o grupo de janelas que você atribui no WindowSafe

## Onde é armazenado

- **No seu perfil do Firefox**, no armazenamento próprio do complemento (um banco de dados IndexedDB), além de marcadores de sessão de curta duração.
- **Como arquivos**: um backup diário na sua pasta de downloads do Firefox (subpasta `WindowSafe`), e as exportações que você mesmo cria em um local de sua escolha.

Esses dados e arquivos armazenados **não são criptografados**. Eles contêm endereços e títulos de abas, que podem ser sensíveis (por exemplo, endereços de páginas internas ou pessoais). Guarde os arquivos onde você guarda seus outros arquivos pessoais.

## O que o WindowSafe nunca armazena

- janelas privadas (o complemento não tem permissão para funcionar nelas)
- conteúdo das páginas
- senhas
- cookies (veja a observação sobre a permissão abaixo)
- histórico de navegação
- qualquer coisa que você digite em páginas da web

## Nenhuma transmissão

O WindowSafe não envia seus dados para lugar nenhum. O complemento não contém requisições de rede, não carrega código remoto e declara "nenhuma coleta de dados" no seu manifesto. A importação apenas lê um arquivo que você escolhe e nunca substitui nem exclui dados existentes.

## Permissões e por que são necessárias

- `tabs`: ler janelas e abas (endereço, título, ordem, estado de fixada) para salvá-las e reabri-las.
- `tabGroups`: salvar e restaurar grupos de abas.
- `sessions`: marcar janelas com os marcadores próprios do Firefox para que uma janela seja reconhecida novamente após uma reinicialização.
- `storage`, `unlimitedStorage`: manter o registro local; perfis grandes precisam de mais do que a cota padrão.
- `alarms`: agendar o backup diário e as novas tentativas sem manter o complemento em execução.
- `downloads`: gravar o backup diário e as suas exportações como arquivos, e gerenciar somente os arquivos de backup do próprio WindowSafe.
- `contextualIdentities`: ler a sua lista de contêineres para que uma janela seja reaberta no contêiner correto.
- `cookies`: o Firefox só informa o contêiner de uma aba com esta permissão. O WindowSafe a usa somente para essa finalidade e nunca lê, armazena nem altera cookies.

O WindowSafe não pede acesso a sites.

## Excluindo seus dados

- **Remover o complemento** exclui o armazenamento do complemento no seu perfil.
- Os **arquivos de backup** na pasta de downloads (subpasta `WindowSafe`) e as **exportações** são arquivos comuns. Eles não são excluídos quando você remove o complemento; exclua-os você mesmo.

## Links externos (somente quando você clica)

O WindowSafe contém dois links. Nada é contatado a menos que você clique neles.

- **Feedback**: abre um Formulário Google. O que você digitar ali vai para o desenvolvedor e é tratado pelo Google; a política de privacidade do Google se aplica. O formulário não pede um endereço de e-mail; por favor, não informe dados pessoais nem nada que você não queira compartilhar.
- **Doar**: abre o PayPal. A política de privacidade do PayPal se aplica; o WindowSafe não recebe dados de pagamento.

## Crianças

O WindowSafe é um utilitário de uso geral e não é voltado para crianças. Ele não coleta dados pessoais de ninguém.

## Alterações

Se esta política mudar, a nova versão será publicada com o complemento e a data acima será atualizada.

## Contato

Para dúvidas, relatos de bugs e ideias, use o formulário de feedback: https://forms.gle/yt7xFvQc5UJGzPXV7

O formulário não pede um endereço de e-mail nem nenhum outro dado pessoal. Por favor, não informe nenhum.

---

[English](privacy-en.html) · [Deutsch](privacy-de.html) · [All languages](index.html)
