# CI kontrollimine

| Katse | Oodatav tulemus | Tegelik tulemus | Selgitus |
|-------|-----------------|-----------------|----------|
| Korrektne programm |pushisime githubi|Kõik toimus|sai pushitud githubi sest programm oli korrektne|
| Süntaksiviga |et katse ebaõnnestub| Katse ebaõnnestus|koodis on kirjavigu ja arvuti ei saa sellest aru|
| Käitusaegne viga |ebaõnnestub|ebaõnnestub|programm jookseb töötamise ajal kokku (sest oli tegemist nulliga jagamisega)|
| Loogikaviga |ebaõnnestub|õnnestub|programm töötab lõpuni, aga annab vale vastuse.|

## Järeldused

1. Milliseid vigu suudab meie CI tuvastada?
süntaksivigu ja käitusaegseid vigu.
2. Milliseid vigu meie CI veel ei tuvasta?
loogikavigu
3. Miks on vaja üksusteste?
Et kontrollida, kas programm arvutab õigesti ja leida üles loogikavead