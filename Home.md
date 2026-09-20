# 🎫 HelpDesk

Sistema Full Stack de gerenciamento de chamados desenvolvido para centralizar solicitações de suporte e facilitar o acompanhamento dos atendimentos.

> 🚧 Projeto em desenvolvimento

---

## 📌 Sobre o projeto

O HelpDesk nasceu da ideia de solucionar um problema comum em pequenas e médias empresas: o gerenciamento desorganizado de solicitações de suporte.

Atualmente, solicitações podem chegar através de diferentes canais, como:

- WhatsApp
- E-mail
- Mensagens internas
- Conversas presenciais

Isso dificulta o acompanhamento dos problemas, a distribuição dos atendimentos e a identificação do histórico de cada solicitação.

O HelpDesk busca centralizar esse processo em uma única plataforma.

---

## 🎯 Objetivo

Criar uma aplicação que permita:

- Funcionários abrirem chamados;
- Equipe de suporte gerenciar atendimentos;
- Administradores controlarem usuários e categorias;
- Acompanhar o histórico dos chamados;
- Organizar chamados por status e prioridade;
- Obter uma visão geral dos atendimentos através de um dashboard.

---

## 👥 Usuários do sistema

### 👤 Funcionário

Pode:

- Criar chamados;
- Visualizar seus chamados;
- Acompanhar o atendimento;
- Adicionar comentários;
- Fechar chamados.

### 🛠️ Suporte

Pode:

- Visualizar chamados;
- Assumir chamados;
- Alterar status;
- Alterar prioridade;
- Responder chamados;
- Finalizar atendimentos.

### 👑 Administrador

Pode:

- Gerenciar usuários;
- Gerenciar categorias;
- Visualizar todos os chamados;
- Gerenciar a equipe de suporte;
- Acompanhar indicadores do sistema.

---

## 🔄 Fluxo de um chamado

```text
Funcionário
     ↓
Cria chamado
     ↓
ABERTO
     ↓
Suporte assume
     ↓
EM ATENDIMENTO
     ↓
Problema solucionado
     ↓
RESOLVIDO
     ↓
Funcionário confirma
     ↓
FECHADO