# Aula 02 — Vite, Vue e Componentização

IFMA — Desenvolvimento de Sistemas Web · INFO 31

Protótipo de interface do Projeto Integrador Web, desenvolvido com Vue 3, JavaScript e Vite.

## Executar

Requer Node.js 20.19+ (linha 20) ou 22.12+.

```sh
npm install
npm run dev
```

Abra o endereço exibido no terminal. Para gerar a versão de produção, execute `npm run build`.

## Organização

- `AppHeader.vue`: identificação do projeto.
- `ProjectCard.vue`: apresentação do problema e botão visual.
- `AppFooter.vue`: créditos.
- `App.vue`: composição da interface.
- `style.css`: estilo global.

Os componentes utilizam CSS com escopo local. O botão ainda não possui evento de clique, pois a interatividade será trabalhada na aula seguinte.

## Conferência

Verifique se os três componentes aparecem na página, se os estilos são aplicados e se o Console do navegador não apresenta erros.
