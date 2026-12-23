# BarCode Pro 2.0

Créer, imprimer, scanner et retrouver des codes-barres et des QR codes, en local, sans abonnement.

## Fonctions

- **Créer** : Code 128, EAN-13, EAN-8, UPC-A, ITF-14, Code 39 et QR codes (lien, Wi-Fi, contact, e-mail, téléphone). Aperçu immédiat, clé de contrôle calculée ou vérifiée. Export PNG, SVG, JPG, WebP.
- **En série** : import Excel ou CSV, contrôle ligne par ligne, images en ZIP.
- **Étiquettes** : planches A4 (21, 24, 40, 65) ou imprimante à étiquettes, en PDF vectoriel.
- **Scanner** : caméra de l'ordinateur, téléphone sur le même réseau, image ou douchette USB. Liste d'inventaire exportable.
- **Vérifier et retrouver** : contrôle d'un code, journal avec recherche, statistiques et exports.

## Lancer

Windows : `lancer.bat`. Linux ou macOS : `./lancer.sh`. Ou :

```bash
python -m pip install -r requirements.txt
python app.py
```

Puis ouvrir `http://127.0.0.1:5000`.

## Documentation

| Document | Contenu |
|---|---|
| [Premier jour](docs/Premier-jour.pdf) | Installer et réussir une première étiquette |
| [Manuel d'utilisation](docs/Manuel-d-utilisation.pdf) | Toutes les fonctions |
| [Présentation du projet](docs/Presentation-du-projet.pdf) | À partager |
| [Preuves](docs/Preuves.pdf) | Tests et limites |

## Organisation

```text
app.py                  Routes et sécurité
services/codes.py       Normes, clés de contrôle, dessin des codes
services/scan.py        Lecture des codes dans une image
services/telephone.py   Liaison avec le téléphone, ouverte à la demande
services/lots.py        Import Excel ou CSV, archive ZIP
services/etiquettes.py  Planches PDF
services/journal.py     Journal JSON, statistiques, exports
tests/                  python -m unittest discover -s .
```

## Sécurité

L'application répond seulement sur cet ordinateur. La liaison avec le téléphone est un serveur séparé : il n'expose que la page de scan, il est protégé par une clé aléatoire et s'arrête après une heure sans scan. Le mot de passe d'un QR code Wi-Fi n'est pas écrit dans le journal.

## Auteur

**OLEKO DIOMBA Glodi-Placide**, dit Glodi-Claver. [Portfolio](https://glodyclaver-ui.github.io/glodyclaver.github.io/)
