# 💻 Memória Tech

> **// RESTAURAÇÃO DE DADOS EM ANDAMENTO**

Um jogo da memória interativo com temática cyberpunk/tecnológica, desenvolvido em um único arquivo HTML, CSS e JavaScript puro, sem dependências externas. O objetivo é testar a memória e os conhecimentos de informática encontrando todos os pares no menor número de jogadas e tempo possíveis.

---

## ✨ Funcionalidades

- **Dois Modos de Jogo:**
  - **Ícones iguais:** Encontre as cartas idênticas contendo o mesmo ícone e termo de tecnologia.
  - **Termo ↔ Definição:** Associe o nome/ícone do conceito tecnológico à sua definição correspondente.
- **Três Níveis de Dificuldade:**
  - **Fácil:** 6 pares (12 cartas)
  - **Médio:** 8 pares (16 cartas)
  - **Difícil:** 12 pares (24 cartas)
- **Sistema de Pontuação e Recordes:**
  - Contabiliza o número de jogadas, pares encontrados e tempo decorrido.
  - Salva automaticamente os melhores recordes no navegador (`localStorage`) de forma independente para cada combinação de modo e nível.
  - Avaliação final de desempenho por estrelas (1 a 3 estrelas) baseada na eficiência de jogadas.
- **Áudio Procedimental (Web Audio API):**
  - Trilha sonora ambiente e efeitos sonoros (virar carta, acerto, erro e vitória) gerados via síntese sonora em tempo real, sem necessidade de arquivos `.mp3` ou `.wav`.
  - Controles independentes para ligar/desligar música e efeitos, com preferência salva no navegador.
- **Visual e Acessibilidade:**
  - Fundo animado em `<canvas>` simulando trilhas de circuitos eletrônicos com pulsos de dados.
  - Layout responsivo que adapta a grade de cartas para telas menores e dispositivos móveis.
  - Suporte a leitores de tela (`aria-label`, `aria-pressed`, `role="status"`) e respeito à preferência do sistema operacional para redução de movimento (`prefers-reduced-motion`).

---

## 🗂️ Temas Abordados no Banco de Dados

O jogo conta com um banco de 20 conceitos da área de tecnologia e computação sorteados a cada partida, incluindo:
- **Hardware:** Notebook, Mouse, Teclado, Impressora, Roteador, Servidor, Bateria.
- **Segurança:** Backup, Criptografia, Firewall, Phishing, Senha.
- **Desenvolvimento e Infraestrutura:** Bug, Nuvem, Contêiner, Linux, Navegador, Cookie.
- **Inteligência Artificial:** Chatbot, Rede neural.

---

## 🚀 Como Executar

Por ser uma aplicação autocontida (zero dependências), basta:

1. Baixar ou clonar o arquivo `index.html`.
2. Abrir o arquivo diretamente em qualquer navegador moderno (Chrome, Firefox, Edge, Safari).

## 📱 Compatibilidade

Pode ser executado em navegadores modernos para computador e dispositivos móveis.

## 📜 Licença

Projeto desenvolvido para fins educacionais e de entretenimento.
