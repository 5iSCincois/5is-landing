# FECHAR AS 2 PEÇAS — guia de 2 cliques (AJL)

## PEÇA 1 — GITHUB (1 clique, VS Code já logado)
Na janela do VS Code (WSL, pasta meus-agentes aberta):
1. **Canto inferior esquerdo: ícone de NUVEM** ("Publish to GitHub") — ao lado do Remote-WSL
2. Escolha: **Private repo** · nome: `5is-landing`
3. O VS Code usa SEU login do GitHub sozinho → cria e faz o push
✅ Pronto: código na nuvem.

## PEÇA 2 — CLOUDFLARE PAGES (site no ar, grátis)
1. Acesse: dash.cloudflare.com → login (se ainda não tem conta, é grátis)
2. Menu **Workers & Pages** → **Create** → aba **Pages** → **Connect to Git**
3. Autorize o GitHub → escolha **5is-landing**
4. Build settings: **deixe tudo em branco** (é HTML puro) → **Save and Deploy**
5. ~1 min depois: site no ar em `5is-landing.pages.dev`
6. (Opcional) Custom domain: aponte seu domínio MAXIMIZE com SSL grátis

Depois disso: cada `git push` = site atualiza automaticamente.
