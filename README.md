# Harvey Deck Studio (HDS)

**Français** · [English](README.en.md)

**Un tableau de bord à touches pour ton PC, à la façon d'un Stream Deck.** Tu le construis sur le PC, et tu l'utilises sur ton téléphone ou ta tablette.

<p align="center"><a href="docs/HDS-infographie.pdf"><img src="docs/HDS-apercu.jpg" alt="Harvey Deck Studio : le même deck sur le PC et sur le mobile" width="600"></a></p>

<details>
<summary><b>Voir toute l'infographie</b></summary>

<p align="center"><img src="docs/HDS-infographie.jpg" alt="Infographie HDS : glisser-déposer, Honu, capteurs, météo, actualités, overlay, écrans secondaires, plugins et installation en trois étapes" width="800"></p>

</details>

[Télécharger l'infographie en PDF](docs/HDS-infographie.pdf)

## Ce que fait HDS
- **Un Studio sur le PC** pour composer tes pages : glisse un widget sur la grille, puis règle-le. Profils, pages, fonds personnalisés, polices et images. Quatre pages toutes prêtes : Audio, Streaming, Musique et Réunion.
- **Le même tableau sur le mobile**, à l'identique : il suffit de scanner un QR code, sans rien installer, sur le même réseau Wi-Fi. Un téléphone Android peut aussi être branché en USB.
- **Des widgets prêts à l'emploi** :
  - **Monitoring** : processeur, carte graphique, mémoire, températures, images par seconde, alertes et notifications ;
  - **Réseau** : débit, ping et Speedtest ;
  - **Horloges animées et météo** ;
  - **Audio et multimédia** ;
  - **OBS** : scènes, live, enregistrement et micro ;
  - **Discord, Twitch, YouTube et Steam** ;
  - **Actualités** d'un site ;
  - **Lancement d'applications et raccourcis.**
- **Une application Windows** qui tourne près de l'horloge, peut démarrer avec Windows et sauvegarde tes profils automatiquement. Une carte « État de HDS » montre ce qui marche ou non, et quoi faire.
- **En français ou en anglais** : Paramètres → Langue. L'installateur suit la langue de Windows.

## Installer sur le PC
1. Ouvre l'onglet **Releases** et choisis la version la plus récente.
2. Télécharge `HarveyDeckStudio-Setup-<version>.exe`, puis lance-le. Aucun droit administrateur n'est demandé.
3. **Pour une mise à jour**, installe-le par-dessus l'ancienne version, sans désinstaller. Tes profils et réglages sont conservés.

Windows 10 ou 11 (64 bits). Windows peut afficher un avertissement, car HDS n'est pas signé : **Informations complémentaires**, puis **Exécuter quand même**.

## Installer sur un téléphone ou une tablette
Dans le Studio : Paramètres → Appareils associés → « Installer HDS sur un appareil ». L'appareil doit être sur le même Wi-Fi que le PC.
- **iPad, iPhone** : scanne le QR code. Dans Safari, touche Partager → **Sur l'écran d'accueil** → Ajouter.
- **Android, avec l'application** (Android 7 et plus) : scanne le QR code et suis la page. L'APK est aussi joint à chaque version. Son numéro peut être plus ancien que celui de HDS : il ne change que si l'application change.
- **Android, sans rien installer** : ouvre l'adresse dans Chrome.

## Contenu d'une version
- `HarveyDeckStudio-Setup-<version>.exe` : l'installateur Windows ;
- `HarveyDeckStudio-Android-<version>.apk` : l'application Android, livrée aussi avec HDS ;
- les fichiers `.sha256` : leurs empreintes, pour vérifier les téléchargements.

## Confidentialité
HDS fonctionne sur ton réseau local. Il ne contacte Internet que pour :
- **la météo** (Open-Meteo) ;
- **le nom du lieu**, seulement quand tu cliques sur « Me localiser » (OpenStreetMap) ;
- **le Speedtest** (Speedtest.net, ou Cloudflare en secours) **et le ping**, seulement si tu utilises ces widgets ;
- **l'outil adb** (Google), seulement quand tu cliques sur son bouton de téléchargement ;
- **le site d'un flux d'actualités**, seulement si tu utilises ce widget. Il voit l'adresse Internet de ton PC, comme quand tu ouvres sa page ;
- **Discord et Twitch**, seulement si tu connectes leur plugin ;
- **les mises à jour** (une demande à GitHub), seulement quand tu cliques sur « Rechercher des mises à jour » ou si la recherche automatique est cochée.

## Suggestions et problèmes
Une idée d'amélioration, une fonction qui te manque, un problème ? Écris-le dans l'onglet [**Issues**](https://github.com/HarveyFrenchy/HDS/issues) (bouton « New issue »), en français ou en anglais. Un compte GitHub gratuit suffit. Je lis tout, sans pouvoir promettre de tout faire. Les messages sont publics : n'y mets ni mot de passe, ni jeton, ni donnée personnelle.

## Conditions d'utilisation
© 2026 HarveyFrenchy. HDS est gratuit pour un usage personnel, y compris pendant tes streams. Merci de ne pas le revendre ni le redistribuer modifié sans mon accord. Les composants tiers gardent leur propre licence.

HDS est un projet personnel, fourni « tel quel », sans garantie. Tu l'utilises sous ta responsabilité. Dans les limites permises par la loi, l'auteur n'est pas responsable des dommages ou pertes de données liés à son utilisation.

HDS est un projet indépendant, ni affilié à Elgato, Corsair, Discord, Twitch, YouTube, Steam, OBS ou aux autres marques citées, ni approuvé par elles. Ces marques appartiennent à leurs propriétaires.

## Licences et crédits
- Données météo : [Open-Meteo.com](https://open-meteo.com/) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)).
- Noms de lieux : [© OpenStreetMap contributors](https://www.openstreetmap.org/copyright) (ODbL).
- Icônes : [Lucide](https://lucide.dev), licence ISC.
- Drapeaux des infographies : [flag-icons](https://github.com/lipis/flag-icons), licence MIT ([texte](docs/LICENCE_flag-icons.txt)).
- Les autres licences sont livrées avec l'application.
