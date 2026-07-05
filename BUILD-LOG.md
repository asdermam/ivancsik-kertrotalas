# Iváncsik Mihály e.v. – kertrotálás — build log

Demó weboldal a workflow (AI WORKFLOW vault) szerint. Lead #5.

## Step 1 — Kontextus
- **Cég:** Iváncsik Mihály e.v. — kertrotálás, gépi talajmarás, talajlazítás
- **Cím:** 2113 Erdőkertes, Liget utca 12. · **Tel:** 06 20 484 8843 · **E-mail:** ivancsikm@gmail.com · **Facebook:** kertrotalas
- **Nyitvatartás:** H–P 16:00–20:00, Szo 8:00–16:00, V zárva · **Szezon:** tavasz és ősz
- **Szolgáltatás:** udvarok, telkek, veteményesek gépi rotálása — ültetésre kész, fellazított talaj a kézi ásás helyett
- Forrás: https://kertesivallalkozasok.hu/item/ivancsik-mihaly-e-v-kertrotalas/

## Step 2 — ChatGPT prompt + dizájn kutatás (ÚJ chat a leadhez)
ChatGPT (browser, új chat) tartalmi/strukturális terve (a TARTALOMHOZ; kódot/vizuált Claude készít):
Szekciók: Hero → Probléma („Ismerős a probléma?") → Mit jelent a kertrotálás → Milyen területek (veteményes/kiskert/telek/szezonális) → Előnyök → Folyamat (kapcsolat→egyeztetés→helyszíni munka→kész talaj, + akadály-figyelmeztetés) → Szolgáltatási terület → Szezonális ajánlás → GYIK → Kapcsolat (tel/email/cím/FB/nyitvatartás) → Záró CTA.
Hangnem: magyaros, természetes, közvetlen, bizalomkeltő, helyi szolgáltatóhoz illő; kerülni a túlzó ígéreteket és a startupos nyelvet. Fő CTA: telefonhívás (helyi szolgáltatásnál a leggyorsabb konverzió). SEO kulcsszavak: „kertrotálás Erdőkertes", „gépi talajmarás", „talajlazítás", „veteményes előkészítés".

Dizájn kutatás (awwwards / landscape, garden): meleg, földes színek (zöld/barna/krém), organikus textúrák, természetes megjelenés → bizalom, kézműves érzet, NEM generikus.

**Választott dizájn irány (Claude sajátja):** meleg zab/krém + földbarna + friss fűzöld + agyag (terrakotta) akcent; „szántott talaj" (furrow) motívum; kézzel írt Caveat akcentek a személyes, helyi érzethez. Betűk: Schibsted Grotesk (display) + Nunito Sans (body) + Caveat (kézírás).

## Step 2 — Logó (ChatGPT kép-generálás, ugyanabban a chatben)
Egy generálásra megfelelő lett: kör alakú embléma — zöld hajtás/palánta nő ki a fellazított, rotált talaj barázdáiból (friss zöld + földbarna, krém háttéren). Pontosan a „kert + talajlazítás" jelképe. 128×128-ra méretezve (~18 kB), a Vite `assetsInlineLimit` felhúzva → base64-ként a build egyfájlos HTML-jébe kerül. Fejlécben és footerben `rounded-full` körben.

## Step 3 — Build & test
**Build:** Vite + React 18 + Tailwind v4, `vite-plugin-singlefile` → egy `dist/index.html` (~234 kB, minden inline).
Szekciók: Header (sticky + mobil menü) · Hero (logó + kép + „gépi rotálás" kártya + furrow divider) · Probléma · Szolgáltatás (mit jelent + „amit kap" + 4 terület-kártya) · Előnyök (zöld sáv) · Folyamat (4 lépés + „Jó tudni" akadály-figyelmeztetés) · Szezon+terület · GYIK (React accordion) · Kapcsolat (tel/email/**Cím→Google Maps**/Facebook/nyitvatartás + űrlap) · Footer.

**Tesztelés (Playwright MCP, `http://localhost:5174`):**
- Console: 0 hiba, 0 figyelmeztetés.
- Reszponzivitás: 390 (mobil) és 1440 (desktop) — layout minden töréspontnál rendben, tartalom hiánytalan.
- Interakciók: GYIK accordion nyit/zár ✓ ; mobil menü nyílik/záródik, 6 link ✓.
- Linkek: logó + hero kép betölt (128px / garden); **Cím → Google Maps** (2 link, új lap), Facebook (2), tel: (6) ✓.
- A „Cím → Google Maps" a korábbi hiba (vault Mistakes) tanulsága alapján eleve beépítve.

## Step 4 — Publikálás (GitHub)
_(következik)_
