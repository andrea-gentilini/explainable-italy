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

Next.js ed `eslint-config-next` sono fissati alla versione `16.4.6`, che include le [correzioni di sicurezza della 16.4.5](https://github.com/vercel/next.js/releases/tag/v16.4.5). Il sito distribuisce file statici su GitHub Pages. Il workflow verifica le dipendenze di produzione (gravità alta o superiore) e quelle di sviluppo (gravità moderata o superiore) a ogni verifica.

Per gli strumenti di sviluppo che richiedono `minimatch` 10, pnpm usa il ramo 11 a partire dalla versione `11.0.9`. Il lockfile registra la versione installata e consente di riprodurre le verifiche. La versione `11.0.9` include le correzioni di [GHSA-cf2h-pxjq-68xw](https://github.com/advisories/GHSA-cf2h-pxjq-68xw) e [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4).

Gli strumenti di sviluppo usano `cross-spawn` `7.1.0`, che include la correzione per [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m) su Windows.

---

<a id="english"></a>

## English

### Reporting a vulnerability

Do not disclose sensitive security details in a public GitHub issue.

Please use the private “Report a vulnerability” feature in the repository’s Security tab on GitHub. Include the potential impact, steps to reproduce the issue and, if available, a suggested fix.

The project exports a static site: it uses no profiling cookies, advertising or identifying trackers, and only includes the official Cloudflare Web Analytics beacon when `NEXT_PUBLIC_CLOUDFLARE_ANALYTICS_TOKEN` is explicitly set at build time for aggregate-only access statistics. The hosting infrastructure may still retain standard technical access logs; dependencies and release workflows remain part of the security surface.

### Dependency audit

Next.js and `eslint-config-next` are pinned to `16.4.6`, which includes the [16.4.5 security fixes](https://github.com/vercel/next.js/releases/tag/v16.4.5). The site serves static files on GitHub Pages. Each CI verification audits production dependencies at high severity and above, and development dependencies at moderate severity and above.

For development tooling that requests `minimatch` 10, pnpm uses the 11.x series starting at `11.0.9`. The lockfile records the installed version for reproducible checks. Version `11.0.9` includes the fixes for [GHSA-cf2h-pxjq-68xw](https://github.com/advisories/GHSA-cf2h-pxjq-68xw) and [GHSA-c859-jr93-m5j4](https://github.com/advisories/GHSA-c859-jr93-m5j4).

Development tooling resolves `cross-spawn` `7.1.0`, which includes the Windows fix for [GHSA-ghv9-86vm-4v8m](https://github.com/advisories/GHSA-ghv9-86vm-4v8m).
