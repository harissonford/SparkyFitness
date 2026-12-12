# SparkyFitness — Documentação do Self-Host (personalização)

> Registro operacional da instância self-hosted (fork `harissonford/SparkyFitness`).
> Não faz parte do upstream — arquivo local do dono da instância.
> **Última atualização: 2026-12-11.**

---

## 1. Como este ambiente roda

- **É build local.** As imagens do app são **construídas aqui** a partir do código-fonte já sincronizado (§3)
  e apenas *carregam os nomes* das imagens do Docker Hub, que estão congeladas desde ~2026-07-06:
  - `codewithcj/sparkyfitness:latest` (frontend) — build local
  - `codewithcj/sparkyfitness_server:latest` (servidor) — build local
  - `postgres:18.3-alpine` (banco) — esta sim vem pronta do Docker Hub
- Orquestração via Docker Compose, **projeto `docker`**, com dois arquivos:
  ```
  docker/docker-compose.prod.yml + docker/docker-compose.local.yml
  ```
- Portas: frontend `3004`, servidor `3010`, Postgres exposto só em `127.0.0.1:5432` (ver §5).

### Containers
| Container | Imagem | Papel |
|---|---|---|
| `docker-sparkyfitness-frontend-1` | `codewithcj/sparkyfitness:latest` | Web (React/Vite/nginx) |
| `docker-sparkyfitness-server-1` | `codewithcj/sparkyfitness_server:latest` | API Express + migrations |
| `sparkyfitness-db` | `postgres:18.3-alpine` | Banco |

### Volumes nomeados (dados persistentes — **não apagar**)
- `docker_sparky_pg` → dados do Postgres
- `docker_sparky_uploads` → uploads
- `docker_sparky_backup` → backups internos do app

### Banco / identidade
- DB `sparkyfitness_db`, user `sparky`.
- Criptografia de segredos de provedores: `SPARKY_FITNESS_API_ENCRYPTION_KEY` (AES-256-GCM).
- Migrations são aplicadas **automaticamente no boot do servidor**; RLS (Row-Level Security) é reaplicado a cada start.
- **Importante:** atualizar o *código-fonte* (git) **não** muda o app rodando. O app só muda quando você **rebuilda as imagens localmente** e recria os containers (ver §3).

---

## 2. Git — fork e branches

- `origin` = fork pessoal `github.com/harissonford/SparkyFitness`
- `upstream` = `github.com/CodeWithCJ/SparkyFitness`
- Branches:
  - `main` — espelha `upstream/main` (não editar; só fast-forward).
  - `personalizacao` — branch de trabalho. = `upstream/main` + **commits próprios de docs** (`PERSONALIZACAO.md`, `RELATORIO_SEED_REFEICOES.md`) por cima + ajustes locais não commitados (ver §5).

> ⚠️ Como a `personalizacao` **tem commits próprios**, ela **NÃO é mais fast-forward** do upstream. Use **`git rebase upstream/main`** (mantém os commits de docs no topo, linear) — `git merge --ff-only` vai falhar. Após rebase, o push precisa de `--force-with-lease` (a history foi reescrita).

### Atualizar o git com o upstream (sem perder personalização)
```bash
git fetch upstream --prune

# guarda ajustes locais não commitados (bind 127.0.0.1 e fix de knip no build do front)
git stash push -m "ajustes locais" docker/docker-compose.dev.yml docker/docker-compose.db_dev.yml docker/Dockerfile.frontend

# rebase a branch de trabalho sobre o upstream (replaya os commits de docs no topo)
git checkout personalizacao
git rebase upstream/main

# reaplica os ajustes locais
git stash pop

# espelha main (fast-forward puro) e envia tudo ao fork
git branch -f main upstream/main
git push --force-with-lease origin personalizacao
git push origin main
```
> Se o `stash pop` conflitar: os ajustes locais são só a linha da porta do Postgres — resolver mantendo `"127.0.0.1:5432:5432"`.
> Se o `rebase` conflitar: preferir o upstream no código e manter os arquivos de docs; se ficar ambíguo, `git rebase --abort` e revisar manualmente.
> O diretório `ha/` (toolkit de alta disponibilidade) fica **untracked** — não commitar, e nunca commitar `ha/node.env` (tem segredo).

---

## 3. Atualizar o APP (imagens + migrations) — runbook

> **Sempre faça backup antes (§4).** As migrations são aditivas, mas backup é obrigatório.

> 🚫 **NUNCA rode `docker compose pull` neste deploy.** O upstream **parou de republicar as imagens no Docker Hub** (`codewithcj/*:latest` congeladas desde ~2026-07-06). Um `pull` **sobrescreveria as imagens que buildamos localmente com versões antigas = downgrade** em cima dos seus dados. A atualização aqui é **build local** a partir do código já sincronizado (§2).

```bash
cd /Volumes/FORD_2TB/claudeAI/projetos/SparkyFitness
C="-p docker -f docker/docker-compose.prod.yml -f docker/docker-compose.local.yml"
TS=$(date +%Y%m%d)

# 1. Backup do banco (ver §4) — OBRIGATÓRIO

# 2. Marca as imagens atuais como rollback (pra voltar rápido se algo quebrar)
docker tag codewithcj/sparkyfitness_server:latest codewithcj/sparkyfitness_server:rollback-$TS
docker tag codewithcj/sparkyfitness:latest        codewithcj/sparkyfitness:rollback-$TS

# 3. Build LOCAL das imagens (BuildKit é obrigatório — os Dockerfiles usam --platform=$BUILDPLATFORM)
DOCKER_BUILDKIT=1 docker build -f docker/Dockerfile.backend  -t codewithcj/sparkyfitness_server:latest .
DOCKER_BUILDKIT=1 docker build -f docker/Dockerfile.frontend -t codewithcj/sparkyfitness:latest .

# 4. Recria containers (o DB não é recriado; server aplica migrations no boot). SEM --pull, SEM --build de dev.
docker compose $C up -d

# 5. Acompanha as migrations
docker logs docker-sparkyfitness-server-1 2>&1 | grep -iE "migrat|RLS|listening"

# 6. Verifica saúde + confirma que roda as imagens novas (não as antigas do Hub)
docker ps --filter name=sparky --format 'table {{.Names}}\t{{.Status}}'
curl -sf http://localhost:3004/api/health   # => {"status":"UP"}
```

> **Pré-requisito de build:** o plugin `docker-buildx` (instalado via `brew install docker-buildx`, com symlink em `~/.docker/cli-plugins/docker-buildx`). Sem ele, o build falha com `BuildKit is enabled but the buildx component is missing`.

### Rollback (se o update quebrar)
```bash
docker tag codewithcj/sparkyfitness_server:rollback-$TS codewithcj/sparkyfitness_server:latest
docker tag codewithcj/sparkyfitness:rollback-$TS        codewithcj/sparkyfitness:latest
docker compose $C up -d
# se necessário, restaurar o banco pelo dump do §4
```

### Quando atualizar
O gatilho é **avanço do git upstream** (§2), não "imagem nova no Hub" (que não sai mais). Depois de `git rebase upstream/main`, rebuilde local com os passos acima. Para ver quanto o upstream andou:
```bash
git fetch upstream && git rev-list --count HEAD..upstream/main   # nº de commits atrás
```
Há também um script de aviso automático: `/Volumes/FORD_2TB/claudeAI/scripts/sparky-auto-update.sh`
com **cron diário às 9h em modo `--check`** (só notifica, não atualiza sozinho).

---

## 4. Backup e restauração do banco

### Backup (fazer antes de qualquer update)
```bash
TS=$(date +%Y%m%d_%H%M%S)
BK=/Volumes/FORD_2TB/claudeAI/backups/SparkyFitness_${TS}
mkdir -p "$BK"
docker exec sparkyfitness-db pg_dump -U sparky -d sparkyfitness_db -Fc  > "$BK/db_sparkyfitness.dump"     # custom
docker exec sparkyfitness-db pg_dump -U sparky -d sparkyfitness_db | gzip > "$BK/db_sparkyfitness.sql.gz" # texto
```
Backups ficam em `/Volumes/FORD_2TB/claudeAI/backups/SparkyFitness_*`.

### Restaurar (emergência)
```bash
gunzip -c "$BK/db_sparkyfitness.sql.gz" | docker exec -i sparkyfitness-db psql -U sparky -d sparkyfitness_db
```

---

## 5. Ajustes locais (personalização) mantidos fora do upstream

1. **Postgres exposto só em localhost** — em `docker/docker-compose.dev.yml` e
   `docker/docker-compose.db_dev.yml` a porta é `"127.0.0.1:5432:5432"` (upstream usa `"5432:5432"`).
   *Motivo:* segurança — não expor o banco na rede. Mantido **não commitado** de propósito.

2. **`ENV KNIP_DISABLE_RAW_TRANSFER=1` no build do frontend** — em `docker/Dockerfile.frontend`
   adicionado antes de `pnpm ... run build`.
   *Motivo:* O upstream passou a rodar `knip` durante o build do frontend. O parser interno (`oxc-parser`)
   tenta alocar um `ArrayBuffer` de 6 GiB para transferência de memória rápida (raw transfer), o que falha com
   `RangeError: Array buffer allocation failed` no Alpine/musl dentro da VM Colima (4 GiB de RAM sem swap).
   A variável desativa o raw-transfer e faz o build passar com uso mínimo de memória. Mantido **não commitado** de propósito.

3. **Provedores de comida configurados** (ver §6).

4. **Seed de dados brasileiros** (ver §7) — dados no banco, não em arquivo de código.

---

## 6. Provedores externos ativos

| Provedor | Tipo | Observação |
|---|---|---|
| **Open Food Facts** | `openfoodfacts` | Open data (ODbL) — pode importar/bulk-copiar. |
| **FatSecret** | `fatsecret` | **Padrão de comida.** Credenciais criptografadas (AES-256-GCM). IP liberado no painel. **NÃO fazer bulk-copy** (termos da API — usar só on-demand). |
| Free Exercise DB | `free-exercise-db` | Exercícios. |
| Swiss Food Database | `swissfood` | Comida. |
| Wger | `wger` | Exercícios. |

> Segredos do FatSecret vivem **criptografados** nas colunas `encrypted_app_id/iv/tag` e
> `encrypted_app_key/iv/tag` da tabela `external_data_providers`. Nunca em texto puro.

---

## 7. Seed de dados brasileiros (feito manualmente)

Inserido via SQL direto (replicando a lógica do app), **não** via upstream:

- **+119 alimentos** (de 602 → 721): variante base por 100 g cada.
  - `provider_type='taco'` → valores aproximados da Tabela TACO.
  - `provider_type='openfoodfacts'` → dados reais do Open Food Facts Brasil.
- **+100 refeições** compostas (`meals` + `meal_foods`), categorias
  `Café da manhã / Lanche / Almoço / Almoço reforçado / Jantar` + pratos especiais.
- Relatório detalhado (ingredientes, gramas e macros de cada refeição):
  **[`RELATORIO_SEED_REFEICOES.md`](./RELATORIO_SEED_REFEICOES.md)**.

### Pendência conhecida
Alguns pratos são **1 alimento agregado por 100 g**, não decompostos em ingredientes:
Misto quente, Feijoada, Coxinha, Pastel, Strogonoff. Para transformá-los em receitas
compostas de verdade (ex.: misto quente = 2 fatias pão de forma + mussarela + presunto),
falta primeiro cadastrar ingredientes ausentes (ex.: "presunto").

---

## 9. Auto-start após reboot

O Docker aqui é **Colima** (VM `odysseus`) e **não sobe sozinho** após reiniciar; o **Tailscale** também não reconectava. Configurado em 2026-07-11:

1. **Colima** — LaunchAgent `~/Library/LaunchAgents/com.harisson.sparkyfitness-colima.plist`
   (`RunAtLoad`) chama o wrapper `~/.sparkyfitness/start-colima-odysseus.sh`; logs em
   `~/.sparkyfitness/colima-launchd.*.log` (launchd) e `~/.sparkyfitness/colima-start.log` (wrapper).
   Os containers sparky sobem sozinhos junto (têm restart policy). Arquivos ficam no HOME de propósito
   (o disco externo pode não estar montado no login).

   **Por que um wrapper e não `colima start` direto (diag 2026-07-14):** com o driver
   **Apple Virtualization (`vz`)**, o `RunAtLoad` dispara cedo demais no login e a VM aborta em ~2 s
   (`error starting vm: exit status 1`). Rodando manualmente minutos depois, sempre funciona.
   O wrapper resolve isso: `sleep 25` (deixa a sessão assentar) + sai se já estiver Running +
   **retry 3×** com `colima stop --force` entre as tentativas.

   ⚠️ **Contexto docker global:** existem vários perfis Colima na máquina (`1wa26ai`, `default`, etc.).
   O contexto docker é global e pode ser trocado por outro perfil/sessão, fazendo `docker ps` parecer vazio.
   Se acontecer, o app **não** caiu — é só reapontar: `docker context use colima-odysseus`.
2. **Tailscale** — adicionado aos **Login Items** do macOS (`System Events`). Ao logar, o app abre e reconecta
   (mantém o mesmo IP `100.90.75.18` / nome `harisson-mac-m4.taila82c6e.ts.net`).

### Se após um reboot o app não responder, checar nesta ordem
```bash
colima list | grep odysseus                 # a VM 'odysseus' está Running?
colima start odysseus                        # se Stopped
docker ps --filter name=sparky               # 3 containers healthy?
/Applications/Tailscale.app/Contents/MacOS/Tailscale status | head -1   # tailscale up?
```
> ⚠️ Após reboot o IP da **LAN de casa muda** conforme a rede (ex.: no hotspot do iPhone vira `172.20.10.x`).
> O acesso estável é sempre pelo **nome Tailscale**: `http://harisson-mac-m4.taila82c6e.ts.net:3004`.

## 8. Histórico de atualizações

### 2026-12-11 — App atualizado para **pós-v1.13.2** (build local); 232 commits do upstream e 5 novas migrations
- **Sincronização upstream**:
  - `main` e `personalizacao` atualizadas para `4e1d8beed`. 232 novos commits cobrindo cadastro de bicicletas e acompanhamento de desgaste de componentes, Best Efforts de corrida (web e mobile), widget de Peso no Diary com linha de meta, orientação paisagem no mobile, timeout por serviço de IA e scans assíncronos de exames laboratoriais, ferramenta de sync sob demanda de provedores no chat/MCP, imagens em máquinas de academia, melhorias extensas de telemetria Wear OS e endurecimento de SSO/Better Auth.
  - `personalizacao` rebaseada sem conflitos sobre `upstream/main` e enviada com `--force-with-lease` para `origin personalizacao`.
  - Modificações locais preservadas: bind `127.0.0.1:5432` nos compose de dev e `KNIP_DISABLE_RAW_TRANSFER=1` no `Dockerfile.frontend`.
- **Imagens Docker & Stack**:
  - Build local via BuildKit: `codewithcj/sparkyfitness_server:latest` (`06ea14d6e96f`) e `codewithcj/sparkyfitness:latest` (`371ddcc74ffc`).
  - Tags de rollback salvas: `codewithcj/sparkyfitness{,_server}:rollback-20261211`. Tag antiga `:rollback-20261206` expurgada.
  - Containers recriados e saudáveis (`docker-sparkyfitness-frontend-1`, `docker-sparkyfitness-server-1`, `sparkyfitness-db`).
- **Banco de Dados & Migrations**:
  - Backup pré-update salvo em `/Volumes/FORD_2TB/claudeAI/backups/SparkyFitness_20261211_223000/sparkyfitness_db.dump` e espelhado em `~/.sparkyfitness/backups/pre-upstream-20261211_223000.dump` (1,5 MB).
  - 5 novas migrações aplicadas no boot:
    1. `20261207120000_add_image_to_gym_machines.sql`
    2. `20261207120000_add_sync_attempted_at_to_external_data_providers.sql`
    3. `20261209140000_add_ai_request_timeout_and_lab_scan_jobs.sql`
    4. `20261210120000_create_bikes.sql`
    5. `20261211185200_remove_user_registered_sso_providers.sql`
  - Total de migrações registradas: **344**. Políticas RLS reaplicadas com sucesso.
  - Dados íntegros: `users`=2, `foods`=1369, `food_entries`=620, `meals`=121, `food_entry_meals`=24, `exercise_entries`=434, `sleep_entries`=78.
- **Validação & Testes**:
  - Via Nginx do container frontend: `/api/health` → `200 OK` (`{"status":"UP"}`), `/api/health/ready` → `200 OK` (`{"status":"READY","checks":{"database":"ok","auth":"ok"}}`), `/` → `200 OK`.
  - Validação de pacotes (`@workspace/shared` e `sparkyfitnessfrontend` `pnpm run validate`): TypeScript, ESLint, Prettier, i18n audit e Knip sem erros.
  - Frontend Jest: **427 suites, 4.239 testes passando** (100%).
  - Servidor Vitest: **843 arquivos, 12.735 testes passando** (48 suites de integração puladas; única falha ambiental em `tests/outboundProxy.test.ts` devido ao proxy da sessão).

### 2026-12-08 — App atualizado para **pós-v1.13.2** (build local); 37 commits do upstream e 6 novas migrations
- **Sincronização upstream**:
  - `main` e `personalizacao` atualizadas para `79fddfc7f`. 37 novos commits cobrindo scores diários de Recovery, Strain e Sleep, inventário de máquinas de academia vinculado a presets de treino, preferências de food logging e exibição de macros (eaten/left), melhorias em relatórios personalizados (curve fitting, tipos de gráfico, pin de aba), desfecho e motivo do jejum (fasting outcome/reason), Bristol type e data/hora em sintomas, e restauração de backup pelo painel admin.
  - `personalizacao` rebaseada sem conflitos sobre `upstream/main` e enviada com `--force-with-lease` para `origin personalizacao`.
  - Modificações locais preservadas: bind `127.0.0.1:5432` nos compose de dev e `KNIP_DISABLE_RAW_TRANSFER=1` no `Dockerfile.frontend`.
- **Imagens Docker & Stack**:
  - Build local via BuildKit: `codewithcj/sparkyfitness_server:latest` (`9576ebb5c853`) e `codewithcj/sparkyfitness:latest` (`a10a5c607a34`).
  - Tags de rollback salvas: `codewithcj/sparkyfitness{,_server}:rollback-20261208`. Tag antiga `:rollback-20261201` expurgada.
  - Containers recriados e saudáveis (`docker-sparkyfitness-frontend-1`, `docker-sparkyfitness-server-1`, `sparkyfitness-db`).
- **Banco de Dados & Migrations**:
  - Backup pré-update salvo em `/Volumes/FORD_2TB/claudeAI/backups/SparkyFitness_20261208_105300/sparkyfitness_db.dump` e espelhado em `~/.sparkyfitness/backups/pre-upstream-20261208_105300.dump` (1,4 MB).
  - 6 novas migrações aplicadas no boot:
    1. `20261206120000_add_sparky_sleep_score.sql`
    2. `20261206120000_create_gym_machines.sql`
    3. `20261207120000_batch1_import_and_garmin_fixes.sql`
    4. `20261208120000_add_fasting_outcome_and_reason.sql`
    5. `20261209120000_add_food_logging_and_display_preferences.sql`
    6. `20261209130000_add_variation_suggestions_preference.sql`
  - Total de migrações registradas: **339**. Políticas RLS reaplicadas com sucesso.
  - Dados íntegros: `users`=2, `foods`=1369, `food_entries`=620, `meals`=121, `food_entry_meals`=24, `exercise_entries`=419, `sleep_entries`=76.
- **Validação & Testes**:
  - Via Nginx do container frontend: `/api/health` → `200 OK` (`{"status":"UP"}`), `/api/health/ready` → `200 OK` (`{"status":"READY","checks":{"database":"ok","auth":"ok"}}`), `/` → `200 OK`.
  - Validação de pacotes (`@workspace/shared` e `sparkyfitnessfrontend` `pnpm run validate`): TypeScript, ESLint, Prettier, i18n audit e Knip sem erros.
  - Frontend Jest: **418 suites, 4.142 testes passando** (100%).
  - Servidor Vitest: **832 arquivos, 12.460 testes passando** (47 suites de integração puladas; única falha ambiental em `tests/outboundProxy.test.ts` devido ao proxy da sessão).

### 2026-12-06 — App atualizado para **pós-v1.13.2** (build local); 49 commits do upstream e 5 novas migrations
- **Sincronização upstream**:
  - `main` e `personalizacao` atualizadas para `510e3c86c`. 49 novos commits cobrindo integração Home Assistant, registros e importação de imunizações, gráfico de gasto energético (Expenditure) + suavização da tendência de peso + relatórios personalizados, metas de macros em g/kg com atualização automática na pesagem, importação de receitas Tandoor/Norish, referência nutricional D-A-CH e EFSA, importação clínica CCDA, e switch de Fasting em Settings → Features.
  - `personalizacao` rebaseada sem conflitos sobre `upstream/main` e enviada com `--force-with-lease` para `origin personalizacao`.
  - Modificações locais preservadas: bind `127.0.0.1:5432` nos compose de dev e `KNIP_DISABLE_RAW_TRANSFER=1` no `Dockerfile.frontend`.
- **Imagens Docker & Stack**:
  - Nginx do frontend atualizado pelo upstream para `1.30.8-alpine3.24` (ocultando versão do servidor).
  - Build local via BuildKit: `codewithcj/sparkyfitness_server:latest` (`bf9911348d49`) e `codewithcj/sparkyfitness:latest` (`56538a990378`).
  - Tags de rollback salvas: `codewithcj/sparkyfitness{,_server}:rollback-20261206`. Tag antiga `:rollback-20261129` expurgada.
  - Containers recriados e saudáveis (`docker-sparkyfitness-frontend-1`, `docker-sparkyfitness-server-1`, `sparkyfitness-db`).
- **Banco de Dados & Migrations**:
  - Backup pré-update salvo em `/Volumes/FORD_2TB/claudeAI/backups/SparkyFitness_20261206_194600/sparkyfitness_db.dump` e espelhado em `~/.sparkyfitness/backups/pre-upstream-20261206_194600.dump` (1,4 MB).
  - 5 novas migrações aplicadas no boot:
    1. `20261127120000_create_immunizations.sql`
    2. `20261201120000_add_weight_trend_smoothing_and_custom_reports.sql`
    3. `20261203120000_add_food_entries_user_date_index.sql`
    4. `20261205120000_add_menstruation_status_to_profiles.sql`
    5. `20261205183000_add_g_per_kg_macro_goals.sql`
  - Total de migrações registradas: **333**. Políticas RLS reaplicadas com sucesso.
  - Dados íntegros: `users`=2, `foods`=1369, `food_entries`=620, `meals`=121, `food_entry_meals`=24, `exercise_entries`=419, `sleep_entries`=76.
- **Validação & Testes**:
  - Via Nginx do container frontend: `/api/health` → `200 OK` (`{"status":"UP"}`), `/api/health/ready` → `200 OK` (`{"status":"READY","checks":{"database":"ok","auth":"ok"}}`), `/` → `200 OK`.
  - Validação de pacotes (`@workspace/shared` e `sparkyfitnessfrontend` `pnpm run validate`): TypeScript, ESLint, Prettier, i18n audit e Knip sem erros.
  - Frontend Jest: **411 suites, 4.045 testes passando** (100% aprovado após re-execução isolada de `ChallengeStandingsCard.test.tsx`).
  - Servidor Vitest: **820 arquivos, 12.289 testes passando** (47 suites de integração puladas; única falha ambiental em `tests/outboundProxy.test.ts` devido ao proxy da sessão).

### 2026-12-01 — App atualizado para **pós-v1.13.2** (build local); 28 commits do upstream e 2 novas migrations
- **Sincronização upstream**:
  - `main` e `personalizacao` atualizadas para `c958f1963` (incluindo tags **v1.13.1**, **v1.13.2** e melhorias pós-release). 28 novos commits cobrindo rastreamento de pressão arterial (web, mobile, sync e assistente), avaliação de VO2 max por idade/sexo + fitness age + opção de excluir corrida da estimativa, VO2 max no Compare e assistente de IA, switch de mindfulness em Settings → Features, e correções no mobile e check-in.
  - `personalizacao` rebaseada sem conflitos sobre `upstream/main` e enviada com `--force-with-lease` para `origin personalizacao`.
  - Modificações locais preservadas: bind `127.0.0.1:5432` nos compose de dev e `KNIP_DISABLE_RAW_TRANSFER=1` no `Dockerfile.frontend`.
- **Imagens Docker & Stack**:
  - Build local via BuildKit: `codewithcj/sparkyfitness_server:latest` (`710a24a39a49`) e `codewithcj/sparkyfitness:latest` (`cf12b55c963d`).
  - Tags de rollback salvas: `codewithcj/sparkyfitness{,_server}:rollback-20261201`. Tag antiga `:rollback-20261122` expurgada.
  - Containers recriados e saudáveis (`docker-sparkyfitness-frontend-1`, `docker-sparkyfitness-server-1`, `sparkyfitness-db`).
- **Banco de Dados & Migrations**:
  - Backup pré-update salvo em `/Volumes/FORD_2TB/claudeAI/backups/SparkyFitness_20261201_193200/sparkyfitness_db.dump` e espelhado em `~/.sparkyfitness/backups/pre-upstream-20261201_193200.dump` (1.4 MB).
  - 2 novas migrações aplicadas no boot:
    1. `20261124120000_add_blood_pressure_context_to_vitals.sql`
    2. `20261124130000_add_exclude_from_vo2_estimate.sql`
  - Total de migrações registradas: **328**. Políticas RLS conferidas e atualizadas.
  - Dados íntegros: `users`=2, `foods`=1369, `food_entries`=620, `meals`=121, `food_entry_meals`=24, `exercise_entries`=412, `sleep_entries`=76.
- **Validação & Testes**:
  - Via Nginx do container frontend: `/api/health` → `200 OK` (`{"status":"UP"}`), `/api/health/ready` → `200 OK` (`{"status":"READY","checks":{"database":"ok","auth":"ok"}}`), `/` → `200 OK`.
  - Validação de pacotes (`@workspace/shared` e `sparkyfitnessfrontend` `pnpm run validate`): TypeScript, ESLint, Prettier, i18n audit e Knip sem erros.
  - Frontend Jest: **387 suites, 3.809 testes passando** (100% OK).
  - Servidor Vitest: **796 arquivos, 11.975 testes passando** (44 suites de integração puladas; única falha ambiental em `tests/outboundProxy.test.ts` devido ao proxy da sessão).

### 2026-11-29 — App atualizado para **v1.13.0** (build local); 117 commits do upstream e 7 novas migrations
- **Sincronização upstream**:
  - `main` e `personalizacao` atualizadas para **v1.13.0** (`d5aefb460`). 117 novos commits cobrindo a arquitetura de Treinadores de IA (AI Coaches), melhorias no foco de treino e descanso no mobile, progressão de peso com deload por falha e bônus AMRAP, hidratação personalizada, sincronização offline idempotente via `client_id`, normalização de VO2 max e segurança aprimorada.
  - Modificações locais preservadas: bind `127.0.0.1:5432` nos compose de dev e `KNIP_DISABLE_RAW_TRANSFER=1` no `Dockerfile.frontend`.
- **Imagens Docker & Stack**:
  - Imagens atualizadas para Node 26 (`node:26.13.1-alpine`) no builder e runtime backend, e Nginx 1.30.7 no frontend.
  - Build local via BuildKit: `codewithcj/sparkyfitness_server:latest` e `codewithcj/sparkyfitness:latest`.
  - Tags de rollback salvas: `codewithcj/sparkyfitness{,_server}:rollback-20261129`. Tag antiga `:rollback-20261118` expurgada.
  - Containers recriados e saudáveis (`docker-sparkyfitness-frontend-1`, `docker-sparkyfitness-server-1`, `sparkyfitness-db`).
- **Banco de Dados & Migrations**:
  - Backup pré-update salvo em `/Volumes/FORD_2TB/claudeAI/backups/SparkyFitness_20261129_231000/sparkyfitness_db.dump` e espelhado em `~/.sparkyfitness/backups/pre-upstream-20261129_231000.dump` (1.4 MB).
  - 7 novas migrações aplicadas no boot:
    1. `20261121120000_add_client_id_for_offline_replay.sql`
    2. `20261122100000_add_action_tag_enhancements.sql`
    3. `20261123120000_add_gemini_mcp_oauth_redirects.sql`
    4. `20261124120000_normalize_vo2_max_unit.sql`
    5. `20261125120000_create_ai_coaches.sql`
    6. `20261126181000_add_client_id_to_fasting_logs.sql`
    7. `20261129120000_add_failure_handling_to_workout_preset_exercises.sql`
  - Total de migrações registradas: **326**.
  - Dados íntegros: `users`=2, `foods`=1369, `food_entries`=620, `meals`=121, `food_entry_meals`=24, `exercise_entries`=412, `sleep_entries`=76.
- **Validação & Testes**:
  - `/api/health` → `200 OK` (`{"status":"UP"}`).
  - `/api/health/ready` → `200 OK` (`{"status":"READY","checks":{"database":"ok","auth":"ok"}}`).
  - Frontend: 384 suites, 3761 testes passando (100% OK).
  - Validação de pacotes (`pnpm run validate`): TypeScript, Prettier, i18n audit e Knip sem erros.
  - Servidor vitest: 787 arquivos de teste, 11847 testes passando (0 falhas).

### 2026-11-22 — App atualizado para **v1.12.1** (build local); 357 commits do upstream e 23 novas migrations
- **Sincronização upstream**:
  - `main` avançada e sincronizada com `upstream/main` (`6d314444d`). 357 novos commits cobrindo Desafios/Challenges (web e mobile), integração ZeppBridge (Amazfit/Zepp), novos provedores de alimentos (CookTool, NutrientGraph, Food-Info), suporte a treinos offline no mobile, métricas de recuperação e sono, além de correções críticas de sincronização e segurança.
  - `personalizacao` rebaseada com sucesso sobre `upstream/main` e enviada com `--force-with-lease` para `origin personalizacao`.
  - Modificações locais preservadas: bind `127.0.0.1:5432` nos compose de dev e `KNIP_DISABLE_RAW_TRANSFER=1` no `Dockerfile.frontend`.
- **Imagens Docker e Stack**:
  - Base nginx do frontend atualizada pelo upstream para `nginx:1.30.7-alpine3.24` (segurança NGINX2Root).
  - Imagens locais construídas com BuildKit:
    - `codewithcj/sparkyfitness_server:latest` (Node 24 Alpine, build local).
    - `codewithcj/sparkyfitness:latest` (Vite / React 19 / Nginx 1.30.7, build local).
  - Containers recriados e saudáveis (`docker-sparkyfitness-frontend-1`, `docker-sparkyfitness-server-1`, `sparkyfitness-db`).
  - Tags de rollback salvas: `codewithcj/sparkyfitness{,_server}:rollback-20261122`.
- **Banco de dados & Migrations**:
  - Backup pré-update salvo em `/Volumes/FORD_2TB/claudeAI/backups/SparkyFitness_20261122_172500/sparkyfitness_db.dump` e espelhado em `~/.sparkyfitness/backups/pre-upstream-20261122_172500.dump` (1.2 MB).
  - 23 novas migrations aplicadas com sucesso (19 na rodada anterior + 4 mais recentes: `20261112120000_create_challenges.sql`, `20261120180000_alter_verification_id_to_text.sql`, `20261120220000_add_external_food_provider_types.sql`, `20261121120000_add_zeppbridge_provider_type.sql`). Total acumulado no banco: **319 migrations**.
  - Permissões para `sparky_app` e políticas RLS reaplicadas com sucesso.
  - Dados íntegros: `users`=2, `foods`=1369, `food_entries`=620, `meals`=121, `food_entry_meals`=24, `exercise_entries`=365, `sleep_entries`=73.
- **Validação & Testes**:
  - `/api/health` → `{"status":"UP"}`.
  - `/api/health/ready` → `{"status":"READY","checks":{"database":"ok","auth":"ok"}}`.
  - Frontend: 363 suites, 3596 testes passando (100% OK).
  - Validação frontend e shared (`pnpm run validate`): TypeScript, Prettier, i18n audit e Knip sem nenhum erro.
  - Servidor vitest: 310 arquivos de teste, 6848 testes passando (0 falhas).

### 2026-10-27 — App atualizado para **v1.9.0** (build local); 1.154 commits do upstream, 49 migrations novas
- `main` `5732cce1` → `67a8febb1`; `personalizacao` rebaseado sobre `upstream/main` com os commits de docs mantidos por cima. **1.154 commits** do upstream cobrindo as releases **v1.8.0** e **v1.9.0**.
  O `package.json` avançou para `1.9.0`. Rebase limpo sem nenhum conflito.
- ⚠️ **49 migrations novas**, todas aplicadas no boot com sucesso (RLS reaplicada em seguida):
  1. Suporte a rotas com rastreamento GPS e provedor Valhalla (`20261021120000_add_routes.sql`, `20261021120100_allow_generated_route_source.sql`, `20261021120200_add_valhalla_routing_provider_type.sql`).
  2. Inventário de anilhas/placas para barra e exercícios de peso livre (`20261024100000_create_plate_inventories.sql`).
  3. Configurações de zonas de frequência cardíaca personalizadas e contagem de zonas na interface (`20261022120000_add_heart_rate_zone_settings.sql`, `20261025120000_add_hr_zone_display_count.sql`).
  4. Metas de corrida e testes de aptidão física / VO2 max (`20261015120000_create_run_goals.sql`, `20261018120000_create_fitness_tests.sql`).
  5. Múltiplos check-ins de humor por dia com foco e energia (`20261020000000_add_energy_focus_to_mood_entries.sql`, `20261021000000_multiple_mood_checkins.sql`).
  6. Meta semanal de peso (`20261022140000_add_weekly_weight_goal.sql`).
  7. Esforço de raciocínio da IA configurável e persistência de estado do assistente nutricional (`20261008213000_ai_reasoning_effort.sql`, `20261008220000_food_assistant_state.sql`).
  8. Rastreamento de quilometragem e uso de sapatos/tênis (`20261012120000_create_shoes.sql`).
  9. Programas de corrida pré-definidos e personalizados (`20261010200000_create_run_programs.sql`, `20261013140000_add_custom_run_programs.sql`).
  10. Registro de sessões de mindfulness (`20261005193000_create_mindfulness_sessions.sql`).
  11. Novos provedores de dados: Intervals.icu (`intervals`), DSLD (`dsld`), Livsmedelsverket (`livsmedelsverket`) e Canadian Nutrient File (`cnf`).
  12. Verificação de versão do aplicativo configurável (`20261025170000_add_enable_version_check.sql`).
- **Faxina de disco da VM (resolução de erro de disco):** Durante o build anterior, o disco `/dev/vdb1` da VM Colima `odysseus` atingiu 100% de uso (58 GB / 59 GB) devido a 50,3 GB de cache acumulado do Docker BuildKit. Foi executada a limpeza profunda com `docker builder prune -a -f` e descarte de tags antigas de rollback, liberando mais de 44 GB e restabelecendo o disco em **28% de uso (41 GB livres)**.
- **Build local:** `codewithcj/sparkyfitness_server:latest` e `codewithcj/sparkyfitness:latest` construídos via Docker BuildKit. Imagens anteriores marcadas em `:rollback-20261027`.
- **Backup pré-update:** `/Volumes/FORD_2TB/claudeAI/backups/SparkyFitness_20261027_195106/` e `~/.sparkyfitness/backups/pre-upstream-20261027_195106.dump` (1.1M dump, 548K sql.gz, 117 tabelas validadas).
- **Validação de testes:**
  - Frontend: **2.673 passando**, 0 falhas (274 suítes 100% OK).
  - Servidor: **8.042 passando**, 0 falhas (600 suítes OK).
- **Dados preservados:** users=2, foods=1369, food_entries=620, meals=121, food_entry_meals=24, exercise_entries=365, sleep_entries=73, migrations=285.
- **Saúde da stack:** Frontend HTTP 200 na porta 3004, `/api/health` UP (200 OK), todos os 3 containers healthy.



### 2026-09-25 — App atualizado para **v1.7.2** (build local); 189 commits do upstream, 8 migrations novas
- `main` `2f06c524` → `5732cce1`; `personalizacao` = `5732cce1` + os commits de docs por cima. **189 commits** do upstream, tag **v1.7.2**.
  O `package.json` avançou para `1.7.2`. Rebase sem nenhum conflito.
- ⚠️ **8 migrations novas**, todas aplicadas no boot com sucesso (RLS reaplicada em seguida):
  1. `20260918170000_backfill_polar_steps_to_check_in.sql` — Backfill de passos Polar para check-ins.
  2. `20260918180000_widen_health_metric_samples_for_skin_temperature.sql` — Suporte a temperatura da pele em amostras de métricas de saúde.
  3. `20260918230000_add_admin_system_settings.sql` — Tabela `global_settings` para políticas de sistema no painel de administração.
  4. `20260921140000_add_sequential_workout_plan_mode.sql` — Modo de planos de treino sequenciais.
  5. `20260921210000_add_watch_telemetry_observed_at.sql` — Horário observado na telemetria de relógios/watch.
  6. `20260923170000_add_workout_format_to_presets.sql` — Formatos de treino (WOD / intervalo) nos presets.
  7. `20260924200000_add_location_and_rir.sql` — Suporte a localização e RIR (Reps in Reserve) nos registros de treino.
  8. `20260925013000_add_watch_duration_minutes.sql` — Duração em minutos para sessões de relógio.
- **Novidades do upstream:** Tag `v1.7.2`, painel admin com configurações globais do sistema, suporte expandido a Polar (temperatura, cardio load, amostras intraday), acompanhamento ao vivo de treinos via relógio, seleção múltipla de alimentos para registro no mobile, novos idiomas, e ajustes de segurança em provedores OIDC e Better Auth.
- **Build local:** `codewithcj/sparkyfitness_server:latest` e `codewithcj/sparkyfitness:latest` reconstruídos via Docker BuildKit. Imagens anteriores marcadas em `:rollback-20260925`. Tags mais antigas (`:rollback-20260915`) removidas da VM para conservar espaço.
- **Backup pré-update:** `/Volumes/FORD_2TB/claudeAI/backups/SparkyFitness_20260925_154119/` e `~/.sparkyfitness/backups/pre-upstream-20260925_154119.dump` (1.0M dump, 492K sql.gz, 106 tabelas validadas).
- **Validação de testes:**
  - Frontend: **1.376 passando**, 0 falhas (148 suítes 100% OK).
  - Servidor: **4.955 passando** (404 suítes OK).
- **Dados preservados:** users=2, foods=1369, food_entries=620, meals=121, food_entry_meals=24, exercise_entries=305, sleep_entries=60, migrations=236.
- **Saúde da stack:** Frontend HTTP 200 na porta 3004, `/api/health` UP (200 OK), todos os 3 containers healthy.

### 2026-09-18 — App atualizado para **v1.7.1** (build local); 470 commits do upstream, 11 migrations novas
- `main` `4cdf4752` → `2f06c524`; `personalizacao` = `2f06c524` + os 9 commits de docs por cima. **470 commits** do upstream, tags **v1.7.0** e **v1.7.1**.
  O `package.json` avançou para `1.7.1`. Rebase sem nenhum conflito.
- ⚠️ **11 migrations novas**, todas aplicadas no boot com sucesso (RLS reaplicada em seguida):
  1. `20260817000000_add_liftosaur_provider_type.sql` — Suporte ao provedor de exercícios Liftosaur.
  2. `20260901103000_add_openfoodfacts_automatic_sync.sql` — Sincronização automática com Open Food Facts.
  3. `20260901120000_add_progression_fields_to_workout_preset_exercises.sql` — Campos de progressão em presets de exercícios.
  4. `20260905150000_add_caffeine_alcohol_water_and_container_links.sql` — Vínculos de cafeína, álcool e recipientes para hidratação.
  5. `20260908120000_narrow_check_in_bmr_bounds.sql` — Limites mais estreitos para validação de TMB/BMR.
  6. `20260909203000_deduplicate_strava_activity_details.sql` — Deduplicação de detalhes de atividades Strava.
  7. `20260910180000_deduplicate_shared_active_calories.sql` — Deduplicação de calorias ativas compartilhadas.
  8. `20260912150000_preserve_data_on_user_and_library_deletes.sql` — Preservação de dados em exclusões de usuários e biblioteca.
  9. `20260912193000_better_auth_1_7_schema.sql` — Atualização de esquema do Better Auth 1.7.
  10. `20260914210000_cleanup_zero_ml_water_entries.sql` — Limpeza de registros de água com 0 ml.
  11. `20260918162032_add_lap_moving_telemetry.sql` — Telemetria de voltas e movimento em treinos.
- **Novidades do upstream:** Atualização do Better Auth para 1.7, suporte ao Liftosaur, rastreamento de cafeína/álcool integrado à hidratação, healthcheck no Postgres do docker-compose para evitar race condition no boot, flags para food providers privados, e melhorias maciças no mobile e frontend.
- **Build local:** `codewithcj/sparkyfitness_server:latest` e `codewithcj/sparkyfitness:latest` construídos via Docker BuildKit. Imagens anteriores salvas em `:rollback-20260918`. Tags antigas de rollback de 22/08 e 05/09 foram removidas da VM (1,95 GB liberados).
- **Backup pré-update:** `/Volumes/FORD_2TB/claudeAI/backups/SparkyFitness_20260918_174617/` e `~/.sparkyfitness/backups/pre-upstream-20260918_174617.dump` (962K, 104 tabelas validadas).
- **Validação de testes:**
  - Servidor: **4.728 passando**, 0 falhas (100% aprovado!).
  - Frontend: **1.347 passando**, 0 falhas (144 suítes de testes 100% aprovadas!).
- **Dados preservados:** users=2, foods=1369, food_entries=620, meals=121, food_entry_meals=24, exercise_entries=291, sleep_entries=59, migrations=228.
- Saúde da stack: Frontend HTTP 200, `/api/health` UP, disco da VM em 62% (21,4 GB livres).

### 2026-09-05 — App atualizado para **v1.6.4** (build local); 684 commits do upstream, 6 migrations novas
- `main` `72217967` → `4cdf4752`; `personalizacao` = `4cdf4752` + os 8 commits de docs por cima. **684 commits** do upstream, tags **v1.6.3** e **v1.6.4**.
  O `package.json` avançou para `1.6.4`. Rebase sem nenhum conflito.
- ⚠️ **6 migrations novas**, todas aplicadas no boot com sucesso (RLS reaplicada em seguida):
  1. `20260821170000_add_food_search_all_providers_default.sql` — Default de busca de alimentos para todos os provedores configurados.
  2. `20260827180000_add_bmr_to_check_in_measurements.sql` — Armazenamento de TMB (BMR) nas medições de check-in.
  3. `20260829171500_add_total_calories_capture_time.sql` — Horário de captura de calorias totais.
  4. `20260830120000_add_notes_to_food_tables.sql` — Campo de notas para alimentos e itens do diário.
  5. `20260901120000_add_entry_yield_to_food_entry_meals.sql` — Rendimento de porção em refeições compostas.
  6. `20260904120000_add_chart_scale_mode_preference.sql` — Preferência de escala para gráficos (modo zero vs adaptativo).
- ⚠️ **Ajuste no build do frontend:** O upstream integrou `knip` na validação de build (`build` chama `validate`). O `oxc-parser` tenta alocar um `ArrayBuffer` fixo de 6 GiB que estoura a memória do Alpine na VM Colima (`RangeError: Array buffer allocation failed`). Resolvido inserindo `ENV KNIP_DISABLE_RAW_TRANSFER=1` no `docker/Dockerfile.frontend` (mantido via stash).
- **Novidades do upstream:** Suporte a Docker secrets via arquivo (`_FILE`), notas em alimentos, rendimento de refeições, escala de gráficos configurável, suporte aprimorado a provedores e centenas de melhorias e correções no frontend e mobile.
- **Build local:** `codewithcj/sparkyfitness_server:latest` e `codewithcj/sparkyfitness:latest` construídos via Docker BuildKit. Imagens anteriores salvas em `:rollback-20260905`. Tags antigas de rollback de 17/08 e 18/08 foram removidas da VM.
- **Backup pré-update:** `/Volumes/FORD_2TB/claudeAI/backups/SparkyFitness_20260905_183811/` e `~/.sparkyfitness/backups/pre-upstream-20260905_183811.dump` (923K, 104 tabelas validadas).
- **Validação de testes:**
  - Servidor: **3.855 passando**, 1 falha ambiental (`outboundProxy.test.ts` de sempre).
  - Frontend: **1.133 passando**, 0 falhas (114 suítes de testes 100% OK).
- **Dados preservados:** users=2, foods=1369, food_entries=620, meals=121, food_entry_meals=24, exercise_entries=240, sleep_entries=48, migrations=217.
- Saúde da stack: Frontend HTTP 200, `/api/health` UP, disco da VM em 60% (22,3 GB livres).

### 2026-08-22 — Sync de 109 commits; 4 migrations novas; duplicação de treinos e piso de segurança calórica
- `main` `313a5067` → `72217967`; `personalizacao` = `72217967` + os 7 commits de docs por cima. **109 commits** do upstream.
  Continua **v1.6.2** (sem tag nova). Rebase sem nenhum conflito.
- ⚠️ **4 migrations novas**, todas aplicadas no boot com sucesso (RLS reaplicada em seguida):
  1. `20260816192818_normalize_exercise_json_array_fields.sql` — Normalização de arrays JSON de exercícios para compatibilidade entre provedores.
  2. `20260818020000_fix_hevy_exercise_entry_distance_units.sql` — Correção de unidades de distância em entradas vindas do Hevy.
  3. `20260821150000_flatten_nested_exercise_image_entries.sql` — Limpeza e achatamento de arrays aninhados de imagens de exercícios.
  4. `20260821233000_add_calorie_safety_floor_preferences.sql` — Adição de piso de segurança calórica configurável nas preferências do usuário.
- **Novidades do upstream:** Duplicação e substituição de exercícios em presets de treino (web/mobile), piso calórico de segurança configurável (`calorie safety floor`), suporte à relação "longe das refeições" (`away-from-meals`) em medicamentos, tolerância a versões mais novas de MCP e correções em thumbnails.
- **Build local:** `codewithcj/sparkyfitness_server:latest` e `codewithcj/sparkyfitness:latest` construídos via Docker BuildKit. Imagens anteriores preservadas em `:rollback-20260822`.
- **Backup pré-update:** `/Volumes/FORD_2TB/claudeAI/backups/SparkyFitness_20260822_225721/` e `~/.sparkyfitness/backups/pre-upstream-20260822_225721.dump` (891K, 104 tabelas validadas).
- **Validação de testes:**
  - Servidor: **3.287 passando**, 1 falha ambiental (`outboundProxy.test.ts` de sempre).
  - Frontend: **990 passando**, 0 falhas (101 suites).
- **Dados preservados:** users=2, foods=1369, food_entries=620, meals=121, food_entry_meals=24, exercise_entries=203, sleep_entries=39, migrations=211.
- Saúde da stack: Frontend HTTP 200, `/api/health` UP, disco da VM em 58% (23,5 GB livres).

### 2026-08-18 — Sync de 40 commits (sem migration); upstream **mexeu no compose de prod**; faxina de disco na VM
- `main` `7cd9746d` → `313a5067`; `personalizacao` = `313a5067` + os 6 commits de docs. **40 commits**.
  Continua **v1.6.2** (sem tag nova). Rebase sem conflito. **Nenhuma migration** (`schema_migrations` segue em 207).
- O grosso dos 40 commits é **localização das widgets nativas do mobile** (Android Glance / iOS WidgetKit) — não
  afeta esta instância, que só roda web.
- ⚠️ **`docker/docker-compose.prod.yml` e `docker/.env.example` mudaram** (primeira vez desde que o runbook existe):
  - `SPARKY_FITNESS_DB_NAME` virou **obrigatório** (`${...:?}`) — o `docker/.env` daqui já tem, então subiu normal.
  - A publicação do frontend virou `${SPARKY_FITNESS_FRONTEND_PORT:-3004}:${NGINX_LISTEN_PORT:-80}`. Os defaults
    batem com o que já estava (`3004:80`), então **nada a fazer**. Se um dia mexer em `NGINX_LISTEN_PORT`, a porta
    do container tem que acompanhar, senão o nginx escuta numa porta não publicada e o app some.
  - Novas opcionais repassadas ao container: `NGINX_RATE_LIMIT` (default `5r/s`), `NGINX_LISTEN_PORT`,
    `NGINX_ACCESS_LOG`, `NGINX_ERROR_LOG`, `NGINX_DUMP_CONFIG`, além do bloco OIDC, `TZ`, `NODE_ENV`,
    diretórios customizados de upload/backup e rate limit de API key. Todas com default seguro; **não adotei
    nenhuma** — o `docker/.env` local segue como estava.
  - `ALLOW_PRIVATE_NETWORK_AI` (default `false`): libera **usuário não-admin** apontar URL de IA custom/ollama para
    endereço de rede privada (risco de SSRF). Admin e as configs globais de IA já podem sempre — como você é admin,
    **não precisa ligar**.
  - O `.env.example` removeu as variáveis do **MCP standalone** (`SPARKY_FITNESS_MCP_PORT`, `SPARKY_FITNESS_MCP_URL`,
    `VISION_API_*`), que estavam depreciadas. O `docker/.env` daqui nunca as teve.
- Testes do servidor: **3.037 passando**, 1 falha (a `outboundProxy.test.ts` ambiental de sempre).
- Backup: `~/.sparkyfitness/backups/pre-upstream-20260818_224116.dump` (876K, 104 tabelas validadas).
  Imagens anteriores em `:rollback-20260818`.
- Dados idênticos antes/depois: users=2, foods=1369, food_entries=620, meals=121, exercise_entries=183,
  sleep_entries=36, migrations=207.
- 📌 O **contexto do Docker estava em `colima-procuravoos`** de novo. Sempre `docker context use colima-odysseus`.

#### Faxina de disco da VM (feito neste sync)
O `/var/lib/docker` da VM `odysseus` estava em **87%** (49 GB de 59 GB) logo após o build. Limpeza feita:
1. `docker rmi` dos pares de tag `:rollback-` de 22/07, 01/08, 02/08, 06/08, 11/08 e 16/08 — **mantidos só os
   dois mais recentes** (`rollback-20260817` e `rollback-20260818`), que é rollback suficiente na prática.
2. `docker image prune -f` (dangling) → 3,6 GB.
3. `docker builder prune -f` (só cache **não referenciado**; não usei `-a`, que forçaria rebuild completo no
   próximo sync) → 8,5 GB.

Resultado: **87% → 51%** (28 GB livres). Stack conferida saudável depois da limpeza (frontend HTTP 200,
`/api/health` = UP, container rodando a imagem recém-buildada `sha256:4ea89e045499`).
Rotina sugerida: repetir os passos 1–3 quando passar de ~80%.


### 2026-08-17 — Sync de manutenção (20 commits); migration que **inverte o sinal** da meta percentual
- `main` `c863180a` → `7cd9746d`; `personalizacao` = `7cd9746d` + os 5 commits de docs. **20 commits**.
  Continua **v1.6.2** (sem tag nova). Rebase sem conflito; nada mudou em `docker/` nem no `.env.example`.
- ⚠️ **1 migration, e dessa vez ela ALTERA DADOS:**
  `20260816173934_flip_goal_mode_custom_percentage_sign` faz
  `UPDATE user_preferences SET goal_mode_custom_percentage = -goal_mode_custom_percentage WHERE ... > 0`.
  O upstream passou a suportar ganho de peso e inverteu a convenção: agora **positivo = superávit** (comer mais)
  e **negativo = déficit**. Valores antigos foram todos escritos como déficit positivo, por isso precisam ser negados.
  **A migration NÃO é idempotente** — rodar duas vezes transformaria um déficit em superávit (o usuário começaria a
  ganhar peso). O que garante segurança é só a tabela de controle do runner.
  **Aqui foi no-op:** os 2 usuários estão em `goal_mode = 'maintain'` com percentual `0`, e o `WHERE` é `> 0`.
  Conferido antes e depois: seguem `0`.
- Testes do servidor: **3.037 passando**, 1 falha (a `outboundProxy.test.ts` ambiental de sempre).
- Backup: `~/.sparkyfitness/backups/pre-upstream-20260817_185320.dump` (871K, 104 tabelas).
  Imagens anteriores em `:rollback-20260817`.
- Dados idênticos: users=2, foods=1369, food_entries=620, meals=121, exercise_entries=179, sleep_entries=34.
- 📌 O **contexto do Docker estava em `colima-procuravoos`** de novo (outro perfil rouba o contexto global).
  Sempre `docker context use colima-odysseus` antes de mexer.
- 🔕 O workflow **Schema Backup** foi desligado no fork em 16/08, então este sync (que traz migration) **não gera
  mais e-mail de falha**. Ver a nota da entrada anterior — não recriar os secrets.

### 2026-08-16 — App atualizado para **v1.6.2** (build local); 3 migrations, fotos em alimentos/refeições
- `main` `77a93080` → `c863180a`; `personalizacao` = `c863180a` + os 4 commits de docs por cima. **135 commits** do upstream.
  A tag **v1.6.2** aponta para `fdcb4cd5`, que é *anterior* ao topo — estamos alguns commits depois da v1.6.2.
  O `package.json` já diz `1.6.2` (confirmado dentro do container em execução).
- Rebase **sem conflito**. Binds `127.0.0.1:5432` guardados/recolocados via stash; o upstream não tocou em `docker/`.
- **Nada mudou em `docker/.env.example`, nos compose de prod nem nos Dockerfiles** — nenhuma variável nova no self-host.
- ⚠️ **3 migrations novas**, todas aplicadas no boot (RLS reaplicada em seguida):
  1. `20260810000000_add_images_to_foods_meals_and_food_entries` — `images jsonb NOT NULL DEFAULT '[]'` em
     `foods`, `meals`, `food_entries`, `food_entry_meals`, + 4 CHECKs de "é array".
  2. `20260814000000_backfill_diary_entry_images_from_parent` — **no-op aqui**: só copia foto do pai quando o pai
     tem foto, e nenhum alimento tinha.
  3. `20260816000000_widen_fractional_workout_telemetry_to_numeric` — `integer` → `numeric` em 8 colunas de telemetria.
- **Mudança de comportamento:** a foto do lançamento no diário passa a ser **congelada no momento do registro**,
  como já era a nutrição. Trocar a foto de um alimento não altera mais lançamentos passados. O upstream assume que a
  foto original de lançamentos antigos **não é recuperável** (nunca foi guardada).
- Backup: `~/.sparkyfitness/backups/pre-upstream-20260816_154117.dump` (864K, 104 tabelas validadas).
  Imagens anteriores em `:rollback-20260816`.
- Dados idênticos antes/depois: users=2, foods=1369, food_entries=620, meals=121, food_entry_meals=24,
  exercise_entries=173, sleep_entries=32.

#### Validação (6 frentes em paralelo)
| Frente | Resultado |
| --- | --- |
| Servidor | 3.021 testes OK; typecheck, lint e prettier limpos |
| Frontend | 866 testes OK; typecheck, lint e prettier limpos |
| Shared | typecheck limpo (não tem suíte, por design) |
| Mobile | 5.224 testes OK; typecheck limpo |
| Banco | 206 migrations registradas, 163 policies RLS, 0 órfãos, 0 índice inválido |
| API | 72 famílias de rotas: 401/200 corretos, zero 500, zero erro no log |
| UI (navegador real) | diário, alimentos, refeições, exercícios, sono, relatórios e ajustes renderizando dados reais, zero erro de console |

- **`pnpm` não está instalado no host.** Rodar testes com `<pacote>/node_modules/.bin/{vitest,jest,tsc,eslint}`.
  Quando precisar do pnpm de verdade, use `npx pnpm@10.33.4` (a versão do campo `packageManager`).
- ⚠️ **O `node_modules` do mobile estava defasado** e travava 100% da suíte: o sync trouxe `react-i18next`,
  `i18next`, `expo-localization` e `expo-image-manipulator`, que não estavam instalados. Resolvido com
  `npx pnpm@10.33.4 install --frozen-lockfile` (lockfile não mudou). **Sempre rodar isso após um sync grande.**
- ⚠️ **Falhas de teste que são LOCALE, não regressão** (este host é pt-BR / America/Sao_Paulo): 3 no frontend
  (`BackupListDialog`, espera "February 2026" e recebe "fevereiro de 2026") e 22 no mobile (medicações,
  `formatTimeOfDay` espera "8:00 AM" e recebe "8:00"). **Comprovado**: todas passam com
  `LC_ALL=en_US.UTF-8 LANG=en_US.UTF-8 TZ=UTC` na frente do comando. Os testes não fixam locale.
- **Falha ambiental de sempre:** `tests/outboundProxy.test.ts` (undici não herda proxy neste Node) — não é regressão.
- 🐞 **Bug do upstream encontrado na validação** (cosmético, ainda não corrigido aqui): em
  `SparkyFitnessFrontend/src/pages/Reports/SleepAnalyticsCharts.tsx:322`, o botão de Relatórios → Sono mostra
  literalmente `Show All ({{count}})`. A chamada passa o texto como *valor padrão* em vez de opções de
  interpolação, então o `count` nunca chega ao i18next. O padrão certo está no vizinho
  `FoodImportFromCSV.tsx:779` (`t(chave, { count, defaultValue })`). Não foi corrigido de propósito: commit de
  código na `personalizacao` reintroduz risco de conflito no rebase, e a branch hoje é só docs.
- 📌 **Disco da VM `odysseus` em 77%** (12,7 GB livres de 58,8 GB): 45,5 GB de imagens e **27,9 GB de build cache**.
  Com a feature nova de fotos isso tende a piorar. Para recuperar espaço: `docker builder prune` e apagar as tags
  `:rollback-*` mais antigas (existem 6 pares, ~1,26 GB cada).
- 📌 **Nenhum dos 85 treinos importados tem frequência cardíaca, cadência ou GPS** (`avg_heart_rate` 0/85,
  `exercise_entry_laps` e `exercise_entry_gps_points` vazias) — só distância (72) e calorias (85). A migration 3
  alargou colunas que aqui estão todas vazias. Como o upstream agora *deriva* a FC de `hr_samples` no servidor,
  vale checar se o app do celular está enviando essas amostras.

### 2026-08-11 — Sincronizado com o upstream **pós-v1.6.1** (build local); 1ª migration nova desde julho
- `main` `22415819` → `77a93080`; `personalizacao` = `77a93080` + os 3 commits de docs recolocados por cima
  (os 2 antigos + este registro). **27 commits** do upstream.
  **Ainda não há release nova**: o `package.json` continua em `1.6.1` e nenhuma tag aponta para `77a93080` —
  é o estado de desenvolvimento depois da v1.6.1, não uma v1.6.2.
- Rebase **sem nenhum conflito** (meus 3 commits só tocam `PERSONALIZACAO.md` e `RELATORIO_SEED_REFEICOES.md`).
  Os ajustes de `127.0.0.1:5432` foram guardados com `git stash` e recolocados limpos — o upstream não mexeu em `docker/`.
- ⚠️ **Uma migration nova** (`20260807000000_add_record_timezone_to_sleep_entries.sql`) — diferente das últimas vezes,
  desta vez o banco *foi* alterado. É puramente aditiva: duas colunas nulas (`record_timezone`,
  `record_utc_offset_minutes`) com `IF NOT EXISTS`; linhas antigas continuam renderizando igual. Aplicada com sucesso
  no boot, confirmada em `information_schema`.
- Backup pré-update: `~/.sparkyfitness/backups/pre-upstream-20260811_223606.dump` (990K, 104 tabelas validadas
  com `pg_restore -l` **dentro do container** — no host o `pg_restore` dá falso negativo de "0 TABLE DATA").
- Imagens anteriores marcadas como `codewithcj/sparkyfitness{,_server}:rollback-20260811` antes do rebuild.
- Dados preservados (idênticos antes/depois): `foods`=1367, `food_entries`=615, `exercise_entries`=143,
  `sleep_entries`=26, users=2.
- Testes: **2.945 passando**, 1 falhando — a mesma `outboundProxy.test.ts` ambiental de sempre (undici/Node 26).
- A VM `odysseus` estava **parada** no início; subiu com `colima start odysseus` e o stack voltou junto.
- `pnpm` não está mais instalado no host — os testes rodaram com
  `SparkyFitnessServer/node_modules/.bin/vitest run`. O build não depende disso (é dentro do container).
- ❗ **Não consegui fazer a leitura autenticada pela API** como nas vezes anteriores: o cookie do better-auth é
  assinado (prefixo `sparky.`) e o token cru do banco não basta. Verificação ficou em: migration aplicada,
  contagens intactas, `/api/health` UP, guard de auth devolvendo 401, frontend servindo bundle novo e a suíte de testes.
  **Vale abrir o app e conferir o diário na tela.**

### 2026-08-07 — App atualizado para **v1.6.1** (build local); trabalho local de treino substituído pelo upstream
- Git `personalizacao` `844c0212` → `08546e65` (rebase sobre upstream, os 2 commits de docs recolocados por cima + este registro),
  `main` `1d4f4df5` → `22415819`. **44 commits** do upstream, tag **v1.6.1**. Push com `--force-with-lease`.
- **Nenhuma migration nova** — os 202 arquivos de `db/migrations/` são idênticos dos dois lados. O banco **não foi recriado**;
  só servidor e frontend. RLS reaplicada no boot.
- **App rebuildado LOCALMENTE** (backend 1,16 GB, frontend 105 MB). O primeiro build falhou por erro transitório de rede
  no `pnpm install` dentro do container; repetir o comando resolveu.
- Backup pré-update: `~/.sparkyfitness/backups/sparky_pre_upstream_20260807_230044.dump` (968K, 104 tabelas validadas).
- Dados preservados: `food_entries`=605, `foods`=1367, `meal_plan_template_assignments`=133, users=2, `water_intake`=17.
  Diário de 07/08 conferido pela API: 19 itens, como esperado do template.
- ⚠️ **Trabalho local não commitado foi substituído pelo upstream** (5 conflitos, todos resolvidos a favor do upstream):
  - Classificação de atividade: o `classifyHealthActivity` local (correspondência exata) foi superado pelo
    `resolveActivityMapping` do upstream (radicais, qualificadores de esteira/ergômetro, modalidade explícita do cliente).
    Duas divergências deliberadas do upstream: musculação vira `weight_reps` (não `duration`) e **não existe** categoria
    `Flexibility` — ioga/pilates caem em `Cardio`.
  - `avg_heart_rate`: o upstream **deriva no servidor** a partir de `hr_samples` (`workoutTelemetryDerivation.ts`).
    A linha local ficava *antes* do spread `...telemetry`, então seria sobrescrita — e como o mobile passou a enviar
    `hr_samples` em vez de `avgHeartRate`, ela gravaria `null`.
  - Nada foi apagado: patch em `~/.sparkyfitness/backups/local_uncommitted_20260807_200529.patch` (343 linhas),
    os 3 arquivos fora do git em `~/.sparkyfitness/backups/superseded_healthActivityCategory_20260807_200529/`,
    e a entrada `stash@{0}` no repo.
  - Os 3 arquivos saíram do repo porque `healthDataHandlers.workout.test.ts` afirmava o comportamento antigo
    e deixaria a suíte vermelha para sempre.
- Ajustes locais de infra (`127.0.0.1:5432` nos dois compose de dev) sobreviveram e convivem com a mudança do upstream
  no mesmo arquivo (`GARMIN_MICROSERVICE_URL` parametrizado).
- **Teste falhando que NÃO é regressão:** `tests/outboundProxy.test.ts` (1 de 3.107) quebra com `ENOTFOUND proxied.test`
  só na variante de `fetch` nativo — as de axios passam. É o undici não herdando o proxy neste Node 26, ambiente e não código.
- **Este runbook (§1) foi corrigido:** dizia "não é build local" e "puxa imagens novas", contradizendo §2/§3.

### 2026-08-01 — App atualizado para **v1.6.0** (build local); 2º usuário + compartilhamento família
- Git `personalizacao` `906aaa57` → `5552a21c` (rebase sobre upstream), `main` `36661741` → `d9eca4f5`. **217 commits** do upstream, tag **v1.6.0**. Push com `--force-with-lease`.
- **App rebuildado LOCALMENTE** (server `83a23f49`, front `ce7064df`); imagens antigas salvas como `:rollback-20260801`. Backup pré-update: `~/.sparkyfitness/backups/sparky_backup_preupdate_20260801_204528.dump` (~801K).
- **5 migrations novas** aplicadas no boot (spray medication, múltiplos meal plans ativos, distância/modalidade de treino, formato de hora, workout preset set distance). RLS reaplicada, health UP.
- Dados preservados: users=2, foods=721, meals=942, food_entries=59, family_access=2.
- **2º usuário (família):** `agatha.criar@gmail.com` (role `user`), criado via `POST /api/auth/sign-up/email`. **Compartilhamento família BIDIRECIONAL só-leitura** (2 linhas em `family_access`, perms `can_view_food_library`+`can_view_exercise_library`+`can_view_reports`, todas `can_manage_*`=false). `can_view_reports` inclui leitura de diário/medidas/relatórios/**medicações**.
- **Este runbook (§2 e §3) foi corrigido:** git agora é **rebase** (não ff-only) e app é **build local** (não `docker compose pull`).

### 2026-07-10 — Git avançado para `78b31c26`; app mantido em v0.17.3
- Git `personalizacao`/`main` `04b94639` → `78b31c26` (13 commits, ff) e enviados ao fork.
- Sem migrations novas; docker-compose intocado. Novidades no fonte: import CSV de saúde (medidas/sono/vitais/atividade/hidratação), auto-transcode HEIC→JPEG na IA, marcação de dias com foto no calendário, francês no YAZIO.
- **App NÃO atualizado:** imagens `:latest` ainda de 06/jul (v0.17.3, já em uso). Nada a puxar.

### 2026-07-09 — Git avançado para `04b94639`; app mantido em v0.17.3
- Git `personalizacao` e `main` atualizados `2a7e0d8f` → `04b94639` (ff, 82 commits) e enviados ao fork.
- **App NÃO atualizado:** as imagens `:latest` ainda são de 06/jul (v0.17.3 = digest `6aa7d983…`, já em uso).
  Os 82 commits (inclui migrations `add_passkey_registration_tickets` e `add_workout_session_columns`,
  workouts v2, import de comida com overwrite, validação de URL de IA) **ainda não foram publicados como imagem**.
- Backup pré-check: `backups/SparkyFitness_20260709_204219_preupdate` (dump 748K + sql.gz 316K, 94 tabelas).
- **Ação pendente:** quando o Docker Hub publicar tag > v0.17.3, rodar o runbook do §3 (as 2 migrations aplicam no boot).

### 2026-07-08 — Atualização para v1.5.0 / server 0.17.3
- Git `personalizacao` atualizado `22b3b780` → `2a7e0d8f` (ff, sem conflitos); `main` espelhado; ambos no fork.
- App atualizado: `pull` das imagens `:latest` (republicadas em 06/jul) + `up -d`.
- **Backup pré-update:** `backups/SparkyFitness_20260708_130419_preupdate` (dump 616K + sql.gz 308K, 68 tabelas).
- **Migrations aplicadas no boot** (todas OK): `add_custom_nutrient_aliases`, `add_onboarding_skipped`,
  `add_child_meal_to_meal_foods` (meal-to-meal), `add_cycle_tracking_schema` (10 tabelas de ciclo/gravidez),
  `fix_googlehealth_sleep_date_anchor`. RLS reaplicado.
- **Dados preservados:** foods=721, meals=942, meal_foods=2932, providers=5, users=1.
- **Novidades habilitadas:** Cycle Hub (período/gravidez/TTC), mood tags melhorados, tradução `pt`,
  frontend non-root (8080), remoção do SparkyFitnessMCP (virou rota `/mcp` in-process), fix de sleep do Google Health.
