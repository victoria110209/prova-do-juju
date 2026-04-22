# 🚀 Consumo de API de Posts - JSONPlaceholder

Este projeto é uma aplicação web simples que utiliza JavaScript para buscar dados de uma API externa e exibi-los dinamicamente na tela. 

> **Nota de Correção:** Esta versão resolve problemas comuns de desenvolvimento, como endpoints incorretos e fechamento de funções no script.

## 🛠️ Tecnologias
- **HTML5**: Estrutura da página.
- **JavaScript (ES6)**: Lógica de busca e manipulação do DOM.
- **Fetch API**: Interface para realizar requisições HTTP.

## 🔧 O que foi corrigido?
O código passou por uma revisão técnica para garantir o funcionamento total:
1.  **Endpoint da API**: O link foi corrigido de `/post` para `/posts`, que é o caminho correto para receber a lista de publicações.
2.  **Sintaxe JavaScript**: Foi adicionado o fechamento da função `buscarDados()`, corrigindo o erro de script que impedia o botão de funcionar.
3.  **Refinação de Interface**: Adicionado o método `.join('')` no mapeamento dos dados para evitar que vírgulas automáticas do array aparecessem entre os itens da lista no HTML.

## 📂 Como testar
1. Baixe o arquivo `index.html`.
2. Abra-o em qualquer navegador (Chrome, Edge, Firefox).
3. Clique no botão **"Buscar"**.

## 👤 Autor
Desenvolvido e corrigido por: victoria olieira da silva