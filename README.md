# FrameFlow Studio

O **FrameFlow Studio** é uma aplicação web pensada para fotógrafos autônomos e pequenos estúdios organizarem seu cadastro de clientes com privacidade e isolamento por conta, desenvolvida no curso **DSAIA** sob a metodologia **Spec-Driven Development (SDD)** (*Specify → Plan → Tasks → Implement*).

## Para que Serve e Como Funciona
Na **Iteração 1**, o sistema entrega uma base enxuta e funcional dividida em três partes:
1. **Página inicial pública (`/`):** apresenta o FrameFlow Studio e direciona o visitante para criar conta (`/signup`) ou entrar (`/login`) — ou encaminha para `/clients` quando já existe sessão ativa.
2. **Autenticação e controle de sessão (`/signup`, `/login`, `/auth/signout`):** permite criar conta com e-mail e senha, fazer login, encerrar a sessão e bloquear o acesso direto a rotas privadas quando não há usuário autenticado.
3. **Gestão dos próprios clientes (`/clients`):** permite que cada fotógrafo autenticado liste, cadastre, edite e exclua (com confirmação) apenas os seus próprios clientes. No banco de dados (Supabase PostgreSQL), o acesso é restringido por `auth.uid()` via **Row Level Security (RLS)**, garantindo que uma conta não veja nem altere os clientes de outra.

> **Escopo intencional:** funcionalidades como agenda, controle financeiro, envio/status de fotos ou portal do cliente ficam fora da Iteração 1 e não fazem parte desta entrega.

## Stack Tecnológica
- **Frontend:** Next.js (App Router), TypeScript e Tailwind CSS
- **Backend, Banco e Autenticação:** Supabase (PostgreSQL, Auth e RLS)
- **Ambiente de desenvolvimento e apoio de IA:** Visual Studio Code e GitHub Copilot (modo Agent), com validação humana antes de cada merge na `main`[cite: 3, 4]

## Rastro SDD no Repositório
- `.specify/memory/constitution.md` — regras de governança e critérios de pronto do projeto
- `specs/001-authentication-clients/spec.md` — especificação funcional e histórias de usuário (US1, US2 e US3)
- `specs/001-authentication-clients/plan.md` — plano técnico e arquitetura
- `specs/001-authentication-clients/tasks.md` — lista de tarefas e acompanhamento do progresso
- `specs/001-authentication-clients/data-model.md` — modelo de dados e restrições da entidade `Client`
- `specs/001-authentication-clients/contracts/routes-and-data.md` — contratos de rotas e dados
- `specs/001-authentication-clients/quickstart.md` — roteiro de validação rápida

## Como Clonar, Configurar, Executar Localmente ou/e abrir o link publico
## Demonstração Online (Vercel)
- **Aplicação publicada:** https://frameflow-studio-flame.vercel.app

### 1. Clonar e instalar dependências
```bash
git clone https://github.com/Pietrohcs/frameflow-studio.git
cd frameflow-studio
npm install