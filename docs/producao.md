# Colocar o Abraço Animal no ar (de graça)

Guia do que falta para o app funcionar 100% fora do computador de desenvolvimento.
Preços e limites dos planos gratuitos mudam: confira no site de cada serviço ao criar a conta.

## 1. Como fica a produção

```
Celular (app da loja ou APK)
   │ HTTPS
   ▼
Máquina virtual gratuita (Oracle Cloud "Always Free")
   ├─ Caddy  → HTTPS automático (Let's Encrypt) para api.<seu-domínio>
   ├─ API    → imagem do GitHub (ghcr.io/brumsz/abraco_animal/api)
   ├─ Postgres 16 → o BANCO REAL (dados da ONG)
   └─ Redis 7     → filas de e-mail e push, limites de tentativa
Cloudflare R2  → fotos (10 GB grátis)
Brevo          → envio de e-mails (300/dia grátis)
Asaas          → Pix
Expo + Firebase→ build do app e push
Sentry         → erros da API e do app
```

Por que uma VM e não serviços separados: o Redis gratuito do Upstash tem cota de comandos
que as filas (o push roda a cada 10 s) estourariam. Na VM, API + Postgres + Redis ficam juntos
e sem limite de uso.

## 2. Contas a criar

| #   | Serviço                        | Para quê                                | Custo                                                  | Quem cria      |
| --- | ------------------------------ | --------------------------------------- | ------------------------------------------------------ | -------------- |
| 1   | **Oracle Cloud** (Always Free) | Máquina que roda API, banco e Redis     | Grátis (pede cartão só para verificar)                 | Você           |
| 2   | **Domínio**                    | Endereço com HTTPS (`api.…`)            | Grátis com DuckDNS; `.org.br` ≈ R$ 40/ano (exige CNPJ) | Você / ONG     |
| 3   | **Cloudflare** (R2)            | Guardar as fotos                        | Grátis até 10 GB                                       | Você           |
| 4   | **Brevo** (ou Resend)          | E-mails (código de senha, adoção…)      | Grátis (300/dia no Brevo)                              | Você           |
| 5   | **Asaas**                      | Receber Pix                             | Conta grátis; **cobra tarifa por Pix recebido**        | **ONG** (CNPJ) |
| 6   | **Sentry**                     | Erros (2 projetos: Node e React Native) | Grátis (plano Developer)                               | Você           |
| 7   | **Expo** (EAS)                 | Gerar o app e atualizações              | Grátis (cota mensal de builds)                         | Você           |
| 8   | **Firebase**                   | Push no Android (FCM)                   | Grátis                                                 | Você           |
| 9   | **Renovate** (app do GitHub)   | PRs de atualização de dependências      | Grátis                                                 | Você           |
| 10  | Google Play (opcional)         | Publicar na loja Android                | US$ 25 uma vez                                         | ONG            |
| 11  | Apple Developer (opcional)     | Publicar para iPhone                    | US$ 99/ano (ONG pode pedir isenção)                    | ONG            |

Sem Google Play dá para distribuir o **APK** direto (link de download). iPhone só com a conta Apple.

## 3. Banco de dados real (novo, separado do de desenvolvimento)

O banco do seu computador tem dados de teste: **não** é reaproveitado.

1. Na VM, o Postgres sobe pelo `docker-compose` de produção (ver seção 7) com uma senha nova e
   forte (`openssl rand -hex 24`). Ele só escuta dentro da VM — nunca exposto à internet.
2. A API usa:
   `DATABASE_URL=postgresql://abraco:<SENHA>@postgres:5432/abraco?schema=public`
3. Criar as tabelas (uma vez, e a cada versão nova). A imagem de produção não tem a CLI do
   Prisma (é ferramenta de desenvolvimento), então as migrações rodam **do seu computador** por
   um túnel SSH até o Postgres da VM:
   ```bash
   ssh -N -L 5434:localhost:5432 <usuario>@<ip-da-vm>     # deixe aberto em outro terminal
   DATABASE_URL="postgresql://abraco:<SENHA>@localhost:5434/abraco?schema=public" \
     pnpm --filter @abraco/api db:deploy
   ```
   (o compose de produção publica o Postgres só em `127.0.0.1` da VM, para o túnel alcançar.)
4. Primeira conta da equipe: cadastre-se **pelo app** e, com o mesmo túnel aberto, rode
   `pnpm --filter @abraco/api criar-admin <seu-email>` com essa `DATABASE_URL` (e as chaves de
   produção no ambiente, porque o script carrega a configuração completa).
5. **Nunca** rode `semear` em produção (o script se recusa com `NODE_ENV=production`).
6. **Backup diário**: `pg_dump` agendado (cron) copiando para o R2. Sem backup, perder a VM é
   perder tudo.

> Alternativa: Postgres gerenciado gratuito (Neon ou Supabase). Aí `DATABASE_URL` vem do painel
> deles e termina com `?sslmode=require`.

## 4. Chaves que você mesmo gera (uma vez, guardar num gerenciador de senhas)

No Git Bash do Windows:

```bash
openssl genpkey -algorithm ed25519 -out jwt.pem          # chave do login
openssl pkey -in jwt.pem -pubout -out jwt.pub.pem
base64 -w0 jwt.pem      # → JWT_PRIVATE_KEY_B64
base64 -w0 jwt.pub.pem  # → JWT_PUBLIC_KEY_B64
openssl rand -base64 32 # → DADOS_CRYPTO_KEY_B64  (cifra CPF e nascimento)
openssl rand -base64 32 # → CPF_HMAC_KEY_B64      (diferente da anterior!)
openssl rand -base64 32 # → CODIGOS_HMAC_KEY_B64
openssl rand -hex 32    # → ASAAS_WEBHOOK_TOKEN
openssl rand -hex 24    # → POSTGRES_PASSWORD e REDIS_PASSWORD (uma para cada)
```

**Atenção:** se `DADOS_CRYPTO_KEY_B64` for perdida, os CPFs e datas de nascimento cifrados
nunca mais podem ser lidos. Guarde em dois lugares seguros. Depois apague `jwt.pem` do disco.

## 5. Variáveis da API (produção)

**Onde ficam:** num arquivo `.env` **na VM** (`chmod 600`, dono só o seu usuário), ao lado do
`docker-compose` de produção. **Nunca** no Git, no WhatsApp ou em print.

| Variável                                                           | Valor em produção                                                        | De onde vem                         |
| ------------------------------------------------------------------ | ------------------------------------------------------------------------ | ----------------------------------- |
| `NODE_ENV`                                                         | `production`                                                             | —                                   |
| `HOST` / `PORT`                                                    | `0.0.0.0` / `3333`                                                       | —                                   |
| `LOG_LEVEL`                                                        | `info`                                                                   | —                                   |
| `CORS_ORIGINS`                                                     | vazio (o app nativo não usa CORS)                                        | —                                   |
| `TRUST_PROXY_HOPS`                                                 | `1` (atrás do Caddy)                                                     | —                                   |
| `POSTGRES_USER` / `POSTGRES_DB`                                    | `abraco` / `abraco`                                                      | —                                   |
| `POSTGRES_PASSWORD`                                                | gerada (seção 4)                                                         | Você                                |
| `DATABASE_URL`                                                     | `postgresql://abraco:<SENHA>@postgres:5432/abraco?schema=public`         | Seção 3                             |
| `REDIS_PASSWORD`                                                   | gerada (seção 4)                                                         | Você                                |
| `REDIS_URL`                                                        | `redis://:<SENHA>@redis:6379`                                            | —                                   |
| `JWT_PRIVATE_KEY_B64` / `JWT_PUBLIC_KEY_B64`                       | geradas (seção 4)                                                        | Você                                |
| `JWT_ISSUER`                                                       | `https://api.<seu-domínio>`                                              | Domínio                             |
| `JWT_AUDIENCE`                                                     | `abraco-animal-app`                                                      | —                                   |
| `DADOS_CRYPTO_KEY_B64`, `CPF_HMAC_KEY_B64`, `CODIGOS_HMAC_KEY_B64` | geradas (seção 4)                                                        | Você                                |
| `DADOS_CRYPTO_KEY_VERSAO`                                          | `1`                                                                      | —                                   |
| `S3_ENDPOINT`                                                      | `https://<ID-da-conta>.r2.cloudflarestorage.com`                         | Cloudflare → R2                     |
| `S3_ENDPOINT_PUBLICO`                                              | o mesmo de `S3_ENDPOINT`                                                 | —                                   |
| `S3_REGION`                                                        | `auto`                                                                   | —                                   |
| `S3_BUCKET`                                                        | `abraco-imagens` (bucket **privado**)                                    | Cloudflare → R2 → Create bucket     |
| `S3_ACCESS_KEY_ID` / `S3_SECRET_ACCESS_KEY`                        | token de API do R2 com permissão só nesse bucket                         | Cloudflare → R2 → Manage API tokens |
| `S3_FORCE_PATH_STYLE`                                              | `true`                                                                   | —                                   |
| `ASAAS_API_URL`                                                    | `https://api.asaas.com/v3` (sandbox: `https://api-sandbox.asaas.com/v3`) | Asaas                               |
| `ASAAS_API_KEY`                                                    | chave de API da conta da ONG                                             | Asaas → Integrações → Chave de API  |
| `ASAAS_CLIENTE_ID`                                                 | id do cliente "ONG" criado no Asaas (`cus_…`)                            | Asaas → Clientes                    |
| `ASAAS_WEBHOOK_TOKEN`                                              | gerado (seção 4)                                                         | Você (e colar no Asaas, seção 6)    |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_SECURE`                          | `smtp-relay.brevo.com` / `587` / `false` (STARTTLS)                      | Brevo → SMTP & API                  |
| `SMTP_USER` / `SMTP_PASSWORD`                                      | login e chave SMTP do Brevo                                              | Brevo → SMTP & API                  |
| `EMAIL_REMETENTE`                                                  | `"Abraço Animal <nao-responda@<seu-domínio>>"`                           | Domínio verificado no Brevo         |
| `EXPO_ACCESS_TOKEN`                                                | vazio (só se ligar "Enhanced Security for Push")                         | expo.dev → Access tokens            |
| `SENTRY_DSN`                                                       | DSN do projeto **Node** no Sentry                                        | Sentry → Projects → Client Keys     |
| `SENTRY_ENVIRONMENT`                                               | `production`                                                             | —                                   |
| `SENTRY_RELEASE`                                                   | hash do commit da imagem (opcional)                                      | —                                   |
| `SENTRY_TRACES_SAMPLE_RATE`                                        | `0.1`                                                                    | —                                   |

## 6. Configurar dentro de cada serviço

| Serviço       | O que configurar                                                                                                       |
| ------------- | ---------------------------------------------------------------------------------------------------------------------- |
| Asaas         | Webhook: URL `https://api.<seu-domínio>/v1/webhooks/asaas`, token = `ASAAS_WEBHOOK_TOKEN`, eventos de cobrança Pix     |
| Brevo         | Verificar o domínio do remetente (registros SPF e DKIM no DNS) — sem isso os e-mails caem no spam                      |
| Cloudflare R2 | Bucket privado (sem acesso público): as fotos saem por URL assinada de 1 h                                             |
| Domínio/DNS   | Registro `A` de `api.<seu-domínio>` → IP público da VM                                                                 |
| Oracle Cloud  | Liberar só as portas 80 e 443 na VM (Security List e firewall); SSH só com chave                                       |
| Firebase      | Criar projeto Android (`org.abracoanimal.app`), gerar chave de conta de serviço e enviar com `npx eas-cli credentials` |
| GitHub        | Segredo `EXPO_TOKEN` (Settings → Secrets → Actions); instalar o app Renovate                                           |

## 7. Variáveis do app

**Onde ficam:** no painel do Expo (expo.dev → projeto → **Environment variables**), separadas
por ambiente (`preview`, `production`). O EAS injeta no build. Para testar no seu computador,
continuam em `apps/mobile/.env`. Nada disso é segredo (vai dentro do app).

| Variável                    | Produção                                  |
| --------------------------- | ----------------------------------------- |
| `EXPO_PUBLIC_API_URL`       | `https://api.<seu-domínio>` (**HTTPS**)   |
| `EXPO_PUBLIC_SENTRY_DSN`    | DSN do projeto **React Native** no Sentry |
| `EXPO_PUBLIC_AMBIENTE`      | `production`                              |
| `EXPO_PUBLIC_INSTAGRAM_URL` | `https://instagram.com/<perfil-da-ong>`   |

Uma vez: `cd apps/mobile && npx eas-cli init` (grava o `projectId` no `app.json`).

## 8. Passo a passo, na ordem

1. Criar as contas da seção 2 (Asaas e lojas dependem da ONG).
2. Criar a VM na Oracle, instalar Docker, apontar o domínio para ela.
3. Gerar as chaves (seção 4) e montar o `.env` da VM (seção 5).
4. Subir Caddy + API + Postgres + Redis com o compose de produção; rodar as migrações (seção 3).
5. Conferir `https://api.<seu-domínio>/health/ready` → `{"status":"ok",…}`.
6. Configurar webhook do Asaas, domínio no Brevo, bucket no R2 (seção 6).
7. Testar um Pix no **sandbox** do Asaas antes de trocar para a chave de produção.
8. Variáveis do app no Expo (seção 7); `eas build --profile production --platform android`.
9. Instalar o APK, cadastrar a primeira conta e promover a admin.
10. Preencher o conteúdo pela Central: Perfil da ONG (Fundação, Fundadores), FAQ, animais com fotos.
11. Agendar o backup do banco.

## 9. O que ainda falta no código / da ONG

| O quê                                                                         | De quem                |
| ----------------------------------------------------------------------------- | ---------------------- |
| `docker-compose` de produção + `Caddyfile` + script de backup                 | Código (próximo passo) |
| Pendências de segurança do checklist (`docs/etapa-12/checklist-seguranca.md`) | Código                 |
| Logo oficial, fotos reais, textos de Fundação/Fundadores/FAQ                  | ONG                    |
| Termos de Uso e Política de Privacidade revisados; canal de contato LGPD      | ONG / jurídico         |
| Conta Asaas com CNPJ e aprovação de documentos                                | ONG                    |
| Contas das lojas (Google Play / Apple)                                        | ONG                    |
