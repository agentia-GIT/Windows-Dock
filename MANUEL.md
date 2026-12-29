# Win-Dock — manuel (v2.5.0)

Dock d'applications pour Windows 10 / 11, en C++ natif. Un seul .exe, sans installation.

## Lancer
- `WinDock_x64.exe` (Windows 64 bits, par défaut) ou `WinDock_x86.exe` (32 bits).
- Le dock lit `Settings.ini` dans son dossier. Fermer l'ancien RocketDock avant.

## Le dock
- **Survol** : zoom des icônes, nom de l'icône, ronds aux extrémités.
- **Rond à 4 flèches** (début du dock) : glisser pour déplacer. Près d'un bord, le dock s'ancre ; ailleurs, il flotte. Alt + glisser fonctionne aussi.
- **Pastille − | +** au-dessus du rond de déplacement : taille des icônes au repos.
- **Rond horloge** (fin du dock) : au survol, heure, date et mini-calendrier à côté du dock. Clic droit : réglages Date et heure.
- **Pastille − | +** sous le rond horloge : taille de la date et de l'heure (30 à 100 % de la barre du dock).
- **Glisser-déposer** : déposer des programmes, raccourcis ou dossiers sur le dock les ajoute.

## Raccourcis vers des dossiers
- Clic droit sur le dock > **Ajouter un dossier…**, ou Paramètres > Éléments > **Ajouter un dossier…**
- Plusieurs dossiers peuvent être choisis en une fois ; chacun devient un raccourci qui s'ouvre dans l'Explorateur.
- Chaque nouveau dossier reçoit une icône `Icons\Dossier <couleur>.png` différente (modifiable dans Éléments > Icône).

## Icônes design (dossier `Icons`)
47 icônes 256 px : dossiers de 10 couleurs, dossiers avec symbole (Documents, Images, Musique, Jeux, Code, IA, Audio, Audio-Video, Casque, Cinema…) et tuiles (IA, IA Robot, IA Chatbot, Audio, Casque, Video, Audio-Video, Terminal, Navigateur…).
Dans Éléments > Icône, saisir `Icons\Tuile IA.png` ou utiliser le bouton « … » (il ouvre le dossier Icons).

## Paramètres (clic droit > Paramètres)
Thèmes · Apparence · Comportement · Date et heure · Heure : affichage · Éléments · Mise à jour.
- **Heure : affichage** : survol seulement / maintenu N secondes (1 à 60) / permanent ; apparition automatique à chaque heure pile ; masquage de l'horloge de la barre des tâches Windows (redémarre l'Explorateur).
- **Mise à jour** : bouton de mise à jour directe ; `Settings.ini` n'est jamais modifié.

## Fichiers
`Settings.ini` (configuration et éléments) · `Themes\` (thèmes) · `Icons\` (icônes).
