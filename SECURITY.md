# Sicurezza / Security

**[Italiano](#italiano) · [English](#english)**

---

<a id="italiano"></a>

## Italiano

### Segnalare una vulnerabilità

Non pubblicare dettagli sensibili in una issue pubblica.

Usa la funzione privata “Report a vulnerability” nella scheda Security del repository GitHub. Indica l’impatto, i passaggi per riprodurre il problema e, se disponibile, una proposta di correzione.

Il progetto è un sito statico: non usa cookie di profilazione, pubblicità o tracker identificativi e può includere, solo se configurato in compilazione tramite `NEXT_PUBLIC_CLOUDFLARE_ANALYTICS_TOKEN`, il beacon ufficiale di Cloudflare Web Analytics per statistiche d’accesso esclusivamente aggregate. L’infrastruttura di hosting può comunque conservare normali log tecnici; dipendenze e flusso di pubblicazione restano parte della superficie di sicurezza.

### Verifica delle dipendenze

Next.js ed `eslint-config-next` sono fissati alla versione `16.5.3` ed `eslint` alla versione `10.17.0`. Il sito distribuisce file statici su GitHub Pages. Il workflow verifica le dipendenze di produzione (gravità alta o superiore) e quelle di sviluppo (gravità moderata o superiore) a ogni verifica.

Il lockfile risolve senza override personalizzati `cross-spawn` `7.1.2` (correzioni per [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) e [GHSA-w3gc-668g-rf8f](https://github.com/advisories/GHSA-w3gc-668g-rf8f)), `semver` `6.3.2` e `7.8.6` (correzione per [GHSA-rfgr-cjwv-66j6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6)) e `minimatch` `11.0.27` (correzioni per [GHSA-cf2h-pxjq-68xw](https://github.com/advisories/GHSA-cf2h-pxjq-68xw), [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4) e [GHSA-3924-r96c-gp9w](https://github.com/advisories/GHSA-3924-r96c-gp9w)), con zero vulnerabilità note nell’audit completo.

---

<a id="english"></a>

## English

### Reporting a vulnerability

Do not disclose sensitive security details in a public GitHub issue.

Please use the private “Report a vulnerability” feature in the repository’s Security tab on GitHub. Include the potential impact, steps to reproduce the issue and, if available, a suggested fix.

The project exports a static site: it uses no profiling cookies, advertising or identifying trackers, and only includes the official Cloudflare Web Analytics beacon when `NEXT_PUBLIC_CLOUDFLARE_ANALYTICS_TOKEN` is explicitly set at build time for aggregate-only access statistics. The hosting infrastructure may still retain standard technical access logs; dependencies and release workflows remain part of the security surface.

### Dependency audit

Next.js and `eslint-config-next` are pinned to `16.5.3` and `eslint` to `10.17.0`. The site serves static files on GitHub Pages. Each CI verification audits production dependencies at high severity and above, and development dependencies at moderate severity and above.

The lockfile resolves without custom overrides `cross-spawn` `7.1.2` (fixes for [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) and [GHSA-w3gc-668g-rf8f](https://github.com/advisories/GHSA-w3gc-668g-rf8f)), `semver` `6.3.2` and `7.8.6` (fix for [GHSA-rfgr-cjwv-66j6](https://github.com/advisories/GHSA-rfgr-cjwv-66j6)) and `minimatch` `11.0.27` (fixes for [GHSA-cf2h-pxjq-68xw](https://github.com/advisories/GHSA-cf2h-pxjq-68xw), [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4) and [GHSA-3924-r96c-gp9w](https://github.com/advisories/GHSA-3924-r96c-gp9w)), reporting zero known vulnerabilities across the full dependency audit.
