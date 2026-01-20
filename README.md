# ⏱️ ChronosTime

**ChronosTime** é um sistema web para **gestão de projetos**, com foco em **controle de horas**, **custos**, **status de projetos** e **visão gerencial**.  
O objetivo é oferecer uma base sólida e moderna para acompanhar produtividade, orçamento e riscos de forma simples e eficiente.

---

## 🎯 Objetivo do Projeto

O ChronosTime foi concebido para resolver problemas comuns em operações de TI e gestão de projetos:

- Falta de controle preciso de horas trabalhadas  
- Dificuldade em acompanhar custos por projeto  
- Baixa visibilidade sobre riscos e desvios  
- Necessidade de relatórios rápidos e confiáveis  

O projeto inicia como um **frontend estático bem estruturado**, já preparado para integração futura com **APIs REST**, **autenticação JWT** e **back-end escalável**.

---

## 🧩 Funcionalidades Atuais

### 🔐 Autenticação (UI)
- Tela de login moderna e responsiva  
- Campos com validação nativa  
- Layout preparado para autenticação JWT  
- Opção de “manter conectado” (nível de interface)

### 🏠 Dashboard (Home)
- Visão geral dos projetos  
- Indicadores principais:
  - Projetos ativos  
  - Horas apontadas  
  - Custo do período  
  - Alertas e riscos  
- Lista de projetos recentes com status visual  
- Ações rápidas:
  - Apontar horas  
  - Registrar custos  
  - Acessar relatórios  

### 📂 Navegação
- Sidebar fixa no desktop e formato *drawer* no mobile  
- Menu preparado para:
  - Projetos  
  - Apontamento de horas  
  - Custos  
  - Relatórios  
  - Usuários  
  - Configurações  

---

## 🖥️ Tecnologias Utilizadas

### Front-end
- **HTML5**
- **CSS3**
  - Design system com variáveis CSS  
  - Layout responsivo  
  - Interface moderna no padrão dashboard  
- **JavaScript (Vanilla)**
  - Manipulação de DOM  
  - Controle de layout e navegação  
  - Base para futura integração com API  

### Back-end (planejado)
- **ASP.NET Core Web API**
- **Autenticação JWT**
- **PostgreSQL**
- Arquitetura REST

---

## 📁 Estrutura do Projeto

```text
ChronosTime/
│
├── index.html        # Tela de login
├── home.html         # Dashboard principal
│
├── css/
│   └── style.css     # Estilos globais e componentes
│
├── js/
│   └── home.js       # Scripts da home e inicialização
│
└── README.md
