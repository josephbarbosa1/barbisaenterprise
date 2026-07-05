# BARBOSA ENTERPRISE — Versão Final Online

Aplicação web pronta para publicar online. Não precisa de Python para rodar no navegador.

## Login
- Usuário: admin
- Senha: 1234

## Recursos inclusos
- Dashboard executivo Full HD
- Login
- Centro operacional
- Mapa operacional ilustrativo
- Ordens de Serviço com CRUD
- Técnicos com CRUD
- Clientes com CRUD
- Agenda visual
- Estoque
- IA operacional simulada
- Relatórios CSV e impressão/PDF
- Gráficos animados em Canvas
- Fundo animado com partículas
- PWA básica com manifest
- Dados salvos no navegador via localStorage

## Como testar no PC
Abra o arquivo `index.html` no navegador.

## Como colocar online — Netlify
1. Acesse https://app.netlify.com/drop
2. Arraste a pasta `barbosa_final_online` para a tela
3. Aguarde publicar
4. O Netlify vai gerar um link online

## Como colocar online — GitHub Pages
1. Crie um repositório no GitHub
2. Envie todos os arquivos desta pasta
3. Vá em Settings > Pages
4. Em Source, selecione Deploy from branch
5. Escolha main / root
6. Salve e aguarde o link

## Observação
Esta versão é front-end. Para multiusuário real, banco em nuvem e login seguro, a próxima evolução recomendada é criar backend com FastAPI + PostgreSQL + autenticação JWT.
