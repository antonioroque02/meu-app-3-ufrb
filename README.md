# Blog Computação de Antonio Roque

![Capa do projeto](public/cover.svg)

Este projeto é um blog em React voltado para conteúdos de computação, tecnologia e notícias em português, com navegação dinâmica, busca, páginas de categoria, tema claro/escuro e uma experiência responsiva.

## ? Funcionalidades

- Página inicial com listagem de artigos
- Página individual de cada post
- Busca por palavras-chave
- Filtro por categoria
- Página sobre o projeto e o contexto da computação no Brasil
- Tema claro/escuro com persistência
- Layout responsivo e componentes reutilizáveis
- Integração com fontes brasileiras e dados públicos

## ?? Rotas principais

- `/` — Página inicial
- `/post/:id` — Post individual
- `/category/:name` — Página de categoria
- `/about` — Sobre o projeto
- `*` — Página 404

## ??? Tecnologias

- React
- React Router DOM
- Vite
- CSS moderno
- GitHub Pages

## ?? Como executar localmente

```bash
npm install
npm run dev
```

Acesse em: http://localhost:5173/

## ?? Publicação online

O projeto já está configurado para publicação no GitHub Pages:

https://antonioroque02.github.io/Meu-app-3-Atividade-UFRB/

Para publicar novamente:

```bash
npm run deploy
```

## ?? Estrutura principal

- `src/components/` — componentes reutilizáveis
- `src/contexts/ThemeContext.jsx` — gerenciamento do tema
- `src/App.jsx` — roteamento principal
- `src/index.css` — estilos globais
- `vite.config.js` — configuração do build para GitHub Pages

## ?? Autor

Desenvolvido por Antonio Roque para a disciplina de Desenvolvimento de Software I da UFRB.
