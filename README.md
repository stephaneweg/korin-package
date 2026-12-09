# korin-package

Le dépôt des paquets de Korin OS, servi par GitHub Pages et lu par `pkg` (docs/PAQUETS.md de KorinOS).

| Chemin | Contenu |
|---|---|
| `index-pi4.txt`, `index-pi4.sig` | l'index signé du Raspberry Pi 4 |
| `index-pi5.txt`, `index-pi5.sig` | l'index signé du Raspberry Pi 5 |
| `index-pc.txt`, `index-pc.sig` | l'index signé du PC (x86-64) |
| `pi/` | les archives du Pi, communes aux deux modèles |
| `pi/pi4/`, `pi/pi5/` | les archives propres à un modèle |
| `pc/` | les archives du PC |

Les archives de plus de 100 Mo (ou découpées) sont dans la Release « packages » de KorinOS : l'index donne leur
adresse complète. Rien ici ne s'écrit à la main : `tools/pkg/pub.py` et `tools/pkg/publish.sh` de KorinOS publient,
signent et poussent.
