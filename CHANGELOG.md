# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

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
