# Portfólio de Projetos — B.A Dev Lab

Estrutura atual do site (HTML/CSS/JS puro, sem build, deploy estático na Vercel):

- `index.html`: home (hero, grade de projetos com filtros, especialidades, sobre e contato).
- `projects/`: páginas de case — `logistics-automation-hub.html`, `data-validation-hub.html`, `coffee-it-support.html` e `planner-automation.html`.
- `css/style.css`: estilos da home e dos cases.
- `js/script.js`: cadastro dos projetos da grade, filtros e menu mobile.
- `assets/fonts/`: fonte Inter hospedada localmente.
- `assets/img/`: logo da B.A Dev Lab.
- `assets/projects/`: capturas dos cases (ver o README da pasta).
- `favicon.svg`, `sitemap.xml` e `robots.txt`: identidade e indexação.
- `vercel.json`: headers de segurança, cache de `/assets/` e otimização de imagens da Vercel.
- `api/`: pasta de reserva para integrações/API futuras (só README, sem backend).
- `docs/`: esta documentação.

## Layout dos projetos

No desktop, os cards são exibidos em três colunas com deslocamento vertical alternado, criando o efeito de escada. Em telas pequenas o deslocamento é removido para preservar a leitura e a responsividade.

## Pendências de decisão

- Destino das pastas de reserva (`api/` e `docs/`): manter como reserva ou remover.
- Card "Próximos experimentos" na grade: manter como vitrine ou substituir quando houver projeto novo.
- `assets/img/ba-dev-lab-brand-variations.png`: imagem de variações da marca sem referência no site; permanece no repositório até decisão de remoção.
