# Especificação Técnica — Ticket #29: Atualizar Perfil Lilya para v2.2.0 e Herdar Kollontai 2.2.0

- **Ticket:** [#29](https://gambi.2lp.in/lumen/gost-profile-lilya/issues/29)
- **Branch:** `feat/29-atualizar-perfil-para-v2-2-0-e-herdar-kollontai-2-2-0`
- **Autoridade Normativa:** GOST v3.0.0 (`tier: fundamental`, Seção 2.2)

---

## 1. Contexto & Motivação

Com a publicação da versão `2.2.0` do perfil tático base Kollontai (que elevou o requisito da toolchain Rust para `rustc >= 1.100.0`), o perfil operacional Lilya deve avançar para a versão `2.2.0` em estrita observância ao Princípio do Encadeamento Linear de Migração (GOST v3.0.0, Seção 2.2).

Toda evolução contratual exige:
1. Elevação da versão de Lilya para `2.2.0`.
2. Herança estrita da base Kollontai em `https://kollontai.2lp.in/2.2.0/`.
3. Publicação do artefato canônico `site/2.2.0/UPGRADE.md` (`replaces: "2.1.0"`, `valid_since: "2.1.0"`, `breaking: true`).
4. Atualização do catálogo `site/versions.json` com `latest: "2.2.0"` preservando `2.1.0`.

---

## 2. Decisão Arquitetural

### 2.1 Herança Tática de Kollontai 2.2.0
Em `profile.md`:
```yaml
standard: "lilya"
tier: "operational"
version: "2.2.0"
inherits_from:
  standard: "kollontai"
  tier: "tactical"
  version: "2.2.0"
  base_url: "https://kollontai.2lp.in/2.2.0/"
```

### 2.2 Frontmatter Canônico de `site/2.2.0/UPGRADE.md`
```yaml
---
standard: "lilya"
tier: "operational"
version: "2.2.0"
replaces: "2.1.0"
valid_since: "2.1.0"
breaking: true
---
```

### 2.3 Estrutura do Guia de Migração (Quatro Seções Normatizadas)
1. **Quebras de Contrato (*Breaking Changes*):**
   - Herança mandatória do perfil tático Kollontai 2.2.0 com `rustc >= 1.100.0`.
   - Rotas normativas servidas sob `{base_url}/2.2.0/RULES.md` e `RULES.toml`.
2. **Mutação de Regras Declarativas:**
   - Preservação das 9 regras operacionais canônicas LILYA-001 a LILYA-009 atualizadas para o ecossistema Kollontai 2.2.0.
3. **Ações Manuais Necessárias:**
   - Atualização da toolchain local para Rust 1.100.0.
4. **Ações Automatizáveis via Ferramenta:**
   - Sincronização e montagem via `cccp profile set lilya` e `cccp profile assemble`.

### 2.4 Preservação Histórica e Fail-Fast
- `site/2.1.0/` permanece intacto e imutável.
- `site/2.2.0/` expõe `RULES.md`, `RULES.toml` e `UPGRADE.md`.
- `site/versions.json` contém `latest: "2.2.0"` e `versions: ["2.1.0", "2.2.0"]`.

---

## 3. Árvore de Decisões e Alternativas Descartadas (Para a Natasha)

- **Alternativa Descartada 1: Manter Lilya em 2.1.0 herdando Kollontai 2.2.0.**
  - *Motivo do Descarte:* Cria assimetria de versões nas camadas de governança e mascara a quebra de contrato de compilador trazida por Kollontai, quebrando o princípio de rastreabilidade.
- **Alternativa Descartada 2: Omitir `UPGRADE.md` por ter sido uma atualização derivada.**
  - *Motivo do Descarte:* Viola o GOST v3.0.0. Repositórios de aplicação regulados pelo perfil Lilya precisam saber exatamente como migrar para 2.2.0.

---

## 4. Critérios de Aceite e Matriz de Testes (Fase 4 - Red Test)

1. `test_upgrade_md_spec.sh`:
   - Valida existência e esquema do `site/2.2.0/UPGRADE.md` e suas 4 seções.
   - 4 mutantes eliminados.
2. `test_versions_catalog_spec.sh`:
   - Valida `site/versions.json` com `latest: "2.2.0"` e presença dos arquivos em `site/2.2.0/`.
   - 4 mutantes eliminados.
3. `test_lilya_v2_1_spec.sh`:
   - Valida herança de Kollontai 2.2.0 e paridade com `site/2.2.0/RULES.md`.

---

## 5. Resultados de Validação (Quality Gate)
- **Suíte Normativa:** Todas as 7 suítes de teste em `tests/*.sh` executadas com 100% de conformidade.
- **Cobertura de Mutações:** 5 mutantes eliminados em `test_versions_catalog_spec.sh`, 4 mutantes eliminados em `test_upgrade_md_spec.sh`, 5 em `audit_profile.sh` e 6 em `test_lilya_v2_1_spec.sh`.
- **Artefato Canônico:** `site/2.2.0/UPGRADE.md` publicado e auditado contra o contrato GOST v3.0.0.
- **Auditoria Strict:** `cccp check --strict` aprovado com 7/7 (100% de conformidade).
