# 日本犯罪ニュースマップ · Japan Crime News Map

Mapa kriminálních zpráv z Japonska. Skript stahuje RSS (NHK, Yahoo!, Asahi, Mainichi), vybírá kriminálky,
přiřazuje je k prefekturám a stránka je zobrazí na mapě. Vše běží zdarma v GitHub Actions a GitHub Pages.

## Nasazení (jednou)
1. Vytvořte **nový veřejný repozitář** a nahrajte do něj obsah této složky (včetně skryté složky `.github`).
2. **Settings → Actions → General → Workflow permissions → Read and write permissions → Save.**
3. **Settings → Pages → Build and deployment → Source: GitHub Actions.**
4. **Actions → Update news and deploy → Run workflow.** Po zelené fajfce je adresa stránky v logu kroku `deploy`
   (a v Settings → Pages). Dál se data aktualizují sama každých 30 minut.

## Struktura
- `site/index.html` – mapa (Leaflet), `site/data/news.json` – data (ukládá je workflow)
- `scripts/fetch_news.py` – stahování a třídění zpráv (jen standardní knihovna Pythonu)
- `.github/workflows/update.yml` – plánované stahování + nasazení na Pages

Zdroje, klíčová slova a města upravíte v horní části `scripts/fetch_news.py`.
Ukládá se jen titulek, krátký výtah a odkaz na originál.
