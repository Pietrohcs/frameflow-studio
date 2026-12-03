# Relatório — FrameFlow Studio — semana 5

## Viabilidade

- Grupo: Dupla 02
- Integrantes: Pietro Henrique Camargo Siqueira e Queren Hapuque
- Repositório: https://github.com/Pietrohcs/frameflow-studio
- Exemplo: https://github.com/Pietrohcs/frameflow-studio/commit/3f633de47e54780d0a5a7e9d2474faff0451fb51
- Veredito: Atende o exemplo. A revisão do outro integrante não ficou no pull request.

O commit `3f633de47e54780d0a5a7e9d2474faff0451fb51` abre. É o merge do pull request 4, feito por Pietrohcs em 28/11/2026. O título é T012 a T016: feedback e landing page pública. A branch tinha um commit, `209889de`, do mesmo autor. O pull request não tem revisão nem comentário.

O que entrou na `main` combina com o que o PDF diz ter mantido. `components/shared/FeedbackMessage.tsx` é o componente de sucesso, erro e informação. `components/landing/LandingHeader.tsx` leva Entrar para `/login` e Criar conta para `/signup`. `app/page.tsx` repete as duas ações e, com sessão, redireciona para `/clients`. No `tasks.md`, T012 a T016 passaram a marcadas. T017 em diante seguem abertas.

A árvore desse commit não tem `app/login`, `app/signup` nem `app/clients`. Os botões apontam para rotas que ainda são a história 2. `FeedbackMessage.tsx` não é importado pela página inicial. O uso previsto está na T023, nos formulários de conta. O trecho recusado por clareza, layout ou recorte não aparece no pull request. O critério de `npm run build` também não está registrado nele.

## SWOT

### Forças

O link é um caso, o merge da landing da história 1, e não uma pasta genérica. Os três arquivos nomeados no PDF estão nesse commit, e o texto da tela está em português: Entrar, Criar conta e a frase da rotina do fotógrafo. Agenda, trabalho e painel não entram nesses arquivos. A constitution, seção 1.2, é a regra citada: nada vai para a `main` sem revisão humana.

### Fraquezas

O pull request 4 foi aberto e mesclado pela mesma conta, sem a leitura do outro integrante que a seção 1.2 pede no passo 2. A recusa fica só no PDF. Quem abre o histórico vê o código aceito, não o trecho que saiu por fugir do `tasks.md`. A porta humana descreve a navegação para `/login` e `/signup`, e essas páginas não estão na árvore.

### Oportunidades

Um comentário no pull request 4, com o que ficou, o que saiu e a leitura de Queren antes do merge, deixa a decisão no próprio histórico. As tarefas T017 a T024 já nomeiam `app/signup/page.tsx`, `app/login/page.tsx` e o uso de `FeedbackMessage` no cadastro e no login.

### Ameaças

Tratar o merge de 28/11/2026 como prova de que a dupla governou o agente esconde que a aprovação separada não está no pull request. Segurar os botões da landing sem as rotas da história 2 deixa a página inicial apontando para endereço que o repositório ainda não tem.

## Stack técnica

**Parecer: Sem mudança.** Next.js, React, TypeScript, Tailwind e o cliente Supabase continuam. A landing usa classes em `app/globals.css`. `FeedbackMessage.tsx` usa classes Tailwind. Não há biblioteca nova neste commit.

## Recomendação

**Registrem no pull request 4 o que foi aceito, o que foi recusado e a revisão de Queren. Em seguida, T017 a T024: cadastro, login e logout.**

O exemplo abre e o recorte da história 1 está nos arquivos. A revisão da dupla, que a constitution já exige antes da `main`, ainda não está no histórico.
