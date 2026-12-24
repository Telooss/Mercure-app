# Mercure

**Un lecteur musical de bureau pour Windows : les vrais sites de SoundCloud, Spotify et Apple Music dans un panneau, et un visuel liquide qui bouge avec le son.**

### [Télécharger Mercure 0.2.1](https://raw.githubusercontent.com/Telooss/Mercure-app/main/Mercure-0.2.1-installation.exe)

Windows 11, 64 bits. Au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur », car l'installateur n'a pas de certificat payant : « Informations complémentaires », puis « Exécuter quand même ».

Ensuite, Mercure se met à jour tout seul. Chaque mise à jour est signée, et l'app refuse un fichier dont la signature n'est pas la bonne.

## Vie privée

- Mercure n'a pas de compte, pas de statistiques et pas de serveur. Ton blaze et tes réglages restent sur ton PC.
- Tu te connectes toi-même sur le site de ton service. Mercure ne lit pas ton mot de passe.
- Le son est analysé en mémoire pour animer le visuel, puis oublié.
- Au lancement, Mercure demande à GitHub s'il existe une version plus récente. GitHub voit donc ton adresse IP, comme pour n'importe quel site. Ça se coupe dans les réglages.
- Les sites sont affichés par WebView2, le navigateur de Windows. Eux et Microsoft appliquent leurs propres règles.
- Tout est dans `%LOCALAPPDATA%\dev.mercure.lecteur`. Supprimer ce dossier efface tes réglages et te déconnecte.

Projet perso, en cours. Sans lien avec SoundCloud, Spotify, Apple ou Microsoft.
