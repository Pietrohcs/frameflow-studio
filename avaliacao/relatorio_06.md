# Relatório — FrameFlow Studio — semana 6

## Viabilidade

- Grupo: Dupla 02
- Integrantes: Pietro Henrique Camargo Siqueira e Queren Hapuque
- Repositório: https://github.com/Pietrohcs/frameflow-studio
- README: https://github.com/Pietrohcs/frameflow-studio/blob/main/README.md
- Veredito: Atende a validação do fluxo e o README

A validação mistura `npm install`, `npm run dev`, `npm run build` e um checklist manual de cinco passos: landing, signup/login, CRUD em `/clients`, signout com redirecionamento e isolamento por RLS entre contas. O README aponta `.env.example`, migração SQL, artefatos SDD e o link público na Vercel. O texto confirma que a Iteração 1 está funcional e nomeia o que ficou de fora.

## SWOT

### Forças

O checklist é reproduzível e cobre autenticação, proteção de rota e isolamento. O README descreve clone, dependências, Supabase e execução. O escopo da Iteração 1 está explícito.

### Fraquezas

Não há suite automatizada no relato; a conferência do CRUD e do RLS depende do roteiro manual. O limite de e-mail do Auth no cadastro sequencial continua como atrito em teste rápido.

### Oportunidades

Levar o checklist do PDF para o `quickstart.md` ou para um teste e2e deixa a validação no próprio repositório.

### Ameaças

Tratar o build verde como prova de que o RLS e o signout foram exercitados. O enunciado pede evidência do caminho, não só compilação.

## Stack técnica

**Parecer: Sem mudança.** Next.js, React, TypeScript, Tailwind e Supabase continuam. Não há biblioteca nova neste relatório.

## Recomendação

**Mantenham o checklist no README ou no quickstart, e registrem um clone limpo quando puderem.**

A validação do recorte da Iteração 1 e o README estão no nível pedido.
