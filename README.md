<p align="center">
  <img src="assets/logo.png" alt="Logo Orical PDF" width="128" height="128">
</p>

<h1 align="center">Orical PDF</h1>

<p align="center">
  <strong>Lecteur et éditeur PDF pour Windows, 100 % hors-ligne.</strong><br>
  Pensé pour les plans (charpente, bâtiment) : annoter, mesurer, organiser les pages, imprimer à la taille réelle.
</p>

<p align="center">
  <a href="https://github.com/orical-app/OricalPDF/releases/latest"><img alt="Dernière version" src="https://img.shields.io/github/v/release/orical-app/OricalPDF?label=version&color=E31414"></a>
  <a href="https://github.com/orical-app/OricalPDF/releases"><img alt="Téléchargements" src="https://img.shields.io/github/downloads/orical-app/OricalPDF/total?label=t%C3%A9l%C3%A9chargements&color=E31414"></a>
  <img alt="Plateforme : Windows" src="https://img.shields.io/badge/plateforme-Windows-0078D4?logo=windows&logoColor=white">
</p>

<p align="center">
  <a href="https://github.com/orical-app/OricalPDF/releases/latest"><strong>Télécharger</strong></a> ·
  <a href="https://orical.app/orical-pdf.html">Site officiel</a> ·
  <a href="#fonctionnalités">Fonctionnalités</a> ·
  <a href="#vérifier-le-téléchargement">Vérifier le téléchargement</a>
</p>

---

Ce dépôt contient uniquement les **versions publiées** d'Orical PDF (installeur, version portable et empreintes SHA-256). Le code source n'y est pas distribué.

## Télécharger

La dernière version est toujours disponible sur la page **[Dernière version](https://github.com/orical-app/OricalPDF/releases/latest)**. Deux fichiers au choix :

| Fichier | Pour qui |
|---|---|
| `OricalPDF-Setup-x.y.z.exe` | **Installeur** : installe Orical PDF pour l'utilisateur courant, sans droits administrateur. |
| `OricalPDF-Portable-x.y.z.exe` | **Portable** : se lance sans installation, rien n'est installé. |
| `SHA256SUMS.txt` | Empreintes SHA-256 pour [vérifier le téléchargement](#vérifier-le-téléchargement). |

**Mise à jour :** lancer le nouvel installeur par-dessus l'ancien ; les réglages, la bibliothèque et les documents sont conservés. Orical PDF ne s'installe pas tout seul : la recherche de mise à jour se contente de signaler qu'une nouvelle version existe.

> **Avertissement de Windows au premier lancement**
> Orical PDF n'est pas signé numériquement. Windows SmartScreen peut donc afficher « Windows a protégé votre ordinateur » au lancement de l'installeur ou de la version portable. Pour continuer : cliquer sur **« Informations complémentaires »**, puis sur **« Exécuter quand même »**. En cas de doute, vérifiez d'abord l'empreinte du fichier (voir plus bas).

## Fonctionnalités

| Domaine | Ce que fait Orical PDF |
|---|---|
| **Lecture** | Onglets, miniatures, signets, recherche, zoom, plein écran, rotation de l'affichage |
| **Annotations** | Texte, modification de texte existant (par recouvrement), formes, flèches, nuages, surlignage, crayon, légende fléchée aimantée, notes, tampons, tampons techniques (silhouettes de profilés et repères de plan), images, signature dessinée |
| **Mesure** | Échelle connue ou calibrage, distances, polylignes, surfaces, angles, cercles, cotes associatives alignées, accroches aux objets (F3) et Ortho (F8), export CSV |
| **Pages** | Rotation, déplacement, duplication, suppression, insertion, recadrage, extraction, division, numérotation ; les signets suivent les pages |
| **Fusion** | Plusieurs PDF en un, plages de pages, rotation par fichier, un signet par fichier |
| **Impression** | Taille réelle (plans A1 / A0), marges, couleur / gris / noir et blanc |
| **Comparaison** | Superposition deux couleurs, côte à côte, fondu, zones modifiées, comparaison du texte, rapport PDF |
| **Formulaires** | Remplissage des champs existants ; création de champs (texte, case, radio, listes, date) par l'extension intégrée « Formulaire » (active par défaut) |
| **Caviardage** | Zones, recherche (mots, e-mail, téléphone, IBAN), application par rastérisation des pages, nettoyage des structures et métadonnées |
| **Document** | Propriétés, protection par mot de passe, optimisation, export des pages en images |
| **Enregistrement** | Annotations « Modifiables » (rééditables à la réouverture, PDF lisible partout) ou « Aplaties » (figées dans la page) |
| **Windows** | « Ouvrir avec » pour les PDF ; un PDF ouvert alors qu'Orical PDF tourne s'ajoute en onglet |

Interface en français. Aide intégrée : touche **F1**.

## Nouveautés de la version 1.8.0

- **Ruban** plus fin et plus aéré ; quand il est trop large pour la fenêtre, de petites flèches aux bords le font défiler, sans barre de défilement.
- **Couleurs** : dans le panneau Propriétés, les couleurs Texte, Fond et Bordure sont indépendantes, chacune avec sa palette et ses couleurs récentes.
- **Zoom** de 10 % à 1600 % (avant : 19 % à 375 %), barre de zoom progressive et pourcentage saisissable au clavier ; au fort zoom, seule la partie visible de la page est dessinée nette, ce qui utilise beaucoup moins de mémoire sur les grands plans.
- **Objets entre pages** : un objet (note, texte, légende, forme, tampon, image, signature, mesure, champ de formulaire…) se glisse d'une page à une autre en gardant sa taille ; un seul Ctrl+Z annule le déplacement. Un objet qui dépasse de sa page reste sélectionnable et modifiable.
- **Impression** : boîte simplifiée, les réglages moins courants sont regroupés dans « Options avancées ».
- **Texte par-dessus une image** collée avec l'outil Texte ; raccourcis Ctrl+Maj+↑ et Ctrl+Maj+↓ pour mettre un objet au premier plan ou à l'arrière-plan.
- **Mesure** : l'outil « Cote » remplace l'outil « Distance » ; les distances des fichiers existants restent affichées, modifiables et enregistrées.
- **Formulaires** : la création de champs devient l'extension intégrée « Formulaire », livrée avec l'application, active par défaut et désactivable dans Réglages > Extensions.
- **Installeur** : case « Utiliser Orical PDF par défaut pour ouvrir les PDF », qui ouvre à la fin de l'installation la page d'Orical PDF dans les paramètres Windows des applications par défaut.
- **Recherche de mise à jour** : au plus une fois par jour calendaire, avec un nouvel essai à l'ouverture suivante en cas d'échec.

Tous les changements, correctifs et points à savoir avant la mise à jour sont détaillés dans les [notes de la version 1.8.0](https://github.com/orical-app/OricalPDF/releases/tag/v1.8.0).

## Configuration requise

- **Windows.**
- Installeur : installation pour l'utilisateur courant, **sans droits administrateur**. La version portable n'installe rien.
- **Aucune connexion** n'est nécessaire pour utiliser le logiciel.

## Vérifier le téléchargement

Chaque version est accompagnée d'un fichier `SHA256SUMS.txt`. Pour vérifier que le fichier téléchargé est bien celui qui a été publié, calculez son empreinte SHA-256 (PowerShell, dans le dossier du téléchargement) :

```powershell
Get-FileHash .\OricalPDF-Setup-1.8.0.exe -Algorithm SHA256
```

Comparez la valeur obtenue avec la ligne correspondante de `SHA256SUMS.txt`. Les deux valeurs doivent être identiques (la casse des lettres ne compte pas). Si elles diffèrent, ne lancez pas le fichier et téléchargez-le de nouveau depuis la [page des versions](https://github.com/orical-app/OricalPDF/releases/latest).

## Confidentialité et fonctionnement hors-ligne

- **Aucune télémétrie**, aucun document envoyé : les PDF ouverts ne quittent jamais le poste.
- **Sans compte**, aucune donnée personnelle n'est collectée ni envoyée.
- Sans compte, la seule connexion réseau est la **recherche de mise à jour** : une requête vers orical.app, au plus une fois par jour, désactivable. Rien n'est installé automatiquement.
- Un **compte est facultatif** et ne sert qu'aux extensions payantes ; la version gratuite n'en a besoin d'aucun.

## Licence

Orical PDF est un logiciel **gratuit**, pour un usage **personnel ou professionnel**, sur autant de postes que nécessaire. Il est concédé sous licence, et non vendu, et fourni « en l'état ».

Son utilisation est régie par le **contrat de licence utilisateur final (CLUF / EULA)** d'Orical, affiché par l'installeur. Orical PDF n'est pas un logiciel open source : © Orical, tous droits réservés.

## Assistance et signalements

- Bogues et suggestions : les [issues de ce dépôt](https://github.com/orical-app/OricalPDF/issues). Indiquez la version (Réglages > À propos) et votre version de Windows, et ne joignez aucun document confidentiel.
- Questions : la [page de contact d'Orical](https://orical.app/contact.html) (contact@orical.app).

## Liens

- Site officiel : [orical.app](https://orical.app)
- Page d'Orical PDF : [orical.app/orical-pdf.html](https://orical.app/orical-pdf.html)
- Toutes les versions : [Releases](https://github.com/orical-app/OricalPDF/releases)
