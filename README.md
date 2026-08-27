[README.md](https://github.com/user-attachments/files/31529526/README.md)
# ComparaPreço — Site de Comparação de Preços

Site completo para pesquisar produtos e comparar preços entre diferentes lojas
online (Mercado Livre, Amazon, Shopee, Magazine Luiza, etc.), com painel
administrativo, histórico de preços, alertas de preço e favoritos.

Este README foi escrito para quem **não é programador**. Siga os passos
na ordem, sem pular nenhum.

---

## 1. Arquitetura do projeto

```
/projeto
├── backend/                  → API (Node.js + Express + SQLite)
│   ├── config/db.js          → conexão com o banco de dados
│   ├── routes/                → endpoints da API (produtos, busca, etc.)
│   ├── middleware/            → autenticação, tratamento de erros
│   ├── integrations/          → um módulo por loja (mercadolivre, amazon...)
│   ├── database/              → schema.sql, seed.js, migrate.js
│   ├── utils/                 → funções auxiliares (sanitização, criar admin)
│   ├── server.js              → ponto de entrada do servidor
│   └── package.json
├── frontend/public/           → site (HTML + CSS + JS puro, sem build)
│   ├── admin/                 → painel administrativo
│   ├── css/style.css
│   ├── js/                    → api.js, main.js, admin.js
│   └── *.html                 → as 16 páginas do site
├── uploads/                   → onde ficam imagens enviadas pelo admin
├── .env.example                → modelo de variáveis de ambiente
├── package.json                → atalhos de comandos na raiz
└── README.md                   → este arquivo
```

**Como o servidor funciona:** o Express (`backend/server.js`) serve tanto a
API (`/api/...`) quanto os arquivos do site (`frontend/public`). Ou seja,
**um único servidor** atende tudo — não é preciso rodar dois processos.

---

## 2. Tecnologias utilizadas (e por quê)

| Camada | Tecnologia | Gratuito ou Pago |
|---|---|---|
| Front-end | HTML5, CSS3, JavaScript puro (sem framework) | Gratuito |
| Back-end | Node.js + Express | Gratuito |
| Banco de dados (desenvolvimento) | SQLite (arquivo local, via `better-sqlite3`) | Gratuito |
| Banco de dados (produção, opcional) | PostgreSQL | Gratuito (self-hosted) ou Pago (serviços gerenciados) |
| Autenticação | JWT + bcrypt | Gratuito |
| Gráfico de histórico de preço | Chart.js (via CDN) | Gratuito |

**Por que SQLite no lugar de PostgreSQL logo de início?** SQLite não exige
instalar um servidor de banco de dados separado — é só um arquivo. Isso
permite que você rode o projeto agora, no Windows, sem instalar nada além
do Node.js. O `schema.sql` foi escrito com compatibilidade em mente, e
quando quiser migrar para PostgreSQL em produção, troque apenas
`backend/config/db.js` por uma conexão `pg`.

---

## 3. Banco de dados

Tabelas principais: `users`, `admin_users`, `stores`, `categories`,
`products`, `prices` (a oferta de um produto em uma loja), `price_history`,
`favorites`, `price_alerts`, `clicks`, `searches`, `banners`,
`integration_tokens`.

Relação chave: um `product` pode ter várias linhas em `prices` (uma por
loja) — é isso que permite comparar o mesmo produto entre lojas diferentes.
Toda vez que um preço muda, uma linha é adicionada em `price_history`.

O arquivo completo está em `backend/database/schema.sql`.

---

## 4. Fluxo do sistema (resumo)

1. Usuário pesquisa um produto → `GET /api/search?q=...`
2. A busca olha a tabela `products` e traz o menor preço de cada uma via `prices`
3. Ao abrir um produto → `GET /api/products/slug/:slug` retorna todas as
   ofertas (uma por loja) ordenadas da mais barata para a mais cara, e o
   histórico de preços
4. Ao clicar em "Ver oferta" → `POST /api/clicks` registra o clique
   (base para métricas de afiliados) e devolve a URL real da loja
5. O admin cadastra/atualiza produtos e preços pelo painel (`/admin`), ou
   sincroniza automaticamente via integração com o Mercado Livre

---

## 5. Passo a passo para rodar no Windows

### Passo 1 — Instalar o Node.js
1. Acesse **https://nodejs.org/** e baixe a versão **LTS** (recomendada).
2. Execute o instalador e siga o padrão (Next, Next, Finish).
3. Para confirmar que instalou, abra o **Prompt de Comando** (pesquise
   "cmd" no menu Iniciar) e digite:
   ```
   node -v
   npm -v
   ```
   Se aparecerem números de versão, está tudo certo.

### Passo 2 — Baixar/extrair o projeto
Extraia a pasta `projeto` (ou `comparapreco`) em um local de fácil acesso,
por exemplo `C:\comparapreco`.

### Passo 3 — Instalar as dependências
No Prompt de Comando, navegue até a pasta do backend e instale:
```
cd C:\comparapreco\backend
npm install
```
Isso vai baixar todas as bibliotecas necessárias (pode levar alguns minutos).

### Passo 4 — Criar o arquivo `.env`
1. Volte para a pasta raiz do projeto: `cd C:\comparapreco`
2. Copie o arquivo `.env.example` e renomeie a cópia para `.env`
   (no Explorador de Arquivos: clique com o botão direito em
   `.env.example` → Copiar → Colar → renomear para `.env`)
3. Abra o `.env` com o Bloco de Notas e gere um valor aleatório para
   `JWT_SECRET` e `ADMIN_JWT_SECRET`. Você pode gerar um valor rodando
   no Prompt de Comando:
   ```
   node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
   ```
   Rode duas vezes (um valor para cada variável) e cole no `.env`.

### Passo 5 — Configurar o banco de dados
Ainda na pasta `backend`:
```
cd C:\comparapreco\backend
npm run migrate
```
Isso cria o arquivo `comparapreco.db` (SQLite) com todas as tabelas.

### Passo 6 — Popular com dados de exemplo (opcional, mas recomendado)
```
npm run seed
```
Isso cadastra lojas, categorias e ~7 produtos de exemplo (Air Fryer,
iPhone, TV, notebook etc.) para você ver o site funcionando de imediato.
**Esses dados são apenas ilustrativos** — substitua pelos reais depois.

### Passo 7 — Criar o usuário administrador
```
npm run create-admin -- "Seu Nome" seuemail@exemplo.com SuaSenhaForte123
```
Troque o nome, e-mail e senha pelos que você quiser usar para entrar no
painel administrativo.

### Passo 8 — Iniciar o servidor
```
npm start
```
Você verá a mensagem `ComparaPreco rodando em http://localhost:3000`.

### Passo 9 — Abrir o site no navegador
Abra o navegador e acesse:
```
http://localhost:3000
```
Para acessar o painel administrativo:
```
http://localhost:3000/admin/login.html
```
Entre com o e-mail e senha criados no Passo 7.

Para parar o servidor, volte ao Prompt de Comando e pressione `Ctrl + C`.
Para rodar de novo depois, repita apenas o **Passo 8** (`npm start`
dentro da pasta `backend`).

---

## 6. Configurar a integração com o Mercado Livre

A integração usa a **API oficial** do Mercado Livre. Nenhum endpoint foi
inventado — tudo segue https://developers.mercadolibre.com/.

1. Acesse **https://developers.mercadolibre.com/** e faça login com sua
   conta do Mercado Livre.
2. No painel, crie uma nova **Aplicação**.
3. Preencha os campos pedidos. No campo **Redirect URI**, use exatamente:
   ```
   http://localhost:3000/api/integrations/mercadolivre/callback
   ```
   (em produção, troque `localhost:3000` pelo seu domínio real).
4. Após criar, copie o **App ID** (Client ID) e a **Secret Key**
   (Client Secret) mostrados no painel.
5. Abra o `.env` e preencha:
   ```
   MERCADOLIVRE_CLIENT_ID=cole_aqui_o_app_id
   MERCADOLIVRE_CLIENT_SECRET=cole_aqui_a_secret_key
   MERCADOLIVRE_REDIRECT_URI=http://localhost:3000/api/integrations/mercadolivre/callback
   ```
6. Reinicie o servidor (`Ctrl+C` e depois `npm start` novamente).
7. No painel admin, vá em **Lojas** e cadastre uma loja com o campo
   "Chave de integração" = `mercadolivre`.
8. Vá em **Integrações** → clique em **Autorizar Mercado Livre**. Uma
   janela abrirá pedindo login/permissão — aceite.
9. Ainda em Integrações, digite um termo de busca (ex: "air fryer") e
   clique em **Sincronizar produtos**. Os produtos serão importados
   automaticamente com preço, imagem e link reais.

**Custo:** criar a aplicação e usar a API é **gratuito**. Há limites de
requisições por aplicação — consulte os limites atuais no próprio painel
de desenvolvedores, pois eles podem mudar com o tempo.

**Importante:** o `Client Secret` fica só no `.env` do servidor, nunca no
HTML/JS do navegador.

---

## 7. Outras lojas (Amazon, Shopee, Magazine Luiza)

Essas integrações **dependem de aprovação em programas de afiliados**
que exigem cadastro e, em alguns casos, análise/aprovação da empresa —
diferente do Mercado Livre, que libera a API assim que você cria uma
aplicação.

A arquitetura já está pronta em `backend/integrations/{amazon,shopee,
magazineluiza}/client.js` — cada arquivo explica exatamente onde
conseguir as credenciais daquela loja. Quando você tiver as credenciais,
preencha o `.env` e implemente as chamadas seguindo a documentação
oficial que cada programa fornecer.

| Loja | Onde se cadastrar | Gratuito/Pago |
|---|---|---|
| Amazon | Amazon Associates (associados.amazon.com.br) | Gratuito para se inscrever; API liberada após metas de vendas |
| Shopee | Programa de Afiliados Shopee | Gratuito para se inscrever; sujeito a aprovação |
| Magazine Luiza | Magalu Parceiro / contato comercial | Depende do modelo negociado |

Até lá, você pode cadastrar produtos dessas lojas **manualmente** pelo
painel admin (Produtos → Adicionar preço → escolha a loja).

---

## 8. Alertas de preço por e-mail

A tabela `price_alerts` e a lógica de detecção (quando um preço atinge o
valor desejado) já estão implementadas em `backend/routes/admin.js`
(rota `POST /admin/products/:id/prices`, que verifica alertas disparados
a cada atualização de preço).

O **envio real do e-mail** depende de um serviço de SMTP, que não
incluímos configurado por padrão (requer uma conta sua). Opções:

| Serviço | Gratuito/Pago |
|---|---|
| Brevo (ex-Sendinblue) | Gratuito até um limite mensal |
| Amazon SES | Pago (bem barato) |
| SendGrid | Gratuito até um limite mensal, depois pago |

Para ativar: crie uma conta em um desses serviços, preencha
`SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASSWORD` no `.env`, e
implemente o envio (ex: usando a lib `nodemailer`, que pode ser
instalada com `npm install nodemailer` dentro de `backend/`).

---

## 9. Segurança implementada

- Senhas armazenadas com hash `bcrypt` (nunca em texto puro)
- Autenticação via JWT, com segredo separado para admin e para usuários
- Todas as queries usam parâmetros (`?`) — proteção contra SQL Injection
- Sanitização de entradas de texto contra XSS (`backend/utils/sanitize.js`)
- CORS restrito aos domínios definidos em `CORS_ORIGINS`
- Rate limiting geral na API e mais rígido nas rotas de login
- `helmet` para cabeçalhos HTTP de segurança
- Credenciais sensíveis (`CLIENT_SECRET`, `JWT_SECRET`, senhas SMTP) só
  existem no `.env`, nunca no front-end

---

## 10. SEO implementado

- URLs amigáveis: `/produto/nome-do-produto` (sem `?id=123`)
- Meta title e meta description dinâmicos por produto
- Open Graph nas páginas principais
- `sitemap.xml` gerado dinamicamente (`GET /sitemap.xml`) com todas as
  páginas, produtos e categorias
- `robots.txt` configurado
- Dados estruturados **Schema.org/Product** na página de produto
  (ajuda o Google a mostrar preço, avaliação etc. nos resultados)
- Breadcrumbs em todas as páginas de navegação profunda

---

## 11. Publicando o site (colocando no ar)

Este projeto está pronto para rodar em qualquer serviço que suporte
Node.js. Alguns exemplos (verifique preços atuais nos sites oficiais,
pois mudam com frequência):

| Serviço | Gratuito/Pago |
|---|---|
| Railway | Tem plano gratuito limitado; depois pago |
| Render | Tem plano gratuito limitado; depois pago |
| VPS (Hostinger, DigitalOcean, Contabo, etc.) | Pago (a partir de poucos dólares/mês) |
| Domínio próprio (.com.br, .com) | Pago (registro.br ou registradores internacionais) |

Passos gerais: suba o código para um repositório Git, conecte ao
serviço escolhido, configure as variáveis do `.env` no painel do
serviço (nunca suba o `.env` para o Git), e troque `SQLite` por
`PostgreSQL` se o serviço não permitir armazenamento em arquivo
persistente (muitos serviços de hospedagem "sem servidor" apagam o
sistema de arquivos a cada deploy).

---

## 12. Próximos passos recomendados

- [ ] Revisar os textos de Política de Privacidade e Termos de Uso com
      um advogado antes de publicar (são textos-modelo)
- [ ] Trocar as imagens de placeholder pelos produtos reais
- [ ] Configurar envio de e-mail para os alertas de preço
- [ ] Avaliar migração para PostgreSQL antes de ir para produção com
      tráfego alto
- [ ] Conseguir as credenciais de Amazon/Shopee/Magazine Luiza, se
      desejar essas integrações
- [ ] Configurar um domínio próprio e HTTPS (certificado SSL, geralmente
      gratuito via Let's Encrypt)

---

Qualquer dúvida sobre um trecho específico do código, procure o
arquivo correspondente pela estrutura de pastas descrita na seção 1 —
todos os arquivos têm comentários explicando o que fazem.
