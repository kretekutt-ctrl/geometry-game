# CI kontrollimine

| Katse | Oodatav tulemus | Tegelik tulemus | Selgitus |
|-------|-----------------|-----------------|----------|
| Korrektne programm |programm töötab|töötab õigesti|vigu pole|
| Süntaksiviga |programm ei käivitu|kuvatakse veateade|kirjavead|
| Käitusaegne viga |programm katkeb|tekib veateade|viga tekib töötamise ajal|
| Loogikaviga |vale tulemus|programm töötab|programmi loogika on vale|

## Järeldused

1. Milliseid vigu suudab meie CI tuvastada?
Süntaksivead, kompileerimisvead, koodistiili rikkumised ja automaattestides ilmnevad vead.
2. Milliseid vigu meie CI veel ei tuvasta?
Loogikavead, kasutajaliidese probleemid, kasutajakogemuse vead ja vead, mida testid ei kata.
3. Miks on vaja üksusteste?
Üksustestid kontrollivad programmi väikeste osade korrektset toimimist ja aitavad vigu varakult avastada.