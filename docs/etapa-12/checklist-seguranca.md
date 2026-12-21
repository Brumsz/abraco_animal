# Etapa 12 — Revisão de segurança (OWASP ASVS L2, MASVS L2, LGPD)

Revisão feita sobre a branch `feat/etapa-11d-push-app` (todas as etapas até a 11).
Legenda: ✅ atendido · ⚠️ parcial · ❌ pendente · ➖ não se aplica.
Cada item aponta onde está a evidência (código ou teste).

## Resumo

| Área           | ✅  | ⚠️  | ❌  | Principais pendências                                                            |
| -------------- | --- | --- | --- | -------------------------------------------------------------------------------- |
| API — ASVS L2  | 42  | 6   | 2   | Senha vazada (HIBP), MFA para admin; HTTPS só existe com o deploy                |
| App — MASVS L2 | 12  | 2   | 2   | Certificate pinning, bloqueio de captura de tela nas telas com dados pessoais    |
| LGPD           | 8   | 2   | 4   | Retenção/expurgo, texto legal oficial, canal do encarregado, plano de incidentes |

Nenhuma pendência é uma falha explorável hoje no código; são controles que faltam para o
nível 2 completo ou que dependem do ambiente de produção (HTTPS, contas, textos jurídicos).

---

## 1. API — OWASP ASVS nível 2

### V1 Arquitetura e V14 Configuração

| Item                                                                | Status | Evidência                                                                           |
| ------------------------------------------------------------------- | ------ | ----------------------------------------------------------------------------------- |
| Camadas (domínio → casos de uso → portas → infra); composition root | ✅     | `apps/api/src/composicao.ts`, `main.ts`                                             |
| Segredos só por variável de ambiente; `.env` fora do Git            | ✅     | `.gitignore`, `config/ambiente.ts` (falha cedo, sem imprimir valores)               |
| Produção recusa Pix simulado                                        | ✅     | `config/ambiente.ts` (`ASAAS_API_KEY` obrigatória com `NODE_ENV=production`)        |
| Imagem mínima (distroless, sem shell), usuário sem privilégio       | ✅     | `apps/api/Dockerfile` (`nonroot`)                                                   |
| Container `read_only`, `cap_drop: ALL`, `no-new-privileges`         | ✅     | `docker-compose.yml`                                                                |
| Dependências: auditoria, Renovate, scan da imagem (Trivy), SAST     | ✅     | `.github/workflows/ci.yml`, `codeql.yml`, `renovate.json`                           |
| Sem documentação/Swagger exposta em produção                        | ✅     | `app.ts` (`gerarOpenapi` só no script)                                              |
| HTTPS de ponta a ponta                                              | ⚠️     | HSTS ligado (`app.ts`), mas o TLS depende do proxy da hospedagem (ainda sem deploy) |

### V2 Autenticação

| Item                                                                    | Status | Evidência                                                                                     |
| ----------------------------------------------------------------------- | ------ | --------------------------------------------------------------------------------------------- |
| Senhas com Argon2id (64 MiB, t=3, p=4)                                  | ✅     | `modules/auth/infrastructure/criptografia.ts`                                                 |
| Tamanho 8–128, aceita qualquer caractere (inclusive espaço e emoji)     | ✅     | `packages/shared/src/validacoes.ts`                                                           |
| Senha conferida contra listas de senhas vazadas (ASVS 2.1.7)            | ❌     | Não há. Sugestão: API gratuita do HIBP com k-anonimato (só 5 caracteres do hash saem)         |
| Sem regra de composição (ASVS 2.1.9)                                    | ⚠️     | Hoje exige letra **e** número. O ASVS recomenda só tamanho + lista de vazadas                 |
| Limite de tentativas no login (5/15 min, progressivo) e por usuário     | ✅     | `auth/infrastructure/redis-auth.ts` (`REGRAS`), `auth.int.test.ts`                            |
| Mesma resposta para e-mail inexistente e senha errada (tempo constante) | ✅     | `auth/application/casos-de-uso.test.ts` ("e-mail inexistente ainda executa uma verificação…") |
| Recuperação: código de 6 dígitos com HMAC, expira em 15 min, tentativas | ✅     | `auth/application/recuperar-senha.ts`; não revela se o e-mail existe                          |
| Troca de senha confere a atual e avisa por e-mail                       | ✅     | `conta/application/casos-de-uso.ts`, `conta.int.test.ts`                                      |
| MFA para contas de administrador                                        | ❌     | Não há. Recomendado para ADMIN (TOTP gratuito, ex.: app autenticador)                         |
| Confirmação do e-mail no cadastro                                       | ⚠️     | Não confirma. Sem ela, alguém pode cadastrar o e-mail de outra pessoa (que recebe os avisos)  |

### V3 Sessões

| Item                                                                    | Status | Evidência                                                        |
| ----------------------------------------------------------------------- | ------ | ---------------------------------------------------------------- |
| Access token EdDSA de 15 min; `alg` fixo (`none`/HS* recusados)         | ✅     | `auth/infrastructure/tokens-jwt.ts`                              |
| Refresh rotativo, vinculado ao aparelho; reuso revoga a família inteira | ✅     | `auth/application/renovar-sessao.ts`, `auth.int.test.ts`         |
| Logout revoga sessão no banco e jti/sid no Redis                        | ✅     | `auth/application/logout.ts`                                     |
| Troca de senha, desativação e exclusão encerram as outras sessões       | ✅     | `conta`, `admin` (encerrarTodas), `conta.int.test.ts`            |
| Limite absoluto de sessão (reautenticar depois de N dias mesmo em uso)  | ⚠️     | O refresh de 30 dias é renovado a cada uso; não há teto absoluto |
| WebSocket do chat autentica e confere a origem                          | ✅     | `chat/http/websocket.ts`                                         |

### V4 Controle de acesso

| Item                                                       | Status | Evidência                                                                     |
| ---------------------------------------------------------- | ------ | ----------------------------------------------------------------------------- |
| Papel conferido no caso de uso, não só na rota             | ✅     | `shared/dominio/permissoes.ts` (`exigirAdmin`) usado em todos os casos de uso |
| IDOR: recurso de outro usuário → 403/404                   | ✅     | `adocoes.int.test.ts`, `doacoes-animais.int.test.ts`, `chat.int.test.ts`      |
| Rotas `/me/*` sem id na URL (dono vem do token)            | ✅     | `conta/http/rotas.ts`, `push/http/rotas.ts`                                   |
| Admin não aprova a própria adoção; não altera contas ADMIN | ✅     | `AUTOAPROVACAO_PROIBIDA`, `ALVO_E_ADMIN`                                      |
| Proteção de rota no app é só navegação                     | ✅     | `apps/mobile/src/app/(app)/admin/_layout.tsx` + validação na API              |

### V5 Validação e saída

| Item                                                             | Status | Evidência                                       |
| ---------------------------------------------------------------- | ------ | ----------------------------------------------- |
| Toda entrada validada com Zod (`strictObject`, tamanhos máximos) | ✅     | `*/http/rotas.ts`, `*/http/esquemas.ts`         |
| SQL só parametrizado (Prisma e `$queryRaw` com template)         | ✅     | Nenhum `$queryRawUnsafe` fora de testes         |
| Markdown das notícias sanitizado no servidor                     | ✅     | `noticias/domain/conteudo.ts` (`sanitize-html`) |
| Corpo JSON limitado a 1 MiB; respostas 500 genéricas             | ✅     | `app.ts`, `shared/http/tratador-erros.ts`       |

### V6 Criptografia

| Item                                                            | Status | Evidência                                                              |
| --------------------------------------------------------------- | ------ | ---------------------------------------------------------------------- |
| CPF e nascimento com AES-256-GCM, IV aleatório, versão da chave | ✅     | `auth/infrastructure/criptografia.ts`                                  |
| Unicidade do CPF por HMAC (blind index) com chave própria       | ✅     | `cpfHash`, `CPF_HMAC_KEY_B64` diferente da chave de dados (verificado) |
| Comparações de tokens em tempo constante                        | ✅     | `timingSafeEqual` (webhook, códigos)                                   |
| Rotação de chave de dados                                       | ⚠️     | A versão é gravada, mas não existe script de recifrar com a chave nova |

### V7 Logs e erros · V8 Proteção de dados

| Item                                                                  | Status | Evidência                                     |
| --------------------------------------------------------------------- | ------ | --------------------------------------------- |
| Logs sem CPF, senha, token, e-mail (redação no pino)                  | ✅     | `CAMPOS_REDIGIDOS` em `app.ts`                |
| Sentry sem dados pessoais (coleta desligada + limpeza antes do envio) | ✅     | `observabilidade/sentry.ts` e testes          |
| Auditoria de ações da equipe (quem, o quê, quando)                    | ✅     | `AuditLog`, tela de auditoria                 |
| URLs de fotos assinadas e com validade de 1 h                         | ✅     | `armazenamento-s3.ts`                         |
| Exportação de dados (com CPF) sem cache                               | ✅     | `Cache-Control: no-store` em `/me/exportacao` |

### V9 Comunicação · V10 Código malicioso · V11 Regras de negócio · V12 Arquivos · V13 API

| Item                                                                                                       | Status | Evidência                                                                          |
| ---------------------------------------------------------------------------------------------------------- | ------ | ---------------------------------------------------------------------------------- |
| TLS nas conexões externas (Asaas, Expo, Sentry, S3, SMTP)                                                  | ✅     | URLs `https`; `SMTP_SECURE` configurável                                           |
| TLS para Postgres/Redis gerenciados                                                                        | ⚠️     | Funciona com `sslmode=require` e `rediss://`, mas não é obrigado pela configuração |
| Webhook do Pix: token em tempo constante + reconsulta da cobrança no Asaas                                 | ✅     | `doacoes-financeiras/http/rotas.ts`; o status do cliente nunca é aceito            |
| Idempotência do Pix (`Idempotency-Key`)                                                                    | ✅     | `doacoes-financeiras`                                                              |
| Upload: tipo pelos bytes (não pela extensão), 5 MB, 10 por envio, reprocessado com Sharp (remove EXIF/GPS) | ✅     | `shared/aplicacao/imagens.ts`, `processador-imagens-sharp.ts`                      |
| Limite global por IP (100/min) e limites por ação                                                          | ✅     | `app.ts`, `REGRAS`                                                                 |
| `X-Forwarded-For` só atrás de proxy declarado                                                              | ✅     | `TRUST_PROXY_HOPS`                                                                 |
| Push: só aparelhos com sessão ativa; token validado                                                        | ✅     | `push/application/casos-de-uso.ts`, `push.int.test.ts`                             |

---

## 2. App — OWASP MASVS nível 2

| Controle                      | Item                                                                               | Status | Evidência                                                                     |
| ----------------------------- | ---------------------------------------------------------------------------------- | ------ | ----------------------------------------------------------------------------- |
| MASVS-STORAGE-1               | Refresh token no Keystore/Keychain (`WHEN_UNLOCKED_THIS_DEVICE_ONLY`)              | ✅     | `core/armazenamento-seguro.ts`; access token só em memória                    |
| MASVS-STORAGE-2               | Backup do Android desligado; sem dados pessoais em logs                            | ✅     | `app.json` (`allowBackup: false`); nenhum `console.*` no código do app        |
| MASVS-CRYPTO                  | Sem criptografia caseira; aleatoriedade do sistema                                 | ✅     | `expo-crypto` (`randomUUID`)                                                  |
| MASVS-AUTH-1                  | Sessão controlada pelo servidor; logout limpa o aparelho                           | ✅     | `core/sessao.ts`                                                              |
| MASVS-AUTH-3                  | Ações sensíveis pedem a senha de novo (excluir conta, trocar senha)                | ✅     | `TelaExcluirConta`, `TelaAlterarSenha`                                        |
| MASVS-NETWORK-1               | Só HTTPS em produção                                                               | ⚠️     | Android/iOS bloqueiam HTTP em build de produção; falta a API ter HTTPS        |
| MASVS-NETWORK-2               | Certificate pinning (pedido na spec)                                               | ❌     | Exige development build + plugin nativo e plano de troca dos pinos            |
| MASVS-PLATFORM-1              | Payload de push validado; só rotas de uma tabela fixa                              | ✅     | `features/notificacoes/domain/push.ts` e testes                               |
| MASVS-PLATFORM-1              | Deep links (`abracoanimal://`) só abrem telas que exigem sessão                    | ✅     | Layout `(app)` redireciona para o login                                       |
| MASVS-PLATFORM-3              | Bloquear captura de tela/miniatura nas telas com CPF e na exportação               | ❌     | Sugestão: `expo-screen-capture` nas telas de cadastro e de exportação         |
| MASVS-CODE-2                  | Atualização do app (EAS Update com canais)                                         | ✅     | `eas.json`, `eas.yml`                                                         |
| MASVS-CODE-3                  | Dependências auditadas (CI) e Renovate                                             | ✅     | `ci.yml`, `renovate.json`                                                     |
| MASVS-CODE-4                  | Entradas validadas (Zod) antes de enviar                                           | ✅     | `features/*/domain/*.ts`                                                      |
| MASVS-PRIVACY                 | Sem analytics; Sentry sem tela, views, usuário nem console                         | ✅     | `core/sentry.ts`, `core/sentry-limpeza.ts`                                    |
| MASVS-PRIVACY                 | Permissões mínimas (galeria só ao enviar foto; sem câmera, microfone, localização) | ✅     | `app.json` (`cameraPermission: false`)                                        |
| Produção sem source maps/logs | Sem upload de source maps; bundle Hermes                                           | ⚠️     | Bloqueado por padrão (script do `@sentry/cli`), falta conferir no build final |
| MASVS-RESILIENCE              | Detecção de root/jailbreak, ofuscação                                              | ➖     | Não é exigido no L2 (perfil "R")                                              |

---

## 3. LGPD

| Item                                                                           | Status | Evidência / o que falta                                                                                                |
| ------------------------------------------------------------------------------ | ------ | ---------------------------------------------------------------------------------------------------------------------- |
| Consentimento registrado com data (termos e tratamento de dados) — art. 7º, 8º | ✅     | `aceitouTermosEm`, `consentimentoDadosEm`                                                                              |
| Acesso e portabilidade (exportar meus dados) — art. 18, II e V                 | ✅     | `GET /v1/me/exportacao`, Configurações → Exportar                                                                      |
| Correção — art. 18, III                                                        | ✅     | Editar perfil (`PATCH /v1/me`)                                                                                         |
| Eliminação com anonimização; histórico da ONG sem vínculo — art. 18, VI        | ✅     | `DELETE /v1/me`, `conta.int.test.ts`                                                                                   |
| Minimização: CPF nunca sai em respostas (só na exportação do próprio titular)  | ✅     | Teste do OpenAPI que proíbe CPF/nascimento nas respostas                                                               |
| Segurança: criptografia, controle de acesso, auditoria — art. 46               | ✅     | Seções 1 e 2                                                                                                           |
| Dados de terceiros fora de logs e serviços externos                            | ✅     | Redação nos logs e no Sentry; push sem dado pessoal                                                                    |
| Revogação do consentimento                                                     | ✅     | Excluir a conta (o app não funciona sem o tratamento básico)                                                           |
| Exportação registrada na auditoria                                             | ⚠️     | Hoje não fica registrada (útil para responder a incidentes)                                                            |
| Política de retenção e expurgo — art. 15, 16                                   | ❌     | Não há rotina que apague sessões/tokens/códigos expirados nem notificações antigas                                     |
| Texto oficial dos Termos e da Política de Privacidade                          | ❌     | O app mostra um resumo; falta o texto revisado (jurídico/ONG)                                                          |
| Canal do encarregado (DPO) — art. 41                                           | ❌     | ONG de pequeno porte pode dispensar o encarregado (Res. CD/ANPD nº 2/2022), mas deve ter um canal de contato publicado |
| Registro das operações de tratamento — art. 37                                 | ⚠️     | O documento `docs/etapa-1` descreve os dados; falta o registro formal da ONG                                           |
| Plano de resposta a incidentes (comunicar ANPD e titulares) — art. 48          | ❌     | Falta o procedimento escrito (quem avisa, em quanto tempo)                                                             |

---

## 4. Ordem sugerida para fechar as pendências

| #   | Pendência                                                        | Esforço | Quem              |
| --- | ---------------------------------------------------------------- | ------- | ----------------- |
| 1   | HTTPS em produção (vem com o deploy)                             | Baixo   | Configuração      |
| 2   | Rotina de expurgo (sessões, tokens, códigos, notificações)       | Baixo   | Código            |
| 3   | Senha vazada (HIBP) e fim da regra letra+número                  | Baixo   | Código            |
| 4   | Bloqueio de captura de tela no cadastro e na exportação          | Baixo   | Código            |
| 5   | Confirmação de e-mail no cadastro                                | Médio   | Código            |
| 6   | Exportação na auditoria; teto absoluto de sessão (90 dias)       | Baixo   | Código            |
| 7   | MFA (TOTP) para administradores                                  | Médio   | Código            |
| 8   | Certificate pinning (após o domínio definitivo)                  | Médio   | Código + operação |
| 9   | Termos, Política de Privacidade, canal LGPD, plano de incidentes | —       | ONG / jurídico    |
| 10  | Script de rotação da chave de dados                              | Médio   | Código            |
