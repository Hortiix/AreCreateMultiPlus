# CreateMulti – Guide d'installation
 
L'installation prend environ 10 minutes, et tu ne la fais qu'une fois par version du modpack.
 
**Lien du modpack (toujours la dernière version) :**
 
```
https://github.com/Hortiix/AreCreateMultiPlus/releases/latest/download/AreCreateMulti.mrpack
```
 
## Avant de commencer
 
Il te faut trois choses :
 
- **Prism Launcher**, installé et fonctionnel. Si tu ne l'as pas encore, télécharge-le sur [prismlauncher.org](https://prismlauncher.org).
- **Un compte Microsoft qui possède Minecraft Java Edition**, ajouté dans Prism via *Comptes* (en haut à droite) → *Gérer les comptes* → *Ajouter Microsoft*.
- **Un PC avec au moins 16 Go de RAM.** Le modpack est lourd, et le jeu seul a besoin de 6 à 8 Go.
- **Être sur la whitelist du serveur.** Contacte **Hortix** sur Discord et envoie-lui ton **pseudo Minecraft** exact. Sans ça, tu ne pourras pas te connecter, même avec le modpack installé.
 
Tu n'as pas besoin d'installer Java, NeoForge ou des mods toi-même. Prism s'occupe de tout.
 
## Installer le modpack
 
1. Copie le lien du modpack (en haut de cette page).
2. Ouvre Prism Launcher et clique sur **Ajouter une instance** (en haut à gauche).
3. Dans la colonne de gauche, choisis **Importer**.
4. Colle le lien dans la case et clique sur **OK**.
5. Attends pendant que Prism télécharge Minecraft, NeoForge et tous les mods. La première fois, ça peut prendre quelques minutes.
6. Une fois terminé, une nouvelle instance apparaît dans ta liste.
 
Si Prism affiche une fenêtre qui te demande de télécharger certains fichiers à la main, clique sur chaque lien et télécharge le fichier. Prism le détectera automatiquement.
 
## Utiliser un autre launcher
 
Prism est recommandé, mais le même lien fonctionne dans ces launchers :
 
| Launcher | Comment importer |
| --- | --- |
| [Modrinth App](https://modrinth.com/app) | Télécharge le fichier avec le lien, puis glisse-le dans l'application (ou double-clique dessus). |
| [ATLauncher](https://atlauncher.com) | *Instances* → *Importer*, puis choisis le fichier téléchargé. |
| [GDLauncher](https://gdlauncher.com) | *Ajouter une instance* → *Importer*, puis choisis le fichier téléchargé. |
| [MultiMC](https://multimc.org) | Même procédure que Prism : *Ajouter une instance* → *Importer* → coller le lien. |
 
Le launcher officiel de Minecraft et l'application CurseForge ne savent pas importer ce format. Pour ceux-là, installe plutôt Prism.
 
Les menus de ces launchers ne sont pas identiques à Prism, mais les autres étapes de ce guide (mémoire, connexion au serveur, mises à jour) restent les mêmes.
 
## Donner assez de mémoire au jeu
 
Règle la mémoire du jeu sur **6144 Mo** (6 Go), ou sur **8192 Mo** (8 Go) si ton PC a 32 Go de RAM.
 
1. Fais un clic droit sur l'instance et choisis **Modifier**.
2. Va dans **Paramètres** → **Java**.
3. Coche **Mémoire**.
4. Mets la **mémoire minimale** et la **mémoire maximale** à la valeur ci-dessus.
5. Ferme la fenêtre. Le changement est enregistré automatiquement.
 
Ne dépasse pas la moitié de la RAM totale de ton PC, sinon le jeu et ton PC ralentiront tous les deux.
 
## Lancer le jeu et rejoindre le serveur
 
1. Sélectionne l'instance et clique sur **Lancer**.
2. Patiente. Avec autant de mods, le premier démarrage prend 2 à 5 minutes, et la fenêtre peut sembler figée. C'est normal.
3. Dans le menu principal, clique sur **Multijoueur**.
4. Si le serveur est déjà dans ta liste, double-clique dessus. Sinon, contacte **Hortix** sur Discord pour obtenir l'adresse du serveur, puis clique sur **Ajouter un serveur** et entre-la. Envoie-lui aussi ton **pseudo Minecraft** pour qu'il t'ajoute à la whitelist : sans ça, la connexion sera refusée.
5. Clique sur **Terminé**, puis sur **Rejoindre le serveur**.
 
Lors de ta première connexion, accepte la configuration du chat vocal si elle s'affiche. Tu pourras changer ton micro plus tard avec la touche **V**.
 
## Quand il y a une mise à jour
 
Quand le modpack est mis à jour, tu reçois un message sur Discord. Ton ancienne instance ne peut plus rejoindre le serveur : il faut installer la nouvelle version.
 
1. Refais les étapes de **Installer le modpack**, avec le même lien. Prism crée une nouvelle instance, par exemple avec « (1) » à la fin du nom.
2. Garde tes réglages et ta carte : clic droit sur l'**ancienne** instance → **Dossier**, et copie :
    - le fichier `options.txt` (tes touches, réglages vidéo et volume) ;
    - le dossier `xaero` (ta minimap, ta carte du monde et tes waypoints). S'il existe, copie aussi `XaeroWaypoints` et `XaeroWorldMap`.
 
    Ensuite, clic droit sur la **nouvelle** instance → **Dossier**, et colle-les en remplaçant ce qui existe déjà.
3. Règle à nouveau la mémoire sur la nouvelle instance (voir **Donner assez de mémoire au jeu**).
4. Clic droit sur l'ancienne instance → **Supprimer**.
5. Facultatif : clic droit sur la nouvelle instance → **Renommer** pour retirer le « (1) ».
 
Tes constructions et tes objets sont stockés sur le serveur : tu ne perds rien en supprimant l'ancienne instance.
 
## Dépannage
 
| Problème | Solution |
| --- | --- |
| « Mod rejections » ou « mismatched mod list » en te connectant | Ton modpack n'est pas à jour. Installe la dernière version (voir **Quand il y a une mise à jour**). |
| Le jeu plante pendant le chargement | Vérifie que la mémoire est réglée sur au moins 6144 Mo. Si ça plante encore, envoie sur Discord le dernier fichier du dossier `logs` de l'instance. |
| « Out of memory » ou FPS très bas | Monte la mémoire à 8192 Mo si ton PC a 32 Go, et baisse la *Distance d'affichage* à 8 dans *Options* → *Paramètres vidéo*. |
| « You are not whitelisted on this server » | Contacte **Hortix** sur Discord avec ton pseudo Minecraft exact pour être ajouté à la whitelist. |
| L'import échoue ou s'arrête en cours | Vérifie ta connexion internet et relance l'import avec le même lien. |
| La fenêtre du jeu semble figée au premier lancement | Attends jusqu'à 5 minutes. Le premier lancement crée des caches et il est bien plus lent que les suivants. |
 
Toujours bloqué ? Demande sur Discord avec une capture d'écran de l'erreur.
 
