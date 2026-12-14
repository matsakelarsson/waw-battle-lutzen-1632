# The Battle of Lützen, 16 November 1632

The battle minute by minute, from the fog of the morning to nightfall: part of
[World at War](https://matsakelarsson.github.io/world-at-war/#/war/thirty-years-war/10),
where it opens from the Thirty Years' War's step "Into Bavaria, and death at
Lützen".

**Site:** https://matsakelarsson.github.io/waw-battle-lutzen-1632/
(`#/t/12:50/follow/gustavus` follows Gustavus Adolphus to where tradition puts
his death).

- 52 units: both armies' brigades, foot squadrons, cavalry, guns and baggage,
  with Pappenheim's horse arriving about noon and his foot at dusk.
- 10 people to follow: Gustavus Adolphus, Bernhard of Saxe-Weimar,
  Knyphausen, Stålhandske, Nils Brahe, Wallenstein, Holk, Piccolomini,
  Pappenheim and Isolani.
- 16 moments. Where the sources disagree (times, numbers, the order of the
  Swedish brigades, where and when Gustavus fell, who won) the text says so.

Unit positions are reconstructions from the sources' descriptions, placed
against the road, the town, the windmills and the Floßgraben; see the notes in
`battle.yaml`. Its main source is André Schürger's thesis (University of
Glasgow, 2015), with the battlefield archaeology.

## Sources

- André Schürger, The Battle of Lützen: an examination of 17th century military material culture (PhD thesis, University of Glasgow, 2015)
- Battle of Lützen (1632) - English Wikipedia
- Schlacht bei Lützen - German Wikipedia
- Slaget vid Lützen - Swedish Wikipedia
- Gustav-Adolf-Denkmal (Lützen) - German Wikipedia
- Gottfried Heinrich Graf zu Pappenheim - English Wikipedia
- Dodo zu Innhausen und Knyphausen - English Wikipedia
- Nils Brahe den äldre - Swedish Wikipedia
- Nicklisch, Ramsthaler, Meller, Friederich, Alt: The face of war - trauma analysis of a mass grave from the Battle of Lützen (1632), PLOS ONE 2017
- OpenStreetMap (town, castle, B87, Floßgraben, villages, Schwedenstein)

## The ground

The ground is the battle's, not today's. The relief is estimated: today's
elevation (Copernicus GLO-30 DEM, © DLR e.V. 2010–2014 and © Airbus Defence and
Space GmbH 2014–2018, provided under COPERNICUS by the European Union and ESA)
smoothed to its broad lie, with the later works left out and filled in from the
ground round them (the A9 and A38, the railways, the Gustav Adolf lignite mine
south of Röcken, landfills, spoil heaps, later suburbs and woods); then the
landforms the sources tell of are added: the Via Regia's hollow way (Schürger's
trenches), the windmill hill, the rise of Hill 126, the Floßgraben and its arm.
Smoothed this way, the battlefield lies at 115–126 m, as Schürger measured it.
The ground cover is the open loess ploughland of November, after the harvest,
with Lützen's walled gardens, the wet ground by the Mühlgraben, meadows and
village gardens; Lützen within its wall, gates and castle moat follows the 1710
field map (via Schürger) and Merian's 1650 view. Houses are drawn along the
streets of each block at the period's sizes: the sources give the blocks, not
each house. What is estimated is marked so in `battle.yaml`, with why.

## Working on it

Made from [waw-battle-template](https://github.com/matsakelarsson/waw-battle-template):
its README tells the `battle.yaml` format and BATTLES.md how battle sites
work. `npm install`, `npm test`, `npm run build`, `node tools/serve.mjs`.
`npm run tracks` checks the tracks; the findings the battle means are listed,
with why, in `research/check-allow.txt`.

GPL-3.0 (LICENSE), with the attribution terms in NOTICE.md.
