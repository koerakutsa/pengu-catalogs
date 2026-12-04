# Pengu Eesti Kataloogid

GitHubis hostitud Stremio/Nuvio addon Eesti filmidele ja sarjadele. Addon annab
`catalog`, `meta` ja `stream` vastused. Nuvio Android TV ei käivita kohalikke
JavaScript-pluginaid `duoplay:`, `err:` või `lasteekraan:` ID-de jaoks, seega
annab voolingid sama addon otse.

## Install (Nuvio)

**Addons** (mitte Plugins) → lisa:

```
https://raw.githubusercontent.com/koerakutsa/pengu-catalogs/main/manifest.json
```

Kui addon oli juba paigaldatud, värskenda või paigalda see uuesti, et Nuvio
loeks manifesti uued `stream` ja otsingu kataloogid. Mobiilse Nuvio pluginad võivad jääda
alles muude kataloogide jaoks, kuid Eesti kataloogid ei vaja neid.

## Streamid

Addon annab voolingid aadressilt `stream/{movie|series}/{id}.json`.
ERR-i DRM-kaitsega kirjetele annab addon valiku **„ava ERR-is (DRM)”**.
Nuvio Android TV avab selle ERR-i ametlikul lehel välises brauseris; see ei ole
Nuvio mängijas esitatav voog. Vaatamine sõltub ERR-i õigustest, asukohast ja
seadme brauseri toest. Kirjed, millele ERR ei anna üldse meediat, võivad jääda
voovalikuta. Olemasolevaid mängitavaid voofaile uuendused ei kustuta.

## Kataloogid

| ID | Sisu |
|----|------|
| duoplay | DuoPlay filmid + sarjad |
| jupiter | ERR Jupiter filmid + sarjad |
| err-archive | ERR Arhiiv (sama VOD inventuur, teine id-prefix) |
| lasteekraan | Lasteekraan filmid + sarjad |

## Otsing

Addoni otsingukataloogid ilmuvad ainult Nuvio otsingus. Kirjuta pealkirja
**neli esimest tähte või numbrit järjest**, jättes pealkirjas olevad tühikud
ja kirjavahemärgid vahele. Näiteks „Katie” annab nelja märgiga `kati`.
Tavaline väiketähtedega, esisuurtähega ja suurtähtedega kirjapilt on indeksis.
ERR Arhiivi samad pealkirjad on otsingus Jupiteri kirjena, et vältida duplikaate.
GitHubi staatiline addon ei vasta teistele otsingupikkustele; Nuvio võib nende
puhul näidata päringuviga. Otsing ei kasuta Vercelit ega muud serverit.

## Uuendamine

`.github/workflows/update-all.yml` käivitub iga päev kell 06:00, 11:00 ja
15:00 Tallinna aja järgi, käsitsi GitHubi Actionsi lehelt ning siis, kui
`main`-harus muutuvad `.github/workflows/` või `scripts/` failid. Täisring
uuendab järjest:

1. kataloogid ja metaandmed;
2. neljamärgilise Nuvio otsinguindeksi;
3. mängitavad vood ning ERR-i ametlikud DRM-lingid;
4. DuoPlay subtiitrid;
5. ERR-i subtiitrid.

Kui üks etapp ebaõnnestub, proovivad järgnevad etapid siiski jätkata viimase
`main`-i seisu põhjal; kogu jooks märgitakse ebaõnnestunuks, kuni kõik
vajalikud etapid õnnestuvad. Otsinguindeks jätkab pooleli jäänud muudatustest.
DuoPlay HLS-aadressid võivad allika poolel muutuda. Actionsi viimasest jooksust
näeb iga etapi tulemust.
