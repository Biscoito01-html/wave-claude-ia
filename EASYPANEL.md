# Deploy do OpenClaude no EasyPanel — passo a passo

Guia completo para subir o OpenClaude em um VPS com EasyPanel instalado.
Pressupõe:

- Você já tem um servidor (Hetzner / Contabo / DigitalOcean / etc.) com
  **EasyPanel** instalado (`https://easypanel.io/docs/installation`).
- Tem um domínio e acesso ao DNS (ex.: Cloudflare, Registro.br).
- O repositório já está num Git (GitHub/GitLab) acessível pelo EasyPanel.

Existem dois caminhos. Escolha **UM**:

- **Caminho A — 3 services separados** (RECOMENDADO). Mais transparente, UI
  do EasyPanel cuida de TLS e domínios para cada app individualmente.
- **Caminho B — Compose**. Cola o `docker-compose.prod.yml` num único
  service do tipo "Compose". Menos clicks, porém os domínios ficam menos
  óbvios de configurar.

---

## 0. DNS (fazer ANTES de criar no EasyPanel)

Crie dois subdomínios apontando para o IP do seu VPS:

| Registro | Tipo | Valor                            |
| -------- | ---- | -------------------------------- |
| `openclaude`      | A | `<IP do VPS>` |
| `api.openclaude`  | A | `<IP do VPS>` |

Se usar Cloudflare, mantenha **proxy desligado (DNS only, nuvem cinza)** no
momento do primeiro deploy para o Let's Encrypt funcionar. Ative o proxy
depois se quiser.

Aguarde a propagação (`nslookup openclaude.suaempresa.com` deve retornar
o IP certo) antes de seguir.

---

## 1. Gerar os secrets (no seu PC, UMA vez)

Abra PowerShell **no Windows**:

```powershell
# JWT_SECRET (>= 32 chars)
[Convert]::ToBase64String([System.Security.Cryptography.RandomNumberGenerator]::GetBytes(48)) -replace '\+','-' -replace '/','_' -replace '='

# ENCRYPTION_SECRET (EXATAMENTE 32 chars)
[Convert]::ToBase64String([System.Security.Cryptography.RandomNumberGenerator]::GetBytes(24)).Substring(0,32)

# POSTGRES_PASSWORD (senha forte do banco)
[Convert]::ToBase64String([System.Security.Cryptography.RandomNumberGenerator]::GetBytes(24)).Substring(0,32)
```

Salve os três no Bitwarden/1Password/Vault. **Perder o
`ENCRYPTION_SECRET` invalida todas as chaves API salvas no banco**, então
não perca.

---

## 2. Criar o projeto no EasyPanel

1. Entre no EasyPanel → **Create Project** → nome: `openclaude`.
2. Dentro do projeto, você vai criar 3 services (Caminho A) ou 1 service
   Compose (Caminho B).

---

# Caminho A — 3 services separados (recomendado)

## A.1. Service: Postgres (banco)

1. No projeto `openclaude` → **+ Service** → **Database** → **Postgres**.
2. Configure:
   - **Service Name**: `db`
   - **Image**: `postgres:16-alpine` (padrão tá ok)
   - **Database**: `openclaude`
   - **User**: `openclaude`
   - **Password**: cole o `POSTGRES_PASSWORD` gerado no passo 1.
3. **Create**.
4. Anote a **Connection URL interna** que o EasyPanel mostra. Vai ser algo
   como:
   ```
   postgres://openclaude:<senha>@openclaude_db:5432/openclaude
   ```
   > Nunca exponha a porta 5432 publicamente. O EasyPanel por padrão deixa
   > acessível só pela rede interna do projeto.

## A.2. Service: Backend (Nest + Bun, mesma imagem)

1. No projeto `openclaude` → **+ Service** → **App**.
2. Aba **General**:
   - **Service Name**: `backend`
3. Aba **Source**:
   - **Owner/Repository**: seu repo Git
   - **Branch**: `main` (ou a branch que vai pra prod)
   - **Build Path**: `/` (raiz do repo — **NÃO** coloque `back-end/openclaude`)
4. Aba **Build**:
   - **Build Type**: **Dockerfile**
   - **File**: `back-end/openclaude/Dockerfile`
5. Aba **Environment**, cole (trocando os valores `?????`):
   ```env
   NODE_ENV=production
   PORT=3002

   BACKEND_URL=https://api.openclaude.suaempresa.com
   FRONTEND_URL=https://openclaude.suaempresa.com

   DATABASE_URL=postgres://openclaude:SENHA_DO_BANCO@openclaude_db:5432/openclaude?schema=public

   JWT_SECRET=????????????????????????????????????????????????????????????????
   JWT_EXPIRES_IN=7d
   ENCRYPTION_SECRET=????????????????????????????????

   OPENCLAUDE_HTTP_HOST=127.0.0.1
   OPENCLAUDE_HTTP_PORT=50052
   HTTP_PORT=50052

   WORKSPACES_ROOT=/data/workspaces

   DISABLE_PUBLIC_REGISTER=true
   ```
   > O host do Postgres dentro do EasyPanel costuma ser `<projeto>_<service>`,
   > ou seja, `openclaude_db`. Confirme no painel do service `db`.
6. Aba **Domains**:
   - **+ Add Domain**: `api.openclaude.suaempresa.com`
   - **Port**: `3002`
   - **HTTPS**: ligado (o EasyPanel emite via Let's Encrypt automaticamente)
7. Aba **Mounts** (persistência dos workspaces e uploads):
   - **+ Add Volume**:
     - **Type**: Volume
     - **Name**: `workspaces`
     - **Mount Path**: `/data/workspaces`
   - **+ Add Volume**:
     - **Type**: Volume
     - **Name**: `uploads`
     - **Mount Path**: `/app/back/uploads`
8. Aba **Resources** (opcional mas recomendado):
   - **Memory Limit**: `2048 MB`
   - **CPU Limit**: `1.5`
9. **Deploy**. Acompanhe os logs — o build leva de 3 a 8 minutos na
   primeira vez.

## A.3. Service: Frontend (nginx + build do Vite)

1. No projeto `openclaude` → **+ Service** → **App**.
2. Aba **General**:
   - **Service Name**: `frontend`
3. Aba **Source**: mesmo repo, mesma branch que o backend.
   - **Build Path**: `/` (raiz do repo)
4. Aba **Build**:
   - **Build Type**: **Dockerfile**
   - **File**: `front-end/Dockerfile`
   - **Build Args** (CRÍTICO — Vite inlinea em tempo de build):
     ```
     VITE_BACKEND_URL=https://api.openclaude.suaempresa.com
     ```
     > Se esquecer esse arg, o frontend em produção vai tentar falar com
     > `http://localhost:3001` e nada funciona.
5. Aba **Domains**:
   - **+ Add Domain**: `openclaude.suaempresa.com`
   - **Port**: `80`
   - **HTTPS**: ligado
6. **Deploy**.

## A.4. Rodar migrations (uma vez, depois do primeiro deploy do backend)

No EasyPanel, service `backend` → aba **Console** (ou **Exec**), rode:

```bash
cd /app/back
npx prisma migrate deploy
```

Espere algo como `All migrations have been successfully applied.` Se der
erro de conexão com o banco, confirme `DATABASE_URL` e que o service `db`
está rodando (estado "Running" verde).

## A.5. Criar o primeiro admin

O seed é interativo, então precisa de TTY. No EasyPanel, o console web
funciona como TTY:

```bash
cd /app/back
npx ts-node prisma/seed.ts
```

Digite email / senha (mín 8 chars) / nome. O **primeiro usuário criado
vira admin automaticamente**.

> Se o TTY do EasyPanel não aceitar entrada interativa, use o fallback
> abaixo rodando pelo `psql` do service `db`:
>
> ```sql
> -- gere o hash bcrypt antes, num container local:
> --   docker run --rm node:20-bookworm-slim \
> --     node -e "const b=require('bcrypt');b.hash('SuaSenhaAqui',12).then(h=>console.log(h))"
> INSERT INTO "User" (id, email, "passwordHash", role, "createdAt", "updatedAt")
> VALUES (gen_random_uuid(), 'admin@suaempresa.com', '<hash_bcrypt>', 'admin', NOW(), NOW());
> ```

## A.6. Smoke test

1. Abra `https://openclaude.suaempresa.com` — deve carregar a tela de
   login.
2. Faça login com o admin.
3. Abra **Administração → Chaves & Funcionários** e cadastre uma
   `ApiKey` (ex.: OpenRouter ou OpenAI).
4. Crie um usuário funcionário pelo painel.
5. Abra um chat, envie "olá" — resposta deve chegar em streaming.
6. No service `backend` → **Console**:
   ```bash
   ls /data/workspaces
   ```
   Deve listar uma pasta por usuário cadastrado.

Se tudo OK, **caminho A concluído**. Pule para a seção **Pós-deploy**.

---

# Caminho B — Compose (alternativa)

Se preferir rodar tudo num único service:

1. No projeto `openclaude` → **+ Service** → **Compose**.
2. **Service Name**: `stack`.
3. Em **Compose File**, cole o conteúdo de `docker-compose.prod.yml` do
   repositório.
4. Em **Environment**, cole as variáveis do `.env.prod.example` com os
   valores reais (o compose usa `${VAR}` para cada uma).
5. Em **Domains**, adicione 2 domínios apontando para os services internos:
   - `api.openclaude.suaempresa.com` → service `backend`, porta `3002`
   - `openclaude.suaempresa.com` → service `frontend`, porta `80`
6. **Deploy** — o EasyPanel vai buildar as duas imagens a partir do seu
   repositório (precisa conectar o Git do projeto primeiro, na aba
   **Source**).
7. Migrations e seed: mesmos comandos dos passos A.4 e A.5, só que
   entrando no service do backend dentro do stack Compose.

---

# Pós-deploy (vale para A e B)

## Backup automático do Postgres

No EasyPanel, service `db` → aba **Backups** → ative **Scheduled backups**
diários. Escolha destino S3/Backblaze B2. **Teste a restauração pelo menos
uma vez** num projeto separado.

## Backup dos workspaces

O volume `workspaces` guarda código que os usuários geraram mas podem não
ter comitado em Git. Opções:

1. EasyPanel → service `backend` → **Volumes** → **Snapshot**
   (se seu plano suportar).
2. Ou crie um cron externo que roda `docker run --rm -v workspaces:/src \
   -v /mnt/backup:/dst alpine tar czf /dst/workspaces-$(date +%F).tgz /src`.

## Verificações de segurança (rode no console do backend)

```bash
# Deve mostrar apenas 127.0.0.1:50052 (Bun NÃO pode estar em 0.0.0.0)
ss -tlnp | grep 50052

# Registro publico deve estar desabilitado
curl -s -o /dev/null -w "%{http_code}\n" \
  -X POST https://api.openclaude.suaempresa.com/auth/register \
  -H "Content-Type: application/json" \
  -d '{"email":"x@y.com","password":"12345678"}'
# Esperado: 403

# Rate limit do login: 6 tentativas seguidas
for i in 1 2 3 4 5 6; do
  curl -s -o /dev/null -w "tentativa $i: %{http_code}\n" \
    -X POST https://api.openclaude.suaempresa.com/auth/login \
    -H "Content-Type: application/json" \
    -d '{"email":"inexistente@x.com","password":"errado"}'
done
# A partir da 6a: 429
```

Se qualquer um desses falhar, **pare e investigue** antes de liberar
acesso aos funcionários.

## Atualizações (deploy contínuo)

Sempre que fizer `git push` na branch configurada:

- EasyPanel detecta (se você ativou "Auto Deploy" na aba Source) e rebuilda.
- Se rodou migrations novas, depois do deploy entre no console do backend
  e rode de novo:
  ```bash
  cd /app/back && npx prisma migrate deploy
  ```

## Logs e troubleshooting

Service `backend` → aba **Logs**. Erros comuns:

| Erro                                            | Causa provável                                     |
| ----------------------------------------------- | --------------------------------------------------- |
| `ENCRYPTION_SECRET obrigatorio` no boot         | Variável vazia ou com menos de 32 chars             |
| `JWT_SECRET contem placeholder`                 | Você deixou o valor `trocar_por...` do exemplo      |
| `Can't reach database server at openclaude_db:5432` | Service `db` não está rodando, ou nome do host errado na `DATABASE_URL` |
| `Rejected traversal for user ...`               | Usuário tentou sair do workspace dele — é o sistema funcionando, não é bug |
| Frontend abre mas todas as chamadas dão CORS   | `FRONTEND_URL` no backend não bate com o domínio real do frontend |
| Login funciona mas chat fica travado (sem stream) | Proxy intermediário (Cloudflare/nginx custom) bufferando SSE. Desligue buffering ou `cache-bypass` no dominio `api.*` |

---

# Checklist final antes de liberar para os funcionários

- [ ] DNS resolve `openclaude.suaempresa.com` e `api.openclaude.suaempresa.com`
      para o IP do VPS.
- [ ] HTTPS válido nos dois domínios (cadeado verde, sem warning).
- [ ] Login com o admin seedado funciona.
- [ ] `POST /auth/register` retorna 403.
- [ ] 6 logins seguidos com credenciais erradas retornam 429 na última
      tentativa.
- [ ] `ss -tlnp | grep 50052` dentro do backend mostra apenas
      `127.0.0.1:50052`.
- [ ] Criar um usuário pelo painel cria a pasta em `/data/workspaces/<id>`.
- [ ] Chat recebe resposta em streaming.
- [ ] Backup agendado do Postgres configurado e testado.
- [ ] Secrets (`JWT_SECRET`, `ENCRYPTION_SECRET`, senha do Postgres)
      guardados no gerenciador de segredos, fora do EasyPanel.

Pronto. Ao terminar, a aplicação está em produção para uso interno.
