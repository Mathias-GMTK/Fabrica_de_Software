# 🍃 App Resíduos - Protótipo Front-end

Um protótipo interativo de aplicativo mobile voltado para a conscientização ambiental e gestão de resíduos. O app facilita o agendamento de coletas, a localização de pontos de descarte ecológico e a realização de denúncias de descartes irregulares.

## 📱 Visão Geral

Este projeto foi construído como uma Single Page Application (SPA) simulando a interface de um aplicativo móvel diretamente no navegador. Ele possui navegação fluida entre telas e um menu lateral interativo, tudo feito sem a necessidade de frameworks complexos, focando em leveza e performance.

## ✨ Funcionalidades

O protótipo conta com as seguintes telas e fluxos:

* **Autenticação:** Telas de Splash (Boas-vindas), Login e Cadastro de novos usuários.
* **Menu de Navegação (Drawer):** Menu lateral interativo para transição rápida entre os módulos do app.
* **Home (Início):** Dashboard central com atalhos rápidos para as principais funções do aplicativo.
* **Mapa de Coleta:** Integração visual com mapa para localizar pontos de descarte específicos (Óleo, Eletrônicos, Móveis).
* **Agendamento de Coleta:** Interface para solicitar a retirada de resíduos, com opções previstas para upload de fotos/vídeos.
* **Denúncias:** Espaço dedicado para reportar descartes irregulares ao órgão responsável, também com suporte visual planejado para mídia.

## 🛠️ Tecnologias Utilizadas

* **HTML5:** Estruturação semântica do aplicativo.
* **Tailwind CSS (via CDN):** Estilização rápida e responsiva, utilizando classes utilitárias e configuração de paleta de cores personalizada (`app-bg`, `app-dark`, `app-text`).
* **JavaScript (Vanilla):** Lógica de navegação entre telas (`Maps()`) e controle do menu lateral (`toggleMenu()`).
* **FontAwesome (via CDN):** Ícones vetoriais utilizados em toda a interface.

## 🚀 Como Executar o Projeto

Como o projeto é estático e baseado inteiramente em tecnologias web padrão, não é necessário instalar dependências ou configurar um servidor local.

1. Faça o clone deste repositório ou faça o download dos arquivos.
2. Navegue até a pasta do projeto.
3. Abra o arquivo `index.html` em qualquer navegador web moderno (Chrome, Firefox, Safari, Edge).

*Nota: Para a melhor experiência de visualização, o design foi travado em um container que simula a proporção de uma tela de smartphone (360x740px).*

## 🚧 Próximos Passos e Melhorias (Backlog)

- [ ] Integrar a API real do Google Maps ou Leaflet para pontos de coleta dinâmicos.
- [ ] Adicionar validação de formulários (CPF, E-mail, Senhas) com JavaScript.
- [ ] Conectar o front-end a um backend (ex: Firebase, Node.js) para salvar usuários, agendamentos e denúncias.
- [ ] Transformar o código em um PWA (Progressive Web App) ou migrar para React Native/Flutter.
