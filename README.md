# 🚗 AutoVanguard AI

> Aplicação web de mobilidade executiva guiada por IA, com catálogo de frota exclusiva, consultor inteligente, simulador de rota e gestão de reservas.

![Preview do AutoVanguard AI](./docs/preview.png)

> Dica: salve um print da tela principal em `docs/preview.png` dentro da pasta do repositório para o preview aparecer no GitHub.

---

## 📋 Sobre o Projeto

O **AutoVanguard AI** é uma aplicação web desenvolvida para apresentar e operar uma proposta de locadora executiva (elétricos de alta performance, SUVs blindados e sedans executivos), combinando navegação por frota com apoio de IA para escolha de veículos e planejamento de viagens.

O foco do desenvolvimento foi estruturar uma interface moderna com React 19 e Vite, mantendo organização de componentes, clareza nos fluxos principais e boa experiência de uso local.

### ✨ Funcionalidades Principais

- [x] Início com posicionamento de mobilidade executiva guiada por IA
- [x] Seção de Frota Exclusiva
- [x] Consultor IA para apoio e dúvidas
- [x] Simulador de Rota para planejamento de trajetos
- [x] Minhas Reservas com contador de reservas
- [x] Recomendação de veículo (Carro Ideal IA)
- [ ] Integração com backend/persistência real de reservas e autenticação

---

## 🛠️ Tecnologias Utilizadas

Este projeto foi construído com as seguintes ferramentas e tecnologias:

- *Front-end:* React (`19.3.1`), React DOM (`19.3.1`), `lucide-react` (`1.72.0`)
- *Build e Dev Server:* Vite (`8.3.6` / `@vitejs/plugin-react` `6.1.2`)
- *Qualidade de Código:* Oxlint (`1.90.0`)
- *Versionamento:* Git e GitHub
- *Ferramentas de Desenvolvimento:* VS Code

---

## 🧠 Decisões Técnicas e Aprendizados

- *Organização de Código:* Separação entre interface, dados/serviços e componentes em `src/`, mantendo ativos estáticos em `public/`.
- *Gerenciamento de Estado / Fluxo de Dados:* Atualização reativa da interface (incluindo contador de reservas e estados de simulação/consulta) com React 19.
- *Desafios Superados:* Padronização do ambiente local com Vite e validação de dependências/scripts (`dev`, `build`, `lint`, `preview`) após clonagem do repositório.

---

## 🚀 Como Executar o Projeto Localmente

Siga os passos abaixo para rodar a aplicação na sua máquina:

### Pré-requisitos

Antes de começar, você vai precisar ter instalado:

- [Node.js](https://nodejs.org) (versão 18 ou superior)
  
- [Git](https://git-scm.com)

### Passo a passo

```bash
# 1. Clone este repositório
git clone [https://github.com/leormilani/autovanguard-ai.git](https://github.com/leormilani/autovanguard-ai.git)

# 2. Acesse a pasta do projeto
cd autovanguard-ai

# 3. Instale as dependências
npm install

# 4. Configure as variáveis de ambiente (se houver)
# Crie um arquivo .env na raiz baseado no .env.example (se existir no repo)

# 5. Inicie o servidor de desenvolvimento
npm run dev
```

Após iniciar, abra o navegador e acesse `http://localhost:5173` (ou a porta exibida pelo Vite no terminal).

---

## 👨‍💻 Autor

Desenvolvido por **Léo Ronaldo Milani** — Graduado em Sistemas de Informação e pós-graduado em Engenharia de Sistemas.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/leo-ronaldo-milani)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/leormilani)