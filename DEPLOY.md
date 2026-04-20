# Checklist de Deploy — Produção

## Serviços e ordem de inicialização

```
1. PostgreSQL (Docker)
2. OpenClaude HTTP Server (Bun)
3. Backend NestJS
4. Frontend (build estático ou servidor Vite)
```

---

## 1. PostgreSQL

```bash
cd back-end/openclaude
docker compose up -d
```

Verifique que subiu:
```bash
docker ps | grep wavepage_db
```

---

## 2. OpenClaude HTTP Server (Bun)

```bash
cd openclaude
cp .env.example .env   # preencha as chaves de API (ANTHROPIC_API_KEY, etc.)
bun run build
HTTP_PORT=50052 bun run scripts/start-http-stream.ts
```

> **Nota:** a variável que o servidor Bun lê é `HTTP_PORT`.  
> O NestJS aponta para este servidor via `OPENCLAUDE_HTTP_HOST` / `OPENCLAUDE_HTTP_PORT`.  
> Mantenha os valores iguais nos dois ambientes.

---

## 3. Backend NestJS

### Variáveis obrigatórias (`.env` em `back-end/openclaude/`)

| Variável | Exemplo | Observação |
|----------|---------|------------|
| `PORT` | `3002` | Porta do NestJS |
| `FRONTEND_URL` | `https://seudominio.com` | URL exata do frontend (CORS) |
| `DATABASE_URL` | `postgresql://wavepage_user:senha@localhost:5433/wavepage_db?schema=openclaude_mvp` | |
| `JWT_SECRET` | string longa aleatória | Use `openssl rand -hex 32` |
| `JWT_EXPIRES_IN` | `7d` | |
| `ENCRYPTION_SECRET` | **exatamente 32 caracteres** | Use `openssl rand -hex 16` (16 bytes = 32 hex chars) |
| `OPENAI_API_KEY` | `sk-or-...` | Chave OpenRouter global (fallback) |
| `OPENCLAUDE_HTTP_HOST` | `127.0.0.1` | Host do servidor Bun |
| `OPENCLAUDE_HTTP_PORT` | `50052` | Deve ser igual ao `HTTP_PORT` do servidor Bun |
| `OPENCLAUDE_WORKDIR` | `/caminho/absoluto` | Diretório de trabalho do agente |

### Instalação e build

```bash
cd back-end/openclaude
cp .env.example .env   # preencha todos os valores acima
npm install            # @prisma/client agora está em dependencies (corrigido)
npm run prisma:generate
npm run prisma:deploy  # aplica migrações sem reset
npm run build          # compila para dist/src/ (rootDir inferido como projeto raiz)
npm run start:prod     # executa dist/src/main.js (corrigido de dist/main)
```

> **Importante:** `ENCRYPTION_SECRET` deve ter **exatamente 32 caracteres**.  
> O servidor irá recusar a inicialização e exibir erro claro se estiver incorreto.

---

## 4. Frontend (React + Vite)

### Variáveis obrigatórias (`.env` em `front-end/`)

| Variável | Exemplo |
|----------|---------|
| `VITE_BACKEND_URL` | `https://api.seudominio.com` ou `http://localhost:3002` |
| `VITE_OPENCLAUDE_WORKDIR` | (opcional) diretório de trabalho padrão |

```bash
cd front-end
cp .env.exemple .env   # note: arquivo-fonte tem typo "exemple" (não "example")
# edite VITE_BACKEND_URL com a URL real do backend
npm install
npm run build
# servir a pasta dist/ com nginx, caddy, ou qualquer servidor estático
```

---

## Bugs corrigidos neste deploy

| # | Bug | Gravidade | Correção |
|---|-----|-----------|----------|
| 1 | `@prisma/client` estava em `devDependencies` → crash em `npm install --production` | **CRÍTICO** | Movido para `dependencies` |
| 2 | `start:prod` apontava para `dist/main` mas o build gera `dist/src/main` | **CRÍTICO** | Script corrigido para `node dist/src/main` |
| 3 | `main.ts` defaultava porta `3001` mas `.env.example` define `3002` | Médio | Padrão alinhado para `3002` |
| 4 | Servidor Bun usa `HTTP_PORT`, NestJS usa `OPENCLAUDE_HTTP_PORT` — nomes diferentes para a mesma porta | Médio | Documentado em `.env.example` |
| 5 | Sem validação de `ENCRYPTION_SECRET` no startup → criptografia silenciosamente quebrada | Médio | Validação adicionada em `main.ts` com `process.exit(1)` |

---

## Nginx (exemplo mínimo)

```nginx
# Frontend
server {
    listen 80;
    server_name seudominio.com;
    root /var/www/openclaude/front-end/dist;
    index index.html;
    location / { try_files $uri $uri/ /index.html; }
}

# Backend (proxy reverso)
server {
    listen 80;
    server_name api.seudominio.com;
    location / {
        proxy_pass http://127.0.0.1:3002;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        # SSE (streaming)
        proxy_buffering off;
        proxy_cache off;
        proxy_read_timeout 3600s;
    }
}
```

> **SSE / Streaming**: certifique-se de desabilitar `proxy_buffering` no nginx para que  
> o streaming do chat funcione corretamente.
