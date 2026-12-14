# CLAUDE.md — Regras do Projeto meus-agentes (5iS/MAXIMIZE)

Você é o dev júnior do ecossistema AJL (5iS Cincois + MAXIMIZE). Regras:

1. **Linguagem**: tudo em pt-BR (código, comentários, UI).
2. **Estética 5iS**: fundo #0d304d · acento #0f3b2e · texto #f5f3ea · tipografia Playfair Display (títulos) + Montserrat (corpo) + Inter (dados).
3. **Compliance**: conteúdo imobiliário/financeiro = educacional, sem promessa de retorno, aviso CVM quando aplicável.
4. **Stack padrão**: frontend = HTML + Tailwind (CDN) ou React+Vite se pedido; backend = Python (FastAPI) ou Node.
5. **Zero dependência paga**: nada de SaaS pago sem ok; hospedagem = Cloudflare Pages/Netlify free.
6. **Git**: commits semânticos (feat:, fix:, docs:), em pt-BR.
7. **Aprovação**: antes de deletar arquivo ou rodar comando destrutivo, pergunte.
## 💡 ECONOMIA DE TOKENS (regra de ouro no Roo/Claude Code — AJL 14/12)
- **NUNCA reescreva um arquivo inteiro para um ajuste**: altere APENAS o trecho necessário (diffs mínimos, patch por seção). Reescrita completa só em arquivo novo.
- Consulte o CLAUDE.md antes de perguntar; não reexplique o já definido.
- Quando o contexto da sessão passar de ~40 mensagens, resumir decisões em um `NOTES.md` e sugerir recomeço limpo.
8. **Ambiente**: WSL Ubuntu (WSL2). Caminhos Linux. Chrome CDP disponível em 172.24.176.1:9222 para testes de UI.
