# PISS – Pípulagnir í stóru og smáu

Vefsíða fyrirtækisins. Ein síða (`index.html`), engin uppsetning eða byggingarskref. Hýst með GitHub Pages.

## Fylla út upplýsingar

Neðst í `index.html` er `SITE`-hluturinn. Fyllið út reitina þar og textinn uppfærist alls staðar á síðunni, líka „Hringja"-hnapparnir:

```js
const SITE = {
  simi: "",       // t.d. "555 1234"
  netfang: "",    // t.d. "piss@piss.is"
  svaedi: "",     // t.d. "Höfuðborgarsvæðið"
  kennitala: ""   // t.d. "000000-0000"
};
```

Auðir reitir sýna sviga-texta á síðunni, t.d. `[SÍMANÚMER]`. Kennitalan er undantekning: hún birtist ekki í fætinum fyrr en hún er fyllt út.

## Verðskrá

Verðin eru í `SITE.verd` á sama stað, í krónum án vsk.:

```js
verd: {
  timagjald: 11000,     // kr. á klst.
  verkfaeragjald: 10,   // % ofan á vinnu
  akstur: 5000,         // kr. á ferð innan höfuðborgarsvæðisins
  vsk: 24               // %
}
```

Síðan reiknar sjálf verð með vsk. og dæmið í kaflanum „Verðskrá". Textarnir við hvern lið eru í HTML-inu í sama kafla.

## Annað sem þarf að yfirfara

- **Starfsmenn:** myndir og nöfn eru í kaflanum „Starfsmenn" í `index.html`, myndirnar í `assets/`.
- **Þjónusta:** listinn er almennur píparalisti. Takið út það sem fyrirtækið sinnir ekki.
- **Lógó:** `assets/logo.png` er klippt úr myndinni sem var send. Skiptið henni út fyrir frumskrána ef hún er til.

## Eigið lén

Til að nota eigið lén (t.d. `piss.is`): Settings → Pages → Custom domain, og vísa léninu á GitHub Pages hjá lénaskráningaraðilanum.
