# Projeto 02 - Livraria (adaptado)

Como usar:
1. Instale dependências: `npm install`
2. Instale json-server globalmente se quiser: `npm install -g json-server`
3. Rodar apenas Angular: `npm start`
4. Rodar json-server: `npm run start:json`
5. Rodar ambos (requer concurrently): `npm run start:all` (opcional)

API (json-server) disponível em `http://localhost:3000/livros`.

Arquivos importantes adicionados/alterados:
- `db.json` - dados iniciais dos livros
- `src/app/services/livro.service.ts` - service para consumir a API
- `src/app/components/*` - componentes: home, listar-livros, cadastrar-livro, navbar, footer
- `src/app/app-routing.module.ts` - rotas configuradas
- `src/app/app.component.html` - navbar + outlet + footer

