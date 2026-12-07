# CineList: guia do projeto

@AGENTS.md

Catálogo de filmes disponíveis nos streamings do Brasil. Projeto de portfólio do Leonardo.
Funcionalidades, arquitetura, variáveis e comandos estão no `README.md`: leia antes de alterar.

- Site: https://cinelist-nine.vercel.app (Vercel)
- Repositório público: `ILeozeraI/cinelist`. Esta pasta se chama `curso-claude-code`, mas é o CineList.
- Planos e decisões de cada fase: `docs/superpowers/`.

## Regras de trabalho com o Leonardo

- Responder sempre em português, com linguagem simples e um passo de cada vez.
- **Nunca fazer push na `main` sem autorização do Leonardo**: isso publica direto no site. Antes, mostrar o que vai mudar.
- Nunca pedir senha ou chave secreta por mensagem, nem colocar no código.
- Ao terminar uma tarefa, dizer o que ainda falta e esperar a resposta dele.
- Em mudanças de visual, sugerir ideias de https://spell.sh, https://www.inspora.design e https://styles.refero.design.
- Quando uma decisão nova for tomada, atualizar este arquivo.

## Antes de publicar

Rodar `npm test`, `npm run typecheck`, `npm run lint` e `npm run build`.
Os testes `npm run e2e` usam o Supabase de verdade e criam usuários de teste: só rodar se o Leonardo pedir.

## Não quebrar

- O token do TMDB fica só no servidor. Só `src/lib/tmdb/client.ts` fala com o TMDB.
- `/api/manter-acordado` grava no banco todo dia para o Supabase grátis não pausar. Só ler não bastava.
