# niscouncil-seo

Repository di hosting esterno per `sitemap.xml` del sito [niscouncil.it](https://www.niscouncil.it).

## Perché esiste
Il sito gira su Wix Vibe (Astro headless) che non genera una sitemap XML valida. Questo repo serve solo a esporre il file `sitemap.xml` via GitHub Pages, così Google Search Console e Bing Webmaster Tools possono leggerlo.

## Setup GitHub Pages (una tantum)

1. Vai su **Settings** → **Pages**
2. Source: **Deploy from a branch**
3. Branch: **main** — Folder: **/ (root)**
4. Save

URL finale (entro 1-2 minuti):
```
https://daviden1.github.io/niscouncil-seo/sitemap.xml
```

## Aggiornamento mensile

Il file `sitemap.xml` viene rigenerato automaticamente il 1° di ogni mese da un task Perplexity Computer.

Workflow di update:
1. Scarica il nuovo `sitemap.xml` dal task Perplexity (notifica mensile)
2. Sostituisci il file in questo repo (puoi farlo da web: clicca sul file → matita → drag&drop)
3. Commit
4. Apri Google Search Console → Sitemaps → clicca refresh
5. Apri Bing Webmaster Tools → Sitemaps → resubmit

## Submit iniziale

**Google Search Console**
- Aggiungi proprietà dominio `niscouncil.it`
- Verifica via DNS TXT
- Sitemaps → incolla `https://daviden1.github.io/niscouncil-seo/sitemap.xml` → Submit

**Bing Webmaster Tools**
- Aggiungi sito `https://www.niscouncil.it`
- Sitemaps → incolla lo stesso URL → Submit

**Wix robots.txt**
- Wix Dashboard → Marketing & SEO → SEO Tools → Editor robots.txt
- Sovrascrivi con il contenuto del `robots.txt` di questo repo
