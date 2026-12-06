---
standard: "lilya"
tier: "operational"
version: "2.3.0"
replaces: "2.2.0"
valid_since: "2.1.0"
breaking: true
---

# Guia de Migração: Perfil Lilya 2.2.0 ➔ 2.3.0

Este documento consolida o alinhamento em cascata da camada operacional **Lilya** com **Kollontai 2.3.0**, **GOSPLAN 1.1.0** e **GOST 3.1.0**.

---

## 1. Quebras de Contrato (*Breaking Changes*)

1. **SSOT Declarativa em `.gost/profile.toml`:** Projetos sob Lilya devem declarar `url`, `version`, `languages` e `locales` exclusivamente em `.gost/profile.toml` (sem `GOSTVER` nem `.rules/`).
2. **Banimento de Links Normativos Sem Versão:** Toda referência a normas e perfis aponta estritamente para URLs imutáveis `{base_url}/{version}/RULES.md`.

---

## 2. Mutação de Regras Declarativas (`.gost/rules.toml`)

- **Modificadas (~):**
  - `docs_url` das portarias `LILYA-001` a `LILYA-009` atualizados para `https://lilya.2lp.in/2.3.0/rules/LILYA-00X`.

---

## 3. Ações Manuais Necessárias

1. Utilizar `gossnab new <slug>` para provisionar novos repositórios já em GOST v3 + Lilya 2.3.0.
2. Em repositórios existentes, remover `GOSTVER` / `.rules/` remanescentes.

---

## 4. Ações Automatizáveis via Ferramenta

```sh
cccp gost setup --profile lilya
cccp profile upgrade 2.3.0
cccp check --strict
```
