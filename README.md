# gost-profile-lilya

Perfil Operacional **Lilya** (`2.4.0`) para a norma **[GOST 3.2.0](https://gost.2lp.in/3.2.0/RULES.md)**, estendendo **[Kollontai 2.4.0](https://kollontai.2lp.in/2.4.0/RULES.md)**.

## 📋 Metadados e Artefatos Versionados

- **ID do Perfil:** `lilya` (`2.4.0`)
- **Herança (`inherits_from`):** [`kollontai.2lp.in/2.4.0/RULES.md`](https://kollontai.2lp.in/2.4.0/RULES.md)
- **Especificação (`2.4.0`):** [`lilya.2lp.in/2.4.0/RULES.md`](https://lilya.2lp.in/2.4.0/RULES.md) · [`profile.md`](./profile.md)
- **Regras (`2.4.0`):** [`lilya.2lp.in/2.4.0/RULES.toml`](https://lilya.2lp.in/2.4.0/RULES.toml) · [`rules.toml`](./rules.toml)
- **Catálogo de Versões:** [`lilya.2lp.in/versions.json`](https://lilya.2lp.in/versions.json)
- **Forja Canônica:** [Forgejo em Gambi](https://gambi.2lp.in/lumen/gost-profile-lilya) · [Espelho Codeberg](https://codeberg.org/lumenpink/gost-profile-lilya)

## 🎯 Especializações e Uso

1. **Dia Zero e SSOT (`.gost/profile.toml`):** Provisione repositórios com `gossnab new <slug>` (que aciona `cccp gost setup` e `cccp hook --install`).
2. **Forja Primária e Push Mirrors:** `gambi.2lp.in` como origem única e espelhos passivos (`pushurl = no_push`).
3. **Rodapé Transfeminista em 2 Linhas:** `Orgulhosamente produzido por uma travesti latina 🏳️‍⚧️ :)` + `{App} v{LongVersion} • por Lumen Pink • Brasil 🇧🇷 • {Licença}`.
4. **Distribuição e CD:** Banca (`banca.2lp.in`), retenção 5/10 no R2 e deploy via Kombinat (`compose.yaml`, `obizero`/`obione`/`obitwo`).

## 🚀 Verificação de Conformidade

```bash
./tests/audit_profile.sh
cccp check --strict
```

## 📄 Licença

Distribuído sob [CC-BY-SA-4.0](./LICENSE). Feito com carinho travesti por [Lumen Pink](https://lumen.pink).
