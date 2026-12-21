# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [2.5.0] - 2026-12-21

### Maintenance
- subir a Lilya na cascata §4.1 — Lilya 2.5.0 (closes #40)' (#41) from chore/40-subir-a-lilya-na-cascata-4-1-lilya-2-5-0-herdando-kollontai-2-5-0 into main
- atualizar testes de versao para Lilya 2.5.0 e docs_url do catalogo (ref #40 - ph8)
- subir a Lilya para 2.5.0 herdando Kollontai 2.5.0, snapshot site/2.5.0 e UPGRADE.md encadeado (ref #40)
- espelho de checks no GitHub, molde do lumen/gost#104 (ref #40)
- remontar .gost/ na cadeia nova via cccp profile assemble (ref #32)' (#37) from chore/32-remontar-gost-cascata-2-4-0 into main
- manter em .gost/rules.toml o catalogo da propria camada (padrao dos repos de perfil); o compilado de cadeia cheia e artefato de consumidor e quebrava o gate strict com warnings herdados (ref lumen/gost-profile-lilya#32)
- remontar .gost/GOST.md e rules.toml na cadeia 3.2.0/1.2.0/2.4.0/2.4.0 via cccp profile assemble (ref lumen/gost-profile-lilya#32)
- declarar .gost/profile.toml pinando Lilya 2.4.0 (ref lumen/gost-profile-lilya#32)

## [2.4.0] - 2026-12-16

### Documentation
- reclassificar severidades do catalogo lilya (closes #33 - ph9)
- reclassificar severidades do catalogo lilya conforme a diretriz em camadas (ref #33 - ph3)

### Maintenance
- subir a Lilya na cascata da revisão 2026-12 (closes #32)' (#36) from chore/32-subir-a-lilya-na-cascata-da-revisao-2026-12 into main
- atualizar testes de versao para Lilya 2.4.0 e docs_url do catalogo compilado (ref #32 - ph8)
- subir a Lilya para 2.4.0 herdando Kollontai 2.4.0, snapshot site/2.4.0 e UPGRADE.md encadeado (ref #32)
- reclassificar as severidades do catálogo LILYA-001..009 conforme a diretriz em camadas (closes #33)' (#35) from docs/33-reclassificar-as-severidades-do-catalogo-lilya-001-009-conforme-a-diretriz-em-camadas into main
- deploy-site somente em tag v* (lumen/gost#57)' (#34) from ci/gost57-deploy-site-so-tag into main
- deploy-site somente em tag v* (ref lumen/gost#57)

## [Unreleased]

### Documentation
- **spec:** cascata de versões — Lilya 2.5.0 herdando Kollontai 2.5.0 (cadeia da tranche §4.1), snapshot `site/2.5.0` e `UPGRADE.md` encadeado (`replaces` 2.4.0, `valid_since` 2.1.0) (ref #40)

### Documentation
- **spec:** cascata de versões da revisão 2026-12 — Lilya 2.4.0 herdando a Kollontai 2.4.0, snapshot `site/2.4.0` e `UPGRADE.md` encadeado (`replaces` 2.3.0, `valid_since` 2.1.0) (closes #32)
- **spec:** severidades do catálogo Lilya reclassificadas pela diretriz em camadas da GOST (§17) — LILYA-002 e LILYA-006 para `warn`, 7 mantidas em `error`, coluna Severidade no §10 e nova §10.1 com antes/depois e justificativas; snapshot `site/2.3.0/RULES.*` sincronizado no próprio ticket (decisão A) (closes #33)

## [2.3.0] - 2026-12-15

### Features
- publicar Lilya 2.3.0 e fluxo gossnab new (closes #30 - ph9)
- **profile:** publicar Lilya 2.3.0 e site (ref #30 - ph5)
- elevar para 2.2.0 herdando kollontai 2.2.0 (closes #29 - ph9)
- publicar versions.json e rotas (closes #21 - ph9)
- publicar versions.json e rotas (ref #21 - ph5)
- normatizar cascata e anti-latest (closes #11 - ph9)
- normatizar cascata deterministica e anti-latest (ref #11 - ph5)
- normatizar registries OCI e Cargo proprios (closes #7 - ph9)
- normatizar registries OCI e Cargo proprios (ref #7 - ph5)
- especificar site/rules.toml no perfil (ref #20 - ph3)
- especificar saneamento de site/profile.md (ref #19 - ph3)
- regra LILYA-006 interface cli (closes #17 - ph9)
- testes de mutacao para LILYA-006 (ref #17 - ph6)
- implementar regra LILYA-006 post-build (ref #17 - ph5)
- testes para regra LILYA-006 post-build (ref #17 - ph4)
- escopos de regras operacionais (closes #16 - ph9)
- validar escopos das regras operacionais (ref #16 - ph4)
- normalizar escopos das regras operacionais (ref #16 - ph3)
- conteinerizacao universal e isolamento (closes #15 - ph9)
- testes de mutacao de isolamento (ref #15 - ph6)
- mandato de conteinerizacao universal (ref #15 - ph5)
- adicionar teste para mandato de conteinerizacao (ref #15 - ph4)
- especificar mandato de conteinerizacao (ref #15 - ph3)
- **spec:** subordinar lilya a kollontai (closes #14 - ph9)
- **spec:** implementar subordinacao e regras (ref #14 - ph5)
- definir retencao 5 e 10 e catalogo unificado (closes #13 - ph9)
- **profile:** definir retencao 5 e 10 e catalogo unificado (ref #13)
- definir orquestracao continua via kombinat (closes #12 - ph9)
- validar quality gate e auditoria gost (ref #12 - ph8)
- documentar analise de mutacao do kombinat (ref #12 - ph7)
- refatorar assercoes de orquestracao (ref #12 - ph6)
- definir orquestracao continua via kombinat (ref #12 - ph5)
- adicionar teste falho de orquestracao kombinat (ref #12 - ph4)
- especificar orquestracao continua via kombinat (ref #12 - ph3)
- **profile:** consagrar git.2lp.in como forja canonica (closes #6)
- **spec:** add configurable auto_update directive (#5)
- **spec:** implement continuous deployment and remove watchtower (#4)
- **spec:** incorporate opendesktop xdg protocol and banca architecture (#3)
- scaffold canonical lumen profile (closes #1)

### Bug Fixes
- delegar testes normativos na esteira de ci (closes #23 - ph9)
- delegar testes a suite normativa sem duplicacao (ref #23 - ph3)
- disponibilizar site/rules.toml (closes #20 - ph9)
- adicionar mutante para site/rules.toml (ref #20 - ph6)
- adicionar site/rules.toml sincronizado (ref #20 - ph5)
- sincronizar site/profile.md e purgar termos (closes #19 - ph9)
- adicionar mutante para site/profile.md (ref #19 - ph6)
- sincronizar site/profile.md e purgar termos (ref #19 - ph5)
- **ci:** remover step obsoleto de deploy para pages (closes #9)

### Refactoring
- delegar deploy do site ao kombinat (closes #28 - ph9)
- especificar delegacao de site ao kombinat (ref #28 - ph3)
- purga de elementos obsoletos no lilya (closes #27 - ph9)
- unificar artefatos sob site version (closes #22 - ph9)
- quality gate aprovado em suite de testes (ref #22 - ph8)
- mutacao de omissao de versions no catalogo (ref #22 - ph7)
- validacao de schema e mutacao de rotas (ref #22 - ph6)
- remover duplicatas da raiz de site (ref #22 - ph5)
- testes rejeitando artefatos na raiz de site (ref #22 - ph4)
- docs(specs): unificar artefatos normativos (ref #22 - ph3)
- sanear 9 portarias operacionais lilya (closes #18 - ph9)
- adicionar mutante de prefixo v em VERSION (ref #18 - ph6)
- implementar 9 portarias operacionais lilya (ref #18 - ph5)
- especificar 9 portarias operacionais lilya (ref #18 - ph3)

### Documentation
- **profile:** alinhar Lilya 2.3.0 e .gost/profile.toml (ref #30 - ph3)
- spec de lilya 2.2.0 herdando kollontai 2.2.0 (ref #29 - ph3)
- publicar artefato upgrade.md da versao 2.1.0 (closes #26 - ph9)
- quality gate aprovado para upgrade.md 2.1.0 (ref #26 - ph8)
- testes de mutacao para upgrade.md e catalogo (ref #26 - ph7)
- validar presenca de upgrade.md no catalogo (ref #26 - ph6)
- publicar site/2.1.0/upgrade.md com valid_since (ref #26 - ph5)
- red test para site/2.1.0/upgrade.md (ref #26 - ph4)
- spec de upgrade.md 2.1.0 e postura fail-fast (ref #26 - ph3)
- incorporar kombinat e kontur no profile (closes #25 - ph9)
- alinhar chamadas operacionais concretas (closes #24 - ph9)
- especificar catalogo versions.json (ref #21 - ph3)
- especificar orquestracao cascata e anti-latest (ref #11 - ph3)
- especificar registries OCI e Cargo proprios (ref #7 - ph3)
- especificar regra LILYA-006 post-build (ref #17 - ph3)
- **spec:** especificar subordinacao e transicao gossnab (ref #14 - ph3)
- finalize Lilya profile migration (closes #10)
- specify Lilya profile rebranding and v2.0.0 (ref #10 - ph3)
- **spec:** adicionar especificacao da forja soberana git.2lp.in (#6)
- finalize changelog for auto-update spec (closes #5)
- formalize spec for configurable auto-update (#5)
- finalize changelog for container cd spec (closes #4)
- formalize spec for container cd and no watchtower (#4)
- finalize changelog for opendesktop updater spec (closes #3)
- define spec for opendesktop updater and banca distribution (#3)
- **profile:** document site_type and ssot in lumen profile (closes #2)

### Testing
- **profile:** testes red de Lilya 2.3.0 (ref #30 - ph4)
- red tests para upgrade.md 2.2.0 em lilya (ref #29 - ph4)
- validar mutantes de versions.json (ref #21 - ph7)
- auditoria falha para versions.json (ref #21 - ph4)
- validar mutantes de cascata e anti-latest (ref #11 - ph7)
- auditoria falha para cascata e anti-latest (ref #11 - ph4)
- validar mutantes de registries proprios (ref #7 - ph7)
- auditoria falha para registries proprios (ref #7 - ph4)
- testar presenca de site/rules.toml (ref #20 - ph4)
- testar ausencia de termos proibidos no site (ref #19 - ph4)
- definir testes para 9 portarias lilya (ref #18 - ph4)
- **mutation:** validar testes de mutacao normativa (ref #14 - ph7)
- **spec:** adicionar teste de conformidade lilya v2.1 (ref #14 - ph4)
- **profile:** adicionar verificacao de cotas 5 e 10 e R2 (ref #13)
- enforce mutation checks for Lilya directives (ref #10 - ph7)
- add Lilya v2.0.0 normative assertions (ref #10 - ph4)
- **audit:** adicionar assercoes de forja soberana e espelhos (#6)
- add mutation check for auto_update directive in audit (#5)
- add automated red audit for auto_update spec (#5)
- fortify audit against mutants with prune and cd checks (#4)
- add automated red audit for container cd spec (#4)
- fortify audit against mutants with fallback and retention checks (#3)
- add automated normative audit for opendesktop and banca (#3)

### Maintenance
- migrar e purgar specs efemeras (closes #31 - ph9)
- **docs:** purgar docs migrados e saneados (ref #31 - ph5)
- quality gate e changelog aprovados (ref #21 - ph8)
- quality gate e changelog aprovados (ref #11 - ph8)
- quality gate e changelog aprovados (ref #7 - ph8)
- **version:** sincronizar VERSION para 0.1.0-dev.33+20261027.7572620
- implement Lilya v2.0.0 profile and directives (ref #10 - ph5)
- **version:** sincronizar VERSION para 0.1.0-dev.26+20261025.01046a9
- **spec:** alinhar especificacao compilada GOST v1.6.0 (closes #8)
- **version:** sincronizar VERSION para 0.1.0-dev.24+20261021.e47d7df
- **version:** sincronizar VERSION para 0.1.0-dev.20+20261020.a6fbbff
- **version:** sincronizar VERSION para 0.1.0-dev.14+20261020.7ee3ec9
- **version:** sincronizar VERSION para 0.1.0-dev.8+20261020.7a4514c

## [Unreleased]

### Documentation
- **spec:** cascata de versões — Lilya 2.5.0 herdando Kollontai 2.5.0 (cadeia da tranche §4.1), snapshot `site/2.5.0` e `UPGRADE.md` encadeado (`replaces` 2.4.0, `valid_since` 2.1.0) (ref #40)

### Features
- **docs:** migrar specs efemeras de `docs/` para a forja, sanear vocabulario e purgar diretorio conforme `GOSPLAN-005` (closes #31)
- **profile:** elevar Lilya para `2.3.0` herdando Kollontai `2.3.0`, formalizar `.gost/profile.toml` + `gossnab new` e publicar `site/2.3.0/` (closes #30)

### Added
- **site:** publicar artefato UPGRADE.md da versao 2.1.0 com valid_since (closes #26)
- **profile:** incorporar kombinat e kontur e expurgar referencias a perfil lumen (closes #25)
- **profile:** alinhar chamadas operacionais concretas dos binarios cccp, gossnab e lunokhod (closes #24)

### Refactored
- **ci:** delegar deploy do site ao Kombinat via Generic Packages (`cccp package upload site`) e alinhar `dir` em `.gost/delivery.toml` (closes #28)
- **site:** unificar artefatos normativos sob site/{version}/ eliminando rotas duplicadas (closes #22)

### Added
- **catalog:** disponibilizar catalogo versions.json e rotas versionadas (closes #21)
- **spec:** normatizar orquestracao em cascata e anti-latest (closes #11)
- **registry:** normatizar container registry OCI e cargo registry proprio em git.2lp.in (closes #7)
- **site:** disponibilizar rules.toml em site/rules.toml sincronizado (closes #20)
- **site:** sincronizar site/profile.md e purgar termos proibidos do site (closes #19)
- **rules:** sanear catálogo operacional com 9 portarias de fábrica (closes #18)
- **rules:** implementar regra LILYA-006 conformidade cli post-build (closes #17)
- **rules:** alinhar escopos de regras operacionais com a tipologia de ciclos (closes #16)

## [2.1.0] - 2026-11-08

### Added
- **docker:** reforcar mandato de conteinerizacao e isolamento de rede (closes #15)
- **spec:** subordinar perfil Lilya a Kollontai v2.1.0 com tier operacional (closes #14)
- **spec:** formalizar servico vivo Gossnab como SSOT e banir manifestos estaticos (ref #14)
- **rules:** migrar regras para rules.toml com scripts Lua em gost.* e locales (ref #14)

## [Unreleased]

### Documentation
- **spec:** cascata de versões — Lilya 2.5.0 herdando Kollontai 2.5.0 (cadeia da tranche §4.1), snapshot `site/2.5.0` e `UPGRADE.md` encadeado (`replaces` 2.4.0, `valid_since` 2.1.0) (ref #40)

### Refactored
- **site:** unificar artefatos normativos sob site/{version}/ eliminando rotas duplicadas (closes #22)

### Added
- **spec(banca):** fixar limites operacionais de retencao 5 e 10 e catalogo unificado (closes #13)
- **spec(kombinat):** definir orquestração contínua via Kombinat para propagação de versões canônicas e compilação em cascata com recomendação flexível (#12)


## [2.0.0] - 2026-10-26

### Added
- **profile:** renomeação oficial do perfil para Lilya (`id: lilya`, `name: "Perfil de Implementação Lilya"`).
- **spec:** alinhamento normativo integral com GOST 2.0.0 e extensão do perfil Kollontai 2.0.0.
- **spec:** nova URL canônica de documentação: `https://lilya.2lp.in/profile.md`.
- **forge:** consagração da forja primária soberana em `gambi.2lp.in` com push mirrors duplos (Codeberg e GitHub).
- **spec:** afirmação identitária transfeminista no rodapé em duas linhas nas 10 línguas oficiais.
- **spec:** diferenciação entre Versão Short no topo e Versão Long no rodapé.
- **web:** padronização de publicação na borda via Cloudflare Workers em `wrangler.jsonc` (`lilya.2lp.in`) e Dioxus (`in.2lp.<slug>`).
- **banca:** catálogo soberano da Banca (`banca.2lp.in`), retention de 5 estáveis / 10 nightlies e auto-update XDG.
- **cd:** continuous deployment de containers em `compose.yaml` (banido `.yml`) com rollback de 15s em `obizero` e deploy via Tailscale em `obione`/`obitwo` sem Watchtower.
- **rules:** manifesto de sobreposição de regras `lilya_rules.json` para deep merge pelo Maestro `cccp`.

### Fixed
- **ci:** remover step obsoleto de deploy para pages (closes #9)

### Added
- **spec:** normatizar flag e mecanismo de auto_update configuravel (closes #5)
- **spec:** normatizar continuous deployment soberano de containers e descomissionar watchtower (closes #4)
- **spec:** normatizar protocolo opendesktop xdg de auto-atualizacao e distribuicao banca (closes #3)
- Inicialização do repositório em conformidade com o padrão GOST.
