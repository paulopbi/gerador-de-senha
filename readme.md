<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=CSS&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/License-MIT-green" />
</p>

## Conteúdo

- [Conteúdo](#conteúdo)
- [Introdução](#introdução)
- [Demonstração](#demonstração)
- [Aprendizados](#aprendizados)
- [Tecnologias Utilizadas](#tecnologias-utilizadas)
- [Licença](#licença)

## Introdução

Um **Gerador de Senhas** altamente customizado podendo ter várias variações na senha, criando senhas fortes, permitindo assim que o usuário utilize essa senha em qualquer sistema de cadastro.

## Demonstração

![Demonstração](./assets/demo.png)

> Foto de demonstração do projeto

## Aprendizados

- **Clipboard:**
  - Utilização da API nativa do Javascript `navigator.clipboard.writeText()` para manipulação de `clipboard` / área de transferência permitindo copiar o conteúdo da senha.
- **Inputs:**
  - Utilização de input do tipo `number` para o usuário digitar a quantidade de caractéres.
- **Checkbox:**
  - Utilização de checkbox e validação do mesmo para o usuário selecionar a variação desejada
- **Math:**
  - Utilização do `Math.floor()` para conversão de valores vindos do input pois esses valores sempre serão strings.
  - Utilização do `Math.random()` para gerar números aleatórios e assim popular a string que será a senha final.

## Tecnologias Utilizadas

- **HTML5**
- **CSS3**
- **JavaScript (ES6)**

## Licença

Este projeto está sob a licença **MIT**, você é livre para **usar, modificar e distribuir** este código, desde que mantenha os créditos originais, consulte o arquivo [LICENSE](./LICENSE) para mais informações.
