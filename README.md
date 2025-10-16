# React + JSONPlaceholder (Vite)

Projeto de exemplo em React que consome a API pública **JSONPlaceholder** e exibe *posts* e *users*.
Pronto para deploy gratuito com HTTPS (certificado TLS automático) via **Vercel**, **Netlify** ou **Cloudflare Pages**.

## 🚀 Como rodar localmente

Requisitos: **Node 18+** e **npm** (ou **pnpm/yarn**).

```bash
npm install
npm run dev
```

Acesse http://localhost:5173

## 🧱 Build de produção

```bash
npm run build
npm run preview
```

## ☁️ Deploy grátis com HTTPS

### Opção A — Vercel (recomendado)
1. Crie um repositório no GitHub e envie este projeto (`git init`, `git add .`, `git commit -m "init"`, `git remote add origin ...`, `git push -u origin main`).
2. Entre em https://vercel.com/import, escolha seu repositório e **Framework: Vite** (auto detecta).
3. **Deploy**. A URL `https://seu-projeto.vercel.app` já sai com **HTTPS** e **certificado digital** gratuito (Let's Encrypt).

**Domínio próprio (opcional, grátis no Vercel):**
- No dashboard do projeto → **Settings → Domains → Add**.
- Aponte seu domínio via **DNS** (CNAME para o domínio gerado pela Vercel). O certificado TLS é emitido automaticamente.

### Opção B — Netlify
1. Crie repositório no GitHub.
2. Em https://app.netlify.com → **Add new site → Import an existing project**.
3. Build command: `npm run build`, Publish directory: `dist`.
4. O site sai em `https://algo.netlify.app` com **HTTPS** automático.

### Opção C — Cloudflare Pages
1. Repositório no GitHub.
2. Em https://dash.cloudflare.com → **Pages → Create a project**.
3. Framework: Vite. Build: `npm run build`; Output: `dist`.
4. Sai em `https://seu-projeto.pages.dev` com **HTTPS** automático.
5. (Opcional) Use um domínio seu na Cloudflare para TLS **full/strict** até a origem.

> **Dica:** Se você não possui um domínio, use o subdomínio gratuito fornecido (vercel.app / netlify.app / pages.dev), que já vem com HTTPS e certificado digital **gratuito**.
