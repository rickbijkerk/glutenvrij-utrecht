# Glutenvrij Utrecht

Een persoonlijke kaart met plekken in Utrecht waar je glutenvrij kunt ontbijten, lunchen of een snack kunt halen, plus tijdelijke acties (zoals oliebollen).

## Starten

```bash
cd glutenvrij
python3 -m http.server 8000
```

Open daarna http://localhost:8000 in je browser.

Op je telefoon (zelfde wifi): open `http://<ip-van-je-computer>:8000`. "Mijn locatie" werkt dan niet, want browsers staan dat alleen toe op https of localhost.

## Bestanden

- `index.html`: de kaart (Leaflet + OpenStreetMap)
- `data/plekken.json`: alle plekken; dit is het enige bestand dat bij een update verandert
- `vendor/`: Leaflet, lokaal meegeleverd

## Hoe een plek eruitziet

```json
{
  "id": "gys-voorstraat", "naam": "Gys Voorstraat", "adres": "Voorstraat 77",
  "lat": 52.09505, "lon": 5.12255,
  "cats": ["ontbijt", "lunch", "snack", "bakker"],
  "niveau": "100",            // "100" = alles glutenvrij, "opties" = glutenvrije opties
  "wat": "Korte omschrijving van het glutenvrije aanbod",
  "let": "Optionele waarschuwing",
  "zekerheid": "hoog",        // hoog = eigen website / recent, midden = recente reviews, laag = oud of één review
  "bronnen": [{"label": "Eigen website", "url": "https://..."}],
  "tijdelijk": [{"wat": "Oliebollen", "van": "2026-11-30", "tot": "2026-12-31",
                 "bestellenTot": "2026-11-28", "info": "...", "url": "https://..."}]
}
```

Tijdelijke acties verdwijnen vanzelf van de kaart na de `tot`-datum.

## Wekelijkse update (prompt voor een Claude-sessie)

> Werk `data/plekken.json` bij voor Glutenvrij Utrecht. Zoek met Exa naar nieuwe of veranderde glutenvrije ontbijt-, lunch-, snack- en bakkersplekken in de stad Utrecht (alleen woonplaats Utrecht: geen Vleuten, De Meern, Zeist, Nieuwegein of andere plaatsen), en naar tijdelijke glutenvrije acties (seizoensproducten, pop-ups). Check de eigen websites van bestaande plekken met zekerheid "midden" of "laag". Geocodeer nieuwe adressen via de PDOK Locatieserver met `fq=woonplaatsnaam:Utrecht`; vindt PDOK het adres niet binnen Utrecht, dan valt de plek af. Verwijder verlopen tijdelijke acties, zet `bijgewerkt` op vandaag, en vat samen wat er nieuw is.

Let bij elke update op:
- **Meerdere vestigingen**: check of een zaak meer locaties heeft (FLFL bleek er twee te hebben).
- **Geen huisnummer** = pin bij benadering: zoek het exacte adres op.
- **Snackbars en ijssalons** staan bijna nooit in lunch- of ontbijtlijstjes. Zoek apart op 'aparte glutenvrije frituur' en op de verkooppunten van VA Foods.
- **Gesloten zaken**: oude lijstjes noemen nog plekken die dicht zijn (The Food Club, dicht sinds mei 2025). Check altijd de eigen website.
- **Reviews op Find Me Gluten Free** noemen soms plekken die niet in de stadslijsten staan (Dikke Dries, Toko Pedis).

Bronnen die goed werkten: eigen websites en menukaarten, Find Me Gluten Free (stadslijsten), ikbenglutenvrij.nl, ookeenoliebol.nl, vorascan.nl, indebuurt.nl, beaufood.nl, vafoods.eu (verkooppunten), maakhetglutenvrij.nl, HappyCow, spinach.guide.

## Snacklab (lokaal)

`prive/` is een aparte, private repository en staat niet op GitHub Pages. Start de server vanuit de projectmap en open http://localhost:8000/prive/ voor de prijsvergelijking per stuk en per 100 g, en de weergave per webshop met verzendkosten.
