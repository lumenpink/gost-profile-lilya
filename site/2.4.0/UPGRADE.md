---
standard: "lilya"
tier: "operational"
version: "2.4.0"
replaces: "2.3.0"
valid_since: "2.1.0"
breaking: true
---

# Guia de Migração: Perfil Lilya 2.3.0 ➔ 2.4.0

Este documento consolida as alterações contratuais e os passos operacionais para elevar um repositório regulado da versão `2.3.0` para `2.4.0`. A 2.4.0 é o elo final da revisão de 2026-12 (pacote lumen/gost#50, cascata lumen/gost#55): herda a **Kollontai 2.4.0**, a **GOSPLAN 1.2.0** e a **GOST 3.2.0**, e reclassifica as severidades do catálogo LILYA pela diretriz em camadas. Migração linear: `replaces` na `2.3.0`, trilha válida desde a `2.1.0` (`valid_since`). A declaração de perfil do repositório consumidor vive em `.gost/profile.toml`, que passa a pinar esta versão.

---

## 1. Quebras de Contrato (*Breaking Changes*)

- **Herança nova em toda a cadeia:** o `inherits_from` passa a apontar para `https://kollontai.2lp.in/2.4.0/`, e as referências normativas sobem para GOST 3.2.0 e GOSPLAN 1.2.0 — incluindo as cláusulas novas da GOST (merge exclusivo da forja, §5.1 cl. 10; waiver sem referência inexistente, §14.2; publicação dos normativos só por tag, §10.5).
- **Remontagem obrigatória dos artefatos compilados:** `.gost/GOST.md` e `.gost/rules.toml` gerados a partir da cadeia 2.3.0 não valem para a 2.4.0; a remontagem via `cccp profile assemble` é parte da migração.

---

## 2. Mutação de Regras Declarativas (`rules.toml`)

- **Adicionadas (+):** nenhuma regra nova neste catálogo.
- **Removidas (-):** nenhuma.
- **Modificadas (~):**
  - `LILYA-002` e `LILYA-006`: severidade reclassificada de `error` para `warn` pela diretriz de severidades em camadas (GOST §17) — conteúdo editorial é forma, sem exceção pela carga identitária da LILYA-002 (julgamento confirmado pela operadora em 2026-12-15); as demais 7 regras seguem em `error` por contrato ou metadado canônico.
  - Todas as regras: `docs_url` passa a apontar para `https://lilya.2lp.in/2.4.0/rules/<id>`.

---

## 3. Ações Manuais Necessárias

1. Atualizar `.gost/profile.toml` para pinar a Lilya 2.4.0 **somente nos repositórios que decidirem adotá-la** — a adoção é voluntária e desacoplada; nenhum repositório é obrigado a sair da 2.3.0 por causa desta cascata.
2. Revisar waivers existentes: sem referência a ticket e motivo, deixam de valer (GOST §14.2).

---

## 4. Ações Automatizáveis via Ferramenta

- `cccp profile upgrade`: atualiza a versão em `.gost/profile.toml` e remonta as regras em cascata a partir dos elos novos (GOST 3.2.0 → GOSPLAN 1.2.0 → Kollontai 2.4.0 → Lilya 2.4.0).
- `cccp profile assemble`: remonta `.gost/GOST.md` e `.gost/rules.toml` a partir da cadeia publicada nova.
