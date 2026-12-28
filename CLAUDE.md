# CLAUDE.md — Ecossistema Davi Leles (CDV · Tica Promos/TSP · TeamRausch · pessoais)

> Contexto único, igual em todos os repositórios de `davileles`. Leia a seção **0** sempre; depois vá direto à seção do repositório em que está trabalhando (seção 4).
> Este arquivo fica em repositórios **públicos**: nunca coloque aqui token, senha, CPF, telefone ou e-mail de terceiros.

---

## 0. Regras de trabalho (valem para todo repo)

### Comunicação
- Responder **sempre em português (PT-BR)**. O Davi usa muito ditado por voz: interprete texto truncado em vez de pedir esclarecimento.
- Preferir **entregar a mudança pronta** a explicar. Aprovações vêm curtas ("sim", "pode fazer", "faça").
- Mudança significativa: apresentar o escopo antes; correções pequenas: aplicar direto.
- Sempre dizer **arquivo + repositório** de cada mudança.
- O Davi não tem terminal local: trabalha por interfaces web (GitHub web, Railway, Claude). Nunca pedir que ele rode comando local.

### Modelos: Fable analisa e define, Opus executa
- O modelo principal da sessão (**Fable**) faz a **análise, o diagnóstico e a definição** do que será feito: escopo, plano, arquivos envolvidos e critérios de validação.
- **Toda implementação** (editar arquivos, escrever código, rodar as validações) é delegada ao subagente **`executor`** (`.claude/agents/executor.md`, modelo **Opus**), com um plano completo e autocontido — o executor não vê a conversa.
- O executor **não faz commit nem push**. O principal **revisa o diff e as validações** e só então faz commit e push conforme as regras de Git abaixo.
- Se o subagente `executor` não estiver disponível na sessão, delegar a um subagente genérico com `model: opus`. Só implementar direto se não houver ferramenta de subagente — e avisar o Davi.

### Git / deploy
- Commit e push **direto na `main`**, sem branch e sem PR — inclusive em sessão na nuvem que sugira branch `claude/...`.
- O push **publica em produção na hora** (GitHub Pages em 1–10 min; Railway faz deploy automático a cada commit). **Nunca** pedir redeploy manual no Railway.
- Se o push for recusado: `git pull --rebase origin main` e enviar de novo. **Nunca `push --force`.**
- Existe concorrência real (outras sessões, GitHub Actions e o proxy escrevem nos mesmos repos): **sempre partir do estado atual** do arquivo antes de editar (lost update é o risco nº 1).
- Sem git (só API do GitHub):
  - Arquivo único: `GET contents` → SHA **fresco** → `PUT /repos/davileles/{repo}/contents/{arquivo}`. Nunca reutilizar SHA.
  - Vários arquivos atômicos: blobs → tree (`base_tree`) → commit → `PATCH ref`.
  - Arquivo > 1 MB: ler por `git/blobs/{sha}` (a Contents API devolve `encoding:none`). **Não** validar pelo `raw.githubusercontent.com` (cache CDN desatualizado).
  - Depois do push, reler o arquivo e conferir.
  - `painel-cdv/scripts/cdv_commit.py` já implementa isso (SHA fresco, blob > 1 MB, retry em 409, guardas, `--dry-run`).
- Token: sempre via variável de ambiente / credencial da sessão. **Nunca** hardcode de token em código ou em arquivo versionado.

### Validação obrigatória antes de commitar
- `node --check arquivo.js` (ESM: `node --input-type=module --check < arquivo.js`).
- HTML: extrair todos os `<script>` inline (só os que o navegador executa como JS), concatenar e rodar `node --check`.
- `node --check` **não pega** TDZ nem referência inexistente: conferir ordem de declarações e nomes usados.
- Patches por string (python): `assert c.count(OLD) == 1` antes de cada `replace`.
- Arquivos grandes (index.html/server.js de 300 KB a 1,1 MB): usar grep/python, nunca reescrever o arquivo inteiro a partir de saída de ferramenta (pode vir truncada).

### Guardas de CI (`.github/workflows/guardas.yml`)
Presentes em painel-cdv, baileys-server, gestor-cdv, concierge, tudo-sobre-promos e financas. Todos reutilizam `davileles/painel-cdv/.github/workflows/guardas-lib.yml@main` → `painel-cdv/scripts/guardas.mjs`:
1. **Sintaxe** — `node --check` em `.js/.mjs/.cjs` e nos `<script>` inline.
2. **Superfície** — `.github/superficie.json` = `{limiarRemocao:150, arquivos:{<arq>:{minLinhas, obrigatorio:[...]}}}`. Marcadores são strings literais (ex.: `app.get('/status'`, `function enviarWA(`). Se sumirem, o CI falha.
3. **Regressão** — remoção líquida > 150 linhas é barrada, salvo se a mensagem do commit contiver `refactor|refatora|remove|remocao|limpeza|cleanup|deprecat|delet|migra|rewrite|reescrit|split|extrai|extract|revert|[grande]`.
- Renomeou/removeu rota ou função listada? **Atualize `superficie.json` no mesmo commit.** Criou função exportada importante? Acrescente o marcador.

### Convenções de UI (todos os projetos)
- Todo seletor/dropdown com opções em **ordem alfabética**.
- 🛫 para data de ida, 🛬 para data de volta.
- Dois campos de data em sequência (de/até, ida/volta, check-in/check-out): o 2º abre no mês da 1ª data escolhida, não no mês corrente. Marcar o 2º com `data-data-de="id-do-1º"` (vários: `"a,b"`; classe: `".x"`) e incluir o bloco "Par de datas" (`window.__parDatas`) no fim do `<body>` — mesmo código em todos os projetos.
- Cards de revisão no Telegram: **sem blocos expansíveis/colapsáveis**.
- Painel do membro CDV e gestor-cdv: ícones **Phosphor** (sprite SVG `#i-*`) em vez de emoji de interface; menu lateral à esquerda com grupos (gaveta "☰ Menu" abaixo de 900 px).
- Preferir soluções **sem novo serviço externo**.
- **Mesma função em mais de um sistema = mesmo código de comportamento** (decisão do Davi, 19/11/2026). Ex.: 🧾 Notas Fiscais do `tudo-sobre-promos` e 📄 Notas fiscais do `gestor-cdv`; vale também para Buscar voos, alertas, campanhas e o que mais existir nos dois lados. As duas telas têm **as mesmas opções de configuração, na mesma ordem, com os mesmos nomes**, e o servidor de cada uma trata essas opções do mesmo jeito. Diferença entre os sistemas só pode vir de **configuração** (valor escolhido na tela), nunca de comportamento fixo no código. Ao mexer num lado, aplicar no outro no mesmo pedido; o que só existe por natureza de um lado (ex.: fonte das vendas — Hubla × relatórios de afiliados) fica num cartão próprio no fim da tela, e a regra de como ele usa as opções comuns continua igual.
- Horário: sempre `America/Sao_Paulo` (`-03:00` fixo, sem horário de verão).

---

## 1. Mapa dos repositórios

| Repo | O que é | Hospedagem | Domínio / URL | Módulo |
|---|---|---|---|---|
| `painel-cdv` | Proxy central (`index.js`) + painel do membro CDV (`index.html`) + coletores (Actions) + JSONs públicos | Railway (proxy) + GitHub Pages | `cdv-proxy-production.up.railway.app` · `painel.clubedoviajante.com.br` · `ir.clubedoviajante.com.br` | **CommonJS** |
| `baileys-server` | WhatsApp (Baileys) + Telegram (GramJS) + radares de afiliados + filas de envio; `wa-envio/` (Go) | Railway (2 serviços) | `baileys-server-production-ebfe.up.railway.app` | **ESM** |
| `gestor-cdv` (ex-`gerador-cdv`) | Painel de Gestão CDV (ofertas, emissões, alertas, campanhas, reentrada, grupos, config) | GitHub Pages | `davileles.github.io/gestor-cdv` (o antigo `/gerador-cdv/` dá 404) | HTML único |
| `concierge` | Painel do Concierge Estratégico + portal do cliente + cadastro + DS-160 + `lembrete-voo.js` | GitHub Pages (`pages.yml`) | `concierge.clubedoviajante.com.br` | HTML único |
| `roteiros` | Páginas de roteiro publicadas (clientes do concierge e membros) | GitHub Pages | `roteiros.clubedoviajante.com.br` | estático |
| `dados` (**privado**) | Todos os dados sensíveis/persistentes (CDV, TSP, concierge) | — | — | JSON |
| `tudo-sobre-promos` | Painel de gestão Tica Promos/TSP + coletor de comissões | GitHub Pages | `gestao.ticapromos.com.br` | HTML único |
| `tica-grupos` (ex-`davileles-grupos`) | Landings de entrada nos grupos TSP (geral + nichos) | GitHub Pages | `grupos.ticapromos.com.br` | estático |
| `tica-site` | Site público de ofertas | GitHub Pages | `ticapromos.com.br` | estático |
| `tsp-site` | Site público antigo (mesmo conteúdo) | GitHub Pages | `www.tudosobrepromos.com` (domínio não será renovado; vence out/2026) | estático |
| `davileles-site` | Espelho "Promos do Davi" | GitHub Pages | `davileles.com` (guarda-chuva em aposentadoria) | estático |
| `teamrausch` | Sistema do estúdio (Wellhub, agenda, totem, TV, mensagens) — `app/` + `whatsapp/` | Railway (2 serviços) | `app.teamrausch.com.br` (via Cloudflare) · `appteamrausch-production.up.railway.app` | CommonJS |
| `financas` | App de finanças da família + proxy de IA próprio | GitHub Pages + Railway (`proxy/`) | `davileles.github.io/financas` | ESM (proxy) |
| `castanheiras` | Gestão de contas do condomínio Edifício Castanheiras | GitHub Pages + Railway (`api/`) | `davileles.github.io/castanheiras` · `castanheiras-production.up.railway.app` | CommonJS |
| `castanheiras-dados` (**privado**) | `dados.json` + comprovantes do condomínio | — | — | JSON |

Nomes antigos que ainda funcionam só por redirect (não depender deles): `gerador-cdv`→`gestor-cdv`, `davileles-grupos`→`tica-grupos`, `cdv-tsp-dados`→`dados`.

---

## 2. Arquitetura

```
Membro ── painel.clubedoviajante.com.br (painel-cdv/index.html)
                                   │
gestor-cdv · concierge · tudo-sobre-promos · roteiros · baileys-server
                                   │
                    PROXY CDV (painel-cdv/index.js, Railway)
                    ├─ GitHub API → painel-cdv (JSON públicos)
                    │             → davileles/dados (sensíveis, tsp/, concierge/, castanheiras/)
                    │             → concierge (reservas, viagens, cfg…) · roteiros (páginas)
                    ├─ encurtador ir.clubedoviajante.com.br / distribuidor ir.ticapromos.com.br
                    └─ BAILEYS_URL → baileys-server
                                   │
                    BAILEYS-SERVER (Railway)
                    ├─ WhatsApp: conta principal (Baileys) → leitura + DM + reserva
                    ├─ wa-envio (Go/whatsmeow, serviço separado) → envio em grupo de tico-02/03
                    ├─ Telegram: GramJS (fonte de cupons) + 3 bots (TSP, Passagens CDV, Ofertas CDV)
                    ├─ radares Amazon/ML/Shopee/Magalu/Awin
                    ├─ sync-github → davileles/dados/tsp/ · feed-publico → tica-site, tsp-site
                    └─ agenda-actions → dispara workflows (cron do Actions é só fallback)

TeamRausch, financas e castanheiras são ISOLADOS (serviços, tokens e dados próprios).
```

**Regra de impacto:** antes de alterar/remover rota do proxy (`painel-cdv/index.js`), verificar consumidores em `gestor-cdv`, `concierge`, `tudo-sobre-promos`, `baileys-server`, `roteiros` (páginas publicadas), `concierge/lembrete-voo.js` e `painel-cdv/index.html`. Rotas do `baileys-server` são consumidas por `gestor-cdv`, `concierge` e `tudo-sobre-promos`.

---

## 3. Dados e segurança

- **`painel-cdv` e `concierge` são repos públicos** (servem o Pages). Dado pessoal **nunca** vive no `painel-cdv`.
- O proxy decide o repo de cada arquivo (`repoDoArquivo`):
  - `tsp/*`, `castanheiras/*` → `GITHUB_REPO_TSP` (padrão `davileles/dados`)
  - `ARQUIVOS_SENSIVEIS` (`membros`, `perfis`, `cartoes`, `assinaturas`, `desejos`, `campanhas`, `roteiros-membros`, `hubla-webhooks-log`) → `GITHUB_REPO_DADOS`
  - resto → `GITHUB_REPO` (painel-cdv)
  - concierge: `concierge/clientes*.json`, `concierge/ds160.json` → `davileles/dados`; reservas/viagens/cfg/modelos/agendamentos/arquivos → repo `concierge`.
- **Dois "cartões":** `cartoes.json` = cartões **dos membros** (sensível, repo dados). `cartoes-catalogo.json` = catálogo público de cartões de crédito (rotas `/catalogo-cartoes`).
- **Modo dev:** `?env=dev` no front liga `IS_DEV` → header `x-cdv-env: dev` → o proxy lê/grava `X-dev.json` e prefixa commit com `[DEV]`.
- **Escrita concorrente:** `ofertas*.json` e `passagens.json` são escritos pelo proxy e pelo Actions ao mesmo tempo → usar `reconciliar-estado.js` ou Contents API com SHA fresco; nunca `pull --rebase` ingênuo em cima de dado.
- Trocar `CONCIERGE_SESSION_SECRET` ou `GITHUB_TOKEN` do proxy derruba todas as sessões do concierge.

---

## 4. Repositórios em detalhe

### 4.1 `painel-cdv`

**Arquivos**
- `index.js` — proxy Express (CommonJS; `express ^4.18`, `node-fetch ^2`), ~9,4k linhas.
- `index.html` — painel do membro (~10,8k linhas). `CNAME` = `painel.clubedoviajante.com.br`.
- `cdv-redesign.css/.js` — camada visual (tema claro padrão, barra inferior no celular, ⌘K, `window.CDV_DENSIDADE=false` desliga densidade).
- `iata.js` — base gerada de ~4.9k aeroportos (fora do guarda de regressão).
- `transferencia-deducao.js`, `passagens-datas.js`, `passagens-escopo.js` — módulos do proxy. **`transferencia-deducao.js` tem cópia espelhada em `gestor-cdv/index.html`: mudar um exige mudar o outro.**
- Coletores/scripts do Actions: `coletar.js`, `coletar-inter.js`, `coletar-meliuz.js`, `coletar-topcashback.js`, `coletar-radar.js`, `coletar-cartoes.js`, `catalogo-meliuz.js`, `resumo-diario.js`, `arquivar-passagens.js`, `reconciliar-estado.js`, `mensagem-radar.js` (kill switch `AUTO_PUBLICAR_VARIACOES=false`), `alerta-operador.js` (kill switch `ALERTAS_OPERADOR=false`).
- `scripts/guardas.mjs`, `scripts/cdv_commit.py`, `valida_catalogo.py`, `PIPELINE.md` (pesquisa de salas VIP), `diag.html`.
- JSONs públicos: `milhas.json`, `historico.json` (~6 MB), `ofertas*.json`, `alertas.json`, `variacoes-notificadas.json`, `historico-transferencias.json`, `validades-livelo.json`, `saude-coleta.json`, `passagens.json` (janela quente) + `passagens-historico-{ANO}-S{1|2}.json` + index, `links.json` (encurtador), `cliques.json`, `cartoes-catalogo.json` + `cartoes-alvos/fontes/fontes-manuais/captura-pendente.json`, `bandeiras.json`, `lounges-db.json` (274 salas / 113 aeroportos), `meliuz-lojas.json`, `topcashback-lojas.json`.

**Variáveis de ambiente (Railway, serviço proxy)**
`PORT`, `GITHUB_TOKEN` (inclui Actions:write para disparar `lembrete-voo.yml` no concierge), `GITHUB_REPO`, `GITHUB_REPO_DADOS`, `GITHUB_REPO_TSP`, `CONCIERGE_SESSION_SECRET`, `HUBLA_TOKEN`, `RESEND_API_KEY` (sem ela, OTP só no log `[OTP-DEV]`), `ANTHROPIC_API_KEY`, `BAILEYS_URL`, `TSP_TENANT_SECRET` (**igual** ao do baileys-server), `TSP_APPS_SCRIPT` (planilha TSP), `CAMPANHAS_KEY` (header `X-CDV-Op`; sem ela campanhas → 503), `GG_HOSTS`, `GG_HOME`, `GG_EMERGENCIA`, `RASTREIO_FALLBACK`, `MELIUZ_MZSYNC`, `MELIUZ_MZSYNC_R`.

**Autenticação**
- CORS `*`; headers aceitos: `Content-Type, X-TSP-Token, X-CDV-Env, X-CDV-Op, X-CDV-Auth, X-CDV-Servico`; body até 20 MB.
- Membros: OTP por e-mail (`/membros/enviar-codigo` → `/membros/verificar-codigo`, TTL 10 min, em memória); `/membros/verificar?email=` checa `status==='ativo'` em `membros.json`. Onboarding/saída via webhook Hubla (`/webhook/hubla-membros`).
- Admin: `/admin/enviar-codigo` + `/admin/verificar-codigo` com `app: tsp|concierge`; allowlists `ADMIN_EMAILS` / `ADMIN_EMAILS_APP`; operadores TSP em `tsp/tenants.json` (token 7 dias); concierge recebe token de 12 h.
- `/concierge/*`: exige `X-CDV-Auth` (sessão HMAC, revalida allowlist) ou `X-CDV-Servico` (chave de serviço usada pelo `lembrete-voo.js`). Rotas públicas: `POST cadastro`, `POST ds160`, `GET portal`, `GET portal/tema`, `GET alertas`, `POST alerta/disparar`.
- Castanheiras via proxy: allowlist dentro de `castanheiras/dados.json` (hoje o app usa a própria API — ver 4.12).

**Hosts tratados por `req.hostname`**
- `ir.clubedoviajante.com.br/<slug>` → redirect com UTM de `links.json` (13 slugs de programas); `?o=` origem; `?u=` deep link só em domínio do slug; bots de preview recebem página de prévia; slug desconhecido → fallback. Slugs reservados: `ir, ir-stats, g, gg, ping, health, fetch, parceiros, bandeiras, links`.
- **Busca preenchida atrás do link mascarado** (desde 28/10/2026, `painel-cdv/busca-links.js`): `ir.clubedoviajante.com.br/<slug>?bo=CNF&bd=GRU&bi=AAAA-MM-DD[&bv=AAAA-MM-DD][&bc=eco|exec][&ba=1]` abre a pesquisa do programa já preenchida (rota, datas, cabine, 1 adulto) **com os params de afiliado de `links.json` aplicados por cima** — mesmos formatos de URL do bloco `bv*` da aba Buscar voos (mudou um, muda o outro). Slugs com builder: `azul`, `azul-mundo`, `latam`, `smiles`; os demais ignoram os parâmetros e vão ao destino padrão. A query da pesquisa é preservada em texto (sem `%5B`/`%2F`) e o parâmetro funcional vence o de campanha de mesmo nome (LATAM: `origin=CNF` fica, `origin=all` não entra). Quem monta: `buscaDaEmissao` + `linkPrograma` (`PROGRAMAS_COM_BUSCA`) no `baileys-server`, nas mensagens de emissão dos grupos (primeira ida, última volta ≥ ida; cidade fora da tabela IATA = link padrão). A aba Emissão do `gestor-cdv` ainda gera só o link padrão.
- Compra bonificada de parceiro único (Tier 1, `tier1:true`): link sai como `ir.clubedoviajante.com.br/cb-<parceiro>?u=<link>&o=of-<programa>` para medir cliques por parceiro em `cliques.json`. Slugs `cb-*` não ficam em `links.json`: o proxy usa a config virtual de `link-parceiro.js` (lista `DOMINIOS_CB`; fora dela → painel; herda params de `smiles/azul/latam` no domínio deles). Montado em `mensagem-radar.js` (auto), `montarMensagemRadar` do proxy e do `gestor-cdv/index.html` (espelho de `link-parceiro.js`).
- `GG_HOSTS` (padrão `ir.ticapromos.com.br, grupo.ticapromos.com.br, grupo.tudosobrepromos.com, ir.tudosobrepromos.com`):
  - `/<slug>` → distribuidor de grupos (= `/g/<slug>`, rodízio de vagas, teto `GG_LIMITE_PADRAO=1010`, `GG_TETO_WA=1024`).
  - `/<loja>/<cod5>-<grupo>` → link rastreado TSP (cache → baileys `/links-rastreio/:codigo` → shard `tsp/links_rastreio_<dia>.json`; prefixo `z` = link fixo).
  - **A ordem de `GG_HOSTS` importa** (o 1º é o exibido) e **não se remove host antigo** (derruba anúncio no ar).
- Classificação de clique (`classificarTrafego`): `preview`, `meta` (faixas IP AS32934), `robo`, `humano` — nada é bloqueado, só não conta. `GET /links/vigia`.
- Clique **nunca** toca GitHub/Baileys na hora: vai para buffer e flush periódico.

**Rotas por domínio (resumo)**
- Infra: `/ping`, `/health`, `/fetch`, `/fetch-oferta` (whitelist de domínios).
- Encurtador/links: `/ir/:slug`, `/ir-stats`, `/links/vigia`, `/links-stats`, `/l/:loja/:cod-:g`, flushes.
- Distribuidor: `/g/:slug`, `/gg/{cliques,links,saude,vagas,grupos-ativos}`, `POST /gg/{links,links/excluir,convite,sync,validar,flush}` (`tsp/grupos-links.json`; guarda anti-destruição impede memória vazia sobrescrever remoto).
- Cashback: `/inter/gift-cards`, `/meliuz/*`, `/topcashback/cashback`.
- Alertas/ofertas: `/alerta`, `/alertas/operador`, `/ofertas/{pendentes,aprovar,aprovar-e-enviar,rejeitar,rejeitar-todas,enviar,publicar,mensagem/:id}`.
- Passagens: `/passagens/{registrar,excluir,listar,comportamento,panorama}`.
- Membros e dados do membro: `/membros/*`, `/perfis/*`, `/milhas/*`, `/cartoes/*`, `/assinaturas/*`, `/compras/desejos{,/aviso}`.
- **Notas fiscais — NFS-e Nacional** (desde 18/11/2026, `notas-fiscais.js` + `nfse.js`, dependência `node-forge`): emite as NFS-e da Tudo Sobre Milhas Curso Online direto no Emissor Nacional (Sefin Nacional, API com mTLS), sem o eNotas. Certificado A1 em env **`NFSE_CERT_PFX`** (o .pfx em base64) + **`NFSE_CERT_SENHA`** (opcional `NFSE_TLS_CA` = PEM extra para o TLS do servidor; `NFSE_AUTOTESTE=1` emite uma nota de teste em homologação 70 s após o boot e escreve o resultado no log). DPS leiaute 1.00 escrita já na forma canônica e assinada RSA-SHA1/C14N (mesmo formato das notas que o eNotas emitia; série padrão `900` para não colidir com a série 1 do eNotas; número reservado e gravado **antes** do envio; envio sem resposta = `verificar`, conferido por `GET /dps/{id}` antes de reenviar). Dados em `notas-fiscais.json` (repo de dados, `ARQUIVOS_SENSIVEIS`): `config` (modo `desligado|homologacao|producao`, `emitirDesde`, `diasEspera` 7, `serie`, `competencia` `emissao|pagamento`, `produtoPadrao`, `loteMax`), `empresa`, `produtos` fiscais (código nacional, municipal, NBS, descrição com `{produto}`/`{oferta}`, informação complementar), `ofertas` (só as **exceções** oferta da Hubla → produto fiscal; sem exceção vale `config.produtoPadrao`), `contadores`, `notas` (produção, com o XML autorizado em gzip) e `testes` (homologação). Fila: a cada 30 min lê as faturas pela API da Hubla (`faturasDesde` em `hubla-assinaturas.js`); fatura paga a partir de `emitirDesde` vira nota `pendente` com data prevista = pagamento + `diasEspera` (fim do prazo de desistência); reembolsada antes = `venda_reembolsada`; reembolsada depois de emitida = aviso para cancelar no Emissor Nacional. Valor = total pago pelo aluno (com juros do parcelamento), descrição = nome do produto na Hubla, tomador = pagador (CPF, nome, e-mail, telefone; **sem endereço** — o eNotas punha o endereço da Hubla). Só em `producao` as vencidas saem sozinhas; em `homologacao` a fila é montada e só sai teste pelo botão. Rotas (`X-CDV-Op`): `GET /notas/estado`, `POST /notas/{config,rodar,emitir,teste,avulsa,situacao}`, `GET /notas/arquivo/:id/{xml|pdf}` (PDF = DANFSe baixado do ADN na hora), `GET /notas/certificado`. Cancelamento pelo evento e101101 (`cancelar` em `nfse.js`, `POST /notas/cancelar {id, teste?, motivo 1|2|9, justificativa ≥15}`; XML do evento guardado, `GET /notas/arquivo/:id/evento`); venda reembolsada integralmente na Hubla depois da nota emitida (`refunded`/`chargeback`/`canceled`) é cancelada sozinha em produção (motivo 2, até 3 tentativas, `config.cancelarReembolso`, padrão ligado): **na hora** pelo webhook da Hubla (`/webhook/hubla-assinaturas` chama `aoEventoHubla` em todo evento `invoice.*` — fatura que deixou de estar paga tira da fila a nota ainda não emitida ou cancela a emitida) e, se o webhook falhar, na rodada de 30 min pela API; reembolso parcial só fica marcado para conferir. "Já cancelei no portal" só marca. Aba **📄 Notas fiscais** do `gestor-cdv`.
- IA: `/ia/{extrair-reserva,reclamacao,roteiro-chat,roteiro-extrair}` (modelo `claude-sonnet-4-6`).
- Concierge: `/concierge/{reservas,viagens,demandas,clientes,clientes-perfil,ds160,cfg,modelos,msgs-enviadas}` (GET/POST), `cadastro`, `ds160/status`, `pendentes{,/aprovar}`, `portal{,/tema}`, `alerta` (POST/DELETE), `alertas`, `alerta/disparar`, `lembretes/checar`, `agendamento` (POST/DELETE), `agendamentos{,/checar}`, `arquivo{,/:reservaId,/:reservaId/:idx}`.
- Roteiros: `/roteiros/{publicar,meus,dados,doc-upload,doc-meta}`.
- Parceiros/lounges/cartões: `/parceiros*`, `/lounges/{buscar,sala,aeroportos}`, `/catalogo-cartoes*`, `/bandeiras`.
- TSP/afiliados: `/tsp/planilha?sheet=` (Apps Script lido **pelo proxy** — direto dá 404 com Chrome multi-conta), `/afiliados/{comissoes,descobertas,rastreio}`.
- Campanhas: `/campanhas{,/ativa,/status,/excluir,/contato,/midia,/midia/:arquivo}`.
- Castanheiras: `/castanheiras/{login,dados,acessos}`.
- **Balcão do CDV** (desde 17/11/2026, `balcao.js` + página `balcao/index.html` = `painel.clubedoviajante.com.br/balcao/`): formulário público de verificação (dados, PIX, 5 documentos, LGPD) → `POST /balcao/verificacao`; registros em `davileles/dados/balcao/verificacoes.json` e arquivos em `balcao/arquivos/<id>/` (251 verificados da planilha antiga do Google Forms importados como `aprovado`, `origem:'forms'`, documentos como link do Drive). Situação por pessoa = CPF (decisão mais recente vale; `situacaoPorCpf`). Vínculo com o WhatsApp (`vincular`, no boot e de 12 em 12 h): telefone/e-mail do formulário, CPF → pagador das faturas da Hubla (`pagadoresPorDocumento` em `hubla-assinaturas.js`, só em memória), e-mail → telefone na Hubla e telefones manuais. **Nome não vincula sozinho**: vira `sugestoes` (até 3 pessoas da Hubla com o mesmo 1º nome + mais um nome em comum), aceitas/recusadas no gestor (`POST /balcao/verificacoes/sugestao {id, telefone, aceitar}`; recusadas em `sugestoesRecusadas`); telefone com sugestão aberta conta como `verificacao_pendente` (não sai do grupo). Se a leitura das faturas falhar (ex.: `HUBLA_API_KEY` inválida → 401), o vínculo por CPF já gravado é mantido e a leitura é tentada de novo em 15 min — em 17/11/2026 uma leitura sem faturas apagou 228 vínculos e o Tico tirou verificados do grupo. **Grupo do Balcão** (papel `balcao` de `grupos-clube.json` ou nome com "balcão"): `auditar` recebe `balcao {jids, aprovados, pendentes}` e quem teria direito sem verificação aprovada vira `nao_verificado` (sai pelo Tico: quem entra sem verificação sai na hora, como o invasor; quem já estava entra na fila da rodada — `esperaVerificacaoH`, padrão 0 = sem espera, com `balcaoExigirVerificacao` ligado em `grupos-remocao.json`; vistos `nv|jid|chave`) ou `verificacao_pendente` (aguardando análise, nunca sai). Rotas (`X-CDV-Op`): `GET /balcao/verificacoes`, `GET /balcao/arquivo/:id/:campo`, `POST /balcao/verificacoes/{status,telefone}`, `POST /balcao/vincular`, `GET /balcao/grupo`; pública só `GET /balcao/resumo` (contagens). Tela **🔐 Balcão** no `gestor-cdv`.

**Workers internos do proxy (`setInterval`)**
flush de cliques (10 min), `ggSincronizar` + validação de convites (4 min / 6 h), flush gg (2 min), cliques de convite e de links (5 min, `tsp/cliques_*_<dia>.json`), `checarLembretes` (10 min), `checarAgendamentos` do concierge (5 min, retenção 7 d, até 5 tentativas), `dispararLembreteVoo` (30 min → `workflow_dispatch` do `concierge/lembrete-voo.yml`).

**Painel do membro (`index.html`)**
- Abas: `inicio, comparador, radar, passagens, buscavoos, mapa, milhas, lounges, calculadoras, reclamacoes, roteiros, cartoes`. **Buscar Voos** (`tab-buscavoos`, desde 20/10/2026): o mesmo gerador de links de pesquisa (Azul, LATAM Pass, Smiles; GOL em dinheiro; opção Ambos) do `gestor-cdv` — bloco `bv*` espelhado em `gestor-cdv/index.html` e `concierge/index.html`, com CSS próprio escopado em `#tab-buscavoos`; só gera links, não consulta os sites.
- **Gestão de Milhas liberada para todo membro logado** (FIFO de custo, assinaturas recorrentes, transferências).
- `DEV_EMAILS` + `devAcesso()` restringem **só** a sub-aba Admin do Comparador de Cartões (`ct-sub-admin`, `ctGerarAnalise`, `ctExtrairFila`) e abas de dev.
- Sessão em `localStorage['cdv_auth']` (7 dias). `_BASE` fixo no proxy de produção. Chart.js 4.4.1, Montserrat, Phosphor.
- `PROGRAMS[].cashback:true` exclui o programa da disputa de "melhor opção".

**Workflows**
| Workflow | Gatilho | Faz |
|---|---|---|
| `coletar-historico.yml` | cron 3/3h (fallback; disparo real de hora em hora pelo `agenda-actions.js` do baileys) | `coletar.js`, `coletar-inter.js`; Méliuz/TopCashback só nas janelas; commit com `reconciliar-estado.js` (até 5 tentativas) |
| `radar-ofertas.yml` | 3/3h | `coletar-radar.js` (RSS → IA → `ofertas-pendentes.json`) |
| `resumo-diario.yml` | seg–sex (fallback; real 18h05 SP pelo baileys) | agenda resumo 20h SP em `cdv_ofertas`/`cdv_emissao` |
| `arquivar-passagens.yml` | diário 04:00 UTC | arquiva em shards semestrais (grava o shard **antes** de reduzir `passagens.json`) |
| `catalogo-meliuz.yml` | seg | `meliuz-lojas.json` |
| `coletar-cartoes.yml` | seg + dispatch com parâmetros | catálogo de cartões + `valida_catalogo.py --corrigir` |
| `guardas.yml` / `guardas-lib.yml` | push/PR | guardas (seção 0) |
Cron do GitHub está degradado (atrasa 2–4 h): disparo real vem do Railway; crons são fallback e os jobs são idempotentes.

**Catálogo de cartões (`cartoes-catalogo.json`)**
- Campo factual sem URL oficial é zerado (`valida_catalogo.py`, espelhado no `coletar-cartoes.js`). Procedência por campo.
- Normalização de `emissor`: Banco Bradesco S.A.→Bradesco; BTG Pactual S.A.→BTG Pactual; BRB/BRBCARD→BRB; Caixa Econômica Federal→CAIXA; variantes Itaú→Itaú; Sicoob→Sicoob; variantes Unicred/null→Unicred; Banco Inter S.A.→Banco Inter; Santander→Santander; XP→XP; Banestes→Banestes.

**Salas VIP (`PIPELINE.md`)**: fontes autoritativas DragonPass, Priority Pass, LoungeKey (Visa Airport Companion = DragonPass); LoungePair/LoungeReview só enriquecem; nome limpo sem data/status; nunca listar DragonPass via Google.

---

### 4.2 `baileys-server`

**Base**
- `package.json`: `"type":"module"` (**ESM — `require()` é inválido**), node ≥20, `start: node --require ./suppress-noise.cjs server.js`. `@whiskeysockets/baileys` **7.0.0-rc14 fixo**, `telegram` (GramJS), express, cors, multer, pino 8, qrcode, sharp (import dinâmico).
- `railway.json`: `numReplicas: 1`, `overlapSeconds: 0` (duas instâncias = loop 440), `drainingSeconds: 25`, volume `/app/sessao`, **sem healthcheck de propósito**.
- `server.js` (~21,9k linhas, 1,1 MB): monólito. Tem `RUNBOOK.md` (operação/incidente).

**Módulos**: `radar-amazon.js` (Creators API + estado compartilhado do radar: trilhas, destinos, cupons, templates, vitrine, listas, escala de números `turnosTsp/contaDoTurno/numerosGrupo/contaDoGrupo`), `radar-ml.js` (OAuth, token em `sessao/ml_token.json`), `radar-shopee.js` (GraphQL SHA256), `radar-magalu.js` (só converte link; preço do texto → `precoDeReferencia:true`), `radar-awin.js` + `awin-feed.js` + `awin-ofertas.js`, `monitor-precos.js`, `preco-de.js`, `categorizador.js`, `config-tsp.js`, `config-cdv.js` (`PAPEIS_CDV=['config','aprovar','disparar','avisos']`), `estados-cdv.js` (aeroporto→UF e regra de inversão dos grupos por estado), `sync-github.js`, `feed-publico.js`, `links-rastreio.js`, `bot-tsp.js`, `bot-cdv-passagens.js`, `bot-cdv-ofertas.js`, `telegram-core.js`, `telegram-faxina.js`, `agenda-actions.js`, `insercao-ml-auto.js`, `matching-desejos.js`, `tenants.js`, `grupos-gestao-ui.js`, `suppress-noise.cjs` (**precisa ser .cjs**).

**`wa-envio/` (Go + whatsmeow)**
- Motor **só de transporte** para envio em grupo das contas secundárias (resolve "Aguardando mensagem" redistribuindo sender key). Serviço Railway separado: Root `wa-envio`, Watch Paths `/wa-envio/**`, volume `/data`.
- Env: `WA_ENVIO_TOKEN`, `PORT=8080`, `WA_LOG_NIVEL`, `QUARENTENA_H` (24 h após pareamento novo; 0 desliga), `LEITURA_URL`, `LEITURA_CONTAS`, `LOG_RETRY_GRUPOS`, `DATA_DIR`.
- No server.js: `WA_ENVIO_URL=http://wa-envio.railway.internal:8080`, `WA_ENVIO_TOKEN`, `WA_ENVIO_CONTAS` (CSV liga o motor por conta), `WA_ENVIO_GRUPOS`. O server.js só enfileira; timeout 115 s.
- Erro traz `fase`: `validacao|conexao|quarentena|preparo|upload|envio`. Antes do envio → cai no Baileys do mesmo número. **`fase: envio` (ambíguo) nunca é reenviado por outro número → outbox.**
- Leitura em sombra via `/interno/wa-leitura/{grupos,mensagens,participantes,comparacao}`.

**Contas WhatsApp (decisão de 17/09/2026)**
- `principal`: lê as passagens do CDV e as fontes do TSP (WhatsApp/Telegram), faz as funções base (DM, Hubla, campanhas, resolver JID) e é **reserva** quando outro número falha.
- `tico-02` e `tico-03`: **exclusivos para disparo em grupos** (via wa-envio). tico-02 não está nos grupos monitorados do CDV.
- Shield (remoção de golpistas) em modo PROTECT sai de tico-02/03, **nunca da principal** (`permitirPrincipal` desligado).
- `camp-*` (ex.: `camp-davi`, número pessoal que a base de ex-alunos já tem salvo — decisão de 29/09/2026): **exclusivo de campanha de DM**. `ehContaCampanha()` tira essas contas de toda escolha automática (substituta de disparo em grupo, reserva de leitura, `haContaDeDisparo`, executor de ação de admin). A campanha escolhe o número em `config.conta` (vazio = principal); com número `camp-*` o envio sai **só** por ele (nunca cai na principal; desconectado = campanha espera), o teto diário vai até 300 (principal segue travada em 25) e respostas recebidas nele marcam `respondido`.
- `paulo`: conta do heartbeat. Contas de tenant: `t-<tenant>-<apelido>`. Credenciais em `sessao/contas/<id>/`.
- Quem dispara: `contaDoGrupo` → `contaDoTurno` → `principal`; se cair, `enviarPorContaSubstituta`. CDV: `contaEnvioCdv()`.
- 16/09/2026 a principal foi bloqueada após usar a aba Reentrada (adicionar ex-aluno em grupos) — tratar ações em massa de grupo com cautela.
- **Inclusão de participante — trava obrigatória** (`POST /grupos-gestao/participante` com `add` e `POST /cdv/entrada/adicionar`): só entra quem mandou mensagem no privado de uma conta apta (principal/ticos) nos últimos 3 dias (`GM_CONTATO_JANELA_MS`; lista em `sessao/gm_contatos.json`, sobrevive a deploy), e **só essa conta inclui**. Sem isso: 412 `sem-mensagem` / `so-conta-campanha`, 503 `conta-desconectada`. Única exceção: número da casa (`_gmNumeroDaCasa` — conta pareada ou admin da Config do CDV). Quando o WhatsApp recusa a inclusão direta (403 privacidade / 408), o servidor manda o **convite particular** do grupo (`add_request` → mensagem `groupInvite`) na conversa da pessoa com a conta — estado `convite-enviado`; o link público do grupo é só último recurso e **não funciona para quem foi removido por um admin**. Conta que cai no meio da tarefa interrompe a tarefa (nenhuma outra conta assume). Toda queda de conta loga o motivo real e a última ação de grupo (`detalheDaQueda`).
- **Não retirar essa trava** (marcadores em `superficie.json`): ela saiu em 06/10/2026 e, na primeira reentrada seguinte (07/10), a principal tentou incluir uma ex-aluna que não a tinha salva — o WhatsApp respondeu 403 e 11 s depois revogou o aparelho conectado (401, novo pareamento). Mesmo gatilho do bloqueio de 16/09.

**Grupos**
- `GRUPOS` (getters): `tsp_cupons`, `cdv_ofertas`, `cdv_emissao`, `cdv_executiva`, `operador`.
- `ehGrupoTsp(jid)` é **allowlist** (operador, cupons, `radarDestinos()`, destinos das trilhas) — na dúvida não marca. Controla marca d'água e links rastreados. `ehGrupoCdv()` bloqueia marca por redundância.
- Grupo do operador (`GRUPOS.operador`): **só alertas graves** (avisos de entrega suspeita e de lista concluída foram retirados).
- Toda emissão em **executiva** publicada no grupo Emissões CDV deve ser **replicada** no grupo "Emissões em executiva - CDV".
- **Grupos por estado** (desde 06/10/2026, `estados-cdv.js` + seção `estados` do `config-cdv.js`, editável na aba Config do gestor): toda emissão do grupo Emissões CDV (inclusive executiva e pagante) sai também, com o texto idêntico, no(s) grupo(s) do **estado de origem**; e, se for ida e volta, sai **invertida** no grupo do **estado de destino** (BH→SP vira SP→BH, ida↔volta trocadas, mensagem regerada por `formatarMensagemCDV` para o link de busca sair no sentido certo). **Doméstico** (as duas pontas no Brasil): inverte sempre, com as datas trocadas inteiras, mesmo que a volta caia antes da ida (cada trecho se emite separado — decisão de 06/10/2026). **Internacional**: só inverte se as datas fecharem, e a invertida mostra só as combinações possíveis. Não inverte: só-ida, tarifa pagante, datas ilegíveis, mesmo estado, sem programa/cia. Exterior não tem estado (BH→Lisboa só MG; Lisboa→BH invertida em MG). Gancho único `copiarDerivadasEmissao` (executiva → estados), pausa de 25 s entre cópias, nenhuma cópia grava `passagens.json`. Prévia sem envio: `POST /cdv/estados/simular {dados}`.

**Saída (camadas, não quebrar)**
1. `saidaSerializada()` — nunca dois `sendMessage` simultâneos; `_saidasEmVoo` adia reconexão (teto 2 min).
2. Portão de publicação global (`comPortaoDePublicacao`) — uma publicação por vez, intervalo aleatório 45–75 s; só `opcoes.semPortao` escapa.
3. `msEntreGrupos` entre destinos.
4. Outbox `sessao/outbox_falhas.json` (backoff 1–30 min, TTL 6 h, 12 tentativas).
5. Janela 8h–21h SP no worker da fila; listas passam pelo portão.

**Variáveis de ambiente principais**
- Núcleo: `PORT`, `ANTHROPIC_API_KEY`, `GITHUB_TOKEN`, `GITHUB_REPO_DADOS` (padrão no código ainda `davileles/cdv-tsp-dados` → funciona por redirect; ideal `davileles/dados`), `GITHUB_PASTA_DADOS` (`tsp`), `GITHUB_REPO_PUBLICO` (`davileles/tsp-site,davileles/tica-site`), `HUBLA_TOKEN`, `RESEND_API_KEY`, `ALERTA_EMAIL`, `CAMPANHAS_KEY`, `TSP_TENANT_SECRET`.
- Telegram: `TG_API_ID`, `TG_API_HASH`, `TG_GRUPO` (canais-fonte de cupom, ex. `@juaocupons`, `@fadadoscupons`), `TG_CANAIS_IGNORADOS`, `TG_FAXINA_DIARIA`, `TELEGRAM_BOT_{TOKEN,SECRET,ADMINS}`, `TELEGRAM_BOT_PASSAGENS_*`, `TELEGRAM_BOT_OFERTAS_*`, `OFERTAS_POLL_MIN`, `BOT_TSP_URL`.
- Flags (padrão): `AUTO_ENVIO_CUPOM` (sombra: off|sombra|on), `AUTO_ENVIO_OFERTA` (off), `AUTO_ENVIO_ALERTA` (on), `GATE_ASSIMETRICO`, `PISO_AUTO_ALERTA`; config do painel `autoEnvio.*` tem precedência.
- ML: `ML_SO_API=1` (nenhuma leitura de página pública do ML; só API oficial; sonda diária `ML_SONDA_PAGINA_H=24`), `ML_SOCIAL`, `CUPONS_ML_PAUSADO`, `CUPONS_ML_INSERCAO_AUTO` + `CUPONS_ML_AUTO_{INTERVALO_MIN,JANELA,TETO_DIA}`.
- Amazon `AMZ_*`, Awin `AWIN_*` (`AWIN_OFERTAS` off|fila|on), `MAGALU_PRECO_TTL_H`.
- `MARCA_DAGUA` (1; `@TICAPROMOS` em imagens só de grupos TSP — é path vetorial, trocar texto = gerar novo path), `RASTREIO_LINKS`, `RASTREIO_BASE` (`https://ir.ticapromos.com.br`), `MATCH_DESEJOS`, `AGENDA_ACTIONS`, `SURDEZ_EXIT`, `PUBLICACAO_SILENCIO_MIN`, `HEARTBEAT_*`, `RESUMO_MANHA_HM` (07:55), `RESUMO_DIARIO_HORA`, `OUTBOX_TTL_H`, `LISTA_JANELAS`, `MEMBROS_TETO`, `RODIZIO_VAGAS_MIN`, `TRAFEGO_*`, `FAXINA_*`, `ENVIADAS_MAX_MB`.
- Credenciais editáveis no painel (`config_tsp.json` → `aplicarCredenciais()` injeta em `process.env`, **prioridade sobre a env do Railway**): `AWIN_*`, `SHOPEE_*`, `ML_*`, `AMZ_*`, `MAGALU_LOJA`, `ANTHROPIC_API_KEY`, `TG_API_*`, `GITHUB_TOKEN`, `GITHUB_REPO_DADOS`. `estadoCredenciais` nunca devolve o valor.

**Rotas (252; 193 obrigatórias em `superficie.json`)** — tenant por token (`X-TSP-Token`/`?tsp_token=`); sem token = `tsp`; **token inválido = 401, nunca cai na raiz**.
- Saúde/sessão: `/`, `/status`, `/health`, `/painel`, `/painel-json`, `/qr`, `/pair`, `/sessao/diagnostico`, `POST /reconectar|reset-sessao|reset-sessao-completo|reset-sender-keys|renovar-identidade|curar-conflito`, `/manutencao/*`.
- Envio: `POST /enviar|enviar-imagem|enviar-arquivo|enviar-audio`.
- Contas: `/contas*`. Grupos: `/grupos*`, `/grupos/censo*`, `/grupos/membros/{eventos,hoje,ltv,permanencia,resumo,retencao,trafego}`, `/grupos-gestao/*`, `/gg/*`, `/monitor*`.
- Fila/aprovação: `/fila-envio*`, `/painel/*`, `/operacao/*`.
- Cupons: `/cupons/*`. Marketplace: `/mkt/*`, `/vitrine*`, `/listas*`, `/templates*`, `/tsp/*`, `/ml/*`, `/shopee/*`, `/magalu/*`, `/awin/*`.
- Monitor de preços: `/monitor-precos{,/config,/produtos,/curadoria,/dinheiro-na-mesa,/vereditos,/fila/:asin{,/publicar,/recusar},…}`.
- Reenvio/links: `/reenvio/candidatos`, `/links/repasse`, `/links-rastreio/*`, `/rastreio/*`.
- Shield: `/shield`, `/shield/config`, `/shield/grupo/:jid`, `/shield/falso-positivo/:id`.
- Alertas: `/alertas*`, `/alertas/travas` (trava só some quando a correção está no ar). Financeiro: `/financeiro/mensal`.
- CDV: `/cdv/*`, `/config-cdv*`, `/radar/*`, `/historico-seats*`, `/backfill-passagens`.
- Config/tenants/sync: `/config-tsp*`, `/tenants*`, `/sync*`, `/publico/{estado,publicar}`.
- Telegram: `/tg-auth*`, `/tg/*`, `/bots/diag`, webhooks `/bot-tsp/webhook/<SECRET>` etc.
- Hubla `POST /webhook/hubla`; campanhas `/campanha/*`; `/agendamentos*`; `/agenda-actions*`; `POST /api/claude` (proxy IA usado pelo gestor-cdv).

**Integrações**
- Proxy CDV fixo em `CDV_PROXY_URL` (server.js e `matching-desejos.js`): `/passagens/registrar`, `/ofertas/pendentes`, `/fetch-oferta`, `/gg/*`, `/links-stats`, `/afiliados/comissoes`, `/tsp/planilha?sheet=trafego`, `/campanhas/*`, `/compras/desejos*`.
- **Espelhos:** `PROGRAMAS_SLUG` e `IR_BASE` (`https://ir.clubedoviajante.com.br/`) devem ser iguais aos de `gestor-cdv/index.html`.
- `sync-github.js`: baixa no boot e faz push com debounce de 10 s para `dados/tsp/` (`cupons_base.json`, `vitrine.json`, `templates.json`, `listas.json`, `radar_config.json`, `config_tsp.json`, `config_cdv.json`, `awin_config.json`, `tenants.json`, `grupos_*`, `rastreio.json`, `categorias.json`…).
- `feed-publico.js`: publica `dados/feed.json` e `dados/cupons.json` em tica-site e tsp-site (debounce 10 min, varredura 30 min). Operação: `GET /publico/estado`, `POST /publico/publicar`.
- Disco `./sessao` (volume), sempre `escreverAtomico` (tmp + rename).

**Nunca faça (sessão WhatsApp)**
- **Nunca apagar `pre-key-*`, `creds.json`, `app-state-sync-*`** (Bad MAC permanente até novo QR). Só `session-*` e `sender-key-*` podem ser apagados — e `sender-key-<grupo>` anda junto com `sender-key-memory-<grupo>`.
- Erro 500 de stream nunca apaga sessão: só reconecta com backoff.
- Flush da sessão antes de qualquer `process.exit`.
- Nunca montar JID concatenando `@s.whatsapp.net` → usar `resolverJidWhatsApp`.
- `/reset-sessao-completo` só como último recurso. Nunca mudar `numReplicas`/`overlapSeconds`/healthcheck.
- Preservar os blocos de integração Telegram do server.js em qualquer edição.

---

### 4.3 `gestor-cdv` (Painel de Gestão CDV; ex-`gerador-cdv`)
- **Layout (desde 29/10/2026):** mesmo padrão do painel do membro — cabeçalho fixo (`.topo`: logo, status do servidor `#ws-bar`, tema) + menu lateral `#main-tabs` (`<nav>`, 228 px) com grupos Publicar / Filas / Análise / Ferramentas / Relacionamento / Administração; abaixo de 900 px vira gaveta (`toggleSidebar`, botão `#side-toggle` mostra a seção atual). Os ids `tab-*`/`panel-*` e `switchMain` não mudaram. Ícones Phosphor no sprite `#i-*` (símbolos tirados de `@phosphor-icons/core`, estilo regular) trocados pelo script do `<head>` **só** em menu, cabeçalho, botões e etiquetas (`ESCOPO`); texto de mensagem (prévias, cards da fila, campanhas) mantém o emoji, porque é o que vai para o WhatsApp. Emoji novo de interface: acrescentar ao mapa `M` e o `<symbol>` correspondente; `[data-emoji]` força manter emoji.
- `index.html` (~6,1k linhas) é o painel inteiro. `index.js` é **servidor Express legado** não usado em produção, mas protegido pelo `superficie.json` (≥360 linhas, 11 rotas): se for remover, remover junto do marcador e com `limpeza` na mensagem.
- Abas: ✈️ **Oferta** (Link/Texto/Arquivo → IA monta mensagem), 🎟️ **Emissão** (`tab-milhas`; IA extrai JSON de emissões; desde 09/12/2026 a mensagem gerada ganha o **selo de feriado** — 🏖️ no título e bloco `🏖️ *FERIADO DE …*` / `Ida … · Volta …` abaixo dele, aplicado antes do bloco de histórico — e o título combina com o mínimo histórico em `*🔥🏖️ … - bateu o mínimo histórico e tem data no feriado!*`; regra em `feriados-cdv.js`, script clássico `window.FeriadosCDV` carregado antes do script principal, **espelho de `baileys-server/feriados-cdv.js`** — mudou um, muda o outro; a aba Alertas recebe a mensagem já com selo do servidor), 🧾 **Assinaturas** (`tab-assin`; produtos excluídos na Hubla — `produtoExcluido` do proxy — ficam escondidos por padrão, caixinha "Mostrar produtos excluídos", e também em Regras de acesso, desde 11/11/2026; desde 29/10/2026: lê `GET /hubla/assinaturas` do proxy com a chave de operador; cartões Vencem em 30 dias / Venceram (60 dias) / Vigentes / Em teste / Renovação desligada / Todas, filtro por produto, busca e "só as que liberam o painel"; botão ⇅ Buscar na Hubla = `POST /hubla/assinaturas/sincronizar` com andamento por `/hubla/assinaturas/progresso`; mostra as divergências painel × Hubla da última busca; filtro de vários produtos + "Esconder vitalícios e acessos sem fatura" (escolha em `localStorage['cdv_assin_filtro']`); **mesma pessoa com várias assinaturas** (`asIndexarPessoas`, e-mail ou telefone): Vencem/Venceram/Renovação desligada escondem quem segue com outra assinatura ativa que termina depois — qualquer produto com prazo, mesmo produto ou uma que libera o painel, comparando todas as assinaturas da pessoa (e-mail e telefone juntos, desde 24/11/2026); só curso vitalício sem painel não conta; nos cards da pessoa, ativas primeiro (vence mais longe no topo) e encerradas depois — lista com **uma linha por pessoa** (cartões contam pessoas): as assinaturas que entraram na visão destacadas + as outras ativas, cada uma com situação, fim e renova/não renova; duplo clique (ou "histórico") abre `asHistorico` com todas as assinaturas e acessos da pessoa; cartão **Acesso gratuito** (desde 11/11/2026: assinaturas e acessos gratuitos ativos de todos os produtos, com oferta/turma quando a Hubla informa; desmarcar "Só o painel" para ver os outros produtos) e botão **⬇ CSV** (baixa a visão atual com os filtros); visão **Grupos × acesso** lê `GET /hubla/grupos-auditoria` e lista quem está nos grupos do CDV sem cadastro na Hubla, com acesso vencido ou cliente do concierge — só relatório; coluna **Assinatura atual / última** (`agColunaOferta`, desde 12/11/2026): assinaturas ativas da pessoa com oferta, vencimento e renova/não renova, ou, sem nenhuma ativa, a última encerrada com a data em que venceu e há quantos dias); visão **Entradas e retiradas** (desde 17/12/2026, bloco `er*`, `erCarregar`): lê `GET /hubla/entradas-retiradas?dias=7|14|30` do proxy (só leitura, não inclui nem remove) e mostra, por pessoa, pendentes de inclusão (conversa do Tico em andamento ou na fila), quem comprou no período e em que grupos com regra já está, quem está prestes a sair (fila do Tico, carência, vencendo sem renovação), quem foi retirado nos últimos 30 dias e quem tem direito e não está (grupos por estado são opcionais; Balcão sem verificação não conta), com busca e ⬇ CSV por seção; no card Retiradas, o bloco **Retirar um contato dos grupos** (desde 17/12/2026, `erManualConferir`/`erManualRetirar`, estado em `ER.manual`, elemento único `erManualEl` que só muda de lugar a cada `erRender`) faz a retirada manual: prévia por telefone (`POST /hubla/grupos-remocao/manual {telefone}`: grupos em que está, admin desmarcado, avisos), confirmação com os grupos marcados e motivo opcional (`confirmar:true`), andamento por `GET /hubla/grupos-remocao/manual/:id` a cada 10 s (para ao sair da visão, retoma ao voltar, desiste em 25 min) e, ao terminar, o resultado por grupo e a lista de Retirados atualizada (motivo "Retirada manual" + justificativa); o cartão Remoção pelo Tico (Grupos × acesso) tem o atalho "Retirar um contato específico" (`erManualIr`); visão **Exceções** (ex-"Acesso ao painel · Exceções", desde 11/11/2026): lista quem está ativo no painel sem assinatura vigente (`GET /hubla/painel/sem-assinatura`), botão "Retirar acesso de N" (`POST /hubla/painel/retirar-acesso`) e cadastro de exceções com justificativa obrigatória (`/hubla/painel/excecoes`) — exceção e admin nunca saem. **Exceções com oferta (desde 12/11/2026, lista única):** cada item de `painel-excecoes.json` = `{id, nome, email?, telefone?, ofertaId, ofertaNome, produtoId, produtoNome, fim? (AAAA-MM-DD, até o fim do dia SP), justificativa}` (e-mail ou telefone obrigatório). Com oferta, a pessoa ganha o que a oferta dá nas Regras de acesso: painel se a regra for `libera` (ou `prazo` com `fim`) e só os grupos marcados na oferta (`excecaoDaPainel`, `chavesExcecao` → Map chave→null|[ofertas], `excVale` em `hubla-grupos-auditoria.js`); sem oferta = acesso total (painel com e-mail + todos os grupos), como as antigas. Exceção vencida não vale. As antigas `excecoesTelefone` do `grupos-remocao.json` aparecem na lista com id `tel:<chave>` e saem de lá ao serem editadas/removidas; `POST /hubla/grupos-remocao/excecao` (compatibilidade) grava na lista única. `GET /hubla/painel/excecoes` devolve também `ofertas` (seletor) e `grupos`; `POST /hubla/painel/excecoes {id?,…}`; `POST /hubla/painel/excecoes/excluir {id}`. No gestor a visão chama **Exceções** e o "Não remover" do Tico abre esse cadastro. **Ajustes de cadastro (desde 12/11/2026):** para quem TEM assinatura, mas usa outro e-mail no painel ou outro telefone nos grupos (não é exceção: vale enquanto a assinatura da Hubla valer). `painel-excecoes.json` → `ajustes:[{id, nome, emailHubla, emailPainel?, telefone?, justificativa?}]`. O e-mail do painel herda a situação do e-mail da Hubla (`ajusteAliasPainel` em `painelSemAssinatura`; o webhook `aplicarAcessoMembroHubla` espelha ativação/desativação no `membros.json`, com `emailHubla` e `origem:'ajuste'`); o telefone novo entra na auditoria dos grupos (`telefonesExtras` em `auditar`). Rotas (`X-CDV-Op`): `GET /hubla/painel/ajustes` (com assinaturas ativas e `daPainel`), `POST /hubla/painel/ajustes` (ativa o e-mail do painel se a assinatura dá o painel), `POST /hubla/painel/ajustes/excluir {id}`. Cartão "Ajustes de cadastro" na visão Exceções do gestor; na lista "sem assinatura vigente", botão "É outro e-mail". **Nomes formatados (desde 12/11/2026):** `nomeProprio()` em `hubla-assinaturas.js` (primeira letra de cada nome maiúscula; da/de/do/das/dos/e minúsculas; II/III maiúsculas) nos nomes gravados da Hubla, no webhook, no login do membro e nas saídas de `/hubla/assinaturas`, auditoria, exceções e sem-assinatura (dado antigo é formatado na leitura).; visão **Regras de acesso** (desde 11/11/2026, bloco `ar*`; coluna **Tempo de acesso** desde 13/11/2026 — `arTempo`/`arMudarTempo`, salvo como `tempo` na oferta, ver painel-cdv): todas as ofertas de todos os produtos da Hubla agrupadas por produto, com pessoas com assinatura ativa, quantas já estão no painel e seletor Libera o painel / Não libera / Só com prazo; "Ver impacto" (`POST /hubla/regras-acesso/simular`) lista quem ganha e quem perde o direito, "Salvar regras" grava (`POST /hubla/regras-acesso`) e abre "Liberar quem tem direito…" (`POST /hubla/regras-acesso/aplicar`, prévia e depois confirmação). Desde 11/11/2026 cada oferta tem também a coluna **Grupos** (botão abre os grupos do CDV em ordem alfabética para marcar, com marcar/desmarcar todos e "copiar para as outras ofertas do produto"; salvo como `{regra, grupos}`) e o impacto mostra, por grupo com regra, quantos participantes ficam sem direito. A visão **Grupos × acesso** confere por grupo (situações vencido, sem direito, sem cadastro, concierge, exceção) e tem o cartão **Remoção pelo Tico** (bloco `rg*`: modo Desligada/Ligada/Sombra, carência, teto diário, "tirar também quem tem assinatura que não dá o grupo", "tirar quem não tem cadastro na Hubla" + espera em horas (desde 11/11/2026; candidato mostra "no grupo há Xh" e botão **Não remover**, que grava exceção por telefone com justificativa; lista "Ficam nos grupos" com Tirar exceção), estado/pausa com Retomar, lista de quem sairia e últimas remoções; rotas `/hubla/grupos-remocao*`). Desde 12/11/2026 há o cartão **Ex-clientes** (`asExPessoa`/`asExPassa`): pessoa — e-mail ou telefone, `asIndexarPessoas` — sem nenhuma assinatura ou acesso ativo em qualquer produto; saída = fim mais recente das encerradas; filtros "Saiu entre" e oferta (barra `#as-ex-filtros`, só nessa visão); "⬇ CSV de ex-clientes" (uma linha por pessoa) e "📣 Levar para Campanha" (guarda a lista em `window.CAMP_IMPORT_PENDENTE`, que o `campToggleImport` coloca no Importar lista da campanha aberta; colunas nome, telefone, email, produto = ofertas, dataFalha = saída, obs = produtos). Desde 12/11/2026 o cartão Vitalícios virou **Vitalício vendido** e **Vitalício concedido** (`vitalicioOrigem` do proxy; concedido inclui assinatura com prazo liberada como vitalícia — `acessoVitalicio`, que sai de "Vencem em 30 dias"); coluna Fim mostra o tipo (`asVitTexto`) e o CSV ganhou a coluna Vitalício. **Busca de aluno** (desde 12/11/2026, `asRenderBusca`/`asCasaBusca`): campo no topo da visão Assinaturas, por nome (sem acento, várias palavras), e-mail ou telefone (4+ dígitos, com ou sem 55); com texto, ignora cartão e filtros e mostra cada pessoa encontrada com todas as assinaturas e acessos (ativas primeiro); clicar num cartão limpa a busca; os cartões contam sem a busca. Desde 11/11/2026 a visão Assinaturas abre com "Só o painel" **desmarcado** (gestão global; o filtro é opcional), visão **Google Contatos** (desde 13/11/2026, `gcCarregar`: prévia de `GET /hubla/contatos` por sigla e último relatório do Apps Script de `painel-cdv/google-contatos/` — nomes que mudam, contatos criados, conflitos), 🔔 **Alertas** (fila do painel Baileys: aprovar/rejeitar/reformatar/reprocessar/mesclar/limpar), ✅ **Enviadas hoje**, 📊 **Dash Emissões** (desde 10/10/2026, `carregarDashEmissoes`: lê `/passagens/listar` — `?desde=` acima de 175 dias — com a whitelist de fontes da Enviadas hoje; filtros de período em chips (hoje, ontem, 7/15/30/90 dias, este mês, personalizado) e escopo; KPIs, barras por dia nacional × internacional, tabela por grupo e por programa. Nacional = as duas pontas com UF, pela tabela `DASH_AEROPORTOS` **espelhada de `baileys-server/estados-cdv.js`** (mudou lá, muda aqui). Grupo Emissões = todas; Executiva = cabine executiva; grupos por estado = **estimativa** pela regra de `planejarCopiasEstado` com a config atual, só a partir de 06/10/2026 — as cópias não ficam registradas), 📡 **Aprovar Ofertas**, 📣 **Campanha** (reescrita em 01/10/2026: três vistas — **lista** de campanhas agrupada por situação → **Preparar** (1. quem recebe, 2. o que recebe com prévia em balões do WhatsApp, 3. como envia com número, horários e ritmos prontos Cuidadoso/Normal/Rápido; os 12 campos ficam em "Ajustar manualmente") → **Acompanhar** (estado do motor via `GET /campanha/status` do baileys, KPIs, barra, lista na ordem de envio com filtros, próximo destacado, `respostaTexto` gravado pelo baileys ao marcar respondido). Um botão principal: Iniciar (salva antes se preciso) / Pausar / Retomar. Blocos texto/imagem/áudio — áudio .ogg/.opus sai como mensagem de voz (ptt), .m4a/.mp3 como arquivo; mídia em `dados/campanhas-midia/`, até 3 MB. Formato de `campanhas.json` inalterado; teto 25 na principal, até 300 em `camp-*`), 👥 **Reentrada**, 🔎 **Buscar voos** (desde 20/10/2026: origem/destino/datas/passageiros/cabine/pagamento → links de pesquisa de Azul Fidelidade, LATAM Pass e Smiles (em dinheiro, a Smiles dá lugar à GOL; pagamento **Ambos** mostra as duas listas, pontos e dinheiro); origem/destino com **autocomplete** por código ou cidade sobre o `iata.js` (cópia do `concierge/iata.js` no gestor; aeroportos de `BV_AERO_PRINCIPAIS` sobem na lista e `BV_APELIDOS` acrescenta nomes em português, ex. Confins, Lisboa, Londres; `BV_AERO_CIDADES` inclui os códigos de cidade SAO, RIO, BHZ, NYC, LON, PAR etc.; `BV_CIDADE_PT`/`BV_TRADUZ` põem a cidade em português (o resto do nome fica como na base) e `BV_AERO_EXTRAS` acrescenta aeroportos que faltam no `iata.js` (PRG, WAW, BUD, KEF, AUA, CUR, SJO, SXM, MLE…); o nome do aeroporto aparece dentro da caixa, ao lado do código; três letras que formam um código mostram só ele na lista); só no navegador, sem proxy; bloco `bv*` **espelhado em `concierge/index.html` e `painel-cdv/index.html`** — mudou um, muda os outros. Todos conferidos com links reais: Azul (`c[i].std=MM/DD/AAAA`, `cc=PTS|BRL`, passageiros `p[i].t=ADT|CHD|INF`), Smiles (datas em ms à meia-noite de Brasília, `cabin=ECONOMIC|BUSINESS`, `tripType` 1 ida e volta / 2 só ida) e GOL (`b2c.voegol.com.br/compra/busca-parceiros`, datas `DD-MM-AAAA`, `volta=` só em ida e volta). LATAM (`oferta-voos/`, datas `AAAA-MM-DD`, `inbound=null` em só ida, `trip=RT|OW`, `redemption=true|false`)), 🛡️ **Grupos** (carrega `SERVER/grupos-gestao/ui.js`), ⚙️ **Config** (contas, QR, admins, entrada em grupos, fila, **grupos por estado** com teste de roteamento).
- 💬 **Mensagens** (`tab-disparos`, bloco `dp*`, desde 28/11/2026; ex-"Mensagens enviadas"): conversas do Clube do Viajante no privado (boas-vindas, inclusão nos grupos, Balcão) — **alerta de preço do Tico não entra** (pede `tipo=balcao,boas-vindas,inclusao-cdv`). Desde 01/12/2026 (pedido do Davi): **uma linha por pessoa** (8 últimos dígitos do telefone), com última mensagem, quantidade, falhas e números que falaram; clicar abre a conversa em balões (nossas à direita com número, assunto e ✓/✕; as da pessoa à esquerda, linhas `dir:'recebida'` do log, registradas desde 01/12/2026). Filtros telefone, assunto, período e só conversas com falha. Lê `GET SERVER/disparos/pessoas` (`limite=2000`) com a chave de operador.
- 📈 **Anúncios** (`tab-anuncios`, grupo Análise, desde 15/12/2026): análise dos anúncios da Meta do @davileles. `anunciosAbrir()` carrega `CDV_PROXY/anuncios/ui.js` (`painel-cdv/anuncios-ui.js`, **a mesma tela do `tudo-sobre-promos`**: mudar lá muda nos dois) e os dados vêm de `GET /anuncios?painel=cdv` com a chave de operador. O Claude lê o Gerenciador de Anúncios e grava `dados/anuncios-meta.json`; não há coleta automática. Nenhum número vai neste repo (público).
- 📅 **Conteúdo 10x** (`tab-conteudo`, grupo Redes sociais): calendário de stories e feed do @davileles + banco de ideias. Desde 19/12/2026 a tela é servida pelo proxy (`painel-cdv/conteudo-ui.js` em `CDV_PROXY/redes/ui.js`, **a mesma do Tica Promos**: mudar lá muda nos dois); aqui fica só `C10_CONFIG` (perfil `cdv`, frentes, cores, feed seg/qua/sex, modos Stories/Feed/Ambos, Importar da página antiga) e `c10Abrir()`, chamado pelo `switchMain`. Dados em `dados/conteudo/` pelas rotas `/redes/*` (X-CDV-Op pelo wrapper de fetch). A biblioteca do editor de artes continua em `vendor/modern-screenshot.js`.
- 📄 **Notas fiscais** (`tab-notas`, bloco `nf*`, desde 18/11/2026): fila de notas da Hubla (pendentes com data prevista, com erro, verificar, emitidas com PDF/XML, reembolsadas, não emitir, canceladas), ações por nota (emitir agora — só em produção —, teste em homologação, trocar produto fiscal, corrigir tomador, não emitir, voltar para a fila, marcar como cancelada) (nota cancelada: "↻ Emitir de novo" com competência e valor ajustáveis — ver painel-cdv, "Notas fiscais"), **Nota avulsa** (tomador digitado: teste ou nota válida, ex. comissão de afiliados), **Testes** e **Configuração** (modo, emitir a partir de, dias de espera, competência, série, empresa, certificado, produtos fiscais e oferta da Hubla → produto fiscal). Tudo por `/notas/*` do proxy (ver painel-cdv, "Notas fiscais"). **Corte eNotas** (19/11/2026): filtro "Com o eNotas" (`antes_do_corte` = paga antes de "emitir a partir de", nunca emitida aqui) e aviso de reembolsos de vendas do eNotas para cancelar lá, com "✓ Já cancelei no eNotas" (`nfTransicaoHtml`, `POST /notas/transicao`). A **Empresa emissora** é cadastro único com a aba 🧾 Notas Fiscais do Tica Promos (19/11/2026; aviso e "última mudança" no cartão, `nf-e-sinc`). **Configuração com a mesma ordem e os mesmos cartões nos dois painéis** (19/11/2026, decisão do Davi): 1. Empresa emissora · 2. Certificado digital A1 · 3. Produtos fiscais (cartões, campos Nome, Tributação nacional, Código municipal, NBS, Descrição, Informação complementar; código com o significado embaixo — `NF_ITENS_LC116`/`NF_NBS`, espelhados em `NS2_ITENS_LC116`/`NS2_NBS` do `tudo-sobre-promos`) · 4. Emissão (Série da DPS e Competência primeiro; série 900 aqui × 70 no Tica) · 5. o que é só do painel (aqui: Ofertas da Hubla → produto fiscal). Mudou um, muda o outro. **Opções iguais nos dois painéis (19/11/2026):** produto fiscal = Nome, Tributação nacional, Código municipal, NBS, Alíquota do Simples (%), Tributação do ISS, ISS retido?, PIS/COFINS (CST), Competência (A padrão da Emissão · Data de emissão · Data do pagamento · Último dia do mês do pagamento), Descrição, Informação complementar, Códigos confirmados com o contador (sem isso o produto não sai em produção; editar código desmarca), Ativo; Emissão = Série, Competência padrão, Modo (Desligado = nada roda sozinho · Homologação = monta a fila, só teste · Produção = notas válidas), Emitir automaticamente (só em Produção), Valor mínimo (abaixo = fora); Certificado enviado pela tela (.pfx + senha; no CDV fica cifrado no `notas-fiscais.json` e vale mais que `NFSE_CERT_PFX`). No relatório mensal de afiliados, "pagamento" = último dia do mês da comissão. O que é só de um lado fica no cartão 5 (CDV: emitir a partir de, dias de espera, notas por rodada, cancelar no reembolso, ofertas da Hubla; Tica: buscar relatório no dia, uma nota por CNPJ, programas). Migração: produtos antigos do CDV herdaram a alíquota da empresa e códigos confirmados, `emitirAuto` ligado; no Tica `ativo` virou modo Produção + `emitirAuto`. **Nota avulsa nos dois painéis** (19/11/2026): tomador digitado (CPF/CNPJ, nome, e-mail, telefone), valor, produto fiscal (padrão = produto padrão), competência (vazio = data de emissão) e descrição (vazio = do produto); "🧪 Emitir teste" vai para homologação e "📄 Emitir nota válida" pede confirmação e só sai no modo Produção, com os códigos do produto confirmados. CDV: `POST /notas/teste` e `/notas/avulsa` (proxy). Tica: `POST /notas-shopee/avulsa {tomador, valor, produtoFiscalId, competencia, descricao, teste, confirmar}` (`emitirAvulsa` em `notas-shopee.js`, guardadas em `E.avulsas`, lista e PDF no cartão 📄 Nota avulsa da aba 🧾 Notas Fiscais) — para comissões de afiliados (Amazon, Mercado Livre, Shopee) que não vêm de relatório.
- **Sonda de busca pelo servidor** (desde 20/10/2026): cartão "🧪 Sonda" na aba Buscar voos (bloco `bvs*`, fora do espelho `bv*`) chama `GET /voos/sonda` do proxy (`painel-cdv/busca-voos.js`) e mostra como Azul, LATAM, Smiles e GOL respondem a uma busca fixa CNF→GRU feita a partir do Railway: código HTTP, tempo, sinais de proteção do site e início da resposta. Logo abaixo, cartão "💲 Preços ao vivo" (bloco `bvp*`, igual no gestor e no concierge, desde 20/10/2026): chama `GET /voos/precos` do proxy (ZenRows) com o formulário e mostra a tabela programa/voo/horários/escalas/pontos/taxas/dinheiro; o gestor manda `X-CDV-Op` (wrapper de `fetch`), o concierge `X-CDV-Auth`. Visão geral e próximos passos da busca de voos em `painel-cdv/BUSCA-VOOS.md`.
- Desde 23/12/2026 o wrapper de `fetch` manda `X-CDV-Op` também em `SERVER/grupos-gestao/*` (o baileys passou a exigir; `ui.js` segue pública).
- Constantes: `CDV_PROXY` (proxy) e `SERVER` (baileys). IA via baileys `/api/claude`. Links via `IR_BASE` + `afiliarLink()/afiliarTexto()`.
- **Sem login** (organiza, não tranca). Só a aba Campanha exige chave de operador (`X-CDV-Op`, guardada em `sessionStorage['cdv_camp_key']`). `localStorage` só para `cdv_gerador_tema`.
- **Chave em toda chamada ao servidor do WhatsApp (28/12/2026):** o wrapper de `fetch` no topo do `index.html` manda `X-CDV-Op` (chave em `localStorage['cdv_op_key']`) em todas as rotas do baileys, menos `/status`, `/health` e `/grupos-gestao/ui.js`. O QR de pareamento abre em janela da própria página (`qrAbrir`, HTML por `fetch` num `<iframe sandbox>`, relido a cada 5 s), nunca em aba nova, que não leva cabeçalho. 401 só apaga a chave salva quando ela foi enviada na chamada. Chamada nova ao baileys tem de passar pelo `fetch` da página (nada de `<img src>`, `window.open` ou chave na URL).
- Regras dos prompts de IA: **nunca** citar a fonte/blog nem usar link do blog; "programa" = programa de fidelidade, não a companhia aérea.

**Regras de negócio CDV (alertas/emissões)**
- Alertas de passagem vêm de grupos WhatsApp monitorados → extração IA → fila pendente → aprovação.
- Auto-envio de emissão aprovada quando pontos ≤ média histórica ± tolerância.
- **Alaska Atmos é proibido de envio automático** — sempre aprovação manual.
- **Gestor x bot de passagens sincronizados** (desde 13/10/2026): passagem aprovada, agendada, descartada ou mesclada num lado some do outro. Bot (`bot-cdv-passagens.js`): todo card aberto fica em `sessao/cards-passagens.json` (sobrevive a deploy, TTL 7 dias) e é conferido contra a fila logo após qualquer `POST /painel/{aprovar,rejeitar,mesclar,limpar}` (middleware no `server.js` → `avisarMudancaFilaPassagens`, debounce 2 s) e a cada 30 s; o que não está mais `pendente` vira recibo de uma linha sem botões ("Aprovada em outro lugar" etc.). Gestor (aba Alertas aberta): relê `/painel-json` a cada 20 s, esmaece e remove o card resolvido fora; item novo só redesenha a lista se nada estiver em edição. Servidor: `/painel/aprovar` devolve 409 `jaResolvida` para `aprovado|agendado|rejeitado|mesclado` (evita envio duplo por tela desatualizada) e `/painel/rejeitar` para `aprovado|agendado|enviando|enviado`.
- **Reenvio x campanha nova (histórico de transferências, desde 01/10/2026):** `GET /ofertas/pendentes` e `/ofertas/mensagem/:id` devolvem `situacaoHistorico` em cada oferta `transferencia` (`reenvio` | `duplicada_fila` | `nova` | `indefinida`, com `texto` pronto), calculada na leitura (nunca gravada) por `situacaoHistoricoTransferencia` no proxy. Mesma campanha = mesma chave origem→destino e (mesmo prazo **ou** registro ainda vigente **ou**, sem prazo, registrado há ≤ 5 dias) — `registroMesmaCampanha`, a mesma regra que `atualizarHistoricoTransferencia` usa na aprovação (reenvio só anexa o `ofertaId`; prazo maior prorroga; bônus maior atualiza). O gestor mostra selo + bloco no card (checkbox "registrar como campanha nova mesmo assim" → `edits.campanhaNova:true` pula a dedup); o bot de ofertas do Telegram mostra a linha no card.
- **Prorrogar oferta já enviada** (desde 30/10/2026): no gestor, aba Aprovar Ofertas → cartão "🔁 Enviadas nos grupos · prorrogar" lista o que saiu nos grupos nos últimos 60 dias (`GET /ofertas/enviadas` do proxy, `X-CDV-Op`, que lê `GET /radar/enviadas` do baileys — as mesmas entradas de `sessao/lembretes_radar.json` do ACABA HOJE — e junta o prazo do `ofertas.json`). "Prorrogar" chama `POST /ofertas/prorrogar {id, novoPrazo, reenviar}` (proxy, `X-CDV-Op`): (1) `ofertas.json` recebe o prazo novo + `prazoOriginal`/`prorrogacoes[]`; (2) baileys `POST /radar/prorrogar` (`X-CDV-Op` = `CAMPANHAS_KEY`) troca a linha `📆 *PRAZO*` do texto guardado e, com `reenviar` (padrão), põe na `filaRadar` o mesmo texto com `*🔁 PRORROGADO ATÉ DD/MM! …*` nos **mesmos grupos**, marcado `lembrete` (não passa pela aprovação); grava `prorrogadoAte` e zera `lembradoEm`, então o ACABA HOJE sai na **data nova** (`prorrogadoAte` vence o prazo antigo que o Pages ainda servir); (3) `historico-transferencias.json`: **estende o prazo do registro que já tem a oferta** em `ofertaIds` (ou, sem ele, o da mesma campanha origem→destino + prazo antigo), com `prazoOriginal`/`prorrogacoes[]` — **nunca cria registro novo**, então média e frequência das campanhas não mudam. Um RSS/grupo que repostar a campanha com a data nova cai como `reenvio` (registro vigente).
- **Origem "Bancos selecionados" (transferências, desde 29/10/2026):** campanha que vale para uma lista de bancos (nem um só, nem todos). Na aba Aprovar Ofertas, a origem "Bancos selecionados" abre os bancos em chips marcáveis (`origens[]` nos edits). A dedução (`painel-cdv/transferencia-deducao.js`, espelhada em `deduzirTransferencia` do gestor) lê também as condições (linhas com "não/exceto" ficam de fora) e, numa campanha "de vários bancos" com 2+ bancos nomeados, já vem com a lista marcada; "todos os bancos" escrito continua sendo Todos. Na aprovação o proxy grava **um registro por banco** (`origensDaOferta` em `transferencia-historico.js`); se a mesma campanha já estava registrada como Todos → destino, esse registro é trocado pelos registros por banco (herdando início, prazo e `ofertaIds`). Reenvio só quando todos os bancos já estão registrados; alertas do concierge casam com qualquer banco da lista.
- Comparador: abas de compras bonificadas e transferências bonificadas; parceiros Tier 1 recebem mensagens individuais; projeções de frequência/próximo aumento.
- Coleta de passagens do seats.aero é feita por automação de navegador (API bloqueada para o Brasil) e entra por `/passagens/registrar`.

---

### 4.4 `concierge` (Concierge Estratégico)
- Arquivos: `index.html` (~10,5k linhas, painel), `portal.html` (portal do cliente), `cadastro.html` (formulário público com ViaCEP), `ds160.html` (formulário público do visto americano), `iata.js`, `lembrete-voo.js`, `tc.html` (página empacotada avulsa, sem ligação). Deploy por `.github/workflows/pages.yml`.
- Dados versionados **no próprio repo** (escritos pelo proxy): `reservas.json`, `viagens.json`, `demandas.json`, `modelos.json`, `agendamentos.json`, `cfg.json`, `msgs-enviadas.json`, `debug-log.json`, `alertas-concierge.json`, `arquivos/RES-<ts>_<n>.json` (anexos base64). Clientes ficam em `davileles/dados/concierge/`.
- Aba **🔎 Buscar voos** (desde 20/10/2026): gerador de links de pesquisa Azul/LATAM Pass/Smiles (GOL em dinheiro; opção Ambos), com autocomplete de aeroporto, bloco `bv*` espelhado do `gestor-cdv/index.html` (detalhe na seção 4.3); mostra o nome do aeroporto pelo `iata.js`.
- Abas: Reservas, Nova Reserva (anexos → `/ia/extrair-reserva` por tipo: voo/hotel/carro/passeio/seguro; HTML vai como texto, PDF/imagem como documento; `normalizarAnoDatas()` completa ano), Demandas, Viagens, Clientes (inclui pendentes de aprovação), Mensagens (modelos + envio em massa `_massa*`), Gerar Roteiro, Config.
- **Autenticação:** OTP por e-mail (`/admin/*-codigo` com `app:'concierge'`) → token no cookie `cdv_conc_sess` (12 h). Wrapper global de `fetch` injeta `X-CDV-Auth` em `/concierge/*`; 401 → apaga cookie e recarrega.
- **Zero localStorage/sessionStorage** para estado. Único resto: `localStorage['concierge_cfg']` como migração/fallback legado — não expandir.
- Config (`/concierge/cfg` → `cfg.json`): grupo de alertas, URL do Baileys, conta de envio, tema, `valoresPontos`. `saveCfg` com debounce de 700 ms (POSTs concorrentes brigavam pelo SHA).
- Variáveis de modelo (`rv()`): `{{nome}}`, `{{primeiro_nome}}`, `{{pnr}}`, `{{link_roteiro}}` (`https://roteiros.clubedoviajante.com.br/<slugRoteiro>/`), `{{nome_viagem}}`, `{{economia}}`, voo (`{{cia}}`, `{{origem}}`, `{{destino}}`, `{{data_ida}}`, `{{hora_partida}}`, `{{nvoo_ida}}`…), prefixos `seguro_*`, `trem_*`, `ferry_*`, `loc_*`, `hotel_*`, `status_*`, `disp_*`, `acumulo_*`.
- Modelo: `{id, nome, texto, modo: manual|programado, gatilho, antecedencia:{valor,unidade}, horaRef}`. Agendamentos → `agendamentos.json`, worker do proxy a cada 5 min.
- **`lembrete-voo.yml`**: de hora em hora + dispatch pelo proxy; Node 20, 3 tentativas. Secrets `CDV_CONCIERGE_TOKEN` (→ `CDV_GITHUB_TOKEN`) e `CDV_SERVICO_CONCIERGE` (→ `X-CDV-Servico`). Gatilhos: `voo_ida_dt`, `voo_ida_d`, `voo_volta_dt`, `voo_volta_d`, `checkin`, `seguro_inicio`, `seguro_fim`, `viagem`, `primeiro_voo_viagem`. Alerta interno de check-in 26 h antes de cada trecho. Fuso pelo aeroporto de partida (`IATA_TZ`).
- **O painel NUNCA escreve `msgs-enviadas.json`** (só o job; chaves `"MOD-x|RES-y"`).
- DS-160: `ds160.html` → `POST /concierge/ds160`; painel acompanha `/concierge/ds160/status`.
- Portal (`portal.html`): tema escuro premium, `font-weight:300`, branco sobre `#0a0c12`, sem partículas/efeitos.
- Modelo do serviço (contexto): contrato de 12 meses (contratante, cônjuge e filhos), pagamento único por link, assinatura via ZapSign, atendimento dias úteis 8h–18h; após assinar, cliente preenche cadastro (dados, beneficiários, logins de fidelidade); aprovações de emissão acontecem na conversa.
- Planejado: extensão Chrome do concierge que preenche cadastros em sites (cias, hotéis) com dados do cliente — primeiro fechar autenticação das rotas `/concierge/*`, depois usar o mesmo login OTP.

### 4.5 `roteiros`
- Raiz: `CNAME`, `README.md`, `CLAUDE.md`, `system-prompt-final.md` (assistente de roteiros: 11 perguntas uma a uma, entrega em blocos de 2 dias), `template/index.html`, `assets/images/`. **Sem `index.html` na raiz.**
- Cada roteiro = pasta `<slug>/` com `index.html` autocontido, `capa.jpg` (Open Graph), `docs/*.pdf`, `docs-meta.json`.
- Publicação só pelo proxy (`POST /roteiros/publicar {slug, html}`), que injeta OG, sobe a capa e comita com o token do servidor.
  - Concierge: com `viagemId`, grava `slugRoteiro`, `urlRoteiro`, `roteiroPubEm` em `viagens.json` (origem do `{{link_roteiro}}`).
  - Membros: pastas `membro-<cidade>-<id5>`, registro em `roteiros-membros.json` (repo dados).
- Pages leva até ~10 min para atualizar. Visual: Barlow Condensed + Plus Jakarta Sans no tema escuro CDV.

### 4.6 `tudo-sobre-promos` (painel Tica Promos/TSP — `gestao.ticapromos.com.br`)
- `index.html` (~14,7k linhas) é o painel; `gestao.html` e `painel.html` só redirecionam para `./` (manter por links antigos).
- Navegação por `SECOES` (aba nova → incluir em `SECOES` **e** `ROTULO_ABA`): Hoje (`hoje`, `alertas`) · Publicar (`aprov`, `filaenvio`, `agend`, `divulg`, `cupom`, `oferta`, `disparos`, `livre`, `conteudo`) · Catálogo (`vitrine`, `cupons`, `monprecos`, `descobertas`) · Resultados (`comissao`, `cliques`, `rastreio`, `trafego`+LTV) · Grupos (`grupos` Trilhas, `dist`, `admgrupos`, `saude`) · Ajustes (`config` Negócio/Técnica, `templates`, `conexao`).
- **Conteúdo 10x** (aba `conteudo` em Publicar, desde 19/12/2026, oculta na visão de operador — CSS + `ABAS_SO_PRINCIPAL` na faixa de sub-abas e no ⌘K): calendário do feed do @ticapromos + banco de ideias. `c10Abrir()` carrega `DIST_PROXY/redes/ui.js` (`painel-cdv/conteudo-ui.js`, **a mesma tela do Gestor CDV**: mudar lá muda nos dois) com `C10_CONFIG` (perfil `tica`, frentes Bebê/Bebidas/Café/Ferramentas/Geral, feed de segunda a sexta, só Feed, sem stories nem Importar). Dados em `dados/conteudo-tica/` pelas rotas `/redes/*?perfil=tica` (X-TSP-Token pelo wrapper de fetch). A biblioteca do editor de artes fica em `vendor/modern-screenshot.js` (cópia da do gestor). Sessões do Claude gravam com `stories/scripts/conteudo.py --perfil tica`.
- **Não remover os botões de `#tabs-legado`** (fora da tela): os badges (`#aprov-badge`…) são filhos deles.
- Login OTP (`app:'tsp'`) → `localStorage.tsp_auth` (24 h). `fetch` interceptado envia `X-TSP-Token` ao baileys e ao proxy; abas próprias usam `?tsp_token=` (`urlComToken()`). Operador (tenant ≠ `tsp`) não vê Comissão/Tráfego/LTV/Resultados (`html.visao-operador`, `localStorage['tsp-visao']`).
- Os endpoints novos do roadmap (fases 1–5 no baileys) **ainda não são consumidos** por este front.
- **Coletor de comissões** (`coletar-comissoes.yml`, 01:30 e 20:00 SP, D-1; `concurrency` sem cancelamento): secrets `AMAZON_COOKIE`, `AMAZON_COOKIE_TS`, `ML_COOKIE`, `SHOPEE_COOKIE`, `SHOPEE_APP_ID`, `SHOPEE_SECRET`, `GH_TOKEN_DADOS`, `AWIN_TOKEN`, `AWIN_PUBLISHER_ID`. `REPO_DADOS: davileles/dados` **fixado no YAML de propósito** (não remover). Grava em `dados/tsp/`: `comissoes-afiliados.json`, `desempenho-produtos.json`, `vendas-descobertas.json`, `categorias-amazon.json`, `epc-produtos.json`.
  - Amazon: JSON embutido em `/p/reporting/earnings` — **não migrar para XHR `/reporting/*`** (401).
  - `desempenho.js` em try/catch — **nunca pode derrubar a coleta principal**.
  - `cliques/vendas/comissao` = foto (gravada uma vez); `vendasRev/comissaoRev` = revisão dentro de `JANELA_REV`. O painel usa a foto.
- Planilha TSP (Apps Script, via proxy `/tsp/planilha`): hoje serve **só para custos de tráfego** (aba *tráfego*, cabeçalho linha 7); a aba *comissionamento* está aposentada/zerada — receita vem de `/afiliados/comissoes`.
- Design: Montserrat; paleta Tico — navy `#2E3348`, coral `#FA5150` (`#C22F2F` no tema claro), `#D93636`, slate `#767D93`, cinza `#D4D7E2`, fundo `#12141C`. **Sem quarta cor de marca**; laranja `#ffa500` antigo não é mais usado. Cores de loja só para dados.

### 4.7 `tica-grupos` (landings — `grupos.ticapromos.com.br`)
- `index.html` (geral) + nichos em subpastas (`bebidas/` com confirmação 18+ em `sessionStorage['tsp-18']`, `babykids/`, `ferramentas/`) + `links/index.html` (agregador de bio/stories; `?o=` origem, `?d=<slug>` destaque; slugs `geral, cupons, bebidas, babykids, ferramentas` precisam existir em `dados/tsp/grupos-links.json`).
- **CTAs sempre** `https://ir.ticapromos.com.br/<slug>?o=<origem>` — **nunca** convite fixo do WhatsApp (distribuidor faz rodízio, censo e atribuição). Origem: `?o=` → `utm_source` → padrão; máx 40 chars.
- GTM `GTM-WSXGHM5P` (o gestor de tráfego coloca rastreadores); evento `entrar_grupo {nicho, local, origem}`.
- `ferramentas/`: texto "Como o Tico escolhe" segue `curadoriaNicho` em `dados/tsp/categorias.json` — mudou lá, mude aqui.
- README ainda fala do roteamento por `?g=` (removido). Fontes Nunito + Bebas Neue; `--orange` é nome legado para coral.

### 4.8 `tica-site`, `tsp-site`, `davileles-site`
- `tica-site` (`ticapromos.com.br`, ativo) e `tsp-site` (`www.tudosobrepromos.com`) têm o mesmo `index.html`; `dados/feed.json` e `dados/cupons.json` são publicados pelo `feed-publico.js` — **ninguém edita `dados/` à mão**.
- `tsp-site` fica no ar enquanto houver anúncio apontando para ele; depois vira redirect.
- `davileles-site` (`davileles.com`) lê dados por HTTP do tsp-site (o fallback `gestao.tudosobrepromos.com/dados/` dá 404). **Quando o tsp-site sair, apontar `BASES_DADOS` para `ticapromos.com.br/dados/`.**

### 4.9 Regras de negócio TSP / Tica Promos
- Fontes: grupos WhatsApp + canais Telegram (GramJS). **O TSP não dispara no Telegram** (Telegram é só fonte).
- Radares: Amazon (Creators API, rodízio de tags), Mercado Livre (OAuth2, links de perfil social, cupons), Shopee, Magalu, Awin (feed + API, cotas, roteamento por nicho).
- **Cupom só entra numa oferta** quando citado explicitamente na oferta monitorada ou sugerido pelo usuário (bot/site) — o sistema **nunca** escolhe sozinho um cupom da base.
- Cupons vão também para os **grupos de nicho** (não só gerais/cupons).
- Gate de cupom (`AUTO_ENVIO_CUPOM`): valida loja, código, tipo, valor, mínimo, regra sem teto para %, cruzamento com o texto-fonte; worker de espaçamento.
- Gate de oferta (`AUTO_ENVIO_OFERTA`): desconto e preço verificado (`precoDeReferencia` bloqueia auto-envio); grava `gruposNicho`/`categoria`. Oferta com preço "por" trocado pelo do post **nunca** auto-envia. Backlog antigo do Telegram **nunca** sai sozinho. Envio interrompido volta para aprovação manual.
- Filtro de disparo pela série de preços (`filtroDisparo` em `/monitor-precos/config`): aprovado, **em modo sombra** medindo o corte — vetar falso desconto; produto com série madura só sai com queda real; produto novo segue critério atual. Captura da Amazon nos grupos alimenta a série.
- Awin: loja com preço de sócio/clube (ex. Clube Wine) → usar **sempre o preço de sócio** como "Por".
- Nicho **Bebidas**: aceita acessórios de quem bebe (ex. kit de copos); shampoo/brinquedo não. **ML não comissiona bebidas** → produto de bebida do ML não entra no nicho.
- Mercado Livre: `ML_SO_API=1` (só API oficial). Inserção de cupons na conta ML: **automática, espaçada** (intervalo aleatório de minutos, janela diurna) — decisão de 22/09/2026; prioridade é ter todos os cupons inseridos na própria conta.
- Links rastreados: todo envio TSP sai como `ir.ticapromos.com.br/<loja>/<codigo>-<grupo>` (grupo = número, ex. `-15`) para contar cliques e decidir reenvio.
- Marca d'água `@TICAPROMOS` só em grupos TSP (`ehGrupoTsp`), nunca em CDV.
- Mascote **Tico** (andorinha-do-ártico), verbo "ticar", Instagram `@ticapromos`; também cobre avatares de grupos do CDV (comunidade, balcão, Superpromos). Bíblia do Tico em `davileles/dados`.
- Extensão Chrome "Captura Tica" (em outro repo): lê a página do produto, cadastra na vitrine e oferece disparo automático.
- Domínio: migração tudosobrepromos → **ticapromos**; chaves `tsp-*` continuam por compatibilidade.
- Roadmap "aprendizados do Cupons do Oda": **fases 1–5 concluídas** (quarentena, travas, resumo da manhã, ledger de membros, defesa do encurtador, custo por entrada, LTV÷CAC, vereditos do monitor, candidatos a reenvio, dinheiro na mesa, Shield em OBSERVE, trava de porta fechada, financeiro mensal, repasse de links, curadoria que aprende). 5.5 (atendimento de pedidos) descartado.

---

### 4.10 `teamrausch` (estúdio — isolado de tudo)
- Dois serviços Railway no mesmo repo (Root Directory diferente):
  - `app/` (`wellhub-checkin`, CommonJS, só `express`) — `app.teamrausch.com.br`.
  - `whatsapp/` (`teamrausch-whatsapp`, CommonJS, `baileys` **6.7.24 fixo**) — serviço Railway "teamrausch", sessão em `/data`. Rotas `GET /status|/health`; com Bearer `WHATSAPP_TOKEN`: `/qr`, `/qr.json`, `/grupos`, `/grupos/participantes`, `/contatos`, `POST /enviar`.
- **Envio do estúdio fica no Baileys próprio** — não migrar para whatsmeow/wa-envio; isolamento do baileys-server/Tica é essencial.
- `WHATSAPP_URL` correto: `http://teamrausch.railway.internal:8080/enviar` (host = nome do serviço, não a pasta). ECONNREFUSED = porta errada; ENOTFOUND = nome errado. Diagnóstico: `/wellhub/whatsapp/sondar`. `config.envio.url` (Configurações → Técnica) sobrepõe a env.
- Railway: `RAILWAY_DEPLOYMENT_OVERLAP_SECONDS=0`, uma réplica (garantia de sem overbooking).
- Auth: `PANEL_TOKEN` (`?token=` ou `X-Panel-Token`), `DEVICE_TOKEN` (totem/catraca), login do aluno por telefone com código de 6 dígitos no WhatsApp.
- Persistência: **volume `/data` é a fonte da verdade** (`agenda.json`, `config.json`, `matriculas.json`, `checkins.json`, `mensagens.json`, `historico-aulas.json`, `wellhub.json`…); GitHub é só backup (repo **privado**, debounce, SHA fresco).
- Env principais: `WELLHUB_*` (API oficial ainda não liberada), poller do portal `POLLER_PORTAL_*` + `WELLHUB_PORTAL_*` + Keycloak `WELLHUB_KC_*`, `FREQ_*`, `MSG_*`, `RELATORIO_*`, `ANIV_AVISO_*`, `PLANILHA_ALUNOS_*`, `RESEND_*`, `GITHUB_*`. A partir da config v2, a aba Configurações vale mais que a env. `config.avisos = {checkinConfirmado, emails[], telefones[], grupos[]}`. `PRESENCA_CONFIRMACAO_ATIVA` foi **removida**.
- Rotas: `/wellhub/*` (webhook, poller, frequência, aniversariantes, relatório…), `/api/*`, `/acesso`, `/agenda-api/*` (+ `/matriculas`, `/mensagens` — envio **um por chamada**, massa conduzida pelo navegador), `/totem-api/*`, `/tv-api/*`.
- Páginas: `app/public/index.html` (aluno+admin), `recepcao.html`, `totem.html` (tablet Android; botão "Ligar TV"), `tv.html` (mural + **receptor Chromecast CAF v3** "Mural Team Rausch" registrado no Google Cast Console → `app.teamrausch.com.br/tv.html`; sem emoji, área segura de overscan).
- Regras de negócio:
  - **Cobrança Wellhub só pelo check-in**, separada da presença do totem. Máximo 12 check-ins/mês por aluno Wellhub; quem passa disso paga à parte.
  - Conquistas contam check-in + dias de totem sem check-in **só depois** de batida a meta de check-ins do mês. Meta: 8 (2x/sem) ou 12 (3x/sem).
  - Aluno que deixa de ser experimental no meio do mês: meta Wellhub e comunicação de cobrança **proporcionais** ao período restante.
  - Experimental recebe **só** a mensagem de boas-vindas (agradecer, convidar a voltar), sem a conquista "Primeira aula".
  - Ciclos: manhã 5h–14h; tarde até 21h. Avisos ao grupo do operador de conquista/meta saem em **dois resumos diários (14h e 21h)**; check-in individual no funcional e aniversariantes continuam na hora.
  - Horários: planilha 05:00, aniversariantes 05:30, relatório 06:00, modelos 09:00, frequência 10:00, redes de segurança 20:30/20:45.
  - Pendências de UI de créditos: badge de saldo, aviso "custa 1 crédito" por horário, botão de fechamento do estúdio em lote, extrato de créditos no perfil.
- Sem `.github/` nem guardas neste repo.

### 4.11 `financas`
- `index.html` (SPA, Pages) + `financas-dados.json` + `proxy/` (Express **ESM**, `financas-ai-proxy`, Railway Root `proxy`). Guardas presentes.
- Persistência: `localStorage` (`gff-data`, `gff-cfg`, `gff-prefs`) + sync **pelo navegador** na API do GitHub (token fine-grained configurado na aba Nuvem, só no navegador).
- Proxy de IA **próprio** (não é o do CDV): `POST /api/interpretar-fatura`; env `ANTHROPIC_API_KEY`, `PROXY_SHARED_SECRET` (`x-proxy-key`), `ALLOWED_ORIGINS`.
- Abas: Visão geral, Despesas, Receitas, Projeção (parcelas), Importar fatura (PDF via pdf.js + IA), Cadastros, Nuvem; modo "ocultar valores".

### 4.12 `castanheiras` (condomínio)
- `index.html` (Pages) + `api/index.js` + `api/inter.js` (Express CommonJS, Railway `castanheiras-production.up.railway.app`). Sem guardas.
- Dados no repo **privado `davileles/castanheiras-dados`** (`dados.json`, `comprovantes/<id>.*` até 6 MB). Só o servidor fala com o GitHub (token restrito a esse repo). Planilha Google Sheets foi **abandonada**.
- API em `/castanheiras/*` e na raiz (compatibilidade): `/login`, `/dados`, `/acessos`, `/inter/{status,saldo,extrato,transacoes}`, `/comprovantes`, `/health`.
- Acesso por e-mail (`acessos`/`admins` dentro do `dados.json`, nunca expostos). Não-admin recebe dados redigidos → **só admin grava** (senão o payload redigido apagaria dados). POST relê SHA e grava `atualizadoPor`.
- Banco Inter via mTLS (`INTER_CLIENT_ID`, `INTER_CLIENT_SECRET`, `INTER_CERT`, `INTER_KEY`, `INTER_CONTA`, `INTER_SCOPE=extrato.read`, `INTER_BASE`).
- Regras: 6 aptos (101, 102, 201, 202, 301, 302); cota R$ 610 (1º e 2º andar) e R$ 725 (3º). Importação de extrato (OFX/QFX/CSV/TXT ou API Inter): créditos → cotas, débitos → despesas. Pagador reconhecido por nome + **apelidos** (Pix do mesmo apto pode vir de nomes diferentes). CS Service (limpeza) tem categoria própria. Reembolsos fora dos lançamentos (regime de caixa). Previsão = média dos últimos 6 meses.

---

## 5. Identidade visual (referência rápida)
- **CDV painéis/gestor/concierge (escuro):** `--bg:#1e2535`, `--surface:#2a3246`, `--surface2:#323c54`, `--border:#3d4a66`, `--accent:#ff585e`, `--accent2:#e04449`, `--blue:#126eff`, `--text:#eeeeee`, `--muted:#8a9bbf`; Montserrat. Gestor tem tema claro (`--bg:#f2f5fa`, `--accent:#d9333a`).
- **CDV conteúdo/roteiros:** Barlow Condensed 900 + Plus Jakarta Sans; `#2a3246`, `#eeeeee`, `#ff585e`, `#126eff`.
- **Tico/Tica Promos:** navy `#2E3348`, coral `#FA5150`, slate `#767D93`, cinza `#D4D7E2`, branco; vermelho de avatar `#D93636`.
- **Green (outro negócio):** verde-lima `#9DC645`, esmeralda `#30B080`.

---

## 6. Riscos e pendências conhecidos (não resolvidos)
- `concierge` é **público** e guarda reservas, viagens, anexos e agendamentos com dados pessoais → candidato a migrar para `davileles/dados` (como já foi feito com clientes e `roteiros-membros.json`).
- `painel-cdv/alertas.json` ainda contém e-mail de membro (migração pendente; `coletar.js` grava via checkout).
- Portal do concierge abre só com e-mail (sem código).
- `concierge/index.html` → `rgChamarIA` chama `api.anthropic.com` direto sem chave — deveria passar pelo proxy (`/ia/*`).
- CORS do proxy lista `GET, POST, OPTIONS`, mas há rotas `DELETE`.
- Concierge: popular retroativamente `roteiros-membros.json` para roteiros publicados antes da associação por e-mail; `cli-31`/`cli-34` com CPF duplicado.
- Mensagens recorrentes/agendadas do TSP ainda não suportam anexo.
- Consolidação de domínios: aposentar `davileles.com`; tudo para `ticapromos.com.br` / `clubedoviajante.com.br`.
- `baileys-server`: padrão de `GITHUB_REPO_DADOS` no código ainda é o nome antigo `cdv-tsp-dados`.
- READMEs desatualizados: `tica-grupos` (`?g=`), `tsp-site`, `tudo-sobre-promos` ("Gerador de mensagens"); `gestor-cdv` ainda cita "gerador-cdv" num comentário.
