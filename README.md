# FrameFlow Studio

Aplicação web desenvolvida no curso **DSAIA** seguindo a metodologia **Spec-Driven Development (SDD)** (*Specify → Plan → Tasks → Implement*) com versionamento contínuo no GitHub e validação humana em cada etapa.

## Escopo da Iteração 1
- **Página inicial pública (`/`)**: apresentação do FrameFlow Studio e navegação para cadastro (`/signup`) e login (`/login`) (com redirecionamento para `/clients` quando há sessão ativa).
- **Autenticação e sessão**: cadastro e login por e-mail/senha com Supabase Auth, encerramento de sessão (`/auth/signout`) e proteção de rotas privadas.
- **Gestão dos próprios clientes (`/clients`)**: listagem, criação, edição e exclusão com confirmação, isolando os registros por usuário autenticado (`auth.uid()`) via Row Level Security (RLS).

> **Recorte intencional:** funcionalidades fora da Iteração 1 (como agenda, trabalhos ou dashboard) não fazem parte desta entrega.

## Stack Tecnológica
- **Frontend:** Next.js (App Router), TypeScript e Tailwind CSS
- **Backend / Banco / Auth:** Supabase (PostgreSQL, Auth e RLS)
- **Ambiente de desenvolvimento e apoio de IA:** Visual Studio Code e GitHub Copilot (modo Agent), com revisão e validação humana antes do merge na `main`[cite: 3]

## Rastro SDD no Repositório
- `.specify/memory/constitution.md` — regras e diretrizes do projeto
- `specs/001-authentication-clients/spec.md` — especificação funcional e histórias de usuário (US1, US2 e US3)
- `specs/001-authentication-clients/plan.md` — plano técnico e arquitetura
- `specs/001-authentication-clients/tasks.md` — lista de tarefas e acompanhamento do progresso
- `specs/001-authentication-clients/data-model.md` — modelo de dados e restrições da entidade `Client`
- `specs/001-authentication-clients/contracts/routes-and-data.md` — contratos de rotas e dados
- `specs/001-authentication-clients/quickstart.md` — roteiro de validação rápida

## Como Clonar, Configurar e Executar Localmente

### 1. Clonar o repositório e instalar dependências
```bash
git clone [https://github.com/Pietrohcs/frameflow-studio.git](https://github.com/Pietrohcs/frameflow-studio.git)
cd frameflow-studio
npm install