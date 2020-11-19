# Kiel la piktogramoj venas en la retpaĝojn

Piktogramojn ni kreas per la programo `metapost`, kiu venas kune kun `latex`. Ni priskribas ilin geometrie kiel linioj, kurboj, formoj... kaj tiel povas transformi ilin al laŭbezone grandaj grafikoj (PNG) kaj ankaŭ vektoraj grafikoj (SVG) kaj tiel eĉ manipuli la kolorojn per stildifinoj (CSS).

La fontotekstoj troviĝas en `voko-grundo/smb/*.mp` kaj tie sub `bin/` ankaŭ la transform-skriptoj `mp2png_svg.sh` kaj `svg2css.sh`.

Por la fakoj ni uzas momente la formon PNG, sed por butonoj kaj referencoj ni uzas la formon SVG, ĉar tiel ni povas ekz-e krei helajn por malhela fono kaj malhelajn por hela fono. La SVG-kodon ni rekte skribas kiel fonbildoj en CSS, ĉar skribi ilin rekte en la artikolojn ne estus sufiĉe fleksebla.

La transforma procedo estas enskribita en `Dockerfile` ĉe la projekctoj `voko-formiko`kaj `voko-araneo`.
