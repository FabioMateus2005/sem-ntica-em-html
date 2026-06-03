# Guia de Semântica HTML - Portfólio João Silva

Este documento explica a estrutura semântica utilizada no arquivo `index.html`. A semântica é fundamental para a acessibilidade (leitores de tela) e SEO (motores de busca como o Google).

## 1. Cabeçalho e Metadados (Configurações Invisíveis)

- **`<!DOCTYPE html>`**: Define que o documento utiliza a versão mais recente do HTML (HTML5).
- **`<html lang="en">`**: O elemento raiz que envolve todo o código. O atributo `lang` informa o idioma principal da página.
- **`<head>`**: Contém informações técnicas (metadados) que não aparecem visualmente na página.
  - **`<meta charset="UTF-8">`**: Define a codificação de caracteres para suportar acentos e símbolos.
  - **`<meta name="viewport">`**: Configura a página para ser responsiva em dispositivos móveis.
  - **`<meta name="description">`**: Uma breve descrição do site que aparece nos resultados de busca.
  - **`<title>`**: O nome que aparece na aba do navegador.

## 2. Estrutura do Corpo (`<body>`)

- **`<body>`**: Contém todo o conteúdo visível para o usuário.
- **`<header>`**: Representa o cabeçalho introdutório da página.
- **`<nav>`**: Indica que o conteúdo interno é um menu de navegação. É essencial para tecnologias assistivas.
- **`<ul>` e `<li>`**: Utilizados para criar listas de links de navegação. Semânticamente, indicam que os itens estão relacionados, mas não possuem uma ordem de importância.
- **`<a>`**: Define links (âncoras). O atributo `href="#id"` cria uma navegação interna para seções da mesma página.

## 3. Conteúdo Principal (`<main>`)

- **`<main>`**: Define o conteúdo central e único desta página. Deve haver apenas um por documento.
- **`<section>`**: Define seções temáticas (Sobre, Habilidades, Projetos). Ajuda a organizar o documento logicamente.
- **Hierarquia de Títulos (`<h1>` a `<h3>`)**:
  - `<h1>`: Título principal (o nome do profissional). Deve ser único na página.
  - `<h2>` e `<h3>`: Subtítulos que organizam a hierarquia de informações.
- **`<p>`**: Define parágrafos de texto comum.
- **`<img>`**: Insere imagens. O atributo `alt` é obrigatório para descrever a imagem para quem não pode vê-la.
- **`<ol>`**: Lista ordenada (1, 2, 3...). Usada para itens onde a sequência ou prioridade importa (ex: objetivos de carreira).

## 4. Rodapé (`<footer>`)

- **`<footer>`**: Contém informações de encerramento, como links úteis e contatos.
- **Links Especiais**:
  - `mailto:`: Link semântico que abre o cliente de e-mail.
  - `tel:`: Link semântico que permite realizar chamadas em celulares.

  ## Resumo
   * <header>: Identifica o cabeçalho da página (onde geralmente fica o logo e o menu).
   * <nav>: Indica que aquela seção é específica para links de navegação.
   * <main>: Envolve o conteúdo central da página. É importante ter apenas um por página para ajudar os motores de busca e        
     leitores de tela.
   * <section>: Agrupa conteúdos que têm um tema em comum (como "Sobre mim" ou "Projetos").
   * <h1>, <h2>, <h3>: Estabelecem a hierarquia de importância dos títulos.
   * <footer>: Define o rodapé com informações de encerramento, contatos e links extras.

   ✦ Para resolver o problema do Live Server não abrir o navegador automaticamente, geralmente o motivo está nas configurações do VS 
  Code ou em algum bloqueio do sistema.

  Vou listar as soluções mais comuns, da mais simples para a mais técnica:

  1. Verifique se o navegador padrão está selecionado no VS Code
  Às vezes o Live Server não sabe qual navegador abrir.
   1. No VS Code, pressione Ctrl + , (vírgula) para abrir as Configurações.
   2. Pesquise por liveServer.settings.CustomBrowser.
   3. Mude de null para o seu navegador de preferência (ex: chrome ou firefox).

  2. Verifique se a opção de abrir automaticamente está ativa
   1. Nas Configurações (Ctrl + ,), pesquise por liveServer.settings.NoBrowser.
   2. Certifique-se de que esta caixa NÃO está marcada. Se estiver marcada, ele inicia o servidor mas não abre a janela.

  3. Tente abrir manualmente pelo endereço
  Se o servidor iniciou (aparece "Port: 5500" na barra inferior), você pode abrir o navegador e digitar:
  http://127.0.0.1:5500/index.html

  4. Reinicie o VS Code e a Extensão
  Parece clichê, mas muitas vezes o processo do Live Server trava em segundo plano.
   1. Clique em "Go Live" para parar o servidor.
   2. Feche o VS Code completamente.
   3. Abra-o novamente e tente clicar em "Go Live".

  5. Verifique se você abriu a PASTA no VS Code
  O Live Server funciona melhor quando você abre a pasta do projeto (Arquivo > Abrir Pasta) em vez de abrir apenas o arquivo      
  index.html isolado.

  ---

  Dica extra: Se você estiver usando o navegador Brave ou algum com bloqueador de anúncios muito agressivo, tente mudar o
  navegador padrão nas configurações do Windows para o Chrome ou Edge apenas para testar se ele abre.

  Se nenhuma dessas funcionar, me avise se aparece alguma mensagem de erro no "Console de Saída" (Output) do VS Code!


---

*Nota: O uso correto dessas tags torna o código mais limpo, fácil de manter e profissional.*
