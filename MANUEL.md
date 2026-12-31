# Win-Dock — manuel (v2.7.0)

Lanceur d'applications pour Windows 10 / 11, en C++ natif. Un seul .exe, sans installation. L'ancien dock en barre n'existe plus : Win-Dock est maintenant un onglet en haut de l'écran.

## Lancer
- `WinDock_x64.exe` (Windows 64 bits, par défaut) ou `WinDock_x86.exe` (32 bits). Fermer l'ancien RocketDock avant.
- Win-Dock lit `Settings.ini` dans son dossier. Au premier lancement de la 2.7.0, il ne garde que les thèmes Dark et Light et supprime les anciennes icônes RocketDock du dossier `Icons` (sauf celles encore utilisées).

## L'onglet et le panneau
- Un petit onglet rond sombre en haut de l'écran, avec des anneaux de couleurs qui tournent. Clic : le panneau glisse vers le bas, avec une ombre, à la taille de son contenu.
- Le panneau est organisé en **groupes (étages)**. Chaque groupe a un titre et ses lanceurs rangés en rangées horizontales. Une **séparation** est un trait vertical entre deux lanceurs.
- Clic sur un lanceur : il s'ouvre. Clic droit : ouvrir, modifier, retirer, ajouter. Clic en dehors ou Échap : le panneau se referme. La molette fait défiler si le contenu dépasse 80 % de l'écran.
- Glisser l'onglet le déplace le long du bord haut. Déposer des fichiers, dossiers ou raccourcis dessus les ajoute.
- Raccourci clavier : ouvrir / fermer le panneau (Paramètres > Comportement).

## Groupes, séparations, lanceurs
- Clic droit (sur un lanceur, un titre de groupe ou le fond) : **Ajouter un programme / un dossier / un lien web / un groupe (étage) / une séparation**. Un lanceur ajouté se place après celui sur lequel vous avez cliqué.
- Paramètres > **Groupes et lanceurs** : liste complète avec + Groupe, + Séparation, + Programme, + Dossier, + Lien web, Supprimer et ▲ ▼ pour réordonner. Supprimer un groupe garde ses lanceurs (ils passent au groupe précédent). Sélectionner un groupe permet de le renommer.
- Au premier lancement de la 2.7.0, les lanceurs existants sont répartis en trois groupes : Dossiers, Liens web, Programmes.

## Date et heure
- Sous l'onglet, à chaque heure pile (:00) et chaque demi-heure (:30), pendant le nombre de secondes choisi.
- Réglages : heure, date, mini-calendrier, secondes, ombre, taille (30 à 200 %), opacité, format, couleur ; masquage de l'horloge de la barre des tâches Windows (redémarre l'Explorateur).

## Paramètres (clic droit > Paramètres)
Thèmes (Dark, Light) · Apparence (écran, police, taille des icônes, largeur de la fenêtre en colonnes, taille et position de l'onglet, vitesse du glissement, opacités) · Comportement · Date et heure · Heure : apparition · Groupes et lanceurs · Mise à jour.

## Icônes
Dossier `Icons` : 47 icônes design (dossiers colorés, dossiers avec symbole, tuiles). Dans Groupes et lanceurs > Icône : `Icons\Tuile IA.png` ou le bouton « … ». Un lien web sans icône reçoit la tuile Navigateur.

## Fichiers
`Settings.ini` (configuration, groupes et lanceurs) · `Themes\` (Dark, Light) · `Icons\` (icônes).
