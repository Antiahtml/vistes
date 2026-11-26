# Generador de fitxes de vistes

**Web:** https://antiahtml.github.io/vistes/

Web per crear peces 3D (cubs + talls inclinats) i generar fitxes i exàmens de vistes
(alçat, planta i perfil esquerre, sistema europeu) en català, castellà i gallec.

La web és `index.html` més la carpeta `logos`. No cal instal·lar res.

## Peces automàtiques

A la pestanya **Peces**:

- **🎲 Peça aleatòria**: crea una peça del nivell triat i l'obre a l'editor per revisar-la. Amb
  **🎲 Una altra aleatòria** (dins l'editor) en surt una altra. No es desa fins que prems **Desar**.
- **🎲 Generar lot de N**: crea N peces del nivell triat i les desa directament («Aleatòria 1, 2…»).
- **🎲 Versions** (a cada peça): crea versions de la mateixa mida amb alguns cubs o talls canviats
  («Nom · v1, v2…»).

Les peces no són del tot a l'atzar: són blocs esglaonats que pugen cap al fons i cap a la dreta
(sense voladissos), amb talls típics que es veuen en perspectiva: rampes, cantonades retallades i
xamfrans verticals. Fàcil: base 3×3 i 0–1 rampa. Mitjà: base 3×3 o 4×4 i 1–2 talls. Difícil: base
4×4 i 2–3 talls.

## Dossier de repàs

A **Documents → ＋ Nou dossier de repàs** tries una **peça inicial** (la més fàcil) i una **peça final**
(el nivell que vols assolir). La web prepara un dossier per temes, i només hi posa els que calen per
arribar a la peça final: 0) què són les vistes, 1) peces de cubs, 2) diverses alçades, 3) rampes,
4) xamfrans verticals, 5) cantonades retallades i 6) línies ocultes.

Cada tema té una explicació, un **exemple resolt** i exercicis **«Ara tu»** amb peces noves que pugen de
dificultat. Al final hi ha l'exercici amb la peça final. Pots triar quantes peces surten a cada exercici
i quins tipus d'exercici vols. Amb **🎲 Generar altres peces** canvien les peces dels exercicis.

Per imprimir-lo: **Generar PDF → Enunciat** (dossier per a l'alumnat) i, a part,
**Generar PDF → Solucionari** (només les solucions dels exercicis «Ara tu» i del final).

## Publicar-la a GitHub Pages

1. Crea un repositori nou a GitHub (per exemple `vistes`), públic.
2. Puja-hi el fitxer `index.html` i la carpeta `logos` (botó **Add file → Upload files**).
3. Ves a **Settings → Pages**. A *Branch* tria `main` i la carpeta `/ (root)` i desa.
4. Al cap d'un minut la web estarà a `https://EL-TEU-USUARI.github.io/vistes/`.

Per actualitzar-la, torna a pujar els fitxers que hagin canviat i substitueix els anteriors.

## On es guarden les dades

- Cada persona que obre la web té les seves dades (centres, logos, peces i documents)
  **només al seu navegador**. No s'envia res a cap servidor.
- A la pestanya **Dades** es poden exportar a un fitxer `.json` (còpia de seguretat,
  canvi d'ordinador o compartir peces amb un company) i tornar-les a importar.
- Si s'esborren les dades de navegació del lloc, es perd el que no s'hagi exportat.

## Requisits

Cal connexió a internet: el motor 3D (Three.js i Manifold) es carrega des de jsDelivr.

## Provar-la a l'ordinador

Obrir `index.html` amb doble clic pot no funcionar per les restriccions del navegador
amb els mòduls. Millor amb un servidor local:

```bash
python3 -m http.server 8765
```

i obrir `http://localhost:8765`.
