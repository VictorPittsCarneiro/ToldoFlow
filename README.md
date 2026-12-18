# ☀️ ToldoFlow

> **Gestão de Ordens de Serviço (OS) para fábricas de toldos e coberturas** — do pedido do cliente à instalação, com Kanban por setor, microtarefas, controle de acesso por perfil e integração opcional com Google Sheets.

[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)]()
[![Google Apps Script](https://img.shields.io/badge/Google%20Apps%20Script-Sheets-4285F4?logo=google&logoColor=white)](https://www.google.com/script/start/)
[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

---

## ✨ Visão geral

O **ToldoFlow** é uma aplicação **single-page** (arquivo único `index.html`) que organiza o fluxo produtivo de uma fábrica de toldos em **6 setores**:

`Pedido do Cliente → Orçamento → Projeto → Produção → Acabamento → Implantação`

Cada OS percorre esses setores conforme as **microtarefas** do setor atual são concluídas — só então o botão de avançar é liberado. É um Kanban com "regra de negócio embutida".

---

## 🚀 Funcionalidades

- 📋 **Kanban de produção** por setor, com busca por OS/cliente e barra de progresso por OS
- ✅ **Microtarefas** atribuídas por funcionário — o operador só vê o que é dele
- 🔒 **Avanço de setor bloqueado** até 100% das microtarefas do setor atual serem concluídas
- 👥 **Cadastro de Equipes e Funcionários** com perfis:
  - `ADMIN` — acesso total (Kanban, Dashboard, Cadastros, Relatórios)
  - `LIDER` — Kanban, Cadastros, Relatórios e sua fila
  - `OPERADOR` — apenas sua fila de microtarefas
- 📊 **Dashboard de gestão** com KPIs, gargalos por setor e execução por funcionário
- 📄 **Relatórios** com posição das OS, histórico de movimentação, **exportação CSV** e **impressão**
- ☁️ **Integração opcional com Google Sheets** via Google Apps Script (Web App `/exec`)
- 🟡 **Modo Demo offline** com persistência em `localStorage` — funciona sem backend
- 🎨 UI responsiva em **Bootstrap 5.3**, sem build step, sem dependências de bundler

---

## 🧱 Stack

| Camada | Tecnologia |
|---|---|
| UI | Bootstrap 5.3 + CSS custom properties |
| Lógica | JavaScript ES Modules (classe `ToldoFlowApp`) |
| Persistência (online) | Google Sheets via Apps Script (JSON over POST) |
| Persistência (offline) | `localStorage` / `sessionStorage` |
| Segurança | Login por e-mail + PIN (4 dígitos) + token de sessão |

---

## 🖥️ Como rodar

1. Clone o repositório
2. Abra `index.html` no navegador (ou sirva com `npx serve .`)
3. **Sem configurar nada**, use o Modo Demo:

| Perfil | E-mail | PIN |
|---|---|---|
| ADMIN | `carlosmendes@email.com` | `1234` |
| LIDER | `anapaula@email.com` | `2222` |
| OPERADOR | `joaosilva@email.com` | `1111` |

4. Para conectar ao Google Sheets, clique em **⚙️ API Sheets** e cole a URL `/exec` do seu Web App.

---

## 🔌 Backend opcional (Google Apps Script)

O backend é um Web App do Apps Script que responde a um `POST` com `{ action, ... }` e devolve JSON no formato `{ status, data, ... }`. Ações suportadas:

`login` · `createOS` · `createTarefa` · `createTarefa`/`updateTarefa`/`deleteTarefa` · `addMicrotask`/`updateMicrotask`/`deleteMicrotask`/`toggleMicrotask` · `createEquipe`/`updateEquipe`/`deleteEquipe` · `createFuncionario`/`updateFuncionario`/`deleteFuncionario` · `advanceSector`

*(o código do Apps Script não está neste repo — apenas o frontend o consome.)*

---

## 📌 Roadmap

- [ ] Drag & drop entre colunas do Kanban
- [ ] Notificações de prazo (e-mail/WhatsApp)
- [ ] Anexos de fotos por microtarefa
- [ ] PWA / modo offline com service worker
- [ ] Multi-tenant (várias filiais)

---

## 📄 Licença

MIT — sinta-se livre para usar, adaptar e melhorar.
